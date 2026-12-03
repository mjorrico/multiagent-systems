# Reading list

Every source in this learning path, in publication order. Read this page to see the whole arc. Each week file tells you what to look for in each piece.

**Role:**
- **Core** means read it closely and answer the guide questions.
- **Supporting** means read it if you have time that week.
- **Optional** is a deep dive.

**Est. read** is the article's stated reading time, or an estimate marked `~`. Budget roughly **2× that** to read closely and take notes.

| # | Published | Title | Where | Week | Role | Est. read |
|---|---|---|---|---|---|---|
| 1 | 2024-12-19 | [Building effective agents](https://www.anthropic.com/research/building-effective-agents) | Anthropic Engineering | 1 | Core | ~20 min |
| 2 | 2025-06-13 | [How we built our multi-agent research system](https://www.anthropic.com/research/multi-agent-research-system) | Anthropic Engineering | 3 | Core | ~12 min |
| 3 | 2025-09-11 | [Writing effective tools for agents — with agents](https://www.anthropic.com/research/writing-tools-for-agents) | Anthropic Engineering | 1 | Core | ~15 min |
| 4 | 2025-09-29 | [Building agents with the Claude Agent SDK](https://claude.com/resources/articles/building-agents-with-the-claude-agent-sdk) | claude.com | 1 | Core | 14 min |
| 5 | 2025-09-29 | [Effective context engineering for AI agents](https://www.anthropic.com/research/effective-context-engineering-for-ai-agents) | Anthropic Engineering | 2 | Core | ~15 min |
| 6 | 2025-10-16 | [Equipping agents for the real world with Agent Skills](https://www.anthropic.com/research/equipping-agents-for-the-real-world-with-agent-skills) | Anthropic Engineering | 2 | Supporting | ~8 min |
| 7 | 2025-10-20 | [Beyond permission prompts: making Claude Code more secure and autonomous](https://www.anthropic.com/research/claude-code-sandboxing) | Anthropic Engineering | 6 | Optional | ~5 min |
| 8 | 2025-11-04 | [Code execution with MCP: Building more efficient agents](https://www.anthropic.com/research/code-execution-with-mcp) | Anthropic Engineering | 2 | Supporting | ~10 min |
| 9 | 2025-11-24 | [Introducing advanced tool use on the Claude Developer Platform](https://www.anthropic.com/research/advanced-tool-use) | Anthropic Engineering | 2 | Supporting | ~12 min |
| 10 | 2025-11-26 | [Effective harnesses for long-running agents](https://www.anthropic.com/research/effective-harnesses-for-long-running-agents) | Anthropic Engineering | 4 | Core | ~10 min |
| 11 | 2026-01-09 | [Demystifying evals for AI agents](https://www.anthropic.com/research/demystifying-evals-for-ai-agents) | Anthropic Engineering | 2 | Core | ~25 min |
| 12 | 2026-01-23 | [Building multi-agent systems: When and how to use them](https://claude.com/resources/articles/building-multi-agent-systems-when-and-how-to-use-them) | claude.com | 3 | Core | 17 min |
| 13 | 2026-02-05 | [Building a C compiler with a team of parallel Claudes](https://www.anthropic.com/research/building-c-compiler) | Anthropic Engineering | 5 | Core | ~12 min |
| 14 | 2026-02-05 | [Quantifying infrastructure noise in agentic coding evals](https://www.anthropic.com/research/infrastructure-noise) | Anthropic Engineering | 2 | Optional | ~8 min |
| 15 | 2026-03-24 | [Harness design for long-running application development](https://www.anthropic.com/research/harness-design-long-running-apps) | Anthropic Engineering | 4 | Core | ~25 min |
| 16 | 2026-03-25 | [How we built Claude Code auto mode: a safer way to skip permissions](https://www.anthropic.com/research/claude-code-auto-mode) | Anthropic Engineering | 6 | Supporting | ~12 min |
| 17 | 2026-04-07 | [How and when to use subagents in Claude Code](https://claude.com/resources/articles/subagents-in-claude-code) | claude.com | 3 | Supporting | 17 min |
| 18 | 2026-04-08 | [Scaling Managed Agents: Decoupling the brain from the hands](https://www.anthropic.com/research/managed-agents) | Anthropic Engineering | 5 | Core | ~10 min |
| 19 | 2026-04-10 | [Multi-agent coordination patterns: Five approaches and when to use them](https://claude.com/resources/articles/multi-agent-coordination-patterns) | claude.com | 3 | Core | 19 min |
| 20 | 2026-04-24 | [Project Deal: our Claude-run marketplace experiment](https://www.anthropic.com/features/project-deal) | Anthropic | 6 | Supporting | ~10 min |
| 21 | 2026-05-19 | [New in Claude Managed Agents: dreaming, outcomes, and multiagent orchestration](https://claude.com/resources/articles/new-in-claude-managed-agents) | claude.com | 5 | Supporting | 6 min |
| 22 | 2026-05-25 | [How we contain Claude across products](https://www.anthropic.com/research/how-we-contain-claude) | Anthropic Engineering | 6 | Core | ~15 min |
| 23 | 2026-05-28 | [Introducing dynamic workflows in Claude Code](https://claude.com/resources/articles/introducing-dynamic-workflows-in-claude-code) | claude.com | 5 | Supporting | 3 min |
| 24 | 2026-08-13 | [Patterns and problems in emerging multiagent systems](https://www.anthropic.com/research/multiagent-systems) | Anthropic Research — Frontier Red Team | 6 | Core | ~20 min |
| 25 | 2026-10-22 | [Building agents: When to fold subagents into your main agent loop](https://claude.com/resources/articles/building-agents-when-to-fold-subagents-into-your-main-agent-loop) | claude.com | 3 | Core | 18 min |
| 26 | 2026-11-06 | [The components of agent memory](https://www.anthropic.com/research/components-of-agent-memory) | Anthropic Engineering | 4 | Core | ~12 min |
| 27 | 2026-11-09 | [Safely scaling multi-agent teams with Claude Fable 5.2](https://claude.dev/blog/safely-scaling-multi-agent-teams-with-fable-5-2/) | claude.dev developer blog | 5 | Core | 12 min |

**Totals:** 17 Core, 8 Supporting, 2 Optional.

## The arc in one paragraph

- **Patterns (2024).** Anthropic started from simple, composable workflow patterns and a warning against needless complexity.
- **First production system (mid-2025).** It shipped a lead agent with parallel subagents for research and wrote down what that costs.
- **Tools, context and evals (late 2025).** It turned to what makes any agent work: well-designed tools, careful context engineering, and evals.
- **When, and which pattern (early 2026).** It published decision guides on when multi-agent systems are worth it and which coordination pattern to pick.
- **Longer and larger (2026).** It pushed agents to run longer, through harnesses, memory and Managed Agents, and wider: 16 peers, then hundreds, then 1,000.
- **Failure and containment (late 2026).** The newest work asks what goes wrong when many agents interact, and how to contain them. It also asks, more and more, whether a single, well-equipped agent loop would have been enough.

## Notes on the sources

- **URL paths moved.** Anthropic Engineering posts now live under `anthropic.com/research/`. Old `/engineering/<post>` links still redirect there, and older posts often cite the `/engineering/` form. Likewise, `claude.com/blog/<post>` redirects to `claude.com/resources/articles/<post>`. Every link here is the final URL, checked on 2026-12-03 (HTTP 200, no redirect). If one breaks, search the title on [anthropic.com/engineering](https://www.anthropic.com/engineering).
- **Moved post.** *Building agents with the Claude Agent SDK* first appeared on anthropic.com/engineering. It now lives on claude.com.
- **claude.dev** is Anthropic's developer blog. claude.com's navigation lists it as "Developer blog", and the post's authors are Anthropic staff. The page itself carries no ownership line.
- **Numbers depend on the model.** Every figure in this path was measured on a specific model generation, and the week files name it. Older numbers, such as anything from the Claude 4 era, describe the *shape* of a trade-off better than its exact size today.
- **Not covered here:** training, fine-tuning, inference serving, GPUs. This path is about *system design with models you call through an API*.

## Hands-on resources

| Resource | Use it for |
|---|---|
| [Claude Agent SDK docs](https://code.claude.com/docs/en/agent-sdk/overview) | The Claude Code harness as a library: built-in tools, subagents, hooks, sessions |
| [Managed Agents docs](https://platform.claude.com/docs/en/managed-agents/overview) | Anthropic-hosted agent loop + sandbox; multiagent orchestration, outcomes, memory |
| [Cookbook: basic agent workflows](https://platform.claude.com/cookbook/patterns-agents-basic-workflows) | Reference implementations of chaining, routing, parallelization (Week 1) |
| [claude-cookbooks `patterns/agents`](https://github.com/anthropics/claude-cookbooks/tree/main/patterns/agents) | Orchestrator-workers and evaluator-optimizer notebooks (Weeks 1, 3, 4) |
| [Cookbook: tool evaluation](https://platform.claude.com/cookbook/tool-evaluation-tool-evaluation) | The eval loop from *Writing effective tools* (Weeks 1–2) |
| [Cookbook: dynamic workflows with the Agent SDK](https://platform.claude.com/cookbook/claude-agent-sdk-08-dynamic-workflows) | Fanning out to many subagents (Week 5 stretch) |
| [claude-quickstarts `autonomous-coding`](https://github.com/anthropics/claude-quickstarts/tree/main/autonomous-coding) | The initializer + coding-agent harness (Week 4) |
| [anthropics/claudes-c-compiler](https://github.com/anthropics/claudes-c-compiler) | The output of the 16-agent compiler run (Week 5) |
| [anthropics/skills](https://github.com/anthropics/skills) | Example Agent Skills (Week 2) |
| [sandbox-runtime](https://github.com/anthropics/sandbox-runtime) | The open-source OS-level sandbox behind Claude Code's sandboxing (Weeks 5–6) |
| [Anthropic Academy](https://anthropic.skilljar.com/) | Free courses on the Claude API, MCP, Agent Skills and Claude Code. The course list changes, so check the current catalog. |
