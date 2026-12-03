# Week 5 — Scaling out: peers, teams and infrastructure

**Goal:**
- See how Anthropic runs *many* agents at once: 16 peers, hundreds of subagents, and 1,000 agents.
- Learn the infrastructure that makes that survivable: shared repositories and databases instead of an orchestrator, one sandbox per agent, and a durable session log.

**Why this comes here:** Up to now there has always been a lead agent. At larger scale, Anthropic often **removes the boss**. Agents coordinate through a shared substrate (git, SQL tables, an event log) and claim work atomically. The infrastructure also moves from "a loop in a script" to stable interfaces you can restart, swap out and contain.

## Time budget (~7 hrs)

| Activity | Hours |
|---|---|
| Core readings (3), read closely | 1.5 |
| Supporting readings (2), skim | 0.25 |
| Lab 5 | 4.5–5 |
| Self-check + cheat sheet | 0.5 |

## Readings

| ✓ | Title | Published | Est. read | Role |
|---|---|---|---|---|
| - [ ] | [Building a C compiler with a team of parallel Claudes](https://www.anthropic.com/research/building-c-compiler) | 2026-02-05 | ~12 min | Core |
| - [ ] | [Scaling Managed Agents: Decoupling the brain from the hands](https://www.anthropic.com/research/managed-agents) | 2026-04-08 | ~10 min | Core |
| - [ ] | [Safely scaling multi-agent teams with Claude Fable 5.2](https://claude.dev/blog/safely-scaling-multi-agent-teams-with-fable-5-2/) | 2026-11-09 | 12 min | Core |
| - [ ] | [Introducing dynamic workflows in Claude Code](https://claude.com/resources/articles/introducing-dynamic-workflows-in-claude-code) | 2026-05-28 | 3 min | Supporting |
| - [ ] | [New in Claude Managed Agents: dreaming, outcomes, and multiagent orchestration](https://claude.com/resources/articles/new-in-claude-managed-agents) | 2026-05-19 | 6 min | Supporting |

---

### 1. Building a C compiler with a team of parallel Claudes (Feb 2026)
*Nicholas Carlini (Safeguards team).*

**Read for:**
- **No orchestrator.**
  - **16 peer agents**, each in its own container with a clone of a shared bare git repo.
  - An agent claims a task by writing `current_tasks/<task>.txt`. If two agents claim the same task, the git conflict sends the second one to pick another.
  - Each agent pulls, merges, pushes and removes its lock.
- **The harness is deliberately simple:** a bash `while true` loop re-running Claude Code headlessly on a prompt file, with **permission prompts turned off**. The author stresses running it **inside a container**. Treat that as a requirement, not a tip.
- **Scale:**
  - about **2,000 Claude Code sessions** over about two weeks
  - **2B input / 140M output tokens**, a little under **$20,000**
  - about **100,000 lines of Rust**
  - it builds Linux 6.9 on x86, ARM and RISC-V, and passes about **99%** of most compiler test suites
- **Most of the work was test and environment design:**
  - High-quality tests, plus CI so new commits can't break existing code.
  - Test output written for agents to read:
    - only a few lines of summary
    - details logged to files
    - `ERROR` and the reason on one line, so grep finds it
    - summary statistics precomputed
  - A `--fast` option runs a deterministic 1% or 10% sample, because agents are "time-blind".
- **Parallelism stalls on a single monolithic task.** When the work became "compile the Linux kernel", all 16 agents hit the *same* bug. The fix:
  - Use GCC as a **known-good oracle**: compile most files with GCC and only some with the new compiler.
  - Use delta debugging to find which files the new compiler gets wrong.
- **Specialized roles were tried:** deduplication, performance, codegen quality, a Rust-quality critic, documentation.
- **Honest limits:**
  - no 16-bit x86 backend (it calls out to GCC)
  - no assembler or linker of its own
  - output code slower than GCC at `-O0`

**Guide questions:**
1. Why does lock-file claiming work without an orchestrator? Where does it break down?
2. How would you redesign your own test runner's output for an agent reader?
3. What is the "oracle" in your domain, the known-good reference you could compare against?

### 2. Scaling Managed Agents: Decoupling the brain from the hands (Apr 2026)
*Lance Martin, Gabe Cemaj, Michael Cohen.*

**Read for:**
- **"Don't adopt a pet."** Putting everything in one container made each container a stateful pet. When the container died, the session died with it, and debugging meant shell access to user data.
- **Three virtualized interfaces**, like an operating system's process and file abstractions:
  - the **session**: an append-only event log
  - the **harness**: the loop that calls Claude and routes tool calls
  - the **sandbox**: where code runs
- **The harness is cattle, not a pet.**
  - It recovers with `wake(sessionId)`, reloads with `getSession(id)` and resumes from the last event.
  - It writes with `emitEvent(id, event)`.
  - Execution reduces to one interface: `execute(name, input) → string`.
- **Credentials stay out of the sandbox.** Git tokens are used at clone time. MCP calls go through a proxy that fetches credentials from a vault.
- **The session log is context that lives outside the window.** The harness takes slices of the log and decides what Claude sees.
- **Provisioning containers lazily** cut median (p50) time-to-first-token by about **60%** and p95 by over **90%**.
- **"Brains" and "hands" are many-to-many.** Many stateless brains can share many hands, and any brain can wake any session. That is the infrastructure multi-agent systems need.
- It repeats Week 4's lesson: context resets were needed on Sonnet 4.5 but became "dead weight" on Opus 4.5.

**Guide questions:**
1. Which parts of your Lab 4 harness are "pets"? What would it take to make them cattle?
2. Why does an append-only session log make multi-agent systems easier to recover *and* audit?

### 3. Safely scaling multi-agent teams with Claude Fable 5.2 (Nov 2026)
*Barry Zhang, Tianyi Peng, Elle Najt, Keller Scholl, Lance Martin. claude.dev developer blog.*

**Read for:**
- **1,000 agents (1 lead + 999 helpers)** with only general tools, a shared SQL database and git. They reproduced a Lean proof of Fermat's Last Theorem in **28.7 hours**. An earlier run took **11 days**.
- **Coordination lives in five SQL tables:** announce, assign, notes, subtasks and landed. Atomic claim-and-mark-done on tasks replaced a dedicated orchestrator.
- **Infrastructure limits.** One shared machine topped out at about **100 agents**, so each agent got its **own VM**. More than half of the 100-agent runs had to be stopped or restarted.
- **Agents give up too early.** Early on, helpers judged **47 of 60** statements infeasible, but most were later proved. Human encouragement helped keep agents from quitting too soon.
- **Safety layers:**
  - no network access, only a single gateway pipe
  - each agent on its own git branch, with a merge job
  - a **5-second SQL statement limit**, and writes refused above **256 MiB**
  - **A blocked tool call by the lead stops the whole team** until a human reviews it. Blocking a helper removes only that helper.
  - A **chain-of-thought monitor** caught every sabotage attempt in red-team evaluations, so it was added to multi-agent runs.

**Guide questions:**
1. Compare the C compiler's git lock files with this post's SQL tables. What does SQL give you that git doesn't?
2. Why should blocking the *lead* stop everything, while blocking a helper doesn't?

### Supporting: the productized versions
- **Dynamic workflows in Claude Code (May 2026):**
  - Claude writes an orchestration script that fans out to **tens or hundreds of subagents**.
  - Other agents try to *refute* the findings, and the loop repeats until the results converge. Progress is saved, so interrupted runs can resume.
  - The Bun rewrite from Zig to Rust: about **750,000 lines**, **99.8%** of the existing test suite passing, **11 days**, two reviewers per file.
  - It uses substantially more tokens, and Claude Code asks for confirmation on first use.
- **New in Managed Agents (May 2026):**
  - **Multiagent orchestration:** a lead plus specialists, each with its own model, prompt and tools, on a shared filesystem, and traceable in the Console.
  - **Outcomes:** a separate grader with a rubric, up to **+10 points** in task success.
  - **Dreaming:** memory consolidation between sessions.
  - One customer runs a *cheap* lead on Haiku and *strong* drafting subagents on Opus.

---

## Lab 5 — Peers without a boss

> **Safety requirements. Don't skip these.**
> - Every agent runs in its **own container or VM**.
> - **No real credentials** inside. Use a proxy, or nothing.
> - Network limited to the model API.
> - A **spending cap**.
>
> The C-compiler loop runs Claude Code with permission prompts turned off. Do that *only* inside a sandbox like this.

**Build:**
1. **A toy repo** with a test suite and **15–30 small, independent tasks**. Examples: functions of a small library, features of a Markdown-to-HTML converter, or commands of a calculator, each with its own tests.
2. **An agent-friendly test runner:**
   - prints a summary only
   - logs failures to a file with `ERROR <reason>` on one line
   - has a `--fast` mode that runs a deterministic sample
3. **3–4 peer agents**, each with its own clone and branch, coordinating through **one** of:
   - **(a) git lock files:** claim a task by committing `current_tasks/<task>.txt`. On a conflict, pick a different task.
   - **(b) a SQLite claim table:** `UPDATE tasks SET owner=?, status='claimed' WHERE id=? AND status='open'`. Success means you own the task.
4. **A session event log** per agent, append-only. Kill one agent's harness mid-task and show that it **resumes from the log**: the `wake(session_id)` pattern.

**Measure:**
- duplicate claims
- merge conflicts
- tasks completed per hour
- tokens per task
- tests broken by merges

**Control run:** the same agents with **no claiming protocol**. Count the collisions. This is a preview of Week 6's "conformity" failures.

**Done when:**
- [ ] a metrics table: protocol (a) or (b) vs. no protocol
- [ ] a short screen recording or log excerpt showing the resume
- [ ] a paragraph: which coordination substrate you'd pick for your domain, and why

**Stretch:** Run the same task with Claude Code dynamic workflows, or Managed Agents multiagent orchestration. Compare cost, throughput and how much of the coordination you no longer own.

**References:**
- [anthropics/claudes-c-compiler](https://github.com/anthropics/claudes-c-compiler)
- [Cookbook: dynamic workflows with the Agent SDK](https://platform.claude.com/cookbook/claude-agent-sdk-08-dynamic-workflows)
- [Managed Agents docs](https://platform.claude.com/docs/en/managed-agents/overview)

---

## End-of-week self-check
- [ ] How do agents coordinate without an orchestrator in the C-compiler project? In the 1,000-agent project?
- [ ] Why did parallelism stall on compiling the kernel, and how did the oracle fix it?
- [ ] What are the three interfaces in Managed Agents? Why is the harness "cattle"?
- [ ] Name four safety layers from the 1,000-agent run.
- [ ] When would you choose peer coordination over a lead agent?

## Add to your cheat sheet
Fill the coordination-substrate part of **§8** and start **§10 "Containment checklist"** in [`cheatsheet.md`](../cheatsheet.md).

---
Previous: [Week 4](week-4-long-running-harnesses-and-memory.md) · Next: [Week 6 — Failure modes and safety](week-6-failure-modes-and-safety.md)
