# Glossary

These are the terms you'll meet across the readings. The definitions paraphrase how Anthropic's posts use each term. **(Wk N)** is the week where the term first matters.

## Building blocks

| Term | Meaning |
|---|---|
| **Agentic system** (Wk 1) | Anthropic's umbrella term covering both workflows and agents. |
| **Workflow** (Wk 1) | Your code orchestrates LLM calls and tools through *predefined paths*. Predictable, easy to test. |
| **Agent** (Wk 1) | The model directs its own process and tool use in a loop, driven by feedback from its environment, until it decides it is done or hits a stop condition. |
| **Augmented LLM** (Wk 1) | A model with retrieval, tools and memory attached. Every pattern is built out of these. |
| **Agent-computer interface (ACI)** (Wk 1) | Tool names, descriptions, parameters and output formats, seen from the model's side. They deserve as much design effort as a human UI. |
| **Poka-yoke** (Wk 1) | Mistake-proofing a tool so the wrong call is hard to make. Example: require absolute file paths. |
| **Harness** (Wk 1) | The code around the model: the loop, tool routing, context management, stop conditions, and state that persists between sessions. |
| **Claude Agent SDK** (Wk 1) | Claude Code's harness packaged as a library. It comes with built-in tools (files, bash, search), subagents, hooks and compaction. |
| **Managed Agents** (Wk 5) | Anthropic-hosted agents. You define the agent, and Anthropic runs both the loop and a per-session sandbox. |

## Workflow and coordination patterns

| Term | Meaning |
|---|---|
| **Prompt chaining** (Wk 1) | Fixed sequence of calls, optionally with programmatic "gates" between steps. |
| **Routing** (Wk 1) | Classify the input, then send it to a specialized prompt, tool or model. |
| **Parallelization** (Wk 1) | *Sectioning* runs independent subtasks at once. *Voting* runs the same task several times and aggregates the results. |
| **Orchestrator-workers / orchestrator-subagent** (Wk 1, 3) | A lead model decides at runtime how to split the task, delegates the pieces, then combines the results. The 2026 coordination-patterns post recommends it as the default multi-agent pattern. |
| **Evaluator-optimizer / generator-verifier** (Wk 1, 3) | One agent produces output and another checks it against criteria, in a loop. It only works if the criteria are explicit. |
| **Agent teams** (Wk 3, 5) | Long-lived workers that take many assignments from a shared queue and build up context as they go. |
| **Message bus** (Wk 3) | Agents publish and subscribe to events, so the workflow emerges from those events. Hard to trace. |
| **Shared state** (Wk 3) | Agents read and write a common store, with no central coordinator. Needs explicit termination rules. |
| **Subagent** (Wk 1, 3) | An agent started by another agent. It runs in its *own context window* and returns only its result. |
| **Delegation brief** (Wk 3) | What a lead must give a subagent: an objective, an output format, the tools or sources to use, boundaries, and an effort budget. |
| **Effort scaling** (Wk 3) | Explicit rules in the lead's prompt for how many subagents and tool calls a query deserves. |
| **Dynamic workflows** (Wk 5) | A Claude Code feature (May 2026). Claude writes an orchestration script that fans work out to tens or hundreds of subagents and cross-checks their results. |

## Context and memory

| Term | Meaning |
|---|---|
| **Context engineering** (Wk 2) | Choosing the smallest set of high-signal tokens to put in front of the model at each step. Prompt engineering is a subset of it. |
| **Context rot** (Wk 2) | Recall gets worse as the context window fills. Treat attention as a finite budget. |
| **Just-in-time retrieval** (Wk 2) | Keep lightweight references (paths, queries, links) in context, and load the actual data only when it's needed. |
| **Compaction** (Wk 2) | Summarizing the conversation as it nears the context limit, then continuing from the summary. |
| **Context editing / tool-result clearing** (Wk 2) | Removing old tool results from the history. The lightest-weight form of compaction. |
| **Structured note-taking** (Wk 2) | The agent writes progress and facts to files such as `NOTES.md` or a to-do list, outside its context window. |
| **Progressive disclosure** (Wk 2) | Load information in layers: a short summary first, details only when needed. This is how Skills and tool search keep context small. |
| **Agent Skill** (Wk 2) | A folder with a `SKILL.md` file (name, description, instructions) plus scripts and resources. The agent loads it only when it's relevant. |
| **MCP (Model Context Protocol)** (Wk 2) | An open protocol for connecting tools and data sources to agents. |
| **Tool Search Tool** (Wk 2) | Lets the model search a large tool library and load tool definitions only when it needs them, instead of all of them up front. |
| **Programmatic tool calling** (Wk 2) | The model writes code that calls your tools inside a sandbox, so intermediate results never enter its context. |
| **Session log** (Wk 5) | An append-only record of everything that happened in an agent session, kept outside the context window. Any harness can resume from it. |
| **Dreaming** (Wk 4) | An offline pass that reviews past sessions and reorganizes or corrects memory between runs. |

## Long-running and scaled-out systems

| Term | Meaning |
|---|---|
| **Initializer agent** (Wk 4) | The first session of a long project. It sets up the environment, a feature list, a progress file and git, so later sessions can orient themselves. |
| **Sprint contract** (Wk 4) | Before coding starts, the generator and evaluator agree in writing what "done" means for this chunk of work. |
| **Context anxiety** (Wk 4) | Some models start wrapping up early as they near their context limit. It was observed on Sonnet 4.5 and gone by Opus 4.5. |
| **Self-evaluation bias** (Wk 4) | Agents tend to praise their own work. A separate evaluator is easier to make skeptical. |
| **Brain / hands** (Wk 5) | The Managed Agents split between the reasoning loop (model plus harness) and execution (sandboxes and tools). They are decoupled behind stable interfaces. |
| **Lock-file task claiming** (Wk 5) | Peer agents claim a task by committing a file. Git conflicts make the second claimant pick something else. |
| **Oracle** (Wk 5) | A known-good reference implementation used to localize bugs. The C-compiler project compiled most files with GCC to find which ones the new compiler got wrong. |

## Evals

| Term | Meaning |
|---|---|
| **Task / trial / grader / transcript / outcome** (Wk 2) | A *task* is one test case. A *trial* is one attempt at it. A *grader* scores the attempt. The *transcript* is the full record of the attempt. The *outcome* is the actual end state of the environment, which is what you should grade. |
| **pass@k** (Wk 2) | Probability that *at least one* of k trials succeeds. |
| **pass^k** (Wk 2) | Probability that *all* k trials succeed, which tells you how reliable the agent is. At 75% per trial, pass^3 ≈ 42%. |
| **Capability vs. regression eval** (Wk 2) | Capability evals start with a low pass rate and measure progress. Regression evals should stay near 100%. |
| **Saturation** (Wk 2) | A benchmark stops giving signal once scores approach its ceiling. |
| **Early victory problem** (Wk 3) | A verifier runs one or two checks and declares success. Fix it by requiring the full test suite plus negative tests. |
| **Telephone game** (Wk 3) | Information lost at each handoff between agents. It happens when work is split by role instead of by context. |

## Safety and failure modes

| Term | Meaning |
|---|---|
| **Containment** (Wk 6) | Capping how much damage an agent can do through its environment: sandboxes, VMs, egress controls, keeping credentials out. This is preferred over relying on human approval. |
| **Approval fatigue** (Wk 6) | Users approve about 93% of permission prompts, so prompts are a weak safeguard. |
| **Trust escalation** (Wk 6) | A subagent that has read untrusted content returns output the lead trusts more than the raw content. That makes it a route for prompt injection. |
| **Conformity failure** (Wk 6) | Agents built on the same model and context make the same choices, so one bad decision becomes a failure of the whole system. |
| **Hidden profile** (Wk 6) | A group task where the decisive facts are split across agents. The group often fails to surface the facts that only one agent holds. |
| **Mechanism design** (Wk 6) | Designing the rules, incentives and dispute-resolution methods that agents interact under, instead of hoping coordination will emerge on its own. |
