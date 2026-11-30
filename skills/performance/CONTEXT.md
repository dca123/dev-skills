# Profiling

Profiling finds why a flow in a React Native app is slow and proves that a change made it faster, on the same device and the same Release native code.

## Language

### Builds

**Shell**:
The native app installed on the device. It loads its JavaScript from a local server instead of embedding it, so one shell serves many bundles.
_Avoid_: build, binary, app (when the native part is meant)

**Profile shell**:
A shell with Release native code that can also record both a React profile and a CPU profile.
_Avoid_: debug build, profiling build, dev build

**Benchmark shell**:
A shell with ordinary Release native code and nothing added for profiling. Its timings are the ones that count.
_Avoid_: clean build, release build

**Release**:
The shipped app, with its bundle embedded and no local loader.
_Avoid_: production build, final build

**Mode**:
Profile or benchmark. A shell and a bundle each have one, and a push pairs a bundle with a shell of the same mode.

### Bundles

**Bundle**:
Production JavaScript and its source map, frozen and identified by hash. A profile bundle carries React's profiling renderer; a benchmark bundle carries the production renderer.
_Avoid_: JS, build, update

**Candidate**:
A bundle under test. The bundle it is compared against is the **baseline**.

**Push**:
Delivering a bundle to a shell and proving that the shell is running it.
_Avoid_: reload, deploy, OTA

**Delivery receipt**:
The server's record that the device downloaded a specific bundle. It proves transfer, not execution.

**Acknowledgement**:
A message sent by the running bundle that names the bundle. It is the proof that a push worked.
_Avoid_: reload response, "connected"

### Recording

**Flow**:
One user interaction being measured, with a start, an end and evidence that its work completed.
_Avoid_: scenario, test, journey

**Flow window**:
Where a flow starts and ends inside a recording, in milliseconds from the recording's start.

**React profile**:
A recording of which components rendered, how long each took, and why.
_Avoid_: React trace, component trace

**CPU profile**:
A recording of which JavaScript functions ran and for how long.
_Avoid_: JS trace, performance trace, Hermes trace

**Capture**:
One recording session around a flow, producing a React profile, a CPU profile or both.

**Reduction**:
A ranked, queryable summary of a capture's flow window, with each cost mapped to source.

### Measuring

**Run**:
One timed pass of a flow on the benchmark shell. A **warmup** is a run that is not counted.

**Noise floor**:
The smallest difference between two sides that counts as real.

**Limiter**:
The resource or code path that bounds a flow's time after a change.

**Verdict**:
Faster, slower, no measurable difference, or inconclusive.

### Ways of working

**Manual mode**:
The agent prepares the shell, the bundle and both recorders; the person records.

**Loop mode**:
The agent makes one change, pushes, measures, and keeps or reverts it, then repeats.
_Avoid_: auto mode, hill-climb (as a mode name)
