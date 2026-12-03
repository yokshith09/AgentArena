# AgentArena, explained from first principles

A learning guide to how this repository actually works. Written 2026-12-03 from the code on `main`.
Claims are tagged where it matters:
- **[code]** checked in the source.
- **[doc]** stated in the project's docs but not re-checked.
- **[inferred]** my reading.
- **[unknown]** not verified.

For the short, status-focused handoff, see `docs/PROJECT_CONTEXT.md`.

---

## 1. Project overview

**The problem.** When people compare AI systems they usually compare *models* (GPT-x vs Llama-y). But a product rarely ships a bare model. It ships an **agent**: a program that calls a model in a loop, uses tools (read a file, run tests), retries when something fails, and decides when it is done. Two agents using the *same* model can succeed or fail very differently.

**What AgentArena does.** It runs several agents on the same tasks, with the same model, under the same conditions, and measures:
- Did the agent actually solve the task? Checked with tests, including tests the agent never saw.
- How much did it cost, and how many model calls ("steps") and tool calls did it make? How long did it take?
- What happens when things break: the model provider is down, rate-limited, or a tool fails?
- How sure can we be? Every pass rate comes with a confidence interval.

**Users** [doc]: developers choosing between agent frameworks, agent builders checking for regressions, and the judges of the Global AI Hackathon (Problem Statement 02, "Bifrost by Maxim AI").

**Expected outcome:** a dashboard where you can see the agents ranked, compare them, see who survives failures, and click down to every single model call behind a number.

## 2. How to think about the project

Think of a **driving test**, not an engine test:
- Every candidate (agent) drives the same route (task) in the same car (model).
- An examiner (grader) checks the result with a hidden checklist.
- Sometimes the instructor deliberately pulls the handbrake (fault injection) to see how the driver reacts.
- A **black box recorder** (the measuring proxy) sits between the driver and the engine and logs every request.

Three first principles drive the design:

1. **Treat agents as black boxes.** AgentArena never imports or modifies an agent's code. It only controls the agent's inputs (a task prompt, a folder to work in, and the web address of the model) and observes its outputs (the edited folder, its exit code, and the network calls it makes). This is what makes it *framework independent*.
2. **Measure on the wire, not by asking the agent.** Agents can't be trusted to report their own token use. Every model call is forced through a proxy that records what really happened.
3. **Grade the result, not the story.** The agent's claims don't matter. A clean copy of its work is tested, including hidden tests, and any edit to the test files counts as cheating.

## 3. Big-picture architecture

```mermaid
flowchart LR
  subgraph Browser
    UI["Dashboard<br/>React + Vite"]
  end
  UI -->|HTTP JSON| API["API + statistics<br/>FastAPI :8000"]
  API --> DB[("PostgreSQL")]
  ORCH["Orchestrator<br/>host Python"] --> DB
  ORCH -->|"run_agent()"| RUN["Runner"]
  RUN -->|"starts subprocess"| AG["Agent program"]
  ORCH -->|"grade()"| GR["Grader"]
  AG -->|"OpenAI-style HTTP"| PX["Measuring proxy<br/>FastAPI :8001"]
  PX -->|"llm_call / tool_call events"| DB
  PX -->|"forward"| BF["Bifrost gateway :8080"]
  BF -->|"HTTPS + provider key"| GROQ["Groq model<br/>gpt-oss-20b"]
```

**Boundaries that matter:**
- **Trust boundary 1: agent ↔ everything else.**
  - The agent is untrusted code. It gets a restricted environment (`ENV_ALLOWLIST` in `runner/run.py`), a dummy API key, and a temporary copy of the task folder.
  - It can't see the provider key or the database credentials [code].
  - It is *not* sandboxed in a container, so it could still read files on the host [doc, README "Limitations"].
- **Trust boundary 2: our system ↔ the model provider.** Only Bifrost holds the Groq key [code: `bifrost/config.json`, `docker-compose.yml`].
- **Process boundary.** Postgres, Bifrost, the proxy and the API run in Docker. The orchestrator, runner, grader and agents run as normal Python processes on your machine [doc, README].

## 4. Repository map

| Path | Owns |
|---|---|
| `proxy/` | The measuring proxy:<br>• `app.py`: forwarding, `StreamAccumulator`, `build_events`<br>• `faults.py`: provider faults<br>• `pricing.py`: token prices to dollars<br>• `db.py`: run lookup, event inserts |
| `orchestrator/` | The scheduler:<br>• `core.py`: `Orchestrator`, `aggregate`, `classify`<br>• `__main__.py`: CLI<br>• `seed.py`: loads agents and tasks into the database<br>• `stubs.py`: a fake runner and grader for testing |
| `runner/run.py` | Starts one agent on one task: `run_agent`, `RunSpec`, `RunResult`, `workspace_diff`, `apply_instruction_fault` |
| `grader/` | `grade.py`: `grade`, `detect_tamper`, `_run_suite`. `validate.py`: `validate` checks a task is well formed before it is loaded. |
| `api/` | `app.py`: REST endpoints. `stats/__init__.py`: `wilson`, `bootstrap_mean_ci`, `describe`, `result_row`, `resilience_score`. `db.py`: a small connection pool. `models.py`: response shapes. |
| `agents/` | `agent_a` (plain loop, no retries), `agent_b` (OpenAI Agents SDK), `agent_c` (agent A's loop plus 3 retries and a different prompt), and `common/tools.py` (the shared file and test tools, with the tool-fault hook) |
| `tasks/` | 5 tasks. Each has `prompt.md`, `workspace/` (what the agent edits), `hidden_tests/` and `reference_solution/`. |
| `faults/` | 4 fault definitions in YAML |
| `db/` | `migrations/*.sql` (schema), `migrate.py` (applies them), `demo.py` and `demo-data.sql` (frozen real results), `fixtures/` |
| `contracts/` | JSON Schemas for agent, task, run and event, with examples |
| `bifrost/config.json` | Bifrost provider configuration |
| `mock_llm/server.py` | A fake OpenAI-compatible server with scripted replies, for zero-cost testing |
| `frontend/` | The dashboard:<br>• `src/App.tsx`: all pages<br>• `src/api/live.ts`: API client<br>• `src/mocks/fixtures.ts`: mock data<br>• `src/types.ts`<br>• `src/components/Landing.tsx` (`/home`) and `CommandPalette.tsx` |
| `pricing.yaml` | Versioned prices per model |
| `docker-compose.yml`, `.env.example` | How the services start, and which settings exist |
| `tests/` | Python tests by component |
| `docs/` | Specs 01–16, plans, the evidence audit, screenshots, pitch and video material |

## 5. Technology stack

| Technology | What it is | Why it's here | How it connects |
|---|---|---|---|
| **Python 3.12** | A programming language | All backend parts and agents | The runner starts agents with the *same* interpreter (`sys.executable`), so agents share installed packages [code] |
| **FastAPI + Uvicorn** | A Python web framework and the server that runs it | The proxy and the API both need HTTP endpoints; FastAPI also generates API docs at `/docs` | The API serves the dashboard; the proxy serves agents |
| **httpx** | An HTTP client | The proxy forwards requests to Bifrost, including streaming | `proxy/app.py` |
| **PostgreSQL 16** | A relational database | The single source of truth for agents, tasks, benchmarks, runs and events | Written by the proxy and orchestrator, read by the API |
| **psycopg 3** | Python's PostgreSQL driver | Database access | `proxy/db.py`, `api/db.py`, `orchestrator/core.py` |
| **PyYAML / jsonschema** | Parsers and validators | Faults, agent manifests, pricing (YAML); contract validation | `scripts/check_contracts.py`, `faults.py` |
| **Bifrost (Maxim AI)** | An open-source AI gateway: one OpenAI-compatible address in front of many providers | The hackathon theme. It also keeps the provider key in one place and gives every agent the same route. | Runs in Docker on 127.0.0.1:8080; the proxy forwards to `/v1` |
| **Groq `openai/gpt-oss-20b`** | A hosted model provider and an open-weight model | Cheap and fast, with a free tier | Reached only through Bifrost |
| **OpenAI Agents SDK** | A framework for building agents | Agent B shows a framework-based agent can be benchmarked the same way | `agents/agent_b/agent.py` uses `Agent` and `Runner.run(..., max_turns=12)` |
| **pytest** | A Python test runner | Two jobs: the project's own tests, *and* grading agents (the grader runs pytest on the agent's work) | `grader/grade.py` (`_run_suite`) |
| **React 19 + TypeScript + Vite** | A UI library, a typed JavaScript, and a dev server and bundler | The dashboard | `frontend/` talks to the API over HTTP |
| **Vitest + Testing Library** | Frontend test tools | Dashboard regression tests | `frontend/src/App.test.tsx`, `api/live.test.ts` |
| **Docker Compose** | Starts several containers from one file | One command brings up Postgres, the migration step, Bifrost, the proxy, the API and optionally `mock_llm` | `docker-compose.yml` |

Recorded tooling decision: Vite, TypeScript and plain CSS, with **no chart library** (D-14 in `docs/01-hackathon-strategy.md`).

## 6. Core concepts

- **Agent:** a program that, given a task, repeatedly asks a model what to do, runs tools, and stops. Here it is any program that honours the environment contract (below).
- **Environment contract:** the agreement between the runner and an agent, set in `runner/run.py`, `_agent_env` [code]. The agent receives:

  | Variable | Contents |
  |---|---|
  | `TASK_PROMPT` | What to do |
  | `WORKSPACE` | The folder it may edit |
  | `OPENAI_BASE_URL` | The model's address; actually the proxy, `…/runs/<run_id>/v1` |
  | `OPENAI_API_KEY` | A dummy key, `arena-dummy-key` |
  | `RUN_ID` | Which run this is |
  | `ARENA_MODEL` | The model to request |
  | `ARENA_TOOL_FAULT` | Set only during a tool fault |

  The agent must edit only `WORKSPACE` and exit 0.
- **OpenAI-compatible API:** the request and response format of `POST /v1/chat/completions`. Most agent frameworks speak it, so pointing `OPENAI_BASE_URL` somewhere else lets us intercept traffic without code changes.
- **Proxy:** a server that sits in the middle, receives a request, forwards it, and returns the reply. Ours also records each call.
- **Gateway (Bifrost):** a proxy specialised for AI providers. It manages provider keys, routing, retries and logs.
- **Streaming / SSE:** the model can send its reply in small pieces ("server-sent events"). The proxy's `StreamAccumulator` stitches the pieces together to count tokens and tool calls. It also forces `stream_options.include_usage = true` so the final piece carries the token counts [code].
- **Tokens:** pieces of text a model reads (`tokens_in`) and writes (`tokens_out`). Price × tokens = cost.
- **Event:** one row in `events` describing something that happened in a run: an `llm_call`, a `tool_call`, `agent_started`, `fault_injected`, `grader_result` and so on.
- **Benchmark → slots → runs:** a benchmark is a plan: agents × tasks × scenarios × repeats. Each combination is a slot, and each attempt at a slot is a run.
- **Scenario:** `baseline` (no fault) or one fault id.
- **Fault layers** [code: `faults/*.yaml`]:

  | Layer | Fault | Where it happens |
  |---|---|---|
  | `proxy` | `provider_503_outage` (first 3 calls get 503), `provider_429_ratelimit` (first 2 get 429) | The proxy answers with an error instead of forwarding |
  | `agent_env` | `tool_run_tests_error` (`run_tests` fails twice) | The agent's shared tools module raises the error |
  | `runner` | `instruction_misleading_hint` | A misleading comment is added to `solution.py` before the agent starts |

- **PASS / FAIL / INFRA_ERROR:**
  - **PASS** means all tests passed and there was no tampering.
  - **FAIL** means the agent's fault: failing tests, tampering, a timeout, or exiting without changes.
  - **INFRA_ERROR** means *our* system broke, so it isn't the agent's fault. These runs are retried and left out of the statistics.
- **Hidden tests:** tests in `tasks/<id>/hidden_tests/` that are copied in only at grading time, so the agent can't overfit to them.
- **Tampering:** the agent changed or deleted a protected test file, or added a pytest config that could influence grading.
- **Confidence interval (95%):** a range that likely contains the "true" pass rate if you ran forever. With 5 tasks, 4/5 = 80% could really be anywhere from 38% to 96%.
- **Wilson interval:** a formula for that range that behaves well with small samples and 0% or 100% results. `api/stats`, `wilson`.
- **Bootstrap interval:** for averages (cost, time), resample the observed values 1000 times with a fixed seed and take the middle 95% of the resampled means. `bootstrap_mean_ci`.
- **Resilience score:** pass rate under a fault ÷ baseline pass rate. Empty when the baseline is 0. `resilience_score`.
- **Spend cap:** the most money a benchmark may spend. New runs stop when it is reached.

## 7. Component-by-component walkthrough

### 7.1 Measuring proxy (`proxy/`)

- **What:** an HTTP server with `GET /health` and `/runs/{run_id}/v1/{endpoint:path}` [code].
- **Why:** to record every model call independently of the agent, and to inject provider faults.
- **How** (`create_app` → `forward`):
  1. Checks that `run_id` is a UUID, then looks up the run (`Database.get_run`). If the run is unknown or not `running`, it returns an OpenAI-style 404.
     - **Fail-open:** if the database itself is down, the proxy forwards anyway so the agent isn't blocked. Events for that call are lost [code comment "T-05"].
  2. For streaming calls, it adds `include_usage` so token counts arrive.
  3. It copies the headers, adds `x-bf-lh-run_id` (so Bifrost's own log is tagged with our run id), and attaches `BIFROST_API_KEY` if one is set.
  4. **Fault check:** `ProviderFaults.next(run_id, scenario)` decides whether this is one of the first N calls of a faulted run. It counts earlier injections from the database once per run, so a restart doesn't reset the count. If it is, the proxy returns a 503 or 429 itself (429 with `Retry-After`) and records the call.
  5. Otherwise it forwards to `UPSTREAM_BASE_URL` (Bifrost, or `mock_llm`) and reads the reply, streamed or not.
  6. `build_events` creates an `llm_call` event (model, tokens, cost from `Pricing.cost`, latency, status, error tag) plus one `tool_call` event per tool the model asked for. `write_events` inserts them.
- **Inputs:** agent HTTP requests. **Outputs:** the model's reply (unchanged) and event rows.
- **Depends on:** Postgres, Bifrost, `pricing.yaml`, `faults/`.

### 7.2 Bifrost (`bifrost/config.json`, `docker-compose.yml`)

- **What:** the official `maximhq/bifrost` container, pinned by image digest.
- **Config:**
  - One provider, `groq`, with key `env.GROQ_API_KEY` for all models.
  - `enforce_auth_on_inference: false`.
  - Port bound to `127.0.0.1` only, because inference isn't password-protected [code comment].
- **Why:** the hackathon theme, one place for the key, an identical route for every agent, and an independent log to cross-check the proxy (`docs/evidence/x8-accuracy-audit.md`) [doc].

### 7.3 Orchestrator (`orchestrator/core.py`, `__main__.py`)

- **What:** a long-running loop (or a single pass with `--once`) that turns queued benchmarks into finished runs.
- **How:**
  1. `recover()`: any run left `running` by a crashed orchestrator becomes INFRA_ERROR and gets a new attempt.
  2. `claim()`: finishes an already-running benchmark first. Otherwise it picks the oldest `queued` one, using `FOR UPDATE SKIP LOCKED` so two orchestrators can't take the same one.
  3. `process()`:
     - `_check_config` checks the benchmark's settings, and `_expand` creates the run slots.
     - A thread pool runs up to `--parallel` runs at once.
     - `_pace` keeps `--min-interval` seconds between starts, to respect Groq's free-tier limits.
     - Before each new run, it checks the spend cap with `_spend()`.
  4. `execute(run)`: calls the runner, then the grader. It reads the run's events and turns them into `Metrics` with `aggregate()`, decides the outcome with `classify()`, and writes the run row.
  5. `_retry()`: re-queues an INFRA_ERROR run until `MAX_ATTEMPTS`.
- **`aggregate`** [code]:
  - steps = successful `llm_call`s (HTTP 2xx)
  - tool_calls = the number of `tool_call` events
  - tokens and cost are summed
  - `upstream_unrecovered` = a real upstream error with no successful call afterwards
- **`classify` order** [code]: runner error → INFRA; grader crash → INFRA; unrecovered upstream error → INFRA; timeout → FAIL; tampering → FAIL; non-zero exit with no changes → FAIL; tests passed → PASS; otherwise FAIL.
  - Injected faults are tagged differently from real upstream errors, so they never cause INFRA [code docstring].
- **Other entry points:** `orchestrator/seed.py` loads `agents/*/agent.yaml` and validated `tasks/*` into the database. `orchestrator/stubs.py` swaps in a fake runner and grader (`--stub`).

### 7.4 Runner (`runner/run.py`)

- **What:** `run_agent(spec) -> RunResult`. It never raises; setup problems become `sandbox_error`, which is classified as INFRA [code].
- **How:**
  1. Only `mode: command` agents are supported (`http` and `docker` exist in the schema but aren't implemented).
  2. Copies the task `workspace/` to a temp folder.
  3. Applies a runner fault (the misleading hint), or passes a tool fault to the agent as the JSON in `ARENA_TOOL_FAULT`.
  4. Takes a baseline snapshot *after* the fault, so the diff shows only the agent's edits.
  5. Builds the restricted environment and starts the agent in its own process group.
  6. Waits up to `timeout_s`. On timeout, `_kill_tree` stops the agent and anything it started.
  7. Returns the exit code, `timed_out`, a unified diff (`workspace_diff`), and the tails of stdout and stderr.

### 7.5 Grader (`grader/grade.py`, `grader/validate.py`)

- **What:** `grade(task_dir, workspace_dir)` returns `{passed, tamper_detected, suites, summary, error}`.
- **How:**
  1. `detect_tamper` compares protected files with the originals by hash, and flags any added or changed pytest config.
  2. Copies the agent's workspace to a clean temp folder.
  3. Restores the protected files from the original task, removing anything planted.
  4. Deletes pytest config files the task didn't ship.
  5. Runs the visible suite, copies in the hidden tests, and runs the hidden suite.
  6. `passed` means all suites passed and there was no tampering.
- A crash of the grader itself raises `GraderInfraError`, which becomes INFRA.
- The validator (`validate`) checks a task is well formed before `seed.py` loads it.
- `_run_suite` removes `OPENAI_API_KEY`, `GROQ_API_KEY` and `BIFROST_API_KEY` from the environment pytest runs in, so the code under test can't read provider keys. It also disables pytest plugin autoloading (`grade.py:103`) [code]. Keeping keys away from the *agent* is the runner's job (`ENV_ALLOWLIST`).

### 7.6 Agents (`agents/`)

| Agent | Design | Retries | Turn limit |
|---|---|---|---|
| A | A hand-written loop | `retries=0` "on purpose: it is the no-resilience baseline" [code comment] | `MAX_TURNS = 12` |
| B | The OpenAI Agents SDK, with tools wrapped as SDK functions | — | 12 turns |
| C | Reuses agent A's `main` | `LLM_RETRIES = 3`, honouring `Retry-After`, with a prompt that encourages retrying failing tests | — |

- **Shared tools** (`common/tools.py`): `list_files`, `read_file`, `write_file`, `run_tests`, all limited to the workspace by `workspace_file`. `ToolFault.take_error` makes `run_tests` fail its first N calls under the tool fault.

### 7.7 API and statistics (`api/`)

- **What:** read endpoints for agents, tasks, scenarios, benchmarks and runs; `POST /api/benchmarks` to queue a benchmark; `GET …/results` and `…/resilience` for the computed tables [code].
- **How:**
  - SQL reads run through `api/db.py` (`Pool`).
  - Rows are grouped by agent, task and scenario. `result_row` computes the Wilson pass rate and a `describe()` of cost, steps, tool calls and time (mean, median, standard deviation, bootstrap interval). INFRA_ERROR runs are excluded.
  - Errors are returned as `{code: NOT_FOUND|CONFLICT|VALIDATION_ERROR|INTERNAL}`.
  - Allowed browser origins come from `CORS_ORIGINS`.

### 7.8 Dashboard (`frontend/`)

- **What:** a single-page React app. `main.tsx` shows `Landing` on `/home`, otherwise `App`.
- **Routes in `App.tsx`:**

  | Path | Page |
  |---|---|
  | `/` | Leaderboard |
  | `/benchmarks`, `/benchmarks/new` | Benchmark list and launcher |
  | `/compare` | Compare |
  | `/resilience` | Failure scenarios |
  | `/catalog` | Catalog |
  | `/runs`, `/runs/<id>` | Run list and run detail |
  | `/limitations` | Limitations |

- **Mock vs live:** without `?mode=live` it shows fixtures from `src/mocks/fixtures.ts`, clearly labelled MOCK DATA. With it, `src/api/live.ts` calls the API. A Mock/Live switch, a coloured data-source banner, and a Ctrl/Cmd+K quick-actions menu (`components/CommandPalette.tsx`) sit in the header.

### 7.9 Database (`db/`)

- `migrate.py` applies `migrations/*.sql` in order and records each in `schema_migrations`.
- `demo.py export|load` moves selected benchmarks, with their runs, events, agents and tasks, to or from `demo-data.sql`.

### 7.10 mock_llm (`mock_llm/server.py`)

- A tiny standard-library HTTP server that returns scripted OpenAI-style replies, so the whole pipeline can be tested for free. Agents can't actually solve tasks against it [doc].

## 8. End-to-end data flow

### 8.1 Running a benchmark

```mermaid
sequenceDiagram
  participant U as User (dashboard)
  participant API
  participant DB as Postgres
  participant O as Orchestrator
  participant R as Runner
  participant A as Agent
  participant P as Proxy
  participant B as Bifrost→Groq
  participant G as Grader
  U->>API: POST /api/benchmarks {agents, tasks, scenarios, n_runs, spend cap}
  API->>DB: insert benchmark (queued)
  O->>DB: claim() → running, _expand() → run slots
  O->>R: run_agent(RunSpec)
  R->>A: start subprocess (env contract, temp workspace)
  loop each model call
    A->>P: POST /runs/{id}/v1/chat/completions
    P->>DB: get_run (must be running)
    alt faulted call (first N)
      P-->>A: injected 503/429
    else normal
      P->>B: forward (+x-bf-lh-run_id)
      B-->>P: reply
      P-->>A: reply
    end
    P->>DB: insert llm_call + tool_call events
  end
  A-->>R: exit code, edited workspace
  R-->>O: RunResult (diff, timed_out, …)
  O->>G: grade(task_dir, workspace)
  G-->>O: passed / tamper / suites
  O->>DB: aggregate(events) → classify() → finalise run
  U->>API: GET /api/benchmarks/{id}/results
  API->>DB: read runs → Wilson / bootstrap
  API-->>U: table with intervals
```

### 8.2 Viewing a run

The dashboard calls `GET /api/runs/{id}` (the run row: status, metrics, diff, grader output) and `GET /api/runs/{id}/events` (the timeline). Each event's payload holds the tokens, cost, latency and error tag [code: endpoints in `api/app.py`].

### 8.3 Frozen demo

`python db/demo.py load` inserts `db/demo-data.sql` [doc]:
- 3 agents, 5 tasks, 4 benchmarks, 33 runs and 421 events.
- The final X6 benchmarks are 15 baseline runs plus 15 fault runs (30 runs). The rest are earlier test runs.

## 9. Data, APIs and state

**Tables** (`db/migrations/001_init.sql`):

| Table | Contents and constraints |
|---|---|
| `agents` | `mode` ∈ command, http, docker |
| `tasks` | Task definitions |
| `benchmarks` | `config` JSON; `state` ∈ queued, running, completed, halted_spend_cap, failed |
| `runs` | `state` ∈ queued, running, done. `status` ∈ PASS, FAIL, INFRA_ERROR, and is required **only** when the run is done (constraint `status_iff_done`). `cost_confidence` ∈ verified, estimated. Also `attempt` and `repeat_index`. |
| `events` | Belong to a run; `type` is checked against a list widened in `002_event_lifecycle_types.sql` |

**Who owns which state:**

| Component | Owns |
|---|---|
| The proxy | `llm_call` and `tool_call` events |
| The orchestrator | Benchmark and run state, lifecycle events, final metrics |
| The API | Nothing; it only reads, except `POST /api/benchmarks` |
| The frontend | Only UI state, held in the URL (`mode`, `benchmark`, `state`, …) |

**Endpoints:**
- API: `/api/health`, `/api/agents[/{id}]`, `/api/tasks`, `/api/scenarios`, `/api/benchmarks[/{id}[/results|/resilience]]`, `/api/runs[/{id}[/events]]`.
- Proxy: `/health`, `/runs/{run_id}/v1/*`.
- Formal shapes: `docs/08-api-contracts.md`, `contracts/*.schema.json`.

## 10. Edge cases and failure handling

| Situation | What happens | Evidence |
|---|---|---|
| Agent calls the proxy for a run that isn't running | OpenAI-style 404 `run_not_found` | [code] `forward` |
| Database down while the proxy is in use | Forwards anyway (fail-open); events lost; no faults injected | [code] |
| Database down for the orchestrator | Logs and retries every 5 s | [code] `serve` |
| Orchestrator crashes mid-run | On restart, `recover()` marks the run INFRA_ERROR and queues another attempt | [code]; tests in `tests/orchestrator` [doc] |
| Real provider error and the agent never recovers | INFRA_ERROR, so it isn't the agent's fault | [code] `aggregate`/`classify` |
| Injected fault the agent doesn't survive | FAIL, never INFRA | [code] |
| Agent runs too long | Process tree killed; FAIL "agent timed out" | [code] |
| Agent edits or deletes test files, or plants `conftest.py` | Tampering detected; protected files restored before grading; FAIL | [code] |
| No tests collected, or a suite times out | Recorded as a grader `error`; FAIL | [code] `classify` docstring |
| Grader itself breaks | `GraderInfraError` → INFRA | [code] |
| INFRA_ERROR keeps happening | Retried up to `MAX_ATTEMPTS`, then the slot is excluded | [code] `_retry` |
| Spend cap reached | No new runs; benchmark → `halted_spend_cap` | [code] |
| Pass rate with n = 0 | Value and interval are null | [code] `wilson` |
| Baseline pass rate is 0 | Resilience score null (shown as "—") | [code], [doc] board C8 |
| Bootstrap with fewer than 2 values | No interval | [code] |
| Unsupported agent mode (`http`, `docker`) | Runner returns `sandbox_error` → INFRA | [code] |
| Agent reads host files or uses the network directly | **Not prevented** (no container sandbox) | [doc] limitation |
| Landing-page animations if IntersectionObserver never fires | Sections stay hidden; there's a fallback only if the browser lacks the feature entirely | [code] `Landing.tsx`; risk [inferred] |

**Tests:** 175 Python tests exist. On 2026-12-03 they gave 100 passed and 75 skipped, because Postgres wasn't running, so the database-backed tests were skipped. The frontend has 17 tests, all passing; `tsc -b` passed too. Neither suite was run with the full stack up during this write-up.

## 11. Alternatives and trade-offs

These are possible alternatives, unless marked **[doc]** as a recorded team decision.

| Choice in this repo | Alternative | Trade-off |
|---|---|---|
| Intercept the agent's model traffic with a proxy | Ask agents to log their own usage, or use an observability SDK (Langfuse- or OpenTelemetry-style tracing) | A proxy works for any agent without code changes and can't be faked by the agent. An SDK gives richer internal traces but needs code changes per framework. |
| Self-hosted Bifrost gateway | Call Groq directly from the proxy, or use LiteLLM or another gateway | Bifrost is the hackathon theme [doc], keeps keys in one place, and provides a second log. Calling directly is simpler but loses both. |
| Run agents as subprocesses | Docker container per run | Container sandboxing was planned (B4) and **cut on 2026-11-15** for time [doc]. Subprocesses are fast and simple but give weaker isolation. |
| Hidden tests plus clean-copy grading | An LLM-as-judge | Tests are deterministic and cheap. An LLM judge handles open-ended tasks but is noisy and costs money. |
| Wilson interval for pass rates | A normal-approximation interval, or Bayesian Beta intervals | Wilson stays sensible at small n and at 0% or 100%. The normal approximation breaks down there. |
| A Postgres row lock (`SKIP LOCKED`) as the job queue | A message queue (Redis, RabbitMQ) | One fewer service. Fine at this scale. |
| PASS/FAIL/INFRA classification computed from events | Trusting the agent's exit code | The event-based approach separates "our system broke" from "the agent failed", which keeps the statistics honest. |
| Plain CSS, no chart library | Recharts, D3 | Recorded as D-14 [doc]. Fewer dependencies; charts are hand-built. |
| Faults at three layers (proxy, tool, instruction) | Only provider faults via Bifrost | The team noted Bifrost doesn't document outage simulation, so it kept fault injection in the proxy (`docs/15-open-questions.md`, V-04) [doc]. |

## 12. Run, test, build and deploy

These commands come from `README.md`, and the project's fresh-clone check passed on 2026-11-15 [doc]. This write-up only re-ran the test commands.

**Prerequisites:** Docker Desktop, Python 3.12+, Node.js 22.12+.

**See the frozen results (no API key needed)**

```bash
cp .env.example .env
docker compose up -d --build migrate api
pip install -r requirements.txt
export $(grep '^DATABASE_URL=' .env)        # PowerShell: see README
python db/demo.py load
cd frontend && npm install && npm run dev   # open http://localhost:5173/?mode=live
```

**Run a real benchmark** (needs `GROQ_API_KEY` in `.env`; it spends provider quota)

```bash
docker compose up -d --build migrate api proxy bifrost
pip install -r requirements-dev.txt -r agents/requirements.txt
python -m orchestrator.seed
# queue a benchmark in the dashboard (Benchmarks → New benchmark), then:
python -m orchestrator --once --parallel 1 --min-interval 35
```

**Tests and build**

```bash
python -m pytest -q             # DB-backed tests need: docker compose up -d migrate
cd frontend && npm test && npm run build
```

**Configuration names:** see `.env.example` (`DATABASE_URL`, `GROQ_API_KEY`, `UPSTREAM_BASE_URL`, `BIFROST_*`, `*_PORT`, `CORS_ORIGINS`, `LOG_LEVEL`). Never commit `.env`.

**Deploy:** there's no deployment setup and no CI; a local run is accepted by the organizers [doc].

## 13. How to debug or extend it

- **A run shows INFRA_ERROR:** read its `error` column. It is prefixed `runner:` or `grader:`, or reads "upstream LLM failure…". Then check the events for `error = 'upstream'`.
- **Numbers look wrong:**
  - Compare the run row with its events, which is what `aggregate` does.
  - Compare the events with Bifrost's log via `x-bf-lh-run_id`, which is what the X8 audit did.
  - Check `pricing.yaml` for the model name.
- **Add an agent:**
  1. Create `agents/<name>/agent.yaml` (`mode: command`, `entrypoint`, `model_config.model`).
  2. Make the program honour the environment contract.
  3. Run `python -m orchestrator.seed`.
- **Add a task:**
  1. Create `tasks/<id>/` with `prompt.md`, `workspace/` (with visible tests), `hidden_tests/`, `reference_solution/` and grader config, following `docs/07-data-schema.md` §5.
  2. Run `python grader/validate.py tasks/<id>`. The seed loader only accepts validated tasks.
- **Add a fault:** create a YAML file in `faults/`.
  - `layer: proxy` needs `first_n` and `status`. It's handled by `proxy/faults.py`.
  - `layer: agent_env` reaches only agents that use `common/tools.py`.
  - `layer: runner` supports only the `instruction` group.
- **High-impact files:** `proxy/app.py`, `orchestrator/core.py` (`classify`, `aggregate`), `grader/grade.py`, `api/stats/`, the migrations (add new ones, never edit applied ones), and `db/demo-data.sql` (frozen evidence).

## 14. Glossary and unknowns

**Glossary:** Agent · Benchmark · Slot · Run · Event · Scenario · Fault · Proxy · Gateway · SSE · Tokens · Wilson interval · Bootstrap · Resilience score · INFRA_ERROR · Tampering · Hidden tests · Spend cap. Each is defined in §6.

**Unknowns:**
- Whether the hackathon submission was completed, whether the repo is public, and whether page 5 of the problem sheet adds requirements.
- Whether the Docker stack starts cleanly today. It wasn't run for this guide.
- Exact behaviour of `api/app.py` result grouping beyond the functions read here (the internals of `result_row` and `sort_rows` were only partly read).
- The internals of `mock_llm` script handling and `contracts/` validation were not read in depth.
- Landing-page animations were not observed in a normal browser.

---

**Coverage note.**
- **Read for this guide:**
  - `README.md` and `docker-compose.yml`
  - `proxy/app.py` (routing, forwarding, faults), `proxy/faults.py`
  - `orchestrator/core.py` (claim, process, recover, aggregate, classify, retry), `orchestrator/__main__.py`
  - `runner/run.py`, `grader/grade.py` (tamper, grade)
  - `api/stats` (wilson, bootstrap, resilience), the `api/app.py` route list
  - the agent heads and retry settings
  - `faults/*.yaml`, the migrations' constraints, `bifrost/config.json`, `.env.example`, `frontend/src/App.tsx` routes
  - the task board and decision docs
- **Only skimmed or not inspected:**
  - `api/models.py`, the full `api/app.py` query code, `proxy/pricing.py` internals
  - `orchestrator/seed.py` internals, `grader/validate.py` checks, `mock_llm/server.py`
  - `contracts/` contents, individual task folders, most test files
- **Checks run:** the Python tests (100 passed, 75 skipped without Postgres) and the frontend tests (17 passed), plus `tsc -b`.
