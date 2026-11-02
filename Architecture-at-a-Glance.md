# Architecture at a glance

A 5-minute orientation. The details are in
[`docs/04-architecture.md`](https://github.com/Kar6677thik/DELPHI/blob/main/docs/04-architecture.md)
and [`docs/06-decision-engine.md`](https://github.com/Kar6677thik/DELPHI/blob/main/docs/06-decision-engine.md).

## The idea in one picture

```
             detection layer (sensing)          decision layer (DELPHI's contribution)
payment ──►  features · prior model · anomaly ─► belief over hypotheses ─► pick next probe by
             mule score                           GENUINE · ATO · coerced   value of information
                                                  victim · MULE · ∅         (lookahead, net of cost)
                                                        ▲                        │
                                                        └──── observe outcome ◄──┘
                                                  stop when nothing is worth asking → decide
```

The same engine drives three loops:

| Loop | When | Chooses | Spec |
|---|---|---|---|
| Guardian | payment time | which probe to show the customer | docs/08 |
| Navigator | investigation | which evidence the investigator fetches next | docs/09 |
| Jatayu (Chase) | after money moves | which accounts to lien first, and for how much | docs/10 |

The **Typology Scout** (docs/11) clusters cases that no hypothesis explains, and FDE engineers
turn those clusters into new, versioned typologies.

## Shape of the system

- **Modular monolith** in Python 3.12 / FastAPI: one image, two processes (`api`, `worker`).
  The React SPA is served by the api.
- **PostgreSQL only:** data, job queue, SSE outbox, model artifacts and the hash-chained audit
  log.
- **Functional core:** `delphi.engine` is pure numpy, deterministic and seeded. External systems
  (registry, telco, CFCFRMS, …) sit behind ports with simulated adapters.
- **The LLM (Claude) only writes text**, such as cited narratives and question drafts. It never
  decides. A template fallback keeps the demo working without it.
- **Deploy:** GitHub Actions → GHCR → Argo CD + Image Updater on the owner's k3s server →
  Cloudflare Tunnel.

## Key numbers to know

- In the research worked example, OTP is worth **₹0** against a coerced victim and the
  call-status check **₹1,686**. This is the core claim, pinned by a golden test.
- Planner latency: p95 **≈ 8 ms** (target 50 ms).
