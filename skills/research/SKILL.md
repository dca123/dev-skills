---
name: research
description: "Research a question using external evidence. Use for natural requests like 'research this', deep dives, comparisons of existing approaches, and investigations of how others solve a problem in practice."
---

# Research

Answer the question with evidence the reader can check. The lead owns the conclusion, including what remains uncertain and whether it matters to the decision.

## Choose the scope

Resolve “this” from the conversation. Ask only if the missing context would change what to investigate. Respect the user's scope, time budget and model choices. Research does not authorize implementation, publication or paid experiments.

Delegate broad questions: those where separate lines of evidence, such as implementation, practitioner reports and counterevidence, could each change the answer. Delegate also when the user asks for independent investigations or a challenge to a conclusion.

Investigate bounded questions directly. A current primary source can settle a precise factual question. No council or report directory required.

## Delegate through council

For delegated research, load the installed `council` skill and act as its lead. Use its model routing, blind assignments, output folder, verification and reporting rules. Don't start a second team. If council or delegation is unavailable or disallowed, investigate directly and state which independent checks were not possible.

Choose council settings for the question:

- **Coverage sweep** for broad questions. Split by implementation, practitioner experience and counterevidence, or by topic when that gives better coverage. Drop overlapping slices. For three slices, suggest Sonnet 5.5, Terra 6.1 and Sonnet 5.5 at high effort, subject to user and local routing rules. These are research defaults, not model specialties.
- **Same brief, independent judgments** when the user asks for independent investigations. Each seat tackles the whole question without seeing the others' conclusions.
- **Stress test** when asked to challenge a conclusion. Distinguish demonstrated failures from hypothetical risks. If no test is feasible, request a second opinion rather than claim proof.

In council's brief, include the decision, constraints, evidence that would distinguish the options and the absolute path to [the researcher instructions](references/researcher.md). Ask every seat to follow them instead of invoking this skill again. Keep private data out of shared briefs and public searches.

## Verify and answer

Open the original evidence behind claims that drive the decision, conflict, surprise, or rest on weak support. Check implementation against documentation when behavior matters. Trace repeated citations to their origin: two reports citing one experiment are one observation.

If uncertainty remains after checking the sources and could reverse the answer, use council's **second opinion** for that claim alone. Give the verifier the disputed question and evidence to inspect, not an answer to defend. Otherwise state the gap without another round.

Lead with the answer. Link decisive claims to sources, distinguish observations from recommendations, and explain material disagreements or missing evidence. Say what would change the conclusion. For council runs, save this synthesis alongside the seat reports and link the notes.
