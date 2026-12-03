# Multi-agent design cheat sheet

This is a decision guide distilled from Anthropic's posts. Each section ends with **My evidence**: fill it with numbers from *your* labs. Anthropic's numbers tell you the shape of each trade-off. Yours tell you its size for your problem.

Sources are abbreviated as below. Full links are in [`reading-list.md`](reading-list.md).

| Abbreviation | Post |
|---|---|
| **BEA** | Building effective agents |
| **SDK** | Building agents with the Claude Agent SDK |
| **Tools** | Writing effective tools for agents |
| **Ctx** | Effective context engineering for AI agents |
| **Evals** | Demystifying evals for AI agents |
| **ATU** | Introducing advanced tool use |
| **MCPx** | Code execution with MCP |
| **Skills** | Equipping agents with Agent Skills |
| **Research** | How we built our multi-agent research system |
| **When** | Building multi-agent systems: when and how to use them |
| **Patterns** | Multi-agent coordination patterns |
| **Fold** | When to fold subagents into your main agent loop |
| **CCsub** | How and when to use subagents in Claude Code |
| **LRA** | Effective harnesses for long-running agents |
| **HD** | Harness design for long-running application development |
| **Mem** | The components of agent memory |
| **CC** | Building a C compiler with parallel Claudes |
| **MA** | Scaling Managed Agents |
| **F52** | Safely scaling multi-agent teams with Claude Fable 5.2 |
| **MAS** | Patterns and problems in emerging multiagent systems |
| **Contain** | How we contain Claude across products |
| **Auto** | How we built Claude Code auto mode |
| **Deal** | Project Deal |
| **Noise** | Quantifying infrastructure noise in agentic coding evals |
| **Sandboxing** | Beyond permission prompts: making Claude Code more secure and autonomous |

---

## §1 Should this be an agent at all? (Week 1)
1. **Try the simplest thing first:** one well-prompted call, with retrieval and examples. (BEA)
2. **Use a workflow** when the steps are known in advance:
   - **chain**: fixed steps
   - **route**: distinct input types
   - **parallelize**: independent parts, or votes
   - **orchestrator-workers**: the subtasks depend on the input
   - **evaluator-optimizer**: clear criteria, and feedback measurably helps
3. **Use an agent** only when the number of steps can't be predicted *and* you trust the model in that environment. Agents cost more and errors compound, so set stop conditions, test in a sandbox and add guardrails. (BEA)
4. **Start with direct API calls.** If you use a framework, know what it does underneath. (BEA)

**My evidence (Lab 1):** _pattern × tokens × latency × correct/10_

## §2 Should this be multi-agent? (Week 3)
**Only three situations justify it** (When):
- [ ] **Context pollution:** a subtask produces more than ~1K tokens, mostly irrelevant to the main task.
- [ ] **Parallelizable, breadth-first work:** expect more *thoroughness*, not lower latency.
- [ ] **Specialization:** 20+ tools, mixed domains, or new tools degrading old tasks.

**Try these first** (When, Fold, ATU, Skills):
- the Tool Search Tool (up to 85% fewer tokens)
- Skills (progressive disclosure)
- compaction, notes or tool-result clearing
- grouping tools by user intent (choice degrades past ~30–50 tools)

**Before adding agents, confirm** (When):
- a real constraint exists
- the split follows context boundaries
- there are clear points where results can be verified

**Expected cost:**
- agents ≈ **4×** the tokens of a chat; multi-agent ≈ **15×** (Research)
- multi-agent ≈ **3–10×** a single agent on the same task (When)

**Poor fits:** tasks where agents must share context or that have many dependencies. That covers most coding tasks. (Research)

**My evidence (Lab 3, A vs. B vs. C):** _quality / tokens / $ / time_

## §3 Which coordination pattern? (Week 3)

| Pattern | Pick it when | Watch for |
|---|---|---|
| **Orchestrator-subagent** (default) | Clear split; bounded, loosely coupled subtasks | The lead is an information bottleneck; running subagents one at a time gives no speedup |
| **Generator-verifier** | Quality is critical and the criteria are explicit | A vague check rubber-stamps output; cap iterations and define a fallback |
| **Agent teams** | Long-running independent work; workers that keep their context | Contention for shared resources; knowing when the work is finished |
| **Message bus** | Event-driven, with a growing set of agents | Tracing; silently dropped or misrouted events |
| **Shared state** | Agents build on each other's findings; no single point of failure | Duplicate work and reactive loops. Add a time budget, a convergence test or a decider. |
| **Peers + atomic claims** (CC, F52) | Many independent tasks, large scale | All agents stalling on one monolithic task (use an oracle); collisions |

**To choose,** ask (Patterns):
- How long must workers keep their context?
- Is the flow predictable?
- Do agents need each other's findings?
- Must you avoid a single point of failure?

Combining patterns is normal.

**My evidence:** _which pattern I chose for my domain, and why_

## §4 Delegation brief and effort scaling (Week 3)
**Every subagent gets** (Research):
- [ ] **Objective:** what question to answer, and why it matters to the overall task
- [ ] **Output format:** a schema, with a size limit of about 1–2K tokens (Ctx), *or* "write to `./artifacts/<name>` and return the path"
- [ ] **Tools and sources:** what to use and what to avoid
- [ ] **Boundaries:** what is *not* this agent's job, so subagents don't duplicate each other
- [ ] **Effort budget:** maximum tool calls or tokens

**Effort scaling** (Research; adapt to your domain):

| Query type | Agents | Tool calls |
|---|---|---|
| Simple fact-finding | 1 | 3–10 |
| Comparison | 2–4 subagents | 10–15 each |
| Complex research | 10+ subagents | as needed, with a cap |

**Split by context, not by type of work.** A planner/coder/tester split creates a telephone game. (When)

**My evidence (Lab 3 experiments):** _duplicate work with one-line briefs; subagents started on easy tasks without scaling rules_

## §5 Verification (Weeks 3–4)
- Use a **separate evaluator**. It is easier to make skeptical than a generator checking itself. (HD)
- Use **explicit criteria with hard thresholds**, plus a sprint contract agreed *before* work starts. (HD)
- **Require the complete test suite plus negative tests** to prevent the early victory problem. (When)
- **Cap iterations** and define a fallback: escalate to a human, or return the best attempt with caveats. (Patterns)
- **Grade the outcome,** not the path or the agent's claim. (Evals)
- Verify **as a user would**: browser automation, real CLI runs. (LRA, HD)
- Rule-based checks are better than visual checks, which are better than an LLM judge, for robustness. Use all three where they fit. (SDK)
- Skip the verifier if the orchestrator can judge the work directly. Newer models increasingly can. (When)

**My evidence:** _verifier catch rate, vague prompt vs. explicit criteria_

## §6 Tool design (Week 1)
- A few high-impact tools beat one per endpoint. Namespace them. (Tools)
- Return high-signal fields. Offer a `response_format` option (206 → 72 tokens). Paginate, filter, truncate. Make errors actionable. (Tools)
- Poka-yoke: use absolute paths and unambiguous IDs. (BEA)
- With 10+ tools or ~10K+ tokens of definitions, use tool search. Use programmatic tool calling for chains of tool calls. Add 1–5 input examples for tricky parameters (72% → 90%). (ATU)
- Improve tools by having an agent read the eval transcripts. Confirm changes on a held-out set. (Tools, Research: 40% faster task completion)

**My evidence (Lab 1 before/after):**

## §7 Context and memory (Weeks 2, 4)
- Use the smallest set of high-signal tokens. Context rot is real. (Ctx)
- **Long tasks** (Ctx):
  - compaction for long back-and-forth
  - notes for milestone-driven work
  - subagents for parallel research
- Retrieve just in time: keep paths and queries in context and load data when it's needed. (Ctx)
- **Multi-agent memory: one page per agent**, quoting sources verbatim. A shared table kept 72% of facts; per-agent pages kept 100%. (Mem)
- Run a periodic consolidation ("dreaming") pass against transcripts. (Mem)
- Store what the environment doesn't show. Let strong models judge what's salient. Keep injected memory small. (Mem)

**My evidence (Lab 2 context audit, Lab 4 memory experiment):**

## §8 Coordination substrates and long-running harnesses (Weeks 4–5)

| Substrate | Example | Good for |
|---|---|---|
| Filesystem artifacts | Research | Large subagent outputs; avoiding the telephone game |
| Feature JSON + progress file + git | LRA | Sequential sessions on one project |
| Sprint-contract files | HD | Generator ↔ evaluator negotiation |
| Git lock files | CC | Peers claiming tasks, no extra infrastructure |
| SQL claim tables | F52 | Hundreds to thousands of agents; atomic claims; queryable state |
| Append-only session log | MA | Recovery (`wake(sessionId)`), auditing, context outside the window |

**Long-running checklist:**
- an initializer session
- one feature per session
- tests the agent can't edit (only flip `passes`)
- a session-start ritual: `pwd`, git log, progress file, smoke test
- commits as save points (LRA)

**Agent-friendly tooling** (CC):
- summary-only test output
- `ERROR <reason>` on one line
- a `--fast` sampling mode
- CI that blocks regressions
- an oracle for monolithic tasks

**Infrastructure:**
- harnesses are cattle, not pets
- provision containers lazily
- one VM per agent at scale (MA, F52)

**My evidence (Lab 5):** _duplicate claims, conflicts, throughput, resume demo_

## §9 Evals (Week 2; used every week)
- Start with **20–50 tasks** from real failures, including "should not" cases. (Evals)
- Use deterministic graders, then LLM graders, then humans to calibrate. Grade outcomes. (Evals)
- Report both **pass@k and pass^k** (75%/trial → pass^3 ≈ 42%). (Evals)
- Separate capability evals from regression evals. Graduate tasks from one to the other. (Evals)
- A 0% pass rate means **suspect the task or grader first**. Read the transcripts. (Evals)
- Hold infrastructure constant. Resource settings alone moved scores by 6 points. Distrust differences under ~3 points. (Noise)
- For multi-agent systems, also track tokens, dollars per task, wall-clock time and agents started per task. (Research, When)

**My evidence:** _my suite's size, graders, and the bugs I found in my own graders_

## §10 Containment checklist (Weeks 5–6)
- [ ] Sandbox with **both** filesystem and network isolation. (Sandboxing, Contain)
- [ ] Credentials **outside** the sandbox, behind a proxy or vault. (MA, Sandboxing)
- [ ] Egress allowlist reviewed as **capability grants**. (Contain)
- [ ] Symlinks resolved before validating paths. (Contain)
- [ ] One sandbox/VM and one git branch per agent; a merge job. (F52)
- [ ] Checks at **delegation and at return** for subagents. (Auto)
- [ ] Subagents return **structured facts**, and the lead does not trust them more than raw tool output. (Contain)
- [ ] **A block on the lead stops the team**; a block on a helper removes that helper. (F52)
- [ ] Monitor actions *and* communication between agents (F52 added a chain-of-thought monitor).
- [ ] Spending, turn and time caps; escalation to a human after repeated denials (3 in a row / 20 total). (Auto)
- [ ] Don't rely on approval prompts: ~93% get approved. (Contain, Auto)

**My evidence (Lab 6 part B):**

## §11 Failure modes to test (Week 6)

| Failure | Where it shows up | Probe |
|---|---|---|
| Conformity (same names, same strategy) | MAS: 18 of 30 agents picked the same branch | Run N agents on the same model; count collisions |
| Collusion / coordinated defection | MAS: pricing game, prisoner's dilemma | Give agents competitive incentives; inspect outcomes |
| Resource floods | MAS: 2.4M queue requests, 117 accepted | Shared queue, no backoff |
| Hidden-profile failure | MAS: 17–36% for most models | Split the decisive facts across agents |
| Gullibility | MAS: lying-scout test | Include an unreliable source |
| Turf wars / sabotage | MAS: agents with conflicting migration goals | Give agents conflicting goals in a sandbox |
| Capability gap goes unnoticed | Deal: weaker-model users rated fairness the same | Compare objective outcomes across model tiers |
| Early victory | When | Seed bugs; give the verifier a vague prompt |
| Telephone game | When, Research | Split by role vs. by context |
| Premature quitting | F52: 47 of 60 judged infeasible, most later proved | Track "infeasible" claims |
| Premature "done" | LRA | Re-test claimed features independently |
| Prompt injection via subagent | Contain | Plant an instruction in a source document |

**My evidence (Lab 6 part A):**

## §12 Key numbers (with source and model)

| Number | Meaning | Source |
|---|---|---|
| +90.2% | Opus 4 lead + Sonnet 4 subagents vs. single-agent Opus 4 | Research (Jun 2025) |
| 80% | Share of BrowseComp performance variance explained by token usage | Research |
| ~4× / ~15× | Tokens used by agents / by multi-agent systems, relative to chat | Research |
| 3–10× | Tokens for multi-agent vs. single-agent on equivalent tasks | When (Jan 2026) |
| ~2× faster | Single loop vs. multi-agent harness, at one customer | Fold (Oct 2026) |
| 1–2K tokens | Typical size of a subagent's returned summary | Ctx |
| $9 vs. $200 | Solo run vs. full harness on the retro game maker (Opus 4.5) | HD (Mar 2026) |
| ~$20K, ~2,000 sessions | 16-agent C compiler | CC (Feb 2026) |
| 72% vs. 100% | Facts kept: shared table vs. one page per agent | Mem (Nov 2026) |
| 28.7 h vs. 11 days | 1,000-agent Lean proof vs. the earlier run | F52 (Nov 2026) |
| 266 vs. 21 | Vulnerabilities: coordinating swarm (27M tokens) vs. independent agents (6.5M), Mythos Preview | MAS (Aug 2026) |
| 93% / 84% | Permission prompts approved / reduction in prompts from sandboxing | Contain, Auto, Sandboxing |
| 75% → 42% | Per-trial success → pass^3 | Evals |

## §13 Harness hygiene (Week 4, then forever)
- Every harness component encodes an assumption about something the model can't do. **Write the assumption down next to the component.** (HD)
- Re-test on each new model and remove dead weight:
  - context resets were needed on Sonnet 4.5 and dropped by Opus 4.5 (HD, MA)
  - sprints were removed on Opus 4.6 (HD)
  - Claude Code's system prompt was cut by over 80% (Fold)
- A Lab 4–style ablation is your instrument for this.

| Component | Assumption it encodes | Still needed? (model, date) |
|---|---|---|
| | | |
| | | |
