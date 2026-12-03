# Week 1 — Foundations: patterns and the single-agent loop

**Goal:** Be able to name Anthropic's agent building blocks, implement each one by hand, and build one honest tool-using agent loop with no framework.

**Why this comes first:** Every multi-agent system later in this path combines the pieces in this week:
- The *orchestrator-workers* pattern from December 2024 becomes the production research system in Week 3.
- *Evaluator-optimizer* becomes the generator/evaluator harnesses in Week 4.
- Tool design matters at every scale.

If you feel shaky, this is where confidence comes back. None of it is exotic.

## Time budget (~6.5–7.5 hrs)

| Activity | Hours |
|---|---|
| Core readings (3), read closely | 1.5–2 |
| Lab 1 | 4–5 |
| Self-check + cheat sheet | 0.5 |

## Readings

| ✓ | Title | Published | Est. read | Role |
|---|---|---|---|---|
| - [ ] | [Building effective agents](https://www.anthropic.com/research/building-effective-agents) | 2024-12-19 | ~20 min | Core |
| - [ ] | [Building agents with the Claude Agent SDK](https://claude.com/resources/articles/building-agents-with-the-claude-agent-sdk) | 2025-09-29 | 14 min | Core |
| - [ ] | [Writing effective tools for agents — with agents](https://www.anthropic.com/research/writing-tools-for-agents) | 2025-09-11 | ~15 min | Core |

---

### 1. Building effective agents (Dec 2024)
*Erik S. and Barry Zhang. This is the first of the two articles you started with.*

**Read for:**
- **Workflows vs. agents.**
  - Workflows run LLMs and tools through *predefined code paths*.
  - Agents *direct their own process and tool use*.
  - Both are "agentic systems". The advice is to start with the simplest option, often a single well-prompted call with retrieval, and add steps only when they measurably help.
- **The augmented LLM:** a model plus retrieval, tools and memory, behind a well-documented interface. MCP is named as one way to provide it.
- **Five workflow patterns**, and when each fits:
  - *Prompt chaining*: fixed steps, with optional gates between them. Trades latency for accuracy.
  - *Routing*: classify, then specialize. Example: send easy questions to a small model (Haiku 4.5 in the updated text) and hard ones to a larger one.
  - *Parallelization*:
    - *Sectioning*: one call answers while another screens for inappropriate content. This tends to beat a single call doing both.
    - *Voting*: several reviews of the same code for vulnerabilities.
  - *Orchestrator-workers*: the orchestrator decides the subtasks **at runtime from the input**. That is the key difference from parallelization. Examples: multi-file coding changes, multi-source search.
  - *Evaluator-optimizer*: generate → critique → revise. It fits when (1) a human's feedback would visibly improve the output, and (2) a model can give that feedback.
- **Agents:**
  - An agent is a model using tools in a loop, getting "ground truth" from its environment at each step.
  - It needs stopping conditions, such as a maximum number of iterations, plus sandbox testing and guardrails.
  - The costs are money and compounding errors.
- **Frameworks:** start with direct API calls, since many patterns are a few lines of code. If you do use a framework, understand what it does underneath. Wrong assumptions about framework internals are a common source of errors.
- **Appendix 2, "Prompt engineering your tools":**
  - Give tool definitions as much attention as prompts.
  - Pick formats that are close to natural text, and avoid ones that need line counting or heavy escaping.
  - **Poka-yoke** your tools, so the wrong call is hard to make.
  - On their SWE-bench agent, the team spent more time on tools than on the overall prompt. Requiring **absolute file paths** fixed a whole class of mistakes.
- **Editor's note:** the page now says some of the *tooling* has changed since 2024. The patterns have not.

**Guide questions:**
1. What single property separates orchestrator-workers from parallelization? Give one example of each from your own work.
2. The post ends with three principles: simplicity, transparency (show the planning steps), and a carefully crafted ACI. Which one does your current project violate most?
3. Take a tool you have written. How would you poka-yoke it?

### 2. Building agents with the Claude Agent SDK (Sep 2025)
*Thariq Shihipar. First published on anthropic.com/engineering; it now lives on claude.com.*

**Read for:**
- **The agent loop:** *gather context → take action → verify work → repeat.*
- **"Give Claude a computer."** Bash, file read/write and search make an agent general-purpose, not only useful for coding.
- **Agentic search first.** Use grep and tail over a well-organized folder. Add semantic search only if you need more speed or variety. *Folder structure is itself a form of context engineering.*
- **Subagents give you two things:** parallelism, and isolated context windows that return only the relevant excerpts. **Compaction** summarizes old messages as the context limit approaches.
- **Tools are the agent's main actions,** because they are the most prominent thing in its context. Code is a strong output format. MCP handles authentication for integrations.
- **Three kinds of verification:**
  - rules (lint, types; the post prefers TypeScript over JavaScript for the extra feedback)
  - visual (screenshots)
  - LLM-as-judge, which is less robust and slower
- **To improve an agent, read its failures** and ask whether it has the right tools.

**Guide questions:**
1. Name one check of each verification type that you could add to an agent you've built.
2. In the post's email-agent example, what exactly does a search subagent return to the main agent, and why not the raw search results?

### 3. Writing effective tools for agents — with agents (Sep 2025)
*Ken A. and many contributors.*

**Read for:**
- **Tools are a contract** between deterministic code and a non-deterministic agent. Design them for the agent, not as thin wrappers around an API.
- **A few high-impact tools beat one tool per endpoint.** `schedule_event`, `search_logs` and `get_customer_context` beat `list_users`, `list_events` and so on.
- **Namespacing:** for example `asana_search` and `asana_projects_search`. Whether the namespace goes first or last has measurable effects that vary by model.
- **Return high-signal fields,** such as names rather than UUIDs and file types rather than MIME types. A `response_format` enum (`"concise"` / `"detailed"`) cut one example response from **206 to 72 tokens**.
- **Limit what tools return:**
  - Paginate, filter and truncate. Claude Code caps tool responses at **25,000 tokens** by default.
  - Make error messages actionable.
  - Rename ambiguous parameters, for example `user` → `user_id`.
- **The improvement loop:**
  1. Prototype the tools.
  2. Evaluate on realistic multi-step tasks with verifiable outcomes.
  3. Let an agent read the transcripts and propose tool fixes.
  4. Confirm the fixes on a held-out set.
  
  What the agent *leaves out* of its feedback is often more telling than what it says.

**Guide questions:**
1. Which of your current tools is a "list everything" tool? What would the search-based version look like?
2. Why does tool design matter *more* once several agents share one tool set? (Keep your answer for Week 3.)

---

## Lab 1 — Patterns by hand, then one honest agent loop

> **Pick your domain for the whole path now.** The labs build on each other, and Week 3 turns your agent into a multi-agent *researcher*. So choose a **research-style task over a corpus you know**: questions that need facts from several places. The corpus could be your team's docs, a set of papers, a public dataset with documentation, or the web through the server-side web search tool. You will reuse it every week.

**Build:**
1. Using the Anthropic SDK directly, with no agent framework, implement three workflows on your domain:
   - **a. Prompt chain** with one programmatic gate. For example: draft an outline, check it against criteria in code, then write the answer.
   - **b. Router** that sends inputs to 2–3 specialized prompts. Optionally, route easy inputs to `claude-haiku-5-5` and hard ones to `claude-opus-5-5`.
   - **c. Orchestrator-workers**, where the orchestrator decides the subtasks *at runtime*, workers run in parallel, and a final call synthesizes their results.
2. **One agent loop, written by hand:**
   - Write the `while stop_reason == "tool_use"` loop yourself, once. It teaches you what every harness hides.
   - Give it exactly **3 tools** designed with this week's guidance, for example `search_docs`, `read_doc` and `save_note`.
   - Add a max-iterations stop.

**Measure** (10 inputs per system):
- input and output tokens (from `response.usage`)
- latency
- correctness, judged by your own check for now
- for the agent: tool calls per task and tool errors

**Then improve the tools once:**
- Apply namespacing, `response_format`, actionable errors, and IDs that can't be ambiguous.
- Re-run and compare.

**Done when:**
- [ ] a table of pattern × tokens × latency × correct-out-of-10
- [ ] a before/after table for the tool rewrite
- [ ] one paragraph: what changed, and why you think it did

**Stretch:** Have Claude read 5 of your agent's transcripts and propose description changes. Apply them and measure again. This is the post's "tools with agents" loop.

**References:** [Cookbook: basic workflows](https://platform.claude.com/cookbook/patterns-agents-basic-workflows) · [claude-cookbooks `patterns/agents`](https://github.com/anthropics/claude-cookbooks/tree/main/patterns/agents)

---

## End-of-week self-check
- [ ] Define *workflow* and *agent* in one sentence each.
- [ ] Give the two signs that evaluator-optimizer will pay off.
- [ ] What does the orchestrator do that a parallel fan-out does not?
- [ ] Name three ways to cut the tokens in a tool response.
- [ ] Where do *gather context*, *act* and *verify* each happen in your Lab 1 agent?

## Add to your cheat sheet
In [`cheatsheet.md`](../cheatsheet.md), fill **§1 "Should this be an agent at all?"** and **§6 "Tool design"** with your Lab 1 numbers.

---
Next: [Week 2 — Context engineering and evals](week-2-context-and-evals.md)
