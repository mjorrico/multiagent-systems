# Week 4 — Long-running harnesses and memory

**Goal:** Learn how Anthropic keeps agents productive over hours and across many context windows. That takes:
- *sequential* multi-agent designs (initializer → worker; planner → generator → evaluator)
- state that lives outside the context window
- memory that holds up across sessions

**Why this comes here:** Week 3 was about agents working *side by side*. This week is about agents working *one after another* on something too big for one context window. These designs coordinate through files and git rather than through messages. They also teach the most important habit in the whole path: **every part of a harness encodes an assumption about a model weakness, so re-test it whenever the model changes.**

## Time budget (~7 hrs)

| Activity | Hours |
|---|---|
| Core readings (3), read closely | 2 |
| Lab 4 | 4.5 |
| Self-check + cheat sheet | 0.5 |

## Readings

| ✓ | Title | Published | Est. read | Role |
|---|---|---|---|---|
| - [ ] | [Effective harnesses for long-running agents](https://www.anthropic.com/research/effective-harnesses-for-long-running-agents) | 2025-11-26 | ~10 min | Core |
| - [ ] | [Harness design for long-running application development](https://www.anthropic.com/research/harness-design-long-running-apps) | 2026-03-24 | ~25 min | Core |
| - [ ] | [The components of agent memory](https://www.anthropic.com/research/components-of-agent-memory) | 2026-11-06 | ~12 min | Core |

---

### 1. Effective harnesses for long-running agents (Nov 2025)
*Justin Young.*

**Read for:**
- **Two failure modes** of naive long runs:
  - The agent tries to build the whole app in one go, runs out of context partway through a feature, and leaves half-built code with no notes.
  - A later session sees the earlier progress and **declares the project done** too soon.
- **Two roles that differ only in their first user prompt.** Same system prompt, same tools.
  - An **initializer agent** sets up `init.sh`, a progress file (`claude-progress.txt`) and a first git commit. It also writes a **feature list** (200+ features in their example, all marked `"passes": false`).
  - A **coding agent** makes incremental progress one feature per session, then commits with a descriptive message.
- **The feature list is JSON, not Markdown,** because the model is less likely to overwrite JSON wholesale. Agents may only flip the `passes` field, and the prompt calls removing or editing tests "unacceptable".
- **Session start ritual:**
  1. Run `pwd`.
  2. Read the git log and the progress file.
  3. Pick the highest-priority unfinished feature.
  4. Run a basic end-to-end check *before* starting new work.
- **Real verification needs a real user's path through the app.** The model only verified features properly once it was told to test through browser automation (Puppeteer MCP) the way a human would.
- **Coordination is sequential.** The shared state is the feature JSON, the progress file, `init.sh` and git history.

**Guide questions:**
1. Why is "only flip `passes`" such an effective guardrail? What failure does it prevent?
2. What would the *initializer* produce for a project in your domain?

### 2. Harness design for long-running application development (Mar 2026)
*Prithvi Rajasekaran (Labs team).*

**Read for:**
- **Three agents:**
  - The **planner** expands a 1–4 sentence prompt into a product spec. It stays high-level on purpose, so mistakes in the spec don't cascade.
  - The **generator** builds one sprint at a time, uses git, and checks its own work before handing it over.
  - The **evaluator** clicks through the *running* app with Playwright MCP and grades it against **hard thresholds**. If any criterion falls below its threshold, the sprint fails.
- **Self-evaluation bias.** Agents praise their own work. A standalone evaluator is far easier to make skeptical than a generator that is told to be self-critical.
- **Sprint contracts.** Before coding, the generator and evaluator negotiate what "done" means. One sprint had **27 criteria**. Agents communicate through files: one writes, the other reads and replies.
- **Subjective quality can be graded.**
  - The frontend rubric had four criteria: design quality, originality, craft and functionality. Design and originality were weighted more heavily, to push away from generic "AI slop".
  - Runs took 5–15 iterations and up to about 4 hours.
- **The trade-off, in dollars:**
  - Retro game maker on Opus 4.5. Solo run: **20 min, $9, core feature broken.** Full harness: **6 hours, $200, playable.**
  - A digital audio workstation (DAW) app on Opus 4.6 with a simplified harness: about **3 h 50 min, $124.70**.
- **Context anxiety.** Sonnet 4.5 began wrapping up early near its context limit. Context *resets* fixed it, while compaction did not. **Opus 4.5 no longer showed the behavior, so the resets were removed.**
- **Strip the harness as models improve.** On Opus 4.6, removing sprints and running the evaluator once at the end still worked. The evaluator is worth its cost only where the task is beyond what the model does reliably on its own.

**Guide questions:**
1. List every component of this harness and the model weakness it compensates for.
2. Why does the generator/evaluator split work better than asking one agent to "be critical of your own work"?
3. At what dollar cost per task would the harness stop being worth it in your domain?

### 3. The components of agent memory (Nov 2026)
*Lance Martin.*

**Read for:**
- **Memory as a division of labor:**
  - In-session notes capture salient facts as the agent works.
  - An offline **"dreaming"** pass later checks those notes against transcripts and reorganizes them.
  - Memory is a *prediction* of what future sessions will need, so it can go stale or be wrong.
- **Memory helps, depending on the model:**
  - On CL-Bench's database task, Opus 5.5 went from **0.655 → 0.838** with memory.
  - Sonnet 4.6 barely moved (**0.330 → 0.364**) until it was prompted to read its memory and test its theories (**0.641**).
- **Store what the environment doesn't already show you.** On Pokémon Red, Sonnet 3.7 wrote **413 memory files in 225 folders** and earned 1 badge. Fable 5 wrote about **10 files** and earned 4 badges.
- **Don't over-constrain what gets saved.** Telling Opus 5 to "record only failures" cut its memory gain by **0.234**. Stronger models should judge salience themselves.
- **Consolidation pays.** Dreaming over 128 sessions of a company wiki raised wiki-only scores from **13% → 48%**. Wiki plus search reached **61%**, against 53% for search alone, and saved about **20,000 tokens per question**.
- **Multi-agent lesson:**
  - Several agents writing to one shared table kept **41 of 57** contract facts (72%).
  - **One page per agent, quoting terms verbatim,** kept **57 of 57** (100%).
- **Keep injected memory small.** Claude Code loads only the first **200 lines / 25 KB** of `MEMORY.md`.

**Guide questions:**
1. Why do shared files lose facts when several agents write to them? What does "one page per agent" fix, and what new problem does it create?
2. What should your research agent remember *across* sessions, and what should it look up again each time?

---

## Lab 4 — A long-running build harness, then take it apart

**Setup:**
- Pick a small app you could build in a weekend, with a clear way to test it end to end. A CLI tool with persistence, or a tiny web app with 15–30 features, both work.
- Run code-executing agents in a **container or sandbox**, with a spending cap: `--max-budget-usd` / `--max-turns` if you're driving Claude Code or the Agent SDK, or your own token counter.

**Build:**
1. **Initializer session.** It writes the spec, `feature_list.json` (all `"passes": false`), `init.sh` (starts the app and runs a smoke test) and a progress file, then makes the first commit.
2. **Planner → generator → evaluator:**
   - The planner expands a 2-sentence prompt into the spec.
   - The generator implements **one feature or sprint per session** and commits.
   - The evaluator runs in a *separate context*. It tests the running app (Playwright, or CLI-driven tests) against a **sprint contract with hard thresholds**, and writes failures to a file the generator reads.

**Measure:**
- total cost and wall-clock time
- number of features **actually** passing, re-tested by you
- number of times the generator claimed "done" prematurely
- number of real defects the evaluator caught

**Ablate one component at a time:**
- no planner
- no sprint contract
- no evaluator (the generator checks its own work)
- evaluator once, at the end only

**Memory mini-experiment** (about 45 min):
- Take **20 facts** from a document set. Have **4 subagents** record them two ways:
  - (a) all writing to one shared file
  - (b) one file each, quoting the source verbatim
- Count how many facts survive in each.
- Add a consolidation pass that checks the notes against the sources, and count its corrections.

**Done when:**
- [ ] an ablation table (configuration × cost × time × features truly passing)
- [ ] a memory table (shared vs. per-agent vs. consolidated)
- [ ] a paragraph: *"Which harness components does my current model still need?"*

**Stretch:** Run the full harness on a weaker and a stronger model, for example `claude-sonnet-5-5` and `claude-opus-5-5`. Note which components become dead weight on the stronger one.

**Reference:** [claude-quickstarts `autonomous-coding`](https://github.com/anthropics/claude-quickstarts/tree/main/autonomous-coding), Anthropic's own initializer + coding agent example.

---

## End-of-week self-check
- [ ] What are the two failure modes that motivated the initializer/coding-agent split?
- [ ] Why does the feature list use JSON rather than Markdown?
- [ ] What is a sprint contract, and which failure does it prevent?
- [ ] What is context anxiety? Why were context resets later removed?
- [ ] What does the shared-table vs. one-page-per-agent experiment teach about multi-agent memory?

## Add to your cheat sheet
Fill the long-running part of **§8 "Coordination substrates and long-running harnesses"**, the memory part of **§7**, and **§13 "Harness hygiene"** in [`cheatsheet.md`](../cheatsheet.md).

---
Previous: [Week 3](week-3-first-multi-agent-system.md) · Next: [Week 5 — Scaling out](week-5-scaling-out.md)
