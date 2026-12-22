# Example output, excerpted (fictional candidate, fictionalised company)

> For complete, unexcerpted outputs see
> [`example-faq-mode-4h.md`](example-faq-mode-4h.md) (4 effective
> hours, revise/FAQ mode) and
> [`example-roadmap-28h.md`](example-roadmap-28h.md) (14 days × 2h =
> 28 effective hours, artefact roadmap). This file is the shorter
> tour of the format at 17.5 effective hours.

> Everything below is invented to show the format: "Priya", a frontend
> engineer with 5 years of React experience, targeting "Northwind AI",
> a fictional agent-platform company. No real person, company, or
> process is described. Time input: interview in 7 days, ~2.5 hrs/day
> → **17.5 effective hours → 12–25h compressed-roadmap band**. A
> revise/FAQ-mode excerpt at the end shows the same inputs at 4 total
> hours.

## 0. Inferred frame

The skill inferred this from the fictional resume + JD — the user never
stated a niche or transition:

- **Domain:** candidate — B2B SaaS dashboards; target — agent-platform
  dev-tools. *Domain pivot (secondary).*
- **Role family:** frontend → AI-product frontend (JD owns the agent
  console, streaming UI, and evals awareness). *Function pivot
  (primary).*
- **Seniority:** mid-senior (5 yrs, design-system owner) → senior
  (JD: owns surfaces end-to-end, sets frontend patterns).
  *Level-up element.*
- **Likely archetype:** hiring-manager deep dive + work sample +
  system design; no DSA signal in JD. To confirm via company research.
- **Confidence:** high. Evidence: JD must-haves name agent inspection
  UI and evals; resume evidences React/TypeScript depth and one
  internal chatbot, no evals. If this frame is wrong, the user
  corrects it before the plan is built.

Because the frame is a function pivot + level-up, the topic taxonomy
below is derived from the JD (evals, agent-console design, ownership
stories) — not from a preset list. A same-role switch would instead
have weighted depth in the existing stack and scope stories.

## 1. Snapshot

- **Role:** Own the console where users run and inspect AI agents;
  streaming UI, component system, evals awareness.
- **Fit:** Strong frontend, partial agent experience (one internal
  chatbot), no evals background.
- **Deciders:** (1) evals gap, (2) streaming-UI system design,
  (3) the take-home work sample.

## 2. Gap table (excerpt)

| Requirement | Resume evidence | Grade |
|---|---|---|
| Production React/TypeScript | 5 yrs, design-system owner | **Strong** |
| Shipped LLM features | Internal support chatbot, 200 users | **Partial** |
| Evals / agent quality | None stated | **Gap** |
| Streaming UI (SSE/WebSocket) | Live dashboard over WebSockets | **Strong** |

## 3. Company pattern

- Published process *(sourced — fictional careers page)*: recruiter
  screen → hiring-manager deep dive → work sample → founder round.
- AI use *(sourced)*: encouraged in prep and the work sample; live
  rounds unaided.
- Whether a DSA round exists: **unknown** — no public evidence; plan
  assumes not, with a swap-in day noted.

## 4. Prioritised topics (excerpt)

### T1. Evals basics — High payoff (must-have × gap × pivot-load-bearing)
- *Predicted:* "How would you know this agent got worse after a prompt
  change?" → golden set, grader, regression gate; honest about learning
  it this week, artefact attached.

### T2. Agent-console system design — High
- *Predicted:* "Design the run-inspection UI." → trace timeline,
  streaming states, approve/reject, audit trail.

## 5. Compressed-roadmap plan — 17.5 effective hours (excerpt)

Time-boxed blocks sum to 15.5h, leaving 2h buffer:

- **Story bank** (3 STAR stories mapped to must-haves) — 2h, Day 1.
- **Evals sprint** — mini harness on a toy agent, 20-case golden set;
  done when one failure cluster is found and fixed — 4h, Days 2–3.
- **Agent-console system design** rehearsal, written + diagrammed —
  2.5h, Day 4.
- **Work-sample dry run** with AI, narrating judgment — 2.5h, Day 5.
- **Mock deep dive**, unaided — 1.5h, Day 6.
- **FAQ deck pass + shaky cards**, questions to ask, profile tidy —
  2h, Days 6–7. Final ~12h: revision only, logistics, stop time.
- **Buffer** — 2h unallocated.
- **Not covering:** courses (17.5h is below the 50h course band), DSA,
  backend depth.

## 6. Questions to ask them (excerpt)

- "How do you evaluate agent quality in production today, and where
  does it hurt?"
- "What does the work sample test, and how is AI use judged in it?"

---

## Same inputs, 4 total hours → revise/FAQ mode (excerpt)

Interview tomorrow; asked for total hours (window under 2 days):
4 effective hours → ≤6h band. No roadmap, no new learning, and no
attempt to properly close the evals gap in 4 hours — instead,
awareness cards for the top gaps. FAQ deck sized to the hours
(~15 cards), run order summing to 3.5h + buffer:

**Must-revise (ranked):** (1) awareness cards below, 45 min;
(2) agent-console design talk-through, 45 min; (3) three STAR stories
out loud, 30 min; (4) company cheat sheet, 15 min.

**Awareness cards (excerpt)** — gaps ranked by benefit of showing
awareness (must-have weight × likely tested × cheap to show):

- **Gap 1: Evals / agent quality.** *Predicted:* "How would you know
  this agent got worse after a prompt change?"
  - *What it is:* Offline evals run a fixed set of representative
    cases through a grader so prompt/model changes are checked for
    regressions before release, instead of discovered by users.
  - *Why here:* The JD owns agent quality for the console; a builder
    who can't tell whether the agent improved can't ship safely.
  - *Name:* golden set, exact-match vs model-graded scoring,
    regression gate per prompt/model version; trade-off to
    volunteer: offline evals miss distribution shift, so pair with
    online signals.
  - *Honest bridge:* "I haven't run evals in production; closest
    I've done is tracking resolution rate and thumbs-down clusters
    on the support chatbot. If I were starting, I'd formalise those
    failure clusters into a golden set and gate prompt changes on
    it."
  - *Not to claim:* any eval framework used in production, or
    statistical rigour she hasn't done.
- **Gap 2: Agent observability / tracing.** *Predicted:* "An agent
  run fails in production — how do you debug it?"
  - *What it is:* Tracing records each step of a run — prompts, tool
    calls, decisions, latencies — so a failure can be replayed and
    localised instead of guessed at.
  - *Why here:* The console she would own *is* the inspection
    surface; the JD's run-inspection work assumes trace data exists.
  - *Name:* trace/span, tool-call timeline, replay; trade-off:
    full-fidelity traces vs storage/privacy cost.
  - *Honest bridge:* "I haven't built agent tracing; closest is
    live-state debugging on the WebSocket dashboard, where we added
    event timelines to localise dropped updates. I'd start from the
    run timeline and work backwards to the data it needs."
  - *Not to claim:* production tracing systems or specific
    observability platforms.

**FAQ deck (excerpt):**

- *Predicted:* "Design the run-inspection UI."
  Skeleton: trace timeline + tool calls → streaming states
  (pending/running/awaiting-approval/failed) → approve/edit/reject
  with audit trail → her WebSocket dashboard experience as evidence
  for live-state handling.
  Follow-up probe: "A tool call hangs mid-run — what does the user
  see?" → timeout state, partial trace, retry/cancel affordances.

**Story refresh:** design-system ownership (level-up scope), chatbot
launch (partial agent evidence, told honestly), dashboard performance
fix (rendering depth).

**Do not touch:** evals courses, backend depth, DSA, new frameworks —
none can be learned or will be tested in this window.

**Run order (3.5h + 30 min buffer):** must-revise + FAQ pass 1 (1.5h)
→ stories out loud (45 min) → shaky cards only (45 min) → cheat sheet
+ questions to ask + logistics (30 min) → stop by 10pm.
