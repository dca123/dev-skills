# Profiling builds, pushes and recordings

Read [CONTEXT.md](CONTEXT.md) for the terms. This file covers how to get a profile shell and a benchmark shell running a chosen bundle, record a flow, and time it. The method (agreeing on the claim, attribution, one change at a time, proof) is in [SKILL.md](SKILL.md).

## Destination

The device runs a shell of the chosen mode, and that shell runs the exact bundle you built from the checkout. For a profile shell, both recorders are connected and idle. Swapping the JavaScript never needs a native rebuild.

Done means an acknowledgement from the running bundle, in the right mode. For profile mode it also means a test capture that exported a React profile and a CPU profile, both non-empty.

## The loop

```text
             native change? ──yes──▶ rebuild the shell (rare)
                   │no
                   ▼
  checkout ──▶ bundle (profile or benchmark) ──▶ push ──▶ acknowledgement
                                                            │
             ┌──────────────────────────────────────────────┤
             ▼ profile mode                                 ▼ benchmark mode
   capture a flow: React + CPU profile          ≥5 runs a side, alternating A/B
   reduce → cost mapped to source               verdict against the noise floor
             │                                              │
             └──── change one thing, push again ◀───────────┘
                                                            │ winning bundle
                                                            ▼
                                        Release: embed those exact bytes, check once
```

| | Profile shell | Benchmark shell | Release |
|---|---|---|---|
| Native code | Release, plus whatever the CPU profile needs | Release, unchanged | Release, unchanged |
| JavaScript | Production, React profiling renderer | Production, production renderer | Production, embedded |
| Bundle source | Local server | Local server | Embedded |
| Use it for | Finding where the time goes | The numbers you report | One check before merging |
| Its timings | Diagnostic: profiling adds overhead | The ones that count | Not for comparison |

All three use the app's real bundle ID and keep its data. Install over the existing app. Uninstalling or reinstalling wipes the signed-in session and the local database.

## Shells

A shell is built once and reused for every JavaScript change. Rebuild it only for a native dependency, native configuration, or a capability the shell lacks.

**A Debug build is the wrong profile shell.** It runs React's development checks and unoptimised native code, so it profiles code you don't ship.

The profile shell has to prove both recordings before anyone relies on it. A React profile on its own isn't enough. Capability that was compiled out of the native code can't be added from JavaScript:

- **React profile:** the bundle selects React's profiling renderer and connects to React DevTools early in startup. This is a bundle setting, so any Release shell that loads bundles can produce one.
- **CPU profile:** the native code has to include React Native's inspector. The prebuilt React Native core leaves it out of Release, so the profile shell builds React Native from source with the inspector enabled.

The benchmark shell is an ordinary Release build that loads its bundle from the local server. Nothing in it is there for profiling.

## Bundles and pushes

Build each bundle from the checkout as a production export: no development mode, minified. Give a profile bundle the profiling renderer, and keep function and class names so profiles stay readable. A benchmark bundle gets neither. Keep the source map with the bundle, and identify the pair by hash.

Serve a fixed set of bytes. A server that rebuilds on request can hand the device a different bundle from the one you hashed.

A push is done only when the running bundle acknowledges itself by name. These do **not** prove a push:

- a reload command returning success;
- the server listening, or the device downloading the bundle;
- the debugger finding a target, or a React tree appearing.

Activate a new bundle by relaunching the app with the device unlocked.

## Recording

- **Connect both recorders over the LAN address.** The development server drops debugger connections whose origin doesn't match its configured host, so a page opened on `localhost` disconnects.
- **Run React DevTools as a desktop app,** with `ELECTRON_RUN_AS_NODE` unset. Start it before the push.
- **Keep each recording under a minute.** Long CPU recordings on an iPad can run the app out of memory while exporting.
- **Mark the flow window** with markers the app emits at its start and end. Save it beside each trace as `<trace>.flow.json`.
- **Leave out the export itself.** React DevTools' export shows up in the CPU profile as a task of several hundred milliseconds that isn't app work.
- **Expect no remote evaluation.** In Release, `Runtime.evaluate` is unsupported, so prove which code ran from the acknowledgement, not from evaluating code in the app.

In manual mode, the person records and the agent leaves both recorders alone. In loop mode, the agent drives the flow with the project's device automation. Each run records evidence that the work completed.

## Timing

- **Time on the physical device the claim is about.** Simulator timings are a different workload.
- **Agree the endpoint before measuring,** for example "Save tapped → worksheet visible and usable". Tool timestamps and React commit times aren't visible-ready times, and native animations need a screen recording.
- **Probes inflate timings.** Measure the baseline and candidate with the same instrumentation, or with none.
- **Keep each pair alike:** same fixture, account, aircraft and input. A pair that differs in any of these compares two workloads.
