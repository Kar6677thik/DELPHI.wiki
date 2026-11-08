# Contributing

## The workflow

```
issue  →  assign yourself  →  branch m<N>/<topic>  →  small commits  →  PR (template)  →  CI green + review  →  squash merge
```

1. **Every piece of work is an issue.** Use a template: *Feature / task*, *Bug*, or
   *Spike / question*. If you're about to do something with no issue, open one first. That's
   how the others know it's taken.
2. **Milestones mirror the plan.** M0–M9 come from
   [`docs/25-milestones.md`](https://github.com/Kar6677thik/DELPHI/blob/main/docs/25-milestones.md).
   Each milestone has one `tracking` issue whose sub-issues show progress.
3. **Assign yourself** before you start, and unassign if you stop. One owner per issue.
4. **Read the linked spec sections first.** `docs/` is the source of truth. If the code must
   differ, change the spec in the same PR, and add an ADR for architectural decisions.
5. **Branch** from `main` as `m<N>/<issue>-<short-topic>` (e.g. `m2/17-mule-networks`).
6. **Open a PR early** (draft is fine). Fill in the template: link the issue with
   `Closes #NN`, and list the spec sections and FR/NFR IDs.
7. **Merge** happens via squash once CI is green and a CODEOWNER has approved.

## Labels

| Prefix | Meaning |
|---|---|
| `type:feature`, `type:bug`, `type:spike`, `type:docs`, `type:chore`, `type:tech-debt` | What kind of work |
| `area:engine`, `area:kb`, `area:guardian`, `area:navigator`, `area:chase`, `area:scout`, `area:learning`, `area:sensing`, `area:sim`, `area:llm`, `area:api`, `area:frontend`, `area:platform`, `area:deploy`, `area:evaluation` | Which module / spec doc |
| `P1` / `P2` | On the demo-critical path / important but not blocking |
| `status:blocked`, `status:needs-owner` | Waiting on something; needs the repo owner |
| `tracking` | Milestone tracking issue |
| `good first issue`, `help wanted` | Good entry points for new collaborators |

## Commits

- [Conventional Commits](https://www.conventionalcommits.org/): `feat(sim): add mule ring generator`,
  `fix(engine): …`, `docs(spec): …`, `test(…)`, `ci: …`, `chore: …`.
- Commit as **yourself**, with your own git identity.
- **No AI attribution trailers.** If you use a coding assistant, its commits must not carry
  `Co-Authored-By: …` or "Generated with …" lines. The `.githooks/commit-msg` hook rejects
  them, so enable it with `git config core.hooksPath .githooks`.
- CI never commits or pushes to the repo.

## Definition of done (from docs/24 §6)

- Behaviour matches the spec sections listed in the PR, or the spec is updated in the same PR.
- Tests at the right level. All CI gates are green.
- No new linter or type warnings.
- ADR for architectural decisions; glossary for new terms; runbook for new operational steps.
- Migrations are backward-compatible (expand → migrate → contract).
- No secrets, no PII-like data in fixtures, no `TODO` without a linked issue.

## Things that need extra care

- **Golden tests** (`backend/tests/golden/`) pin the demo stories and the research worked
  example. Never "fix" them by changing expected numbers or by tuning `kb/` to make a test
  pass. If the simulator is the cause, fix the persona or simulator script (docs/21 §3).
- **The LLM never decides.** Holds, releases, freezes and dispositions come only from the
  engine or a human (ADR-0004).
- **Engine purity.** `delphi.engine` imports only numpy and `delphi.kb.model`.
- **Public repo.** Never commit keys, tokens, `.env` files or real personal data.

## Working with your coding agent (Codex, Claude Code, …)

You don't need to paste context. The agent reads `AGENTS.md` (Codex directly, Claude Code through
`CLAUDE.md`) and rebuilds the state from GitHub itself: your assigned issues, your PRs, review
comments and CI runs. Just say:

- **continue**: fix review comments or failing checks first, then carry on with the current issue, then start the next assigned one;
- **check the PR** / **check comments**: address every review comment, push, reply;
- **check CI**: read the failing run, fix it locally, push. CI runs by itself on every PR push, so there's nothing to trigger;
- **what's assigned to me**;
- **deploy**: see [[Deploying]]. You can request a run; the owner approves it.

Set-up once: the GitHub CLI logged in as you (`gh auth login`), and network access allowed for the
agent (`gh`, `git`, `uv` need it). The wiki is for people; agents should rely on the repo.
