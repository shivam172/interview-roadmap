# Example: artefact roadmap, 28 effective hours (complete output, fictional)

> Complete, unexcerpted sample output. Everything is invented:
> "Priya", a frontend engineer with 5 years of React experience,
> targeting "Northwind AI", a fictional agent-platform company. No
> real person, company, or process is described. Company-pattern
> claims show the labelling the skill uses; here the "sources" are
> fictional too.

**Inputs given:** JD (agent-console frontend role), resume, company
Northwind AI, interview in 14 days, ~2 hours/day.
**Effective hours: 14 × 2 = 28 → 25–50h artefact-roadmap band.**
Courses are not allowed in this band — building beats watching.
~60% of hours build evidence, ~40% rehearse.

## 0. Inferred frame

- **Domain:** candidate B2B SaaS dashboards → target agent-platform
  dev-tools. *Domain pivot (secondary).*
- **Role family:** frontend → AI-product frontend (JD owns the agent
  console, streaming UI, evals awareness). *Function pivot
  (primary).*
- **Seniority:** mid-senior (5 yrs, design-system owner) → senior
  (owns surfaces end-to-end, sets frontend patterns). *Level-up.*
- **Likely archetype:** hiring-manager deep dive + work sample +
  frontend system design; no DSA signal in JD.
- **Confidence:** high. Evidence: JD must-haves name agent
  inspection UI and evals; resume evidences React/TypeScript depth
  and one internal chatbot, no evals.

## 1. Snapshot

- **Role:** Own the console where users run and inspect AI agents;
  streaming UI, component system, evals awareness.
- **Fit:** Strong frontend, partial agent experience, no evals.
- **Deciders:** (1) evals gap, (2) agent-console system design,
  (3) the work sample.

## 2. Gap table

| Requirement | JD evidence | Resume evidence | Grade |
|---|---|---|---|
| Production React/TypeScript | "own the console frontend" | 5 yrs, design-system owner | **Strong** |
| Streaming UI (SSE/WebSocket) | "live run inspection" | Live dashboard over WebSockets | **Strong** |
| Shipped LLM features | "has shipped agent/LLM product" | Internal support chatbot, ~200 users | **Partial** |
| Evals / agent quality | "owns quality signals for agents" | None stated | **Gap** |
| Agent observability | "run inspection, traces" *(implied)* | Event-timeline debugging only | **Partial** |
| 0→1 without a spec | "ambiguous, fast-moving" *(signal)* | Design-system roadmap ownership | **Partial** |

## 3. Company pattern

- Loop *(sourced — fictional careers page)*: recruiter screen →
  hiring-manager deep dive on real projects → work sample →
  founder round.
- AI use *(sourced)*: encouraged in prep and the work sample,
  including showing your AI setup; live rounds unaided.
- Work sample tests *(inferred from JD + careers page)*: product
  judgment and directing/verifying agents, not raw coding speed.
- DSA round: **unknown** — no public evidence; plan assumes not,
  with a swap-in block noted in Risks.

## 4. Prioritised topics

### T1. Evals, hands-on — High payoff (must-have × gap × pivot-load-bearing)
- *Predicted:* "How would you know this agent got worse after a
  prompt change?" → answer from the artefact below: golden set,
  grader, regression gate, one real failure cluster found and fixed.

### T2. Agent-console system design — High (must-have × partial × tested)
- *Predicted:* "Design the run-inspection UI." → trace timeline,
  streaming states, approve/reject with audit trail, failure modes.

### T3. Ownership stories at senior scope — High (level-up load-bearing)
- *Predicted:* "Tell me about owning something ambiguous
  end-to-end." → design-system roadmap story, told at scope.

### T4. Streaming-UI depth — Medium (strong already; polish, don't rebuild)
- *Predicted:* "10× the event rate — what breaks?" → batching,
  virtualisation, worker parsing.

### T5. Domain fluency: agent platforms — Medium
- Vocabulary and trade-offs: tool calling, context management,
  human-in-the-loop, offline vs online quality signals.

## 5. The plan — 28 effective hours

Blocks sum to **25h + 3h buffer = 28h**. Final ~12h before the
interview is revision-only.

### Week 1 — build evidence (~15h)

- **Story bank + company brief — 3h (Days 1–2).** Three STAR stories
  mapped to must-haves; one-page company brief from public sources,
  labelled. Done when: each story survives its follow-up traps out
  loud.
- **Evals artefact — 7h (Days 3–6).** Mini eval harness on a toy
  agent: 20-case golden set built from realistic failure clusters,
  exact-match + model-graded checks, regression gate script.
  Done when: one failure cluster is found, fixed, and the gate
  catches a deliberately broken prompt. Write it up in 10 lines —
  that write-up is the interview answer.
- **Agent-console design doc — 3h (Day 7).** Written + diagrammed:
  data model for runs/traces, streaming states, approval flow,
  failure modes. Done when: explainable in 15 minutes unaided.
- **FAQ deck v1 — 2h (spread Days 5–7).** Cards for T1–T5 from real
  evidence; awareness framing only where still a gap after the
  artefact (observability depth).

### Week 2 — rehearse per round (~10h)

- **Work-sample dry run — 3h (Days 8–9).** Timed, with AI, narrating
  judgment: what was delegated, what was verified, what was
  rejected. Done when: setup walkthrough fits in 5 minutes.
- **Mock hiring-manager deep dive — 2h (Day 10).** Unaided, recorded;
  stories + artefact walkthrough. Review recording, fix top 3
  stumbles.
- **Mock system design — 2h (Day 11).** Console design under time
  pressure, whiteboard-style, no AI.
- **FAQ spaced review + shaky cards — 2h (Days 12–13).** Two passes,
  second pass shaky only.
- **Final day — 1h (Day 14).** Cheat sheet, questions to ask,
  logistics, stop time. Nothing new.
- **Buffer — 3h unallocated** for overruns and life.

**Not covering:** courses (28h is below the 50h course band), DSA
drills (no signal it is tested — see Risks), backend depth, a second
artefact. Each is dropped deliberately, not forgotten.

## 6. Story bank

1. **Design-system ownership** → 0→1/level-up: roadmap from consumer
   pain, adoption outcome. Traps: disagreement, wrong call.
2. **Chatbot launch** → shipped LLM feature (partial, honest):
   ~200 users, informal quality signals — now paired with the evals
   artefact as "what I'd do next, and have since prototyped."
3. **Dashboard performance fix** → rendering depth: profiled cascade,
   virtualised, measured. Traps: first failed attempt, proof.

## 7. Questions to ask them

- "How do you evaluate agent quality in production today, and where
  does it hurt?"
- "What does the work sample test, and how is AI use judged in it?"
- "What does the console team own vs the platform team — where's the
  seam?"
- "What would make this hire a clear success in six months?"

## 8. Risks & honest unknowns

- Evals depth after one artefact is real but thin; if the deep dive
  goes statistical, fall back to honest framing — do not inflate.
- DSA round unknown; if the recruiter reveals one, swap the Day 11
  mock for coding drills and spend buffer there.
- Work-sample format inferred, not sourced; confirm with recruiter
  at screen stage and re-aim Week 2 if wrong.
