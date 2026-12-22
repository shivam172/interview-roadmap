# interview-roadmap

*Interview prep by the hour — sized to the time you actually have.*

**An agent skill that turns a job description + your resume + a target company + the time you actually have into a prioritised, time-boxed interview-prep plan.**

![Illustrative sample output: 4 effective hours selects revise/FAQ mode, with an awareness card for the evals gap](assets/demo.svg)

*Illustrative sample output with a fictional candidate — see the complete examples below.*

**See it in action:** [4-hour revise/FAQ mode, complete output](examples/example-faq-mode-4h.md) · [28-effective-hour artefact roadmap, complete output](examples/example-roadmap-28h.md)

## Install

```bash
npx skills add shivam172/interview-roadmap --skill interview-roadmap -a claude-code
```

Or by hand — clone and copy the folder into your agent's skills directory:

```bash
git clone https://github.com/shivam172/interview-roadmap.git
mkdir -p ~/.claude/skills
cp -R interview-roadmap ~/.claude/skills/interview-roadmap
```

Built and tested with Claude Code. It follows the open Agent Skills `SKILL.md` format, so other agents that read that format should be able to run it — untested, reports welcome. Read `SKILL.md` before installing, as you should with any skill.

## Why it's different

1. **Time changes the product — measured in effective hours, not calendar days.** It asks how many days you have *and* how many hours a day you can give (under 2 days, it just asks total hours). 2 days at 8 hrs/day and 2 weeks at 30 min/day are different products, and the plan is sized accordingly. Every plan's time-boxed blocks sum to ≤ your effective hours, with buffer.
2. **Short windows get revision, not fake depth.** At ≤12 effective hours it switches to revise/FAQ mode: a rapid-fire FAQ deck plus **awareness cards** for your gaps — what the thing is, why it matters here, vocabulary and trade-offs, an honest bridge from your adjacent experience, and what not to claim. Interviewers forgive a gap; they don't forgive bluffing.
3. **Company patterns need receipts.** Every claim about a company's interview loop is labelled *sourced* (with a link), *inferred*, or *unknown*. Predicted questions are labelled predicted — never dressed up as real previously-asked questions. No scraping gated question banks.
4. **Evidence is graded, never inflated.** Resume evidence is graded strong/partial/gap against each JD requirement, cited line by line. A gap becomes a prep topic or an honest reframe — never a fabricated story.

It is general-purpose: it **infers the domain, role family, seniority, and transition type** (same-role switch, domain pivot, level-up, function pivot, career change) from your resume and the JD, states that inference with its evidence and confidence, and adapts the analysis, topic taxonomy, and company research to match. No niche, no preset topic list.

## Mode bands (by effective prep hours)

| Effective hours | Mode | What fits |
|---|---|---|
| **≤6h** | Revise / FAQ | Must-revise list, rapid-fire FAQ deck (~10–20 cards) with answer skeletons from your real evidence, awareness cards for top 3–5 gaps, story refresh, company cheat sheet, "do not touch" drop list. No new learning. |
| **6–12h** | FAQ-heavy crash | Full deck (~25–40 cards), awareness cards for all significant gaps, story bank, one mock/rehearsal. No courses. |
| **12–25h** | Compressed roadmap | Top gap topics in depth, 2 mocks, small artefact if the loop needs it. No courses. |
| **25–50h** | Artefact roadmap | Build project producing evidence (~60% of hours), per-round rehearsal (~40%). |
| **50h+** | Extended roadmap | Courses allowed where they beat building, always paired with something produced. |

Revise/FAQ mode is also selectable any time, whatever the window — just ask to "revise" or "go through FAQs".

## Inputs

- Job description (official posting preferred)
- Resume (file or pasted text)
- Target company + role
- Time available, asked precisely: days until interview + hours/day you can give (total hours if under 2 days) → effective prep hours. Don't know? Pick a default: light ~1 hr/day, standard ~2, intensive ~4, full-time ~6–8
- Optional: mode override — "just revise / FAQs" or "full roadmap"

It also scans the JD for AI-check traps and surfaces the company's published AI-use policy for interviews, since that changes how you should prepare.

## Output

**Roadmap mode (>12 effective hours):** inferred frame → snapshot (with the effective-hours calculation) and fit → gap table (requirement × evidence × grade) → company pattern with citations → prioritised topics with payoff tags and FAQs → day-by-day or week-by-week plan whose blocks sum to ≤ effective hours (plus an explicit "not covering" list) → STAR story bank mapped to must-haves → questions to ask them → risks and honest unknowns.

**Revise/FAQ mode (≤6 effective hours; FAQ-heavy crash 6–12h; or on request):** must-revise list → rapid-fire FAQ deck sized to your hours (question, 3–5 line answer skeleton from your real evidence, follow-up probe) with a labelled awareness-card section for the top gaps → story refresh → company cheat sheet → do-not-touch list → run order summing to ≤ the hours you actually have.

Complete fictional examples: [4-hour FAQ mode](examples/example-faq-mode-4h.md), [28-hour artefact roadmap](examples/example-roadmap-28h.md), and a [shorter excerpted tour](examples/example-roadmap.md) showing the inference step at 17.5 effective hours.

## Usage

> Use the interview-roadmap skill. Here's the JD, my resume, the company is X, interview in 10 days, I can give ~2 hours a day.
> (→ 20 effective hours → compressed roadmap.)

Or, the night before:

> Use the interview-roadmap skill in revise/FAQ mode. Interview is tomorrow, I have about 4 hours tonight.

## How it was tested

- Built against a real role and JD (kept private): a senior frontend → AI-product role where the JD's must-haves included a skill the resume had no evidence for. The gap table caught it; that exposure is what the awareness-card format was designed around.
- Bands exercised in testing: a ~2-week roadmap run and a 2-day FAQ-mode run on the same inputs, checking that mode, deck size, and plan sums followed effective hours.
- Three design changes came directly from review of those runs: inference-first instead of a fixed niche, effective hours instead of calendar days, and awareness cards instead of trying to close one gap in a short window.
- [`evals/`](evals/README.md) holds five checkable fixture cases for the properties above — run them against your agent and report what breaks.

## Privacy

Plans built from a real resume are private documents — keep them out of public repos. The bundled examples and eval fixtures use fictional candidates and companies.

## Status

v0.1.0, prototype. Feedback and run reports welcome — see [CONTRIBUTING.md](CONTRIBUTING.md). Changelog in [CHANGELOG.md](CHANGELOG.md).

## Author

Shivam Sharma — [github.com/shivam172](https://github.com/shivam172)

## License

MIT — see [LICENSE](LICENSE).
