# Changelog

## Unreleased

- README reordered: tagline → demo visual → install → why different
  → examples. Added illustrative sample-output card (`assets/demo.svg`,
  clearly labelled fictional, not a recording).
- Two complete fictional examples: 4-hour revise/FAQ mode and
  28-effective-hour artefact roadmap, linked from the README top.
- `evals/` with five checkable fixture cases (mode selection,
  hours-not-days, no fabrication, labelled company claims, course
  band) and manual run instructions.
- `SKILL.md` trimmed: FAQ-mode spec moved to
  `references/faq-mode.md` (loads only in that mode); band table has
  one canonical home.
- Fixed `skill.yaml` name to `interview-roadmap`; added version
  metadata (0.1.0).
- Added CONTRIBUTING and issue templates.

## 0.1.0 — 2026-12-22

Initial release.

- General-purpose interview-prep skill: infers domain, role family,
  seniority, and transition type from resume + JD.
- Effective prep hours (days × hours/day, or total hours under
  2 days) select the mode: revise/FAQ with awareness cards at low
  hours, roadmap with artefacts/courses only as hours allow.
- Evidence grading (strong/partial/gap), sourced/inferred/unknown
  company-pattern claims, AI-check trap scan, honesty rules.
