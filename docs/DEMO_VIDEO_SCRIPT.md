# AgentArena demo video script (about 6 minutes)

Target length: 6:00 (organizer suggestion). Record at 1920×1080, browser zoom 100%.
Before recording: `docker compose up`, restore `db/demo-data.sql`, start the API and `npm run dev`. Open http://localhost:5173/home.
Every number spoken below is from the frozen X6 run in `db/demo-data.sql`. Do not round them up.

Each beat lists **Screen** (what to show) and **Say** (voiceover). The judging criterion it serves is in brackets.

---

## 0:00–0:35 · The problem  [Problem / impact]

**Screen:** Landing page hero, mouse still. Slowly hover the three rows of the chart.

**Say:**
"When teams choose an AI agent, they usually look at a model leaderboard. But two agents on the *same* model can behave very differently. One retries when the provider fails, one gives up. One passes the tests it can see but breaks hidden ones. Model benchmarks don't measure that. AgentArena benchmarks the whole agent, as a black box, on identical tasks."

## 0:35–1:25 · How it works  [Innovation, Use of AI]

**Screen:** Scroll to "How it works". Point at each box left to right.

**Say:**
"You plug in any agent that speaks the OpenAI API. No code changes. You just point its base URL at AgentArena.
Every call goes through our measuring proxy, which records tokens, cost, latency and tool calls, and can inject failures on demand: a 503 outage, a 429 rate limit, a broken tool.
The proxy forwards everything through Bifrost by Maxim AI, which is the single gateway to the model. Here that's Groq's gpt-oss-20b, and provider keys live only in Bifrost.
When the agent finishes, a grader runs the visible tests *and* hidden tests on a clean copy of the workspace, and checks the agent didn't edit or delete tests to cheat."

## 1:25–2:00 · Launch a benchmark  [User experience]

**Screen:** Click "Open dashboard". Show the Mock/Live switch, then switch to **Live**. Press **Ctrl+K**, type "new", press Enter → New benchmark page. Show agents, tasks, scenarios and the budget cap. Do **not** submit.

**Say:**
"This is the dashboard. The switch at the top right toggles between safe sample data and live results from our API, and the banner always tells you which one you're looking at.
Ctrl+K opens quick actions. Launching a benchmark means picking agents, tasks and failure scenarios, with a hard spending cap. The orchestrator can also run the same benchmark from the command line."

## 2:00–3:10 · Leaderboard  [Technical execution]

**Screen:** Leaderboard for the final X6 benchmark. Point at the summary strip, then the ranking table: success rate with interval, cost, steps, time.

**Say:**
"Here's our real final run: three agents on five Python repair tasks for the baseline, plus a fault round: 30 runs in total.
Agent B, built on the OpenAI Agents SDK, passed all five. Agents A and C passed four of five. Both missed a hidden test on the off-by-one task that the visible tests didn't catch, which is exactly why hidden tests matter.
Every pass rate comes with a 95% confidence interval. With five tasks those intervals overlap, and we show that honestly instead of crowning a winner.
Cost is real too: the whole benchmark cost about one cent, around $0.011."

## 3:10–4:10 · Failure scenarios  [Innovation, Problem / impact]

**Screen:** Failure scenarios page. Point at the matrix: Agent A failing under outage, rate limit and tool error; Agent C passing the 429 cell. Click a cell to open its runs.

**Say:**
"This is what model leaderboards can't show. We broke things on purpose.
Agent A, a plain loop, failed under the outage, the rate limit and the broken tool.
Agent C has retry logic in its code, and it was the only agent to survive the 429 rate limit.
Same model, different engineering, different outcome. Every cell links to the runs behind it."

## 4:10–5:00 · Run detail  [Technical execution, Use of AI]

**Screen:** Open one run. Scroll the event timeline: LLM calls, tool calls, the grader result with visible and hidden suites.

**Say:**
"Every number traces back to a run. Here is every LLM call and tool call in order, with tokens, cost and latency, and the grader's verdict.
We also checked the measurements: our proxy's token counts matched Bifrost's own logs exactly, and the proxy adds a median of only 17 milliseconds per call. Across the final run there were zero infrastructure errors."

## 5:00–5:35 · Honest limits and what's next  [Scalability / potential]

**Screen:** Limitations page, then the README on GitHub.

**Say:**
"We're upfront about limits. It's one run per cell on a free tier, so this demonstrates the method, not a final ranking. Next steps are more runs per cell for tighter intervals, more task suites and container sandboxing.
Because agents are black boxes behind a standard API and Bifrost, adding a new agent or a new model is configuration, not code."

## 5:35–6:00 · Close

**Screen:** Back to the landing page closing section.

**Say:**
"AgentArena: benchmark the agent, not just the model. Built on Bifrost by Maxim AI. The code, setup steps and data are in our public GitHub repo. Thank you."

---

## Recording checklist

- [ ] Live mode shows the X6 benchmark (API running, demo data restored); no red "API unavailable" banner.
- [ ] No API keys, `.env` files or terminals showing secrets on screen.
- [ ] Don't click "Queue benchmark", because it spends provider budget.
- [ ] Mention AI tool usage only as the README states it.
- [ ] Final length is about 6 minutes; trim the "How it works" section first if it runs long.
