# Getting started

## Prerequisites

| Tool | Version | Install |
|---|---|---|
| Git | any recent | — |
| Python | 3.12.x | python.org, or `uv python install 3.12` |
| uv | latest | `pipx install uv`, `winget install astral-sh.uv`, or see [docs.astral.sh/uv](https://docs.astral.sh/uv/) |
| just (optional) | ≥ 1.38 | `winget install Casey.Just`, `brew install just` |
| Docker | recent | PostgreSQL 16 for the integration tests and running the API (`compose.yaml`) |
| Node 22 + pnpm 9 | — | needed once the frontend lands (M0) |

## First run

```sh
git clone https://github.com/Kar6677thik/DELPHI.git
cd DELPHI
git config core.hooksPath .githooks     # enables the commit-msg hook (required)
cd backend
uv sync --frozen
uv run delphi kb validate ../kb         # should print "KB valid: DELPHI KB v1 ..."
uv run pytest                           # unit, property and golden tests; integration tests skip
```

## Database (integration tests, running the API)

```sh
docker compose up -d postgres           # from the repo root: PostgreSQL 16 on localhost:5432
export DELPHI_TEST_DATABASE_URL=postgresql://postgres:dev-only@localhost:5432/postgres
uv run pytest                           # now including tests/integration
export DELPHI_DATABASE_URL=postgresql://postgres:dev-only@localhost:5432/delphi
uv run delphi migrate                   # alembic upgrade head
uv run delphi api                       # http://localhost:8000/api/v1/ready
```

PowerShell: `$env:DELPHI_DATABASE_URL = "postgresql://..."` instead of `export`.

The integration tests create and drop their own databases on that server, so never point
`DELPHI_TEST_DATABASE_URL` at a database you care about. CI runs them on a `postgres:16`
service and fails (rather than skips) if they cannot run. Every `DELPHI_*` setting is listed in
[docs/23 §4.1](https://github.com/Kar6677thik/DELPHI/blob/main/docs/23-deployment.md#41-process-settings).

With `just` installed, run `just sync`, `just check`, `just kb-validate` and `just test` from
the repo root.

## Before you push

Run the same gates CI runs (`.github/workflows/ci.yml`):

```sh
cd backend
uv run ruff check src tests
uv run ruff format --check src tests
uv run mypy
uv run lint-imports
uv run delphi kb validate ../kb
uv run coverage run -m pytest           # with DELPHI_TEST_DATABASE_URL set
uv run coverage report --include="src/delphi/engine/*" --fail-under=95
uv run coverage report --fail-under=80
```

## Orientation

- `backend/src/delphi/engine/`: the pure decision engine (docs/06). It must not import
  anything with I/O; import-linter enforces this.
- `backend/src/delphi/kb/`: the knowledge-base model, loader and validator (docs/07).
- `backend/src/delphi/platform/`: settings, logging, ids, clock, errors, database, wiring.
- `backend/src/delphi/api/`: FastAPI app, routers and problem+json errors (thin; no logic).
- `backend/migrations/`: Alembic migrations, hand-written, expand/contract (docs/17 §1).
- `kb/`: KB v1 as YAML. Editing a likelihood or loss is a spec change, so reference docs/07 in
  your PR.
- `backend/tests/golden/`: the tests that pin the demo stories and the research worked example.
  If one of them fails, stop and ask before "fixing" the test.

## Windows notes

- The repo enforces LF line endings via `.gitattributes`. Don't fight it.
- PowerShell 5.1 has no `&&`. The `justfile` uses one command per line, so it works there too.
- In YAML, quote `"YES"`/`"NO"`. YAML 1.1 reads them as booleans, and the KB validator will
  reject the file.
