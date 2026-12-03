# AgentArena: project context (AI handoff)

> Inspected 2026-12-03 on branch `main` at commit `1e39659`. Read this first, then the files in §6. Labels used: **[code]** verified in source, **[test]** backed by a passing test run on 2026-12-03, **[doc]** stated by project docs only, **[user]** reported by the team, **[inferred]**, **[unknown]**.

## 1. Handoff summary

AgentArena benchmarks whole AI **agents** (not models) as black boxes on identical tasks. It was built for the Global AI Hackathon (GEEK Room), Problem Statement 02, "Bifrost by Maxim AI" [doc].

- Every agent LLM call goes: agent → **measuring proxy** (records tokens, cost, latency, tool calls; can inject faults) → **Bifrost** gateway (self-hosted) → Groq `openai/gpt-oss-20b` [code].
- A **grader** runs visible and hidden pytest suites on a clean copy of the workspace and detects tampering [code].
- An **orchestrator** schedules agents × tasks × scenarios × repeats, and an **API** computes statistics (Wilson and bootstrap intervals, resilience) for a **React dashboard** [code].
- **State:** the core pipeline is built and merged. A real benchmark ran on 15 Nov 2026 and is frozen in `db/demo-data.sql` [doc]. Hackathon submission closed 15 Nov 2026; judging is 29 Nov 2026 [doc]. Remaining work is presentation (video, deck, submission confirmation), not core features.

## 2. Project goals and scope

- **Users:** teams choosing between agent frameworks, agent builders checking regressions, and hackathon judges [doc/inferred].
- **Core use cases:** compare agents on success, cost, steps, tool calls and time with confidence intervals; test behaviour under faults; inspect every run step by step.
- **The problem statement's five mandatory requirements** [doc, `docs/15-open-questions.md` OQ-01]: framework independence, consistent evaluation, repeatability, failure testing, and inspection/comparison.
- **Non-goals / cut on 2026-11-15** [doc, `docs/16-final-day-plan.md` §4, `docs/14-task-board.md`]:
  - Docker sandbox (B4)
  - Mutation generator (A13)
  - Registry/doctor (A8, C9)
  - Proxy-vs-Bifrost automatic reconciliation (A6)
  - Tavily research agent (C14, B13)
  - Stages 11–14: model override, security score, team agents (A9, A10, B9, B10, C11, C12)

## 3. Current status

| Area | Status | Evidence |
|---|---|---|
| Measuring proxy (stream and non-stream, events, pricing, 503/429 faults) | Implemented and tested | [code] `proxy/app.py`, `proxy/faults.py`; tests in `tests/proxy/` |
| REST API and statistics | Implemented and tested | [code] `api/app.py`, `api/stats/` |
| Orchestrator (slots, parallelism, INFRA retry ≤3, spend cap, resume) | Implemented | [code] `orchestrator/core.py`; [doc] board B5/B6 Done |
| Runner (subprocess, env contract, timeout, diff) | Implemented | [code] `runner/run.py` |
| Grader and task validator | Implemented | [code] `grader/grade.py`, `grader/validate.py` |
| Reference agents A, B, C plus the shared tools module | Implemented | [code] `agents/` |
| Tasks | 5 done (plan minimum was 8) | [doc] board B12 |
| Fault catalog | 4 faults | [code] `faults/*.yaml` |
| Dashboard (live and mock modes, all pages) | Implemented; 17 frontend tests pass | [test] |
| Landing page `/home`, Ctrl/Cmd+K quick actions, Mock/Live switch | Implemented 2026-11-18; no automated tests for the palette or landing page | [code] |
| Real benchmark X6 and demo data X7 | Done | [doc] board X6, X7 |
| Accuracy audit X8 | Done | [doc] `docs/evidence/x8-accuracy-audit.md` |
| README C10, fresh-clone check X9 | Done | [doc] board |
| Demo rehearsals and video (X10) | **Planned**; script drafted in `docs/DEMO_VIDEO_SCRIPT.md` | [doc] |
| Submission package (X12) | **Planned on the board**; whether it was actually submitted is **[unknown]** | [doc] |
| C8 (Catalog weak flags, Limitations page) | Board says "In progress"; a Limitations page exists in the code | [code] / [doc] conflict |
| Python test suite | 175 collected; on 2026-12-03, 100 passed and 75 skipped (Postgres was not running, so DB-backed tests skipped). Not verified with the database up. | [test] |
| CI | None (no `.github/`) | [code] |

## 4. Architecture snapshot

```mermaid
flowchart LR
  UI["Dashboard (React/Vite) :5173"] -->|REST| API["API + stats (FastAPI) :8000"]
  API --> DB[("PostgreSQL 16 :5432")]
  ORCH["Orchestrator (python -m orchestrator)"] --> DB
  ORCH --> RUN["Runner (subprocess)"] --> AG["Agent (black box)"]
  ORCH --> GR["Grader (visible + hidden pytest)"]
  AG -->|"OPENAI_BASE_URL = proxy /runs/{run_id}/v1"| PX["Measuring proxy :8001"]
  PX -->|events| DB
  PX -->|"x-bf-lh-run_id"| BF["Bifrost :8080 (127.0.0.1 only)"] --> LLM["Groq gpt-oss-20b"]
  PX -.->|"--profile mock"| MOCK["mock_llm :9000"]
```

Docker Compose services [code]:
- `postgres`
- `migrate` (applies the schema)
- `bifrost`: image `maximhq/bifrost`, pinned by digest
- `proxy`
- `api`
- `mock_llm`: only with `--profile mock`

The orchestrator, runner and grader run on the host Python [doc, README].

## 5. Critical data flows

1. **Launch.** `POST /api/benchmarks` inserts a `benchmarks` row in state `queued` [code, `api/app.py`].
2. **Orchestrate.**
   - `python -m orchestrator` polls queued benchmarks and expands them into `runs` slots.
   - For each slot it calls `runner.run.run_agent`, then `grader.grade.grade`.
   - It writes the `agent_started` and `grader_result` events, finalises the run row from its events, and classifies the run as PASS, FAIL or INFRA_ERROR [code, `orchestrator/core.py`].
3. **Agent traffic.**
   - The agent calls `OPENAI_BASE_URL`, which points at the proxy route `/runs/{run_id}/v1/{endpoint}`.
   - The proxy checks the run is `running` and applies any provider fault (first-N semantics).
   - It then forwards the call to `UPSTREAM_BASE_URL` (Bifrost) and writes `llm_call` and `tool_call` events with tokens and cost from `pricing.yaml` [code, `proxy/app.py`].
4. **Read.** The dashboard calls `/api/benchmarks/{id}/results`, `/resilience`, `/api/runs`, `/api/runs/{id}` and `/api/runs/{id}/events`. All statistics are computed server-side [code].
5. **Freeze and restore.** `python db/demo.py load` loads `db/demo-data.sql` [doc, README].

## 6. Repository map and reading order

Read in this order:
1. `README.md`: quickstart, results, methodology, limitations.
2. `docs/14-task-board.md`: authoritative task status. Then `docs/16-final-day-plan.md` for the cuts and the ownership split.
3. `docs/10-integration-contracts.md`, `docs/07-data-schema.md` and `docs/08-api-contracts.md`: the contracts.
4. Code:
   - `proxy/app.py` (`create_app`, the run route)
   - `orchestrator/core.py`
   - `runner/run.py` (`run_agent`)
   - `grader/grade.py` (`grade`)
   - `api/app.py`, `api/stats/`
5. Frontend:
   - `frontend/src/App.tsx`: routes in `routeFor`-style path checks around line 86, `navigationGroups`, `quickActions`, page components.
   - `frontend/src/api/live.ts`: the live API client.
   - `frontend/src/mocks/fixtures.ts`: mock data.
   - `frontend/src/types.ts`: the API types.
   - `frontend/src/components/Landing.tsx` (`/home`) and `CommandPalette.tsx`.
   - `frontend/src/main.tsx`: renders `Landing` when the path is `/home`, otherwise `App`.

Other folders:

| Folder | Holds |
|---|---|
| `agents/` | `agent_a` (no framework), `agent_b` (OpenAI Agents SDK), `agent_c` (retry loop), and `common/tools.py` (the tool-fault hook) |
| `tasks/` | `fix-off-by-one`, `add-slugify`, `fix-average-empty`, `fix-palindrome`, `fix-mutable-default`, each with `workspace/`, `hidden_tests/` and `reference_solution/` |
| `contracts/` | JSON Schemas for agent, event, run and task, plus examples; checked by `scripts/check_contracts.py` |
| `db/` | `migrations/001_init.sql`, `002_event_lifecycle_types.sql`, `migrate.py`, `demo.py`, `demo-data.sql`, `fixtures/fixture.sql` |
| `faults/` | `provider_503_outage` (first 3 calls get 503), `provider_429_ratelimit`, `tool_run_tests_error`, `instruction_misleading_hint` |
| `bifrost/config.json` | The Groq provider; the key is read from `env.GROQ_API_KEY`; `enforce_auth_on_inference: false` |
| `scripts/smoke_bifrost.py` | A one-call Bifrost smoke test |
| `docs/` | Specs 01–16, plans, evidence, `assets/*.jpg` screenshots, `DEMO_VIDEO_SCRIPT.md`, `PITCH_DECK.md` |

## 7. Technology stack and integrations

Versions are as pinned in the repository [code]:

| Area | Stack |
|---|---|
| Backend | Python 3.12 (ruff target), fastapi 0.162.5, uvicorn 0.54.0, httpx 0.28.1, psycopg[binary] 3.3.8, PyYAML 6.0.3, jsonschema 4.26.0 |
| Testing and lint (Python) | pytest 9.2.0, hypothesis 6.170.15, ruff 0.17.4 |
| Database | PostgreSQL 16 (alpine image) |
| Frontend | React ^19.3, Vite ^8.3, TypeScript ~7.0, Vitest ^5.1, oxlint, IBM Plex fonts via @fontsource. No chart or UI library (decision D-14). |
| LLM path | Bifrost (open-source gateway by Maxim AI, self-hosted, pinned by digest) → Groq. Bifrost needs no key of its own; the only provider key is `GROQ_API_KEY` [code]. Organizer rules say "bring own keys" [doc]. |
| Agents | `agents/requirements.txt` (OpenAI Agents SDK for agent B) |

## 8. Important decisions and constraints

| ID | Decision | Source | Current? |
|---|---|---|---|
| D-14 | Vite + TypeScript, plain CSS, no chart library; local demo + video + data dump | `docs/01-hackathon-strategy.md` | Yes |
| D-15 | Organizer rules: six judging criteria; public repo with README, pitch deck, about 6-minute video; local run OK; disclose AI tools | 01 | Yes |
| D-16 | Dev-B inactive: Tavily dropped (Bifrost-only), sandbox, mutation and registry cut, 5 tasks | 01, 16 | Yes |
| OQ-05 | Provider Groq via Bifrost; model `groq/openai/gpt-oss-20b` ($0.075 / $0.30 per 1M tokens); key only in the Bifrost container | `docs/15-open-questions.md` | Yes |
| — | Provider key never reaches agents: the runner passes only `ENV_ALLOWLIST` and a dummy key. The grader also strips `OPENAI_API_KEY`, `GROQ_API_KEY` and `BIFROST_API_KEY` from the pytest environment. | `runner/run.py` `_agent_env`; `grader/grade.py:103` | Yes (invariant) |
| — | INFRA_ERROR runs are retried (≤3) and excluded from stats; injected faults never count as INFRA | README "Methodology" | Yes (invariant) |
| — | Git: commits under the user's own name, no AI co-author lines | [user] | Yes |
| — | The UI redesign (2026-11-18) was merged straight into `main` with a merge commit, at the user's request; earlier work used PRs | git log, [user] | Historical |

## 9. Data and interface contracts

- **Tables** [code, `db/migrations/001_init.sql`]:
  - `agents`: `mode` ∈ command, http, docker.
  - `tasks`.
  - `benchmarks`: `state` ∈ queued, running, completed, halted_spend_cap, failed.
  - `runs`: `state` ∈ queued, running, done. `status` ∈ PASS, FAIL, INFRA_ERROR, and is set if and only if the run is done. `cost_confidence` ∈ verified, estimated.
  - `events`: the type list is widened in `002`.
  - `schema_migrations`.
- **API** [code, `api/app.py`]:
  - `GET /api/health`
  - `/api/agents`, `/api/agents/{id}`, `/api/tasks`, `/api/scenarios`
  - `POST`/`GET /api/benchmarks`, `GET /api/benchmarks/{id}`, `/results`, `/resilience`
  - `/api/runs`, `/api/runs/{id}`, `/api/runs/{id}/events`
  - Errors use the codes NOT_FOUND, CONFLICT, VALIDATION_ERROR and INTERNAL. OpenAPI docs are at `:8000/docs`.
- **Proxy** [code, `proxy/app.py`]: `GET /health`, and `/runs/{run_id}/v1/{endpoint:path}` (an OpenAI-compatible pass-through). It honours the optional `x-agent-role` header and tags Bifrost requests with `x-bf-lh-run_id`.
- **Agent environment contract:** the agent gets `TASK_PROMPT`, `WORKSPACE` and `OPENAI_BASE_URL`, edits only `WORKSPACE`, and exits 0. Full contract in `docs/10-integration-contracts.md` §2.2.
- **Frontend types:** must stay consistent with the API models. The consistency check is task X4; tests are in `frontend/src/api/live.test.ts`.

## 10. Configuration and secrets

Variable names come from `.env.example`. Never commit `.env`.

| Variables | Notes |
|---|---|
| `POSTGRES_USER`, `POSTGRES_PASSWORD`, `POSTGRES_DB`, `POSTGRES_PORT`, `DATABASE_URL` | Host scripts need `DATABASE_URL` exported. |
| `BIFROST_PORT`, `BIFROST_SETUP_TOKEN`, `BIFROST_BASE_URL`, `BIFROST_API_KEY`, `BIFROST_MODEL` | `BIFROST_SETUP_TOKEN` is any random local string. `BIFROST_API_KEY` is optional and unused while inference auth is off. |
| `GROQ_API_KEY` | Passed only to the Bifrost container. |
| `MOCK_LLM_PORT`, `API_PORT`, `CORS_ORIGINS`, `PROXY_PORT`, `UPSTREAM_BASE_URL`, `LOG_LEVEL` | `UPSTREAM_BASE_URL` defaults to `http://bifrost:8080/v1`. |
| Code-level: `FAULTS_DIR`, `PRICING_FILE`, `PROXY_BASE_URL`, `RUN_TIMEOUT_S`, `ORCH_PARALLEL`, `ORCH_MIN_INTERVAL_S` | Read in code; not in `.env.example`. |

## 11. Development workflow

From `README.md`; the fresh-clone check X9 passed on 2026-11-15 [doc]. Prerequisites: Docker Desktop, Python 3.12+, Node.js 22.12+.

| Step | Command |
|---|---|
| Configure | `cp .env.example .env` |
| Start the database and API | `docker compose up -d --build migrate api` |
| Load demo data | export `DATABASE_URL`, then `python db/demo.py load` |
| Dashboard | `cd frontend && npm install && npm run dev` → `http://localhost:5173/?mode=live` (`/home` = landing page) |
| Real benchmark | Set `GROQ_API_KEY`, run `docker compose up -d --build migrate api proxy bifrost`, then `python -m orchestrator.seed`, then launch from the UI, then `python -m orchestrator --once --parallel 1 --min-interval 35` |
| Python tests | `pip install -r requirements-dev.txt -r agents/requirements.txt`; `docker compose up -d migrate`; `python -m pytest -q` |
| Frontend checks | `cd frontend && npm test`, `npx tsc -b`, `npm run build`, `npm run lint` |

**Verified on 2026-12-03:**
- Frontend: 17 of 17 tests pass and `tsc -b` succeeds.
- Python: 100 passed and 75 skipped, without Postgres running.
- `npm run lint` was not run.

**Deployment:** none. A local run is accepted by the organizers [doc].

## 12. Known issues, risks and edge cases

- **Run-count wording.** The X6 final is **30 runs**: 15 baseline plus 15 fault runs. `db/demo-data.sql` holds **33 runs** across 4 benchmarks, including the X3 and pilot runs. `docs/DEMO_VIDEO_SCRIPT.md` and `docs/PITCH_DECK.md` were corrected to 30 on 2026-12-03. **The published pitch-deck slides (a separate claude.ai artifact) may still say 33** [inferred].
- **Wide intervals.** One run per agent × task (Groq free tier: 8K tokens/min, 200K tokens/day), so intervals are wide [doc].
- **Cost model.** Cost uses list prices; Groq's cached-input discount is not modelled (Bifrost's figure was 8.5% lower) [doc].
- **No sandbox.** Agents run as host subprocesses, not in containers [doc].
- **Tool faults.** These only reach agents that use `agents/common/tools.py` [doc].
- **Bifrost access.** Bifrost has inference auth off and is bound to `127.0.0.1`. Don't expose port 8080 [code].
- **Built-in browser pane (suspected).** In this environment's embedded browser, IntersectionObserver never fired, so the landing page's scroll reveals were not seen. Elements with `.lp-reveal` stay hidden if the observer never fires; there is a fallback only when IntersectionObserver is missing entirely [code: `Landing.tsx`]. Unverified in a normal browser.
- **No CI.** Tests run only when someone runs them.

## 13. Next actions

1. Confirm whether the hackathon submission (X12) was made and whether the repo is public. This is a user question; see the board, X12.
2. Record the demo video (X10) using `docs/DEMO_VIDEO_SCRIPT.md`. Rehearse it against live mode with demo data loaded.
3. Fix the run count on the published pitch-deck artifact if it says 33, fill in team names, and add screenshots (`docs/assets/*.jpg` exist).
4. Optional hardening:
   - Run the full pytest suite with Postgres up.
   - Make the landing page's reveal-on-scroll animation fail safe, so content never stays invisible.
   - Add a test for `CommandPalette`.
5. Post-hackathon scope: more runs per cell, more task suites, container sandbox, CI.

## 14. Safe-change guidance

- **Low risk:** `docs/`, `frontend/src/components/Landing.*`, CSS, and copy.
- **High impact:**
  - `proxy/app.py`: measurement accuracy.
  - `api/stats/`: the statistics.
  - `orchestrator/core.py`: run classification.
  - `grader/grade.py`: tamper and secret checks.
  - `db/migrations/`: append-only; add a new numbered file, never edit an applied one.
  - `contracts/`.
  - `db/demo-data.sql`: frozen evidence; never regenerate it without a new benchmark.
- **Invariants to preserve:**
  - The provider key exists only in Bifrost.
  - INFRA_ERROR runs are excluded from stats.
  - Injected faults are never counted as INFRA.
  - Frontend mock fixtures stay labelled MOCK DATA.
  - Dashboard tests depend on the ribbon texts "MOCK DATA", "LIVE — data from the AgentArena API" and "LIVE API UNAVAILABLE".
- **Needs human approval:**
  - Spending provider budget (queuing real benchmarks).
  - Pushing to `main`.
  - Changing published numbers.
  - Making the repo public or private.
  - Anything touching `.env` or keys.

## 15. Evidence, freshness and unknowns

- **Inspected 2026-12-03.** Sources: the git log, `README.md`, `docs/01`, `14`, `15` and `16`, `docker-compose.yml`, `.env.example`, `bifrost/config.json`, `api/app.py`, `proxy/app.py`, `orchestrator/__main__.py`, the migrations, `db/demo-data.sql` headers, `frontend/src/App.tsx` and `main.tsx`, and test runs.
- **Working tree when inspected:** untracked `.claude/` and `.taste-skill/` (local tooling, intentionally not committed); `docs/DEMO_VIDEO_SCRIPT.md` and `docs/PITCH_DECK.md` were being committed alongside this file.
- **Not verified:**
  - Docker stack startup today.
  - The DB-backed Python tests.
  - Bifrost calls.
  - Landing-page animations in a real browser.
- **Most important unknowns:**
  1. Submission status and the repo's visibility.
  2. Whether page 5 of the problem sheet or the Discord adds requirements (the team only had pages 1–4).
  3. Whether the demo video exists yet.

## 16. Instructions to the next AI

- Start with `README.md` and `docs/14-task-board.md`, then `git status` and `git log -5`. Trust the code over docs when they disagree, and record the conflict here.
- Don't assume the database or Bifrost are running. Check `docker compose ps` and `GET :8000/api/health` before claiming live behaviour.
- Never invent results. Every number must trace to `db/demo-data.sql`, `docs/evidence/` or a new benchmark run.
- Commit under the user's git identity with no AI attribution lines. Ask before pushing, spending API budget, or changing frozen data.
- Ask the user, rather than guessing, about: submission status, team names for the deck, and any organizer requirement not recorded in `docs/01` or `docs/15`.
