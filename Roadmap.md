# Roadmap

The plan, deliverables and exit criteria are in
[`docs/25-milestones.md`](https://github.com/Kar6677thik/DELPHI/blob/main/docs/25-milestones.md).
Live progress is in the [milestones](https://github.com/Kar6677thik/DELPHI/milestones) and the
tracking issues below.

| Milestone | Tracking issue | Demo stories unlocked |
|---|---|---|
| M0 Walking skeleton and continuous deployment | [#20](https://github.com/Kar6677thik/DELPHI/issues/20) | — |
| M1 Knowledge base and decision engine | [#21](https://github.com/Kar6677thik/DELPHI/issues/21) | golden test |
| M2 Simulation | [#22](https://github.com/Kar6677thik/DELPHI/issues/22) | — |
| M3 Sensing layer | [#23](https://github.com/Kar6677thik/DELPHI/issues/23) | — |
| M4 Guardian loop and mock phone | [#24](https://github.com/Kar6677thik/DELPHI/issues/24) | S-1 (Guardian half), S-2 |
| M5 Navigator | [#25](https://github.com/Kar6677thik/DELPHI/issues/25) | S-1 complete |
| M6 Jatayu (Chase) loop | [#26](https://github.com/Kar6677thik/DELPHI/issues/26) | S-3 |
| M7 Learning loop and Typology Scout | [#27](https://github.com/Kar6677thik/DELPHI/issues/27) | S-4 |
| M8 Evaluation harness and metrics | [#28](https://github.com/Kar6677thik/DELPHI/issues/28) | S-5 |
| M9 Hardening and demo readiness | [#29](https://github.com/Kar6677thik/DELPHI/issues/29) | full rehearsal |

**Demo-critical path:** M0 → M1 → M2 → M3 → M4 → M5 → M6 → M8, with M7's Scout part before
M8. Cuttable scope if time is short: OPE and trace analytics (M7), ablations (M8), and the load
test (M9).

**Parallel work for new collaborators:**
- **M2 (simulation)** only needs M1, which is done or in review.
- **M0's frontend skeleton (#8)** is independent of the backend work.
