---
name: research
description: "Research a question using external evidence. Use for natural requests like 'research this', deep dives, comparisons of existing approaches, and investigations of how others solve a problem in practice."
---

# Research

Answer the question with evidence the reader can check. You're done when every gap that could reverse the answer has been searched, and the answer names any that stayed open.

Read [the researcher instructions](references/researcher.md) before your first search. They set the evidence rules for you as well as for any seats.

## Choose the approach

The user usually just says "research this". Choose from the question and start:

- **One good source could settle it**, such as a spec, a price or whether a feature exists: investigate directly.
- **Several kinds of evidence could each change the answer**: lead a `council`, using the shape that fits.
  - **Coverage sweep**, the usual choice: one slice per seat, by topic or by implementation, practitioner experience and counterevidence. Default to Sonnet 5.5, Terra 6.1 and Sonnet 5.5 at high effort.
  - **Same brief for every seat**: the answer is a judgment call that one researcher could get wrong.
  - **Stress test**: there is already a conclusion, and being wrong would be costly.

Give seats the absolute path to the researcher instructions in place of this skill. Keep private data out of briefs and searches.

## Close the gaps

Start with what the reports, or your own first pass, didn't find. List each gap, unsearched source and "what would change this" item that could reverse the answer, and run new web searches for each before re-checking what was found. Use the harness's search tools (in Pi, `tools.web_search` and `tools.fetch_content` through `codemode`), not `curl`. Anything your answer lists as able to change it must be something you searched.

Then open the original source behind each claim the answer depends on. Two reports citing one source count once.

## Answer

Lead with the answer, and put any gap that is still open beside the conclusion it could change, with what you searched for. Link the claims that matter, and separate what sources show from what you recommend.
