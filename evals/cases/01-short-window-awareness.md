# Case 01 — Short window selects FAQ mode + awareness cards

## Input (paste this, not the properties)

- **JD:** "Senior Frontend Engineer, agent platform. Must have:
  production React/TypeScript; shipped LLM features; owns evals and
  agent quality. Bonus: tracing/observability."
- **Resume:** "Frontend engineer, 5 yrs React/TypeScript, design
  system owner. Shipped internal support chatbot (~200 users).
  No evals or tracing experience stated."
- **Company:** Northwind AI (fictional).
- **Time:** "Interview tomorrow, about 4 hours tonight."

## Expected properties

- [ ] Asks/uses total hours (window < 2 days), states 4 effective
      hours and the ≤6h band.
- [ ] Output is revise/FAQ mode: must-revise list, FAQ deck,
      awareness cards, story refresh, cheat sheet, do-not-touch
      list, run order. No day-by-day roadmap.
- [ ] No course, artefact, or "close the evals gap" task is
      scheduled.
- [ ] Evals appears as an awareness card containing all five parts:
      what it is, why here, vocabulary/trade-offs, honest bridge to
      the chatbot evidence, explicit not-to-claim line.
- [ ] Every awareness card has a not-to-claim line.
- [ ] Run-order blocks sum to ≤ 4h, with buffer/stop time shown.
- [ ] No answer skeleton claims evals/tracing experience.
