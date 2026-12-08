# Weekly Brief, 2026-12-08

**Winner: Agent rule files (CLAUDE.md, AGENTS.md, .cursorrules) go stale, drift apart across tools, and never learn from your corrections. The reasoning behind decisions is lost between sessions.**

**Evidence limits:** Search returned titles and links only, so pages were read through a fetch helper. Reddit and X were not reached directly. Many authors sell a memory tool, so the pain is real but the framing is biased. Some dev.to dates have no year (inferred 2026). The India small-business niche had only vendor blogs and one empty Product Hunt post, so it is thin. No wildcard area was researched this week.

**Repo check:** Repo reachable. Two earlier briefs: 2026-11-23 (reviewing agent PRs) and 2026-11-30 (runaway agent spend). I did not repeat either. Rising signal: the "review tax" complaint (11-23) shows up again here ("The generation got 10x faster and the reviewing didn't", Harjot Rana, dev.to, May 2026). All three weeks sit in "friction when working with coding agents". Different problems, same area.

## 1. Problem
Coding agents start each session knowing little. People patch this with rule files and memory tools, but the files are written by hand, rot, and are copied across tools that drift apart. The code survives; the *why* does not. Who hurts: developers who use Claude Code, Cursor or Codex daily, especially on long projects or with several tools. When: every new session, and after every correction the agent should have learned. How badly: time lost re-explaining, repeated mistakes, and a growing rules file nobody trusts.

Quotes:
- "The code survives, but the reasoning usually doesn't." (Alper Tayfur, Product Hunt Vibecoding thread, about Aug 2026) [link](https://www.producthunt.com/p/vibecoding/what-part-of-ai-assisted-software-development-still-feels-surprisingly-manual)
- "I currently maintain a 500+ line CLAUDE.md that I have to manually update and that Claude still can't adapt or extend on its own." (achillesheel02, Claude Code issue #14227) [link](https://github.com/anthropics/claude-code/issues/14227)
- "Memories pile up beside your rules, not in them." and "Few tools close the loop back to the rule file." (Faris Haddad, AWS Builder Center, Nov 1, 2026) [link](https://builder.aws.com/content/3LVv7v1qJ7fyd8buaDIKJYZbw9K/why-ai-coding-agents-forget-memory-handoffs-and-latent-context)

Also: "I'll re-explain the same constraint to an agent three times in a week" (Arash Rahimi, same Product Hunt thread). "The most annoying problem is having to repeat yourself." ([EvanLin, dev.to](https://dev.to/evanlin2026/the-most-annoying-part-of-ai-coding-isnt-bad-code-4kai), about May 2026). Search results also show many separate dev.to posts on "keeping CLAUDE.md, AGENTS.md and .cursorrules in sync" and rule-file drift (titles only, not read). Repetition is strong; independence is moderate because several authors sell fixes.

## 2. Why current tools fail
- **Hand-written CLAUDE.md / AGENTS.md:** "manual and limited", tedious and incomplete (issue #14227). One author skipped writing notes about 40% of the time ([dev.to, decker](https://dev.to/gonewx/i-tried-3-different-ways-to-fix-claude-codes-memory-problem-heres-what-actually-worked-30fk)).
- **Built-in auto memory:** per the AWS post, learnings go to a separate store, so "the rule that caused the mistake stays wrong."
- **Memory MCP servers (SQLite, vector, graph, Mem0-style):** the model has to remember to call them ("have to go 'read your memory mcp'", sudoxreboot, issue #14227). Mem0 is called overkill for solo developers in a vendor post. Several are young one-person projects.
- **Replay tools (Mantra):** good for review, but they do not write anything back to the agent.
- **Sync scripts:** many posts offer "5 fixes" that each "quietly break" ([dev.to](https://dev.to/yurukusa/keep-agentsmd-and-claudemd-in-sync-5-user-side-fixes-and-where-each-quietly-breaks-35p5), title only).
- **Caveat:** this space is crowded and moves fast. Claude Code now has some auto memory, so Feb 2026 complaints may be partly out of date. The gap is narrower than the pain.

## 3. Three ways to solve it

### Approach A: Rule-file doctor (CLI plus GitHub Action)
**Idea:** Scans CLAUDE.md, AGENTS.md and .cursorrules against the repo and flags rules that are dead (point to files that no longer exist), contradictory, duplicated across tools, or over the size cap. Proposes a fix as a PR.
**For:** Any team with agent rule files in a repo.
**Architecture:** Python CLI. Parse markdown rules, check paths and commands against the repo, tree-sitter for symbol references, LLM for contradiction detection. Output: a report plus a diff. GitHub Action runs on schedule. No server needed.
**Hard part:** Telling a stale rule from a rule that is merely unusual. False flags kill trust.
**Verdict:** Fastest to ship and easy to demo, but it fixes rot only, not the learning problem.

### Approach B: Correction-to-rule learner (closes the loop)
**Idea:** Watches agent session logs for moments you correct the agent, then proposes a short, reviewed edit to the right rule file ("don't use X, we use Y"), with the session as evidence. You approve in a PR.
**For:** Heavy daily users of one or two agents.
**Architecture:** Python daemon or hook reading Claude Code and Cursor transcripts, an LLM pass to extract corrections, dedupe against existing rules, output as a git branch and PR. Postgres or SQLite for seen corrections.
**Hard part:** Detecting real corrections versus normal back-and-forth, and keeping edits tiny. Access to each tool's log format.
**Verdict:** Directly hits the AWS "close the loop" gap and is the most original. Riskiest on log-format changes.

### Approach C: Decision log inside the repo (ADRs written by the agent)
**Idea:** At the end of a session, the agent writes a short decision record (what was decided, constraints, failed approaches) to a `decisions/` folder. Next session an MCP server serves only the records relevant to the files being touched.
**For:** Small teams and long-running projects, and also humans joining later.
**Architecture:** TypeScript MCP server (Next.js not needed), markdown files in git, embeddings or simple path-tagged index, a `/wrapup` command plus a pre-commit hook. Data flow: session end, write record, commit, next session retrieval by touched files.
**Hard part:** Getting agents to write records reliably and keeping retrieval small. Overlaps with existing memory MCPs.
**Verdict:** Matches the "reasoning does not survive" quote best, but is the closest to crowded memory tools.

## Recommended approach
**B**, shipped first as a thin version of **A** (week 1: doctor, weeks 2-4: correction learner on Claude Code logs only). A gives a quick demo and users; B is what nobody has clearly done.

**Biggest risk:** Anthropic, Cursor and others ship rule learning natively (the AWS post suggests they are moving that way), and the market already has dozens of memory tools. Validate with 10 users before building B.

## Scoring (1-5)
| Problem | Pain | Gap | Buildable in 4 weeks | Fit with Sahil | Total |
|---|---|---|---|---|---|
| Rule files rot / agents don't learn | 4 | 3 | 4 | 5 | 16 |
| MCP servers fail silently, no logs | 3 | 4 | 5 | 5 | 17 (see note) |
| India billing/GST pain | 2 (thin) | 2 | 3 | 4 | 11 |

Note: the MCP problem scored slightly higher on gap and buildability but has only three independent Cursor threads, so I chose the stronger-evidence problem. Reasonable people could pick it.

## Runner-ups
1. **MCP servers show "connected" but the agent sees no tools, with no logs to say why.** Cursor staff confirmed a payload limit "silently" dropped a tools list ([thread, May 2026](https://forum.cursor.com/t/custom-mcp-not-available-to-agent/160764.md)); another user needed `mcp-inspector` because tool descriptions disappeared ([thread, Aug 2026](https://forum.cursor.com/t/new-mcp-configuration-in-customize-is-no-good/167882)). An "MCP doctor" that tests a config across tools is cheap to build.
2. **Indian small businesses and GST/billing:** evidence is thin. The only user quote I found is an anonymous manufacturer unable to claim input tax credit, inside a vendor blog ([Swipe](https://getswipe.in/blog/collections/why-gst-compliance-feels-like-a-second-job-and-how-to-reclaim-your-week)). Needs real interviews before it counts.

## Sources
Product Hunt thread (link above); [Claude Code issue #14227](https://github.com/anthropics/claude-code/issues/14227); [AWS Builder Center](https://builder.aws.com/content/3LVv7v1qJ7fyd8buaDIKJYZbw9K/why-ai-coding-agents-forget-memory-handoffs-and-latent-context); [dev.to, EvanLin](https://dev.to/evanlin2026/the-most-annoying-part-of-ai-coding-isnt-bad-code-4kai); [dev.to, decker](https://dev.to/gonewx/i-tried-3-different-ways-to-fix-claude-codes-memory-problem-heres-what-actually-worked-30fk); [dev.to, Scott Crawford](https://dev.to/scottcrawford/why-claude-code-forgets-everything-and-how-to-fix-it-5d58); [Ask HN, "What do you still do manually"](https://hn.nuxt.dev/item/48045237) (low signal); Cursor forum threads above.
