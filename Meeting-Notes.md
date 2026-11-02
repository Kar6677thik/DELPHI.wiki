# Meeting notes

Newest first. Keep each entry short: date, attendees, decisions, actions (as issue links).
A decision that changes the spec becomes a PR (and an ADR if it is architectural). These notes
only point to it.

## Template

```
### YYYY-MM-DD — <topic>
Attendees: @a, @b
Decisions:
- …  (→ PR #NN / ADR-NNNN)
Actions:
- [ ] #NN @owner
```

---

### 2026-11-02 — Project kickoff (owner)
Decisions:
- Spec (docs/01–25, ADRs 0001–0014) accepted as the baseline.
- M1 (KB + engine) implemented first, while M0's deploy half waits on Pre-M0 inputs
  (#1, #2) → PR #30.
- Work is tracked in issues and milestones; the wiki holds onboarding only.
Actions:
- [ ] #1, #2 owner inputs for M0
- [ ] #14 protect `main`
