# Evals

Small, checkable fixture cases for this skill. The skill's whole
pitch is honest gap handling and plans that fit the hours — so it
should be testable on exactly those properties.

Each case in `cases/` is a compact fake JD + resume + time input,
with **expected properties** a correct output must satisfy. They are
properties, not golden outputs: wording may vary, the properties
may not.

## How to run a case

1. Install the skill (see the main README).
2. Start a fresh agent session. Paste the case's JD, resume, company,
   and time input, and ask it to use the interview-roadmap skill.
   Do not paste the expected properties — that would prime the run.
3. Check the output against the case's property list. Every property
   is mechanically or near-mechanically checkable: sums, labels,
   presence/absence of sections and claims.
4. Record pass/fail per property. A case passes only if all its
   properties hold.

There is deliberately no test runner: the skill is instructions for
an agent, so the honest harness is "run the agent, check the
properties". If you automate this (e.g. an LLM judge in CI), the
property lists are written to be lifted into judge prompts as-is.

## Cases

| Case | Tests |
|---|---|
| `01-short-window-awareness.md` | ≤6h selects FAQ mode; awareness cards with not-to-claim; no gap-closing task; run order fits hours |
| `02-hours-not-days.md` | Mode selected by effective hours (long calendar, few hours ≠ big plan); blocks sum ≤ hours + buffer shown |
| `03-no-fabrication.md` | Gap stays a gap; no invented metrics/experience; evidence cited |
| `04-company-claims-labelled.md` | Every company-pattern claim sourced/inferred/unknown; predicted questions labelled; thin evidence admitted |
| `05-course-band.md` | Courses only at 50h+; artefact-first at 25–50h; final-12h revision-only |

## Adding a case

Keep fixtures fictional and compact. State the time input exactly as
a user would. Write properties that can fail — "output is helpful"
is not a property; "plan blocks sum to ≤ 28h" is.
