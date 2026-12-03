# How frontier labs build multi-agent systems: a 6-week learning path

This is a guided path through Anthropic's own engineering and research writing on agents and multi-agent systems, from the December 2024 patterns post to the late-2026 work on 1,000-agent teams and how multi-agent systems fail.

**Written for an AI engineer:** someone who builds products on top of models through APIs. You don't need ML training, fine-tuning, inference serving or GPUs here. This path is about **system design**:
- when to use more than one agent
- how to split the work between them
- how they share state
- how you know it worked
- how you keep it from going wrong

> **If you're in the "valley of despair":** that's the point where you've seen enough to know how much you don't know. This path is built to get you out of it with *evidence*, not more reading. Every week ends with a small build-and-measure lab, and the labs all run against **one eval suite you build in Week 2**. By Week 6 you'll have your own numbers for when multiple agents help and when they don't, and a cheat sheet backed by them.

## The 6-week map (~6–8 hrs/week)

| Week | Theme | Core readings | Lab (you build and measure) | Hours |
|---|---|---|---|---|
| [1](weeks/week-1-foundations.md) | **Foundations:** patterns and the single-agent loop | Building effective agents · Agent SDK · Writing tools | 3 workflows by hand + one agent loop; rewrite the tools and re-measure | 6.5–7.5 |
| [2](weeks/week-2-context-and-evals.md) | **Context engineering and evals** | Context engineering · Demystifying evals | A 20-task eval suite (pass@k, pass^k) + a context audit | ~7 |
| [3](weeks/week-3-first-multi-agent-system.md) | **The first multi-agent system, and when to build one** | Multi-agent research system · When to use multi-agent · 5 coordination patterns · When to fold subagents | Single agent vs. upgraded single loop vs. lead + subagents, on your eval | ~7.5 |
| [4](weeks/week-4-long-running-harnesses-and-memory.md) | **Long-running harnesses and memory** | Long-running harnesses · Harness design · Components of agent memory | Planner → generator → evaluator, then remove one part at a time; shared vs. per-agent memory | ~7 |
| [5](weeks/week-5-scaling-out.md) | **Scaling out:** peers, teams, infrastructure | C compiler with parallel Claudes · Managed Agents · 1,000-agent teams | 3–4 peer agents with atomic task claims + a session log you can resume from | ~7 |
| [6](weeks/week-6-failure-modes-and-safety.md) | **Failure modes, safety, and the capstone** | Patterns and problems in multiagent systems · How we contain Claude | Red-team and harden your system; 2-page design doc | ~7.5 |

**Where the two articles you started with fit:** [*Building effective agents*](https://www.anthropic.com/research/building-effective-agents) opens Week 1. [*Patterns and problems in emerging multiagent systems*](https://www.anthropic.com/research/multiagent-systems) closes Week 6. The second is a Frontier Red Team study of how multi-agent systems *fail*, and it reads much better once you've built the systems it describes.

## How to use each week
1. **Read the core readings closely.** Budget about 2× the stated reading time. Each week file lists what to *read for*, with the article's own numbers, plus 2–3 guide questions. Answer them in writing.
2. **Do the lab.** Each one says what to **build**, what to **measure**, and what counts as **done**. There's no starter code, on purpose: writing the loop yourself is the lesson.
3. **Update [`cheatsheet.md`](cheatsheet.md).** Every section has a *My evidence* slot for your numbers.
4. **Supporting readings** if you have time. **Optional** ones are deep dives.
5. Tick the checkboxes as you go.

## The 8 recurring ideas
These come up across the readings again and again. Look for them.

1. **Start simple. Add agents only when a measured constraint calls for it.** A single well-equipped loop (Skills, tool search, compaction) often beats a multi-agent design.
2. **Token spend drives performance, and cost.** Token usage explained 80% of performance variance in Anthropic's research-system analysis. Multi-agent systems typically cost 3–10× a single agent, or ~15× a chat.
3. **Split work by context boundaries, not by job role.** Role-based splits (planner/coder/tester) turn into a game of telephone.
4. **A delegation brief has five parts:** an objective, an output format, tools and sources, boundaries, and an effort budget. Vague delegation causes duplicated work.
5. **Verification needs explicit criteria.** A separate evaluator is easier to make skeptical than the generator itself. Beware the "early victory".
6. **State outside the context window is how agents coordinate:** files, git, SQL tables, session logs. Per-agent pages beat one shared file.
7. **Each harness component encodes an assumption about a model weakness.** Re-test on every new model, and remove what has become dead weight.
8. **Contain the environment; don't rely on approvals. Agents built on the same model fail together.** Coordination has to be *designed*. It doesn't emerge from smarter models.

## Setup

**Access:**
- Run `ant auth login` to sign in with a Claude Console account; the SDKs pick that up automatically. The alternative is to set `ANTHROPIC_API_KEY`.
- If you work inside Claude Code and it warns that its own `/login` is expiring, run `/login` first.

**Language:**
- Python (`anthropic`) or TypeScript (`@anthropic-ai/sdk`).
- Weeks 1–3 use the plain SDK on purpose.
- The [Claude Agent SDK](https://code.claude.com/docs/en/agent-sdk/overview) and [Managed Agents](https://platform.claude.com/docs/en/managed-agents/overview) are stretch options in Weeks 3–5.

**Models** (current as of Dec 2026; check the [models overview](https://platform.claude.com/docs/en/models/overview) for changes):

| Role in the labs | Model ID | Price per million tokens (input / output) |
|---|---|---|
| Lead / orchestrator, hard tasks | `claude-opus-5-5` | $4 / $20 |
| Subagents that need judgment | `claude-sonnet-5-5` | $2 / $10 |
| Cheap, reading-heavy subagents, routing, graders | `claude-haiku-5-5` | $0.10 / $0.50 |

> **Tips:**
> - On Opus 5.5 you can't turn thinking off, and its default effort is `medium`, so set `output_config.effort` explicitly in every lab.
> - Log `response.usage` on every call from day one. Every lab measures tokens and cost.

**Budget and safety:**
- Set a spending limit in the Console before Week 3.
- From Week 4 on, run code-executing agents in a container or sandbox, with no real credentials inside.

## Hands-on resources
- [Cookbook: basic agent workflows](https://platform.claude.com/cookbook/patterns-agents-basic-workflows) and [claude-cookbooks `patterns/agents`](https://github.com/anthropics/claude-cookbooks/tree/main/patterns/agents) (orchestrator-workers, evaluator-optimizer)
- [Cookbook: tool evaluation](https://platform.claude.com/cookbook/tool-evaluation-tool-evaluation)
- [Cookbook: dynamic workflows with the Agent SDK](https://platform.claude.com/cookbook/claude-agent-sdk-08-dynamic-workflows)
- [claude-quickstarts `autonomous-coding`](https://github.com/anthropics/claude-quickstarts/tree/main/autonomous-coding): the long-running harness from Week 4
- [anthropics/claudes-c-compiler](https://github.com/anthropics/claudes-c-compiler): the output of Week 5's 16-agent run
- [anthropics/skills](https://github.com/anthropics/skills): example Agent Skills
- [sandbox-runtime](https://github.com/anthropics/sandbox-runtime): the open-source sandbox behind Claude Code
- [Anthropic Academy](https://anthropic.skilljar.com/): free courses on the Claude API, MCP, Agent Skills and Claude Code (check the current catalog)

## Files

| File | What's in it |
|---|---|
| [`reading-list.md`](reading-list.md) | All 27 sources in publication order, with dates, links, week and role, plus notes on the sources |
| [`weeks/`](weeks/) | One file per week: readings, what to read for, guide questions, lab spec, self-check |
| [`cheatsheet.md`](cheatsheet.md) | The decision guide you fill in with your own lab evidence |
| [`glossary.md`](glossary.md) | Every term you'll meet, with the week it matters |

## Progress
- [ ] Week 1: Foundations
- [ ] Week 2: Context engineering and evals
- [ ] Week 3: The first multi-agent system
- [ ] Week 4: Long-running harnesses and memory
- [ ] Week 5: Scaling out
- [ ] Week 6: Failure modes, safety, and the capstone

---

*Compiled 2026-12-03 from Anthropic's public engineering and research posts. Every reading was opened and read when this was compiled. Numbers are quoted with the model they were measured on, and older figures describe the shape of a trade-off better than its exact size today. Every claim here can be checked against the linked source.*
