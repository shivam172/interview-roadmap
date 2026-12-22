# Contributing

Feedback is welcome — especially from real prep runs.

## Most useful contributions

- **Run reports:** you used the skill for a real interview. What
  mode/band did it pick, what did it get right, where did the output
  need correction? Anonymise: no employer names, no resume content,
  no internal details. Open a "Feedback / run report" issue.
- **Eval cases:** a new fixture in `evals/cases/` — fake JD + resume
  + time input with checkable expected properties. See
  `evals/README.md` for the format. Properties that can fail are the
  point.
- **Skill fixes:** a behaviour rule that misfired (wrong band,
  fabricated evidence, unlabelled company claim, plan that didn't
  fit the hours). Quote the output line and the rule it broke.

## Ground rules

- Keep `SKILL.md` lean: detailed templates belong in `references/`
  so they load only when needed. The effective-hours band table has
  one canonical home (Inputs); reference it, don't restate it.
- Never weaken the honesty rules (no fabricated evidence, labelled
  company claims, awareness ≠ experience, plans fit the hours).
  Changes there need a strong argument and an eval case.
- Examples and fixtures must be fictional. Real resumes and real
  prep plans never belong in this repo.
- Update `CHANGELOG.md` under Unreleased with your change.

## Before opening a PR

Run at least eval cases 01 and 02 against your change and note the
result in the PR. If you changed mode/band behaviour, run all five.
