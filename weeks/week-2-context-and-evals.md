# Week 2 — Context engineering and evals

**Goal:**
- Understand *why* multi-agent systems exist at all: the context window is a scarce resource.
- Build the eval suite you'll use to judge every system in the rest of this path.

**Why this comes here:** In Anthropic's framing, multi-agent architecture is mainly a *context-management technique*. Each subagent gets a clean context window and hands back a short summary. Without context engineering, multi-agent designs look like magic. Without evals, you can't tell whether one actually helped. Every later post leans on both.

## Time budget (~7 hrs)

| Activity | Hours |
|---|---|
| Core readings (2), read closely | 1.5 |
| Supporting readings (3), skim | 0.75 |
| Lab 2 | 4–4.5 |
| Self-check + cheat sheet | 0.5 |

## Readings

| ✓ | Title | Published | Est. read | Role |
|---|---|---|---|---|
| - [ ] | [Effective context engineering for AI agents](https://www.anthropic.com/research/effective-context-engineering-for-ai-agents) | 2025-09-29 | ~15 min | Core |
| - [ ] | [Demystifying evals for AI agents](https://www.anthropic.com/research/demystifying-evals-for-ai-agents) | 2026-01-09 | ~25 min | Core |
| - [ ] | [Introducing advanced tool use](https://www.anthropic.com/research/advanced-tool-use) | 2025-11-24 | ~12 min | Supporting |
| - [ ] | [Code execution with MCP](https://www.anthropic.com/research/code-execution-with-mcp) | 2025-11-04 | ~10 min | Supporting |
| - [ ] | [Equipping agents for the real world with Agent Skills](https://www.anthropic.com/research/equipping-agents-for-the-real-world-with-agent-skills) | 2025-10-16 | ~8 min | Supporting |
| - [ ] | [Quantifying infrastructure noise in agentic coding evals](https://www.anthropic.com/research/infrastructure-noise) | 2026-02-05 | ~8 min | Optional |

---

### 1. Effective context engineering for AI agents (Sep 2025)
*Prithvi Rajasekaran, Ethan Dixon, Carly Ryan, Jeremy Hadfield.*

**Read for:**
- **Definition.** Context engineering means curating the *smallest set of high-signal tokens* for each inference step. Prompt engineering is part of it.
- **Context rot.** Recall degrades as context grows. Attention behaves like a finite budget, because every token relates to every other one (n² pairs).
- **The "right altitude" for system prompts.** Avoid brittle hard-coded if-else logic, and avoid vague guidance. Start with a minimal prompt on the best model, then add instructions only for failures you actually observe.
- **Tools and examples:**
  - Keep tools minimal and non-overlapping. If a human can't say which tool to use, the agent can't either.
  - A few diverse, canonical examples beat a long list of edge-case rules.
- **Just-in-time retrieval.** Keep lightweight references (paths, queries, links) in context and load the data at runtime. Claude Code uses a hybrid: `CLAUDE.md` is loaded up front, and glob/grep find everything else.
- **Three techniques for long tasks:**
  - **Compaction.** Summarize near the limit and continue. Tune it for recall first, then precision. Clearing old tool results is the lightest form.
  - **Structured note-taking.** Persist memory outside the window, for example in `NOTES.md` or a to-do list. The post's Pokémon-playing agent tracked progress this way.
  - **Sub-agent architectures.** Each subagent explores with *tens of thousands of tokens* and returns a condensed summary of roughly **1,000–2,000 tokens**.
- **Rule of thumb from the post:**
  - compaction for long back-and-forth work
  - note-taking for work organized around milestones
  - multi-agent for parallel research

**Guide questions:**
1. Which of the three long-task techniques fits your Lab 1 agent's task, and why?
2. Why does the *size* of a subagent's summary matter so much to the lead agent? Connect your answer to context rot.
3. Where in your current prompts are you "too low altitude", with hard-coded logic, or "too high", with vague guidance?

### 2. Demystifying evals for AI agents (Jan 2026)
*Mikaela Grace, Jeremy Hadfield, Rodrigo Olivares, Jiri De Jonghe.*

**Read for:**
- **Vocabulary:** task, trial, grader, transcript, outcome, harness, suite. Grade the **outcome** (for example, did the database row actually change?), not the agent's claim that it succeeded.
- **Start small.** **20–50 tasks** drawn from real failures are enough early on, because early effect sizes are large.
- **pass@k vs. pass^k:**
  - pass@k: at least one of k trials succeeds.
  - pass^k: all k trials succeed.
  - At **75% per trial, pass^3 ≈ 42%**. Pick the metric that matches whether your users get one attempt or several.
- **Capability evals vs. regression evals.** Capability evals start at a low pass rate. Regression evals should sit near 100%. Capability tasks "graduate" into the regression suite once they pass reliably.
- **Graders:** deterministic where you can, an LLM where you must, humans to calibrate. Grade outcomes, **not** a rigid sequence of tool calls.
- **Suspect the eval first.** A 0% pass rate across many trials usually means the task or grader is broken. On CORE-Bench, Opus 4.5 scored **42%** until grading bugs were fixed, then scored **95%**.
- **Saturation.** SWE-bench Verified went from about 40% to over 80% in a year and stopped giving signal.
- **Balance your cases.** Test both "should do X" and "should *not* do X", or you'll optimize toward over-triggering.

**Guide questions:**
1. For your domain, which matters more, pass@k or pass^k? Why?
2. Name one outcome in your domain you can grade *deterministically*, and one that needs an LLM grader.
3. What would a "should *not* act" task look like for your agent?

### Supporting: advanced tool use, code execution with MCP, Agent Skills
These three posts are about **keeping tools from eating the context window**. Read them before you add agents to fix a "too many tools" problem.

- **Advanced tool use (Nov 2025):**
  - A five-server MCP setup with 58 tools costs about **55K tokens** before any conversation starts.
  - The **Tool Search Tool** (`defer_loading: true` on rarely used tools) cut context use by about **85%**. It raised accuracy on MCP evals from **49% → 74%** on Opus 4 and from **79.5% → 88.1%** on Opus 4.5.
  - **Programmatic Tool Calling**, where tools are called from code in a sandbox, cut average tokens from **43,588 to 27,297** on complex research tasks.
  - **Tool Use Examples** raised accuracy on complex parameters from **72% → 90%**.
  - Reach for tool search at 10+ tools or more than about 10K tokens of tool definitions.
- **Code execution with MCP (Nov 2025):**
  - Present MCP servers to the agent as a tree of code files. The agent loads only the tools it needs and filters data in code. For example, it can scan 10,000 spreadsheet rows and log only the 5 that matter.
  - One example workflow went from about **150,000 to 2,000 tokens (98.7%)**.
  - The cost is that you now run and secure a sandbox.
- **Agent Skills (Oct 2025):**
  - A `SKILL.md` file with a `name` and `description`, which are preloaded so the agent knows when the skill applies.
  - Three levels of progressive disclosure: metadata, then the body, then bundled files.
  - Scripts can run *without their code entering context*.
  - The name and description are effectively trigger logic. Audit third-party skills before installing them.

### Optional: Quantifying infrastructure noise in agentic coding evals (Feb 2026)
- Container resource settings alone moved Terminal-Bench 2.0 scores by **6 percentage points** (p < 0.01). That is bigger than many gaps between models on leaderboards.
- Specify a guaranteed resource allocation and a separate kill threshold, and report both.
- Be skeptical of differences under about 3 points until configurations are matched. When you compare your single-agent and multi-agent systems in Week 3, hold timeouts and concurrency constant.

---

## Lab 2 — Build the eval suite you'll use for the rest of the path

**Build:**
1. **Write 20 tasks** for your Lab 1 research agent, drawn from real questions you or your users ask.
   - Include **at least 4 "should not" tasks**, for example questions whose answer is *not* in the corpus, where the right behavior is to say so.
   - Include **at least 5 hard tasks** that need facts from 3 or more places. Week 3's multi-agent system should beat the single agent on these if it's going to beat it anywhere.
2. **Graders:**
   - Start deterministic: required facts present, citations point to real sources, the "not found" response on "should not" tasks.
   - Then add an LLM rubric grader that outputs a 0.0–1.0 score and pass/fail. Score on factual accuracy, citation accuracy, completeness, source quality and tool efficiency. (Week 3's research-system post uses this same rubric.)
3. **Run 3 trials per task.** Report pass@1, pass@3 and pass^3, plus mean tokens, mean tool calls and cost per task.
4. **Context audit.**
   - For 3 transcripts, break the tokens down by component: system prompt, tool definitions, tool results, conversation history.
   - Apply **one** technique: tool-result clearing, compaction, `response_format`, a notes file, or tool search.
   - Re-run the suite.
5. **Read 10 failed transcripts** and label each one *agent failure* or *task/grader bug*. Fix the grader bugs.

**Done when:**
- [ ] the suite runs end-to-end with one command and writes a results file
- [ ] a table comparing the baseline with the context-technique version
- [ ] a list of the grader bugs you found, and how you fixed them

**Stretch:**
- Add the Tool Search Tool or Programmatic Tool Calling and measure the change.
- Package one recurring procedure as a Skill, then check how often it triggers correctly on 10 prompts: 5 that should trigger it and 5 that shouldn't.

> **API pointers. Check the current docs; names change.**
> - Tool search: `tool_search_tool_bm25_20251119` or `tool_search_tool_regex_20251119`, with `defer_loading: true` on the deferred tools. At least one tool must not be deferred.
> - Programmatic tool calling: the `code_execution_20260120` tool, plus `allowed_callers` on your custom tool.
> - Tool-result clearing: context editing, strategy `clear_tool_uses_20250919`.
> - Server-side compaction: beta `compact-2026-01-12`. Append the full `response.content` each turn, not just the text, or you lose the compaction state.

---

## End-of-week self-check
- [ ] Explain context rot to a colleague in two sentences.
- [ ] What does a subagent return, and roughly how large should it be?
- [ ] Compute pass^3 for a 90% per-trial success rate. (≈73%)
- [ ] Why grade outcomes rather than the path of tool calls?
- [ ] Name two things to try *before* adding agents to fix a "too many tools" problem.

## Add to your cheat sheet
Fill **§7 "Context and memory"** and **§9 "Evals"** in [`cheatsheet.md`](../cheatsheet.md).

---
Previous: [Week 1](week-1-foundations.md) · Next: [Week 3 — The first multi-agent system](week-3-first-multi-agent-system.md)
