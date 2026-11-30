# Weekly Brief, 2026-11-30

**Winner: AI agents that loop and burn money overnight, and nothing stops them before the bill arrives.**

**Evidence limits:** Search returned titles and links only, so I read pages through a scrape tool. Reddit and X were not reached directly. Many posters are selling their own fix, so the pain is real but the framing is biased. Dates are approximate where a page shows "8 months ago". The India small-business niche had only vendor blogs this week, so I treat it as thin. The "$47K, 11 days" story is second-hand and I did not verify it.

**Repo check:** Repo reachable. One earlier brief exists (2026-11-23, winner: reviewers can't trust agent PRs). I did not repeat it. Mild rising signal: last week's runner-up "replay failed agent runs without paying again" is the same theme (agent runs cost money and are hard to control). The winning problem itself is new this week.

## 1. Problem
People who run LangChain-style agents (or retry-heavy coding agents) get a surprise bill because one run loops or retries. Dashboards show totals after the money is gone. Who hurts: solo developers and small teams (5-50 people) running agents unattended. When: overnight, weekends, or any run nobody is watching. How badly: hundreds to thousands of dollars, and trust in running agents at all.

Quotes:
- "My agents retry a bit more than it should, and there goes my bill up in the sky... everything shows up as aggregate usage." (HN user bhaviav100, Ask HN, ~Mar 2026) [link](https://hn.svelte.dev/item/47559293)
- "an agent gets stuck in a loop and burns through API credits before anyone notices... None of it actually stops the charge before it fires." (DeboJolaosho, LangChain forum, Jun 13, 2026) [link](https://forum.langchain.com/t/how-are-you-handling-runaway-agent-costs/3913)
- "A forgotten test script, a teammate's one-off notebook, a cron job nobody remembers wrapping - none of that touches the middleware, so it's invisible until the bill arrives." (sifatahmedsrk52-cybe, same thread, Oct 5, 2026) [link](https://forum.langchain.com/t/how-are-you-handling-runaway-agent-costs/3913)

Also: "A LangChain agent I built went into a recursive loop in production. No alert. No warning." ([ceaksan, dev.to](https://dev.to/ceaksan/an-ai-agent-got-stuck-in-a-loop-the-monitoring-tools-saw-nothing-1ai)). "They had logging. They had monitoring. They did not have a hard limit." (post-mortem of the reported $47K loop, quoted in [this dev.to post](https://dev.to/prashar32/the-47k-agent-loop-why-logging-monitoring-and-maxtokens-all-failed-to-stop-it-19ch)). The same theme shows up independently on Product Hunt ([AgentGate thread](https://www.producthunt.com/p/agentgate-2/what-s-your-biggest-headache-with-llm-cost-management-in-production)) and in at least a dozen dev.to posts, so repetition is strong.

## 2. Why current tools fail
- **Observability (LangSmith, Langfuse, Helicone):** shows what happened, does not stop anything. A Langfuse alerting request has been open since Dec 2023 ([issue #714](https://github.com/langfuse/langfuse/issues/714), cited by ceaksan).
- **Framework limits:** LangChain's own team points to Model Call Limit middleware and LangGraph recursion limits ([forum](https://forum.langchain.com/t/how-are-you-handling-runaway-agent-costs/3913)). These cap call count, not dollars or tokens (a LangChain forum proposal says exactly that), and they only cover code you wrapped.
- **Max iterations:** "kills valid workflows" (Microloop author, same thread).
- **Gateways (LiteLLM, hosted ones):** basics like audit logs and cost controls "locked behind $1,000+/month tiers", and self-hosting is "too busy" for small teams (AgentGate post).
- **New small open-source guards (RiskKernel, Microloop, aegis-node, Fusebox):** each solves one slice. RiskKernel says no streaming and single instance only. Fusebox only alerts. All are young, one-maker projects.
- Nobody offers a simple "stop it from my phone" step.

## 3. Three ways to solve it

### Approach A: Account-level watcher that revokes the key (zero code change)
**Idea:** Connect read-only usage access for OpenAI/Anthropic. A service watches spend per API key every few minutes and, when a key crosses its rule, rotates or disables it.
**For:** Developers with scripts, cron jobs and notebooks that no middleware covers.
**Architecture:** Next.js dashboard, small worker on AWS Lambda/EventBridge polling provider usage/admin APIs, Postgres for per-key rules and history, provider key-management APIs for disable. Flow: poll, compare to rules, alert, disable.
**Hard part:** Provider usage data lags, so a fast loop can still overspend. Disabling keys needs admin-level access people may not want to grant.
**Verdict:** Easiest to ship and covers the "forgotten script" case, but Fusebox already alerts and the lag limits it.

### Approach B: Cost test in CI plus a per-run budget in code
**Idea:** A Python library gives every agent run a hard dollar/loop budget. A CI step replays the agent in a mock mode to find the worst-case cost of the graph and fails the build if a loop has no exit.
**For:** Teams who ship LangChain/LangGraph agents and want to catch loops before deploy.
**Architecture:** Python package (LangChain callbacks and a LangGraph wrapper), static analysis of the graph for cycles without termination, fake LLM that forces "keep going" outputs, GitHub Action, JSON report.
**Hard part:** Static detection of loops in dynamic agents will miss cases. Covers only code you control.
**Verdict:** Most original (no one I found does worst-case cost testing), but the value is hard to prove and it is LangChain-bound.

### Approach C: Phone "leash" with Pause / Extend / Kill
**Idea:** A thin gateway or SDK sends a push or WhatsApp/Telegram message when a run passes its budget or repeats itself. The message has three buttons: Pause, Extend by $X, Kill. Until you answer, the run is held, not billed further.
**For:** Solo builders and small teams who leave agents running while away, including Indian freelancers and agencies using WhatsApp daily.
**Architecture:** Go or Node proxy exposing an OpenAI-compatible endpoint, per-run budget and duplicate-call detection in code (no LLM in the decision), Redis for run state, Next.js for settings, Telegram/WhatsApp bot for the buttons, signed callback to resume or kill. Flow: call in, check budget, forward or hold, notify, apply the answer.
**Hard part:** Streaming responses, and holding a run safely without corrupting its state.
**Verdict:** Best fit with the exact quote "none of it stops the charge before it fires" plus a clear user action. Proxy part is crowded, the phone control part is not.

## 4. Recommendation
Build **Approach C**, starting with the smallest version: an OpenAI-compatible proxy with a per-run dollar cap and repeat-call detection, and a Telegram bot with Kill/Extend. Add Approach A's key-disable later as a backstop for code that bypasses the proxy.

**Biggest risk:** The space is crowded with free one-maker tools and LangChain/LiteLLM could add the same features, so a better phone experience may not be enough of a reason to switch. Second risk: I found complaints but no evidence yet that people will pay.

## 5. Scores (1-5, my judgment)
| Problem | Pain | Gap | Buildable in 4 weeks | Skills fit |
|---|---|---|---|---|
| Runaway agent spend | 4 | 2 | 4 | 5 |
| MCP tool-list bloat eating tokens | 3 | 2 | 4 | 4 |
| Cron/backup jobs failing silently for small teams (wildcard) | 3 | 2 | 4 | 4 |
| Indian shop credit (udhar) reminders | 3 | 2 | 3 | 4 |

## 6. Runner-ups
- **MCP tool-list bloat:** "3 servers cost ~24k tokens before you even say hi" ([Toolport launch, Product Hunt](https://www.producthunt.com/p/conduit-12/conduit-14)). Already has a free open-source fix with a modest benchmark, so the gap is small.
- **Wildcard: silent cron and backup failures for small teams:** several Indie Hackers and dev.to builders ask how people monitor cron jobs ([Indie Hackers](https://www.indiehackers.com/post/how-are-you-monitoring-cron-jobs-scheduled-tasks-and-background-automations-today-1b42091385)), but they are mostly makers pitching tools and Healthchecks-style services exist. Thin evidence.

## 7. India small business
Only vendor blogs this week, such as [OkCredit](https://okcredit.in/payment-reminder-app) and [Swipe](https://getswipe.in/blog/collections/customers-not-paying-invoices-despite-reminders). No shop owners complaining in their own words, and Khatabook, OkCredit and Vyapar already cover udhar tracking. Evidence is too thin to rank it.
