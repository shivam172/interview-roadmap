# interview-roadmap

*Interview prep by the hour — sized to the time you actually have.*

**An agent skill that turns a job description + your resume + a target company + the time you actually have into a prioritised, time-boxed interview-prep plan.**

> **Sample awareness card** (fictional candidate; gap: evals; 4-hour prep window, so no attempt to "close" the gap — just demonstrate awareness honestly):
>
> *Predicted question:* "How would you know this agent got worse after a prompt change?"
>
> - **What it is:** offline evals run a fixed set of representative cases through a grader to catch regressions before release.
> - **Why it matters here:** the JD owns agent quality.
> - **Name:** golden set, exact-match vs model-graded, regression gate, offline-vs-online trade-off.
> - **Honest bridge:** "I haven't run evals in production; closest is tracking resolution rate and thumbs-down clusters on a support chatbot — I'd formalise that into a golden set first."
> - **Not to claim:** any eval framework in production.

Generic "paste a JD, get a prep plan" tools are everywhere, and this skill doesn't pretend the basic idea is new. It differs in three ways:

1. **Time changes the product — measured in effective hours, not calendar days.** It asks how many days you have *and* how many hours a day you can give (under 2 days, it just asks total hours). 2 days at 8 hrs/day and 2 weeks at 30 min/day are different products, and the plan is sized accordingly (see mode bands below). Every plan's time-boxed blocks sum to ≤ your effective hours, with buffer.
2. **Company patterns need receipts.** Every claim about a company's interview loop is labelled *sourced* (with a link), *inferred*, or *unknown*. Predicted questions are labelled predicted — never dressed up as real previously-asked questions. No scraping gated question banks.
3. **Gaps are handled honestly.** Resume evidence is graded strong/partial/gap against each JD requirement, cited line by line. In a short window, a gap becomes an **awareness card** (above): demonstrate awareness and judgment, bridged honestly to adjacent experience, with explicit what-not-to-claim lines. Never a fabricated story, never fake depth.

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

Full sample with a fictional candidate and company, showing the inference step and both modes: [`examples/example-roadmap.md`](examples/example-roadmap.md)

## Install

With the [`skills` CLI](https://github.com/vercel-labs/skills) (Node.js 22.20+):

```bash
# Claude Code, this project
npx skills add shivam172/interview-roadmap --skill interview-roadmap -a claude-code

# Claude Code, all projects
npx skills add shivam172/interview-roadmap --skill interview-roadmap -a claude-code -g
```

Or by hand — clone and copy the folder into your agent's skills directory:

```bash
git clone https://github.com/shivam172/interview-roadmap.git
mkdir -p ~/.claude/skills
cp -R interview-roadmap ~/.claude/skills/interview-roadmap
```

Works with Claude Code and any agent that reads the open Agent Skills `SKILL.md` format. Read `SKILL.md` before installing, as you should with any skill.

## Usage

> Use the interview-roadmap skill. Here's the JD, my resume, the company is X, interview in 10 days, I can give ~2 hours a day.
> (→ 20 effective hours → compressed roadmap.)

Or, the night before:

> Use the interview-roadmap skill in revise/FAQ mode. Interview is tomorrow, I have about 4 hours tonight.

## Privacy

Plans built from a real resume are private documents — keep them out of public repos. The bundled example uses a fictional candidate and company.

## Status

Prototype, tested against a real role. Feedback and issues welcome.

## Author

Shivam Sharma — [github.com/shivam172](https://github.com/shivam172)

## License

MIT — see [LICENSE](LICENSE).
