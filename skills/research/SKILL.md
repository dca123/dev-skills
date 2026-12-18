---
name: research
description: "Research a question using external evidence. Use for natural requests like 'research this', deep dives, comparisons of existing approaches, and investigations of how others solve a problem in practice."
---

# Research

Answer the question with evidence the reader can check. The lead owns the conclusion, including what remains uncertain and whether it matters to the decision.

## Choose the scope

Resolve “this” from the conversation. Ask only if the missing context would change what to investigate. Respect the user's scope, time budget and model choices. Research does not authorize implementation, publication or paid experiments.

- **Bounded question:** investigate directly. A current primary source can settle a precise factual question. No team or report directory required.
- **Broad question:** split the work when separate lines of evidence could change the answer. Start with implementation, practitioner experience and counterevidence, or divide by topic if that gives better coverage. Drop redundant assignments. If delegation isn't available or allowed, cover the relevant perspectives yourself and don't claim independent review.
- **Independent judgments requested:** give each researcher the same neutral question instead of dividing it. Use `council` for a blind cross-model review or second opinion when available.

## Run a broad investigation

Write a short, answer-neutral brief: the decision, constraints, questions, and what evidence would distinguish the options. For substantial work, retain the brief, individual notes and synthesis in a fresh directory outside the checkout unless directed otherwise. Keep private data out of shared briefs and public searches.

Launch independent assignments in parallel where allowed. Give each researcher the brief, one scope, a unique output path and the absolute path to [the researcher instructions](references/researcher.md). Do not share a preferred conclusion or sibling findings. Ask for a short handoff with decisive links and gaps.

Use the current model as lead. Follow local model and approval rules. When available, a starting mix for three assignments is Sonnet 5.5, Terra 6.1 and Sonnet 5.5 at high effort. Mix families for different perspectives, not assumed specialties. Model availability does not justify extra assignments.

## Verify and answer

Open the original evidence behind claims that drive the decision, conflict, surprise, or rest on weak support. Check implementation against documentation when behavior matters. Trace repeated citations to their origin: two reports citing one experiment are one observation.

If a remaining uncertainty could reverse the answer, commission a focused independent check where allowed. Give the verifier the disputed question and evidence to inspect, not the answer to defend. Prefer a different family from the original researcher, such as Sol 6.2 or Sonnet 5.5 at high effort. Otherwise state the gap rather than launching another round.

Lead with the answer. Link decisive claims to sources, distinguish observations from recommendations, and explain material disagreements or missing evidence. Say what would change the conclusion. For substantial work, link the retained notes and identify any failed assignments. Do not turn a simple answer into a process report.
