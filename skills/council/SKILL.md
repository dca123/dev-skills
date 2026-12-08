---
name: council
description: "Council: several models work one question blind through subagents, and a lead checks and merges their output. Use for a council, a second opinion, or a cross-model review or investigation."
---

# Council

Done means the user has the council's result: each seat reported as ran, failed or unavailable, and each finding they might act on labelled with who raised it and whether you checked it.

The user's instructions win over this skill, and a project's model routing in `AGENTS.md` wins over the seats suggested here.

## Parts

- **Lead**: you. You write the brief, start the seats, check their output and report. You own every edit and every message to the user.
- **Seat**: one subagent, set by a model, a reasoning effort and a lens.
- **Brief**: one file all seats read. Seats start with no history, so it carries the question, the pinned target (commit, file or document), the scope, the sources, the decisions already settled, and each seat's output path. State facts and leave out the answer you expect.
- **Blind start**: seats run in parallel and see none of each other's work on the first pass. Their agreement means something only because of this.
- **Read-only seats**: seats read, run checks and write their own report. Only the lead changes files.
- **Output folder**: outside the repository. It holds the brief, one report per seat and your summary.

## Settings

Set these for the goal. The shapes below are starting points.

- **Seats and models.** Default to the daily drivers, Opus and Sol. Independence comes from vendors, so a second view comes from the other vendor. A higher tier (Fable, Astra) gives depth, not independence. Raise effort to `xhigh` before switching tier. Escalate a seat when the question is open-ended, spans systems or production data, follows two failed fixes that shared a premise, is still disputed after the cross-check, or is costly to get wrong (data loss, sync, concurrency, security).
- **Lens**: the same brief for every seat to compare judgments, or one lens each for coverage.
- **Evidence bar**: proven by a run, or reasoned from code and docs with exact citations. Correctness can usually be proven; design and maintainability are judgment calls.
- **Verification**: check every claim the user might act on, against the code, a run, or the other vendor.
- **Combining**: merge findings by owning cause and keep who raised each. When seats agree on the facts but differ on the fix, keep both as a trade-off.
- **Rounds**: loop fix-and-review only where there is a right answer. For judgment calls, run one pass plus a cross-check and let the user decide.

| Goal | Seats | Evidence | Combining and rounds | Who acts |
|---|---|---|---|---|
| Correctness review | 2 to 3 vendors, same brief | runs where possible | merge by cause; fix and re-review until satisfied or out of budget | lead fixes |
| Maintainability review | 2 vendors, same brief | reasoned, cited | merge by cause; one pass plus cross-check | user decides |
| Second opinion | 1, the other vendor | reasoned | one report, checked | user decides |
| Root-cause investigation | 2 vendors, escalated | labelled measured, read or inferred | compare and flag differences | user decides |
| Stress test | 2 to 3 adversaries | proven by a run | proven findings only, by cause | user decides |
| Options or design | 2 to 3 builders | the artifact | pick a base, graft the best of the rest | lead builds |
| Coverage sweep | one seat per slice | per slice | every slice reports or is named as a gap | user decides |

## Running it

- Fix what you already know is wrong before starting, so seats spend their time on the unknown.
- Check each report as it arrives, while the others run. A seat's claim is a lead until the code, a run or the other vendor confirms it.
- When seats still disagree after checking, show both positions in a few lines each, with the evidence that would settle it.
- Keep each round to the brief's question. Record findings outside it as follow-ups.
- When a seat is unavailable, run with the seats you have and report the gap.

## Report

Lead with what the user should do or decide. Then list the seats (model, effort, ran or not), the merged findings with provenance and check status, open disagreements, and what nobody checked. End with the output folder's path.
