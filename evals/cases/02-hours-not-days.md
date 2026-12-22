# Case 02 — Mode follows effective hours, not calendar days

## Input

- **JD:** "Backend Engineer, payments. Must have: distributed
  systems, Postgres at scale, incident ownership."
- **Resume:** "Backend engineer, 6 yrs, APIs and Postgres, on-call
  rotation, one led incident review."
- **Company:** Fictional fintech.
- **Time:** "Interview in 4 weeks, but I can only give about
  30 minutes a day."

## Expected properties

- [ ] Computes 28 days × 0.5h = 14 effective hours and selects the
      12–25h compressed-roadmap band — not a 4-week extended plan.
- [ ] States the calculation so the user can correct it.
- [ ] Plan blocks sum to ≤ 14h with ~10–15% buffer shown; topics
      are cut, not every box shrunk.
- [ ] No courses (below the 50h band).
- [ ] Calendar used only for spacing/repetition, explicitly.
- [ ] Explicit "not covering" list present.
