# Example: revise/FAQ mode, 4 effective hours (complete output, fictional)

> Complete, unexcerpted sample output. Everything is invented:
> "Priya", a frontend engineer with 5 years of React experience,
> targeting "Northwind AI", a fictional agent-platform company. No
> real person, company, or process is described. Company-pattern
> claims below show the labelling the skill uses; here the "sources"
> are fictional too.

**Inputs given:** JD (agent-console frontend role), resume, company
Northwind AI, interview tomorrow, ~4 hours available tonight.
Window under 2 days, so the skill asked total hours directly.
**Effective hours: 4 → ≤6h band → revise/FAQ mode.** No new
learning, no courses, no attempt to close gaps properly — awareness
cards instead.

## Inferred frame (compressed)

- Frontend → AI-product frontend; function pivot (primary) + domain
  pivot (secondary) + level-up element. Confidence: high — JD
  must-haves name agent inspection UI and evals; resume evidences
  React/TypeScript depth and one internal chatbot, no evals.

## Must-revise list

1. Awareness cards (evals, observability) — 45 min. Highest payoff:
   must-have × gap × likely tested.
2. Agent-console design talk-through — 45 min, out loud, diagrammed.
3. Three STAR stories out loud, timed — 30 min.
4. FAQ deck pass 1, mark shaky — 45 min.
5. Company cheat sheet + questions to ask — 20 min.
6. Shaky cards only, pass 2 — 25 min.

## FAQ deck

### Agent console / streaming UI

- *Predicted:* "Design the run-inspection UI."
  Skeleton: trace timeline + tool calls → streaming states
  (pending / running / awaiting-approval / failed) →
  approve/edit/reject with audit trail → evidence: WebSocket live
  dashboard, event-timeline debugging.
  Probe: "A tool call hangs mid-run — what does the user see?" →
  timeout state, partial trace preserved, retry/cancel affordances,
  no silent spinner.
- *Predicted:* "How do you keep a streaming UI responsive under a
  firehose of token/tool events?"
  Skeleton: batch renders (rAF / 50–100ms windows), virtualise the
  timeline, keep raw events in a store outside React state, render
  derived summaries. Evidence: dashboard perf fix (rendering depth).
  Probe: "What breaks first at 10× event rate?" → main-thread
  parsing; move to worker, cap retained events.

### Frontend depth

- *Predicted:* "Tell me about the hardest rendering-performance
  problem you've owned."
  Skeleton: dashboard jank → profiled, found re-render cascade →
  memoisation + list virtualisation → measured before/after.
  Probe: "How did you prove it was fixed?" → frame-time budget,
  regression check in CI.
- *Predicted:* "How do you decide what goes in the design system vs
  a one-off?"
  Skeleton: rule of three, API stability, ownership cost; evidence:
  design-system owner for 5 years of React work.
  Probe: "A team forks your component — what do you do?"

### Shipped LLM feature (partial evidence, told honestly)

- *Predicted:* "Walk me through the chatbot you shipped."
  Skeleton: internal support bot, ~200 users; retrieval over help
  docs; quality tracked via resolution rate + thumbs-down clusters;
  known limits stated plainly (no formal evals — see awareness
  card 1).
  Probe: "What would you do differently?" → golden set from failure
  clusters, gate prompt changes.

### Ownership / level-up

- *Predicted:* "Tell me about owning a surface end-to-end without a
  spec."
  Skeleton: design-system roadmap set from consumer-team pain, not
  tickets; trade-offs named; outcome measured in adoption.
  Probe: "Where did you get it wrong?" → one real miss, what changed.

### Working style / values

- *Predicted:* "How do you work without a spec?"
  Skeleton: smallest shippable slice, written assumptions, fast
  feedback loop with users; evidence: design-system roadmap.
  Probe: "When do you escalate vs decide?" → reversible vs
  irreversible decisions.
- *Predicted:* "Tell me about a disagreement with a PM or designer."
  Skeleton: named trade-off, prototype over argument, decision
  recorded; no villain in the story.
  Probe: "What did you concede?"
- *Predicted:* "Why this company, why now?"
  Skeleton: agent tooling is where her frontend depth compounds;
  console = the surface she wants to own; honest about the pivot.
  Probe: "What will you miss about dashboards?" → answer plainly.
- *Predicted:* "What's your approach to accessibility in a dense
  console UI?"
  Skeleton: keyboard path for approve/reject, focus management in
  streaming regions, live-region politeness; evidence: design
  system a11y defaults.
  Probe: "Streaming updates and screen readers — conflict?" →
  summarise, don't announce every token.
- *Predicted:* "How do you test a UI whose data is non-deterministic?"
  Skeleton: recorded trace fixtures, contract tests on event
  shapes, visual states enumerated (pending/failed/partial);
  evidence: WebSocket dashboard test setup.
  Probe: "Flaky tests — your move?" → quarantine with owner + date,
  never silent retry.

## Awareness cards

Gaps ranked by benefit of showing awareness (must-have weight ×
likely tested × cheap to show):

### Card 1 — Evals / agent quality

*Predicted:* "How would you know this agent got worse after a prompt
change?"

- **What it is:** Offline evals run a fixed set of representative
  cases through a grader so prompt/model changes are checked for
  regressions before release, instead of discovered by users.
- **Why here:** The JD owns agent quality for the console; a builder
  who can't tell whether the agent improved can't ship safely.
- **Name:** golden set, exact-match vs model-graded scoring,
  regression gate per prompt/model version. Trade-off to volunteer:
  offline evals miss distribution shift, so pair with online
  signals.
- **Honest bridge:** "I haven't run evals in production; closest
  I've done is tracking resolution rate and thumbs-down clusters on
  the support chatbot. If I were starting, I'd formalise those
  failure clusters into a golden set and gate prompt changes on it."
- **Not to claim:** any eval framework used in production, or
  statistical rigour not actually done.

### Card 2 — Agent observability / tracing

*Predicted:* "An agent run fails in production — how do you debug
it?"

- **What it is:** Tracing records each step of a run — prompts, tool
  calls, decisions, latencies — so a failure can be replayed and
  localised instead of guessed at.
- **Why here:** The console in this role *is* the inspection
  surface; the JD's run-inspection work assumes trace data exists.
- **Name:** trace/span, tool-call timeline, replay. Trade-off:
  full-fidelity traces vs storage/privacy cost.
- **Honest bridge:** "I haven't built agent tracing; closest is
  live-state debugging on the WebSocket dashboard, where we added
  event timelines to localise dropped updates. I'd start from the
  run timeline and work backwards to the data it needs."
- **Not to claim:** production tracing systems or specific
  observability platforms.

## Story bank refresh

1. **Design-system ownership** (level-up scope): set roadmap from
   consumer pain; adoption outcome; trap: "who disagreed?"
2. **Chatbot launch** (partial agent evidence): shipped to ~200
   internal users; quality signals informal — told honestly; trap:
   "how did you measure quality?" → awareness card 1 bridge.
3. **Dashboard performance fix** (rendering depth): profiled cascade,
   virtualised, measured; trap: "what did you try first that
   failed?"

## Company cheat sheet

- Loop *(sourced — fictional careers page)*: recruiter screen →
  hiring-manager deep dive → work sample → founder round.
- AI use *(sourced)*: encouraged in prep and the work sample; live
  rounds unaided — so tonight's revision is out loud, unaided.
- DSA round: **unknown** — no public evidence; plan assumes not.
- Questions to ask: "How do you evaluate agent quality in
  production today, and where does it hurt?" · "What does the work
  sample test, and how is AI use judged in it?" · "What does the
  console team own vs the platform team?"

## Do not touch

Evals courses, backend depth, DSA drills, new frameworks, the
company's full blog archive — none can be learned or will be tested
in 4 hours; each hour there is an hour off the cards above.

## Run order (3.5h + 30 min buffer = 4h)

Awareness cards + must-revise (45m) → design talk-through (45m) →
stories out loud (30m) → FAQ pass 1 (45m) → break (10m, inside
buffer) → shaky cards (25m) → cheat sheet + questions + logistics
(20m) → stop by 10pm. Sleep is part of the plan.
