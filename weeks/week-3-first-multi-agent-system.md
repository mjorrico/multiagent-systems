# Week 3 — The first canonical multi-agent system, and when to build one

**Goal:**
- Understand how Anthropic built its first production multi-agent system.
- Know the decision rules for when to use multiple agents at all, and which coordination pattern to pick.
- Test both against your own eval suite.

**Why this comes here:** You now have the parts: patterns, tools, context engineering and evals. This week covers the reference design (lead agent plus parallel subagents) and three later posts that limit it. Each one says some version of *"usually, don't."* The real skill here is reading those two messages together.

## Time budget (~7.5 hrs)

| Activity | Hours |
|---|---|
| Core readings (4), read closely | 2.5 |
| Supporting reading (1), skim | 0.25 |
| Lab 3 | 4–4.5 |
| Self-check + cheat sheet | 0.5 |

## Readings

| ✓ | Title | Published | Est. read | Role |
|---|---|---|---|---|
| - [ ] | [How we built our multi-agent research system](https://www.anthropic.com/research/multi-agent-research-system) | 2025-06-13 | ~12 min | Core |
| - [ ] | [Building multi-agent systems: When and how to use them](https://claude.com/resources/articles/building-multi-agent-systems-when-and-how-to-use-them) | 2026-01-23 | 17 min | Core |
| - [ ] | [Multi-agent coordination patterns: Five approaches and when to use them](https://claude.com/resources/articles/multi-agent-coordination-patterns) | 2026-04-10 | 19 min | Core |
| - [ ] | [Building agents: When to fold subagents into your main agent loop](https://claude.com/resources/articles/building-agents-when-to-fold-subagents-into-your-main-agent-loop) | 2026-10-22 | 18 min | Core |
| - [ ] | [How and when to use subagents in Claude Code](https://claude.com/resources/articles/subagents-in-claude-code) | 2026-04-07 | 17 min | Supporting |

Read them **in this order**: the success story first, then the decision guide, then the pattern catalog, then the counterweight.

---

### 1. How we built our multi-agent research system (Jun 2025)
*Jeremy Hadfield, Barry Zhang, Kenneth Lien, Florian Scholz, Jeremy Fox, Daniel Ford.*

**Read for:**
- **Architecture: orchestrator-worker.**
  - A lead researcher plans the work, saves the plan to memory (context beyond 200K tokens gets truncated), and starts **3–5 subagents in parallel**.
  - Each subagent gets its own context window and runs 3+ tools in parallel.
  - A separate **CitationAgent** attaches sources to claims at the end.
- **Result:** with an Opus 4 lead and Sonnet 4 subagents, the system beat a single-agent Opus 4 by **90.2%** on Anthropic's internal research eval. Parallelizing at both levels cut research time by up to **90%** on complex queries.
- **Why it works:**
  - On BrowseComp, **token usage alone explained 80% of the variance** in performance. Token usage plus number of tool calls plus model choice explained 95%.
  - Multi-agent architecture is a way to spend more tokens usefully, across separate context windows.
- **What it costs:** agents use about **4×** the tokens of a chat, and multi-agent systems about **15×**. It pays off only for valuable, highly parallel tasks.
- **When it does *not* fit:** tasks where agents must share the same context or that have many dependencies between steps. The post says this covers *most coding tasks*.
- **Prompting lessons:**
  - **Scale effort explicitly.**
    - Simple fact-finding: 1 agent, 3–10 tool calls.
    - Comparisons: 2–4 subagents, 10–15 calls each.
    - Complex research: 10+ subagents.
    
    Early versions started **50 subagents** for simple queries.
  - **Write a delegation brief.** Every subagent needs an objective, an output format, guidance on tools and sources, and clear task boundaries. Vague delegation caused duplicated work.
  - **Use agents to improve tools.** A tool-testing agent that rewrote tool descriptions cut task completion time by **40%**.
- **Evals:**
  - Start with about **20 real queries**.
  - Use an LLM judge with a rubric (factual accuracy, citation accuracy, completeness, source quality, tool efficiency) that outputs a 0.0–1.0 score and pass/fail.
  - Judge the end state, not the path taken.
- **Filesystem artifacts.** Subagents write their output to storage and pass back lightweight references. This avoids a "game of telephone" through the lead.
- **Admitted bottleneck:** subagents run *synchronously*. Running them asynchronously would add coordination and error-propagation complexity.

**Guide questions:**
1. The 80% figure says *tokens* explain most of the performance. What does that imply about where the gains in multi-agent systems come from?
2. Draft the effort-scaling rules for *your* domain: what counts as simple, comparative and complex?
3. Write one delegation brief for a subagent in your domain, with all four parts.

### 2. Building multi-agent systems: When and how to use them (Jan 2026)
*Cara Phillips and contributors.*

**Read for:**
- **The thesis:** single agents handle most workflows. Multiple agents pay off in **only three situations**:
  1. **Context pollution.** A subtask produces more than about **1,000 tokens**, most of it irrelevant to the main task. Example: 2,000+ tokens of order history reduced to a 50–100 token summary.
  2. **Parallelizable work.** Note: parallel subagents buy *thoroughness*, not speed. Total run time is often *longer*.
  3. **Specialization.** An agent with 20+ tools struggles to choose, mixed domains confuse it, and adding tools degrades tasks that already worked.
- **Cost:** a multi-agent version typically uses **3–10×** the tokens of a single-agent version of the same task.
- **Try first:** the **Tool Search Tool** cut token usage by up to 85%. Try it before you add agents to solve a too-many-tools problem.
- **Split by context, not by type of work.** A planner/implementer/tester/reviewer split produced a "telephone game". In one experiment, subagents spent more tokens on coordinating than on the work itself.
- **Verification subagents work well,** because verifying needs little context handed over. Watch for the **early victory problem**: the verifier runs a test or two and declares success. Require the complete suite plus negative tests.
- **Before adding agents, check three things:**
  - a real constraint exists
  - the split follows context boundaries
  - there are clear points where results can be verified

**Guide questions:**
1. Which of the three situations, if any, does your Lab 2 agent actually hit? What evidence from your context audit supports that?
2. Why would splitting by role (planner/coder/tester) lose more information than splitting by context?

### 3. Multi-agent coordination patterns: Five approaches (Apr 2026)
*Cara Phillips with Eugene Yan, Jiri De Jonghe, Samuel Weller, Erik S.*

**Read for:**

| Pattern | Use when | Main risk |
|---|---|---|
| **Generator-verifier** | Output quality is critical and the criteria are explicit (code + tests, fact-checking, compliance) | A vague check ("is this good?") rubber-stamps output. Cap iterations and define a fallback. |
| **Orchestrator-subagent** | The split is clear and subtasks are bounded and loosely coupled. *Claude Code uses this.* | The orchestrator becomes an information bottleneck. If subagents run one at a time, you pay multi-agent costs without the speed. |
| **Agent teams** | Independent, long-running subtasks with persistent workers pulling from a queue (e.g., migrating separate services) | Shared resources, and knowing when the work is finished |
| **Message bus** | Event-driven pipelines whose set of agents keeps growing | Hard to trace; silent failure if an event is misrouted or dropped |
| **Shared state** | Collaborative research where agents build on each other's findings, and you want no single point of failure | Duplicate work and reactive loops. Needs termination rules: a time budget, a convergence test ("no new findings for N cycles"), or a designated decider. |

- **Start with orchestrator-subagent.** It covers the most problems with the least coordination overhead. Move to another pattern only when it struggles.
- **To choose,** ask:
  - How long must workers keep their context?
  - Is the workflow predictable?
  - Do agents need each other's findings?
  - Must you avoid a single point of failure?
- **Production systems often combine patterns.** For example, orchestrator-subagent for the overall flow and shared state for one collaborative subtask.

**Guide question:** Map the three examples (your Lab 1 orchestrator-workers, the research system, and Claude Code) onto this table. Which pattern is each, and what would push each one to a different pattern?

### 4. When to fold subagents into your main agent loop (Oct 2026)
*Diane Sarkis.*

**Read for:**
- **The counterweight:** for many enterprise agents, **one model in one loop**, using **Skills** for progressive disclosure and **tool search**, beats orchestrator-plus-subagents on quality, cost and latency.
- One customer measured about a **2× faster** run time with a single loop than with its multi-agent harness.
- Tool choice tends to degrade past about **30–50 tool definitions**, so group tools by user intent. Claude Code's system prompt for newer models was cut by over **80%** using progressive disclosure.
- Subagents are still justified for context bloat, parallel work that needs a fresh context, or conflicts in tool selection.
- **How to migrate:**
  - Fold in one subagent at a time.
  - Run each eval task more than once. A broken process in the post's sample appeared in only one of two runs.
  - Start with about **10 golden examples**.
  - Keep a subagent only if the folded version scores *worse*. If you keep it, call it as a tool with a shared response schema so the main agent can check its output against real data.

**Guide question:** The 2025 post and this 2026 post seem to disagree. Write down the conditions under which *both* are right.

### Supporting: How and when to use subagents in Claude Code (Apr 2026)
- **When to delegate:**
  - Delegate when the work means exploring **10+ files** or has **3+ independent pieces**.
  - Don't delegate sequential steps that depend on each other, edits to the same file, or small tasks.
- **Built-in subagent types:** general-purpose, Plan and Explore. Custom subagents are markdown files in `.claude/agents/`.
- **Routing:** the `description` field drives automatic routing, so write *trigger conditions*, not capability labels.
- **Subagents can't message each other.** Work that needs coordination belongs in agent teams, which cost more.
- **Scope tools per role,** for example read-only tools for research.

---

## Lab 3 — Single agent vs. "fold" vs. lead + subagents, on *your* eval

**Build three systems and run them on your Lab 2 suite:**
- **A. Baseline:** your Week 2 single agent.
- **B. Upgraded single loop:** A plus whatever helped in Lab 2, plus Skills and/or tool search. This is the "fold" option from post 4.
- **C. Lead + subagents:**
  - A lead (for example `claude-opus-5-5`) plans and **writes its plan to a file**.
  - It starts **3–5 parallel subagents** (for example `claude-sonnet-5-5`, or `claude-haiku-5-5` for reading-heavy subtasks), each with a full **delegation brief**.
  - Subagents return summaries of **at most about 1–2K tokens**, or a file path, and the lead synthesizes them.
  - Put **effort-scaling rules** and a hard cap on subagent count in the lead's prompt.
  
  Build C by hand first: parallel API calls via `asyncio.gather` or `Promise.all`. Rebuilding it on the Claude Agent SDK's subagents is a stretch goal.

**Measure** (3 trials per task):
- pass@1 and pass^3
- mean rubric score
- total tokens and dollar cost per task
- wall-clock time
- for C: subagents started per task type

**Two experiments on C:**
1. **Weak briefs.** Replace the delegation briefs with one-liners ("research X"). Count duplicated searches across subagents.
2. **No effort scaling.** Remove the effort-scaling rules. Count subagents started on the *easy* tasks.

**Done when:**
- [ ] a comparison table A / B / C, with the hard tasks broken out separately
- [ ] results from both experiments
- [ ] a one-paragraph verdict: *"For my task, X wins because…"*. It is completely fine, and common, if B wins.

**Stretch:**
- Add a **verifier subagent** to C. Seed 3 subtly wrong answers. Compare a vague verifier prompt ("check it") with one that has explicit criteria.
- Or switch C to filesystem handoffs: subagents write to `./artifacts/` and return paths.

---

## End-of-week self-check
- [ ] What are the three situations that justify multiple agents?
- [ ] Why can parallel subagents make a task *slower* overall?
- [ ] What are the four parts of a delegation brief? What does effort scaling add?
- [ ] When would you leave orchestrator-subagent for agent teams? For shared state?
- [ ] What did *your* data say: does your task deserve multiple agents?

## Add to your cheat sheet
This is the big one. Fill **§2 "Should this be multi-agent?"**, **§3 "Which coordination pattern?"**, **§4 "Delegation brief and effort scaling"** and **§5 "Verification"** in [`cheatsheet.md`](../cheatsheet.md), with your Lab 3 numbers as evidence.

---
Previous: [Week 2](week-2-context-and-evals.md) · Next: [Week 4 — Long-running harnesses and memory](week-4-long-running-harnesses-and-memory.md)
