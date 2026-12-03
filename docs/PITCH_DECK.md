# AgentArena pitch deck content

12 slides, about 6–8 minutes. Every number is from the frozen X6 run (`db/demo-data.sql`, 15 Nov 2026).
The judging criterion each slide serves is in brackets.

---

## 1. Title
**AgentArena: benchmark the agent, not just the model.**
Global AI Hackathon · Problem Statement 02 · built on Bifrost by Maxim AI
Team names · GitHub: github.com/yokshith09/AgentArena
*Visual:* landing page hero with the pass-rate chart.

## 2. The problem  [Problem / impact]
- Teams choose agents by looking at **model** leaderboards.
- But an agent is a model *plus* a loop, tools, retries and error handling, and those decide whether the job gets done.
- Two agents on the same model can differ in success, cost and how they behave when things break.
- Today there's no simple, fair way to compare whole agents, under failure, with honest statistics.

*Speaker note:* "Picking an agent by its model is like picking a car by its engine alone."

## 3. Our solution  [Innovation]
AgentArena runs any agent as a **black box** on identical tasks and measures:
- **Success:** graded with visible *and hidden* tests on a clean copy, with tamper checks.
- **Cost and efficiency:** tokens, dollars, steps and time per run.
- **Resilience:** pass rate under injected outages, rate limits and broken tools.
- **Confidence:** every pass rate comes with a 95% interval.

## 4. How it works  [Technical execution, Use of AI]
*Visual:* flow diagram. Agents → measuring proxy → Bifrost → Groq `gpt-oss-20b`.
1. Point the agent's `OPENAI_BASE_URL` at AgentArena. No code changes.
2. The proxy records every LLM call and can inject 503 or 429 faults.
3. Bifrost is the single gateway, and provider keys live only there.
4. The grader runs hidden tests and tamper checks. Results go to Postgres, then the API, then the dashboard and CLI.

## 5. Why Bifrost  [Use of AI]
- One route to the model for every agent, so comparisons are fair.
- Keys are centralised: agents never see provider credentials.
- Swapping or adding models is a gateway change, not an agent change.
- We checked it: proxy token counts matched Bifrost's own logs **exactly**.

## 6. Product tour  [User experience]
*Visuals:* four screenshots.
- **Leaderboard:** summary strip, ranking with confidence intervals, cost and steps.
- **Failure scenarios:** an agent × fault matrix where each cell links to its runs.
- **Run detail:** the timeline of LLM calls, tool calls and the grader verdict.
- **Launch:** pick agents, tasks, scenarios and a budget cap. Plus the Mock/Live switch and Ctrl+K quick actions.

## 7. Real results: baseline  [Technical execution]
Three agents, one model, five Python repair tasks, **30 real runs** (15 baseline + 15 under faults).
| Agent | Design | Passed |
|---|---|---|
| B | OpenAI Agents SDK | **5 / 5** |
| A | plain loop | 4 / 5 |
| C | loop with retry on 429/5xx | 4 / 5 |
A and C both missed a **hidden** test on `fix-off-by-one` that the visible tests didn't catch.

## 8. Real results: under failure  [Innovation, Problem / impact]
- Agent A failed under the **outage, rate limit and broken tool**.
- Agent C was the **only agent to survive the 429 rate limit**, thanks to retry logic in its code.
- **Same model, different engineering, different outcome.** A model leaderboard can't show this.

## 9. Trustworthy measurement  [Technical execution]
- **0** infrastructure errors in the final run.
- **+17.3 ms** median proxy overhead per call.
- **≈ $0.011** total cost for the whole benchmark.
- Grader defences: clean-copy grading, protected tests restored before grading, hidden suites, edited or deleted tests and planted `conftest.py` flagged, zero tests collected counted as a failure.

## 10. Honest limits  [Credibility]
- One run per cell on the Groq free tier, so the intervals are wide. **This demonstrates the method, not a final ranking.**
- Five tasks in one domain (Python repair).
- No container sandbox yet. Agents run as local processes.

## 11. Scalability and what's next  [Scalability / potential]
- **More runs per cell** for tighter intervals.
- **More task suites:** web, data and research tasks.
- **Container sandboxing** and parallel runs at scale.
- **CI integration:** gate agent releases on resilience regressions.
- Who it's for: teams choosing between agent frameworks, agent builders checking regressions, and platform teams setting reliability bars.

## 12. Close
**Benchmark the agent, not just the model.**
- Public repo, README with setup steps, and frozen demo data, all reproducible locally.
- Demo video: see the submission.
- Thank you. Questions?

---

### Design notes
- Use the product's own colours: navy `#0e1726` text, violet `#5b4fd9` accent, blue→violet gradient for highlights, pale `#f5f7fa` background.
- One idea per slide. Show numbers large and labels small.
- Use real screenshots from live mode with the X6 benchmark loaded. Never show mock data as results.
