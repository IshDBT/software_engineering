---
title: "Multi-Agent Architectures: Topologies, Internals, State Sharing & Production Do's and Don'ts"
date: 2026-12-22
updated: 2026-12-22
category: ai-and-agentic-dev
tags: [multi-agent, agentic-architecture, context-engineering, orchestration, state-sharing, reliability]
status: evergreen
---

# Multi-Agent Architectures: Topologies, Internals, State Sharing & Production Do's and Don'ts

> **TL;DR:** A **Multi-Agent System (MAS)** is not a room full of sentient bots chatting—it is **multiple isolated `messages[]` loops** coordinated by a deterministic **Runtime Harness**. Production-grade multi-agent systems win by isolating context windows, sharing state via **Pass-by-Reference** or **Typed Blackboards** instead of copying raw transcripts, enforcing **Separation of Duties** in code (not prompts), and capping failure loops with **Circuit Breakers**.

> **Companion Case Study:** See these patterns running end-to-end in production inside **[Building an Agentic Software Factory](./agentic-software-factory.md)**.

---

## 1. The 30-Second Mental Model

**The Problem:** Giving one Large Language Model (LLM) agent 25 tools, 50 pages of instructions, and a 10-step goal causes **context rot**—its context window fills with noisy tool logs, latency compounds sequentially, and it starts dropping constraints.

**The Core Idea:** Think of a **hospital emergency team** instead of a lone doctor. A triage lead splits the case and hands clean, focused patient charts to parallel specialists (radiology, lab, surgery), who each return a concise summary—keeping every specialist sharp and preventing one mistake from corrupting the whole room.

### Interactive Simulator: Core Multi-Agent Topologies

Switch between **Single Agent**, **Orchestrator–Worker**, **Handoff (Swarm)**, and **Evaluator–Optimizer**, watch the **context-window bars** under each agent, and click **Inject Failure** to see how each topology handles a real fault:

<iframe src="assets/visuals/multi-agent-topologies.html" class="interactive-frame" height="365" title="Multi-Agent Topologies Interactive Simulator" loading="lazy"></iframe>

> *Tip: Viewing on GitHub.com? Open the [interactive Learning Hub site](https://ishdbt.github.io/software_engineering/#/ai-and-agentic-dev/multi-agent-architectures) to run all three interactive simulators on this page.*

### Mental Model → Real Engineering Map

| In Our Mental Model | Real Engineering Term | What It Actually Does |
| :--- | :--- | :--- |
| Triage / Lead Doctor | **Orchestrator (Supervisor)** | Decomposes goals, delegates sub-tasks, and synthesizes final results. |
| Radiology / Surgery | **Specialist Sub-Agents** | Scoped agents with narrow prompts, minimal toolsets, and tailored model tiers. |
| Separate Patient Charts | **Context Isolation** | Each agent gets its own clean context window so raw tool logs never pollute peers. |
| Passing the Chart | **Structured Handoff / Shared State** | Passing typed JavaScript Object Notation (JSON) schemas or file pointers instead of raw chat history. |
| Chief Medical Officer Sign-Off | **Human-in-the-Loop (HITL) Gate** | Pauses execution for human approval before irreversible actions (payments, deploys, deletes). |
| Calling Time-Out on a Loop | **Circuit Breaker & Token Budget** | Hard caps on recursion depth, hops, and token spend to stop infinite agent loops. |

---

## 2. How Multi-Agent Systems Actually Work Internally

**The Reality Under the Hood:** An agent is **not** a background daemon with persistent memory. It is a **stateless Hypertext Transfer Protocol (HTTP) call to an LLM inside a deterministic `while` loop** managed by a **Runtime Harness** (such as LangGraph, Google Agent Development Kit (ADK), AutoGen, or a custom 100-line orchestrator).

Every turn follows the same 4-step internal cycle:

1. **Context Assembly:** The Runtime slices the current state (system prompt + schema + relevant memory/pointers) into a fresh `messages[]` array.
2. **Stateless Inference:** It sends `POST /v1/messages` to the LLM. The model returns either **final text** or a structured **`tool_call`** (including routing tools like `delegate_to_agent` or `handoff`).
3. **Deterministic Execution:** Your *code* (not the LLM) executes the tool, enforces permission allowlists, or spawns the next sub-agent's `while` loop.
4. **State Reduction & Checkpointing:** The Runtime persists the structured delta to storage (PostgreSQL, Redis, or Git) so the workflow can survive crashes or pause cleanly for a human approval gate.

```mermaid
sequenceDiagram
    participant RT as Runtime Harness (Code)
    participant A1 as Agent A (Stateless LLM)
    participant Store as Shared State / Git Store
    participant A2 as Agent B (Stateless LLM)

    RT->>A1: POST /messages (System A + Task Slice)
    A1-->>RT: tool_call: write_artifact(spec.md)
    RT->>Store: Write spec.md + Save Checkpoint #1
    RT->>A2: POST /messages (System B + pointer: spec.md)
    A2-->>RT: tool_call: read_file(spec.md, L40-95)
    RT->>Store: Read slice & return to Agent B
    A2-->>RT: Final verified output (JSON)
    RT->>Store: Commit State + Checkpoint #2
```

---

## 3. How Agents Share Information Internally

How Agent A passes information to Agent B is the single biggest driver of **token cost**, **accuracy**, and **latency** in production.

### Interactive Simulator: 3 State-Sharing Patterns

Click through the **3 real-world data-sharing mechanisms** below and inspect the **Prompt Size** and live **wire payload** entering Agent B's LLM call:

<iframe src="assets/visuals/multi-agent-internals.html" class="interactive-frame" height="385" title="Multi-Agent Internals and State Sharing Simulator" loading="lazy"></iframe>

### Comparing the 3 Sharing Mechanisms

| Sharing Pattern | How Data Moves | Token Cost | Best Use Case & Primary Pitfall |
| :--- | :--- | :--- | :--- |
| **1. Full Transcript Copy** | Copy Agent A's entire `messages[]` array into Agent B | High — `O(N^2)` | **Use:** Quick 2-agent prototypes only. **Pitfall:** Context rot & quadratic token bills. |
| **2. Shared State (Blackboard)** | Typed JSON store; Runtime projects only subscribed keys per agent | Low — `O(N)` | **Use:** Structured workflows (triage, approvals, data pipelines). **Pitfall:** Needs strict schema versioning. |
| **3. Pass-by-Reference (Files / Git / URIs)** | Write heavy payloads to disk/S3/Git; pass tiny pointer (`path@sha`) | Lowest | **Use:** Coding factories, research, large docs. **Pitfall:** Needs concurrency locks or isolated branches/worktrees. |

### Real-World Example: How Our Agentic Software Factory Shares State

Our **[Agentic Software Factory](./agentic-software-factory.md)** avoids **Full Transcript Copy** entirely by combining **Pass-by-Reference** + **Shared State**:

| Internal Multi-Agent Mechanism | In the Agentic Software Factory | Why It Scales Cleanly |
| :--- | :--- | :--- |
| **Immutable System Prompt** | `AGENTS.md` + `SKILL.md` | Loaded cleanly at turn 0 of every sub-agent's `messages[]` array. |
| **Pass-by-Reference (Artifact Store)** | `docs/specs/<slug>.md`, `<slug>-design.md`, Git branch diffs | Heavy specs and code live in Git—sub-agents receive tiny file paths and pull only needed lines on demand. |
| **Shared State / Blackboard** | GitHub Epic & Sub-Tickets + `status:blocked` labels | Acts as a durable, auditable state machine across phases and human approval gates. |
| **Runtime-Enforced Tool Allowlist** | `flutter-developer` ≠ `firestore-rules-author` | The Runtime omits write permissions for `firestore.rules` from the app coder's tool schema. |

---

## 4. Basics-to-Pro Industry Mastery Roadmap

Everything an engineer needs to master to design and operate multi-agent systems in today's industry:

| Level | Module | What You Must Master |
| :--- | :--- | :--- |
| **1. Basics** | **Single-Agent Foundations** | Reason + Act (ReAct) loop, structured tool/function calling, JSON schema contracts, and knowing when a deterministic workflow beats an autonomous agent. |
| **2. Intermediate** | **Core Coordination Topologies** | **Orchestrator–Worker** (fan-out/fan-in), **Router / Handoff Swarms** (peer transfer), **Evaluator–Optimizer** (generator–critic reflection), and **Sequential Pipelines** (Directed Acyclic Graphs (DAGs)). |
| **3. Advanced** | **Context, Memory & Protocols** | **Context Engineering** (compaction, scratchpads, pass-by-reference pointers), episodic vs. semantic memory, **Model Context Protocol (MCP)** for agent-to-tool integration, and **Agent2Agent (A2A)** protocol for cross-vendor agent interoperability. |
| **4. Production** | **Reliability, Evals & Security** | **Durable Execution** (checkpointing, idempotent tool calls, crash replay), **Observability** (OpenTelemetry (OTel) spans for token/latency/tool traces), **Evals** (trajectory grading + LLM-as-a-Judge), **Sandboxing** (microVMs/containers), and **Indirect Prompt Injection** defense. |
| **5. Pro / Principal** | **Economics & Scale** | **Model Tier Routing** (frontier models for planning; fast/cheap models for extraction & verification), managing the 3×–15× multi-agent token multiplier, multi-tenant budget isolation, and self-healing topologies. |

---

## 5. Production Do's & Don'ts

### Interactive Audit: Production "Do" vs. Anti-Pattern "Don't"

Select any of the **5 architecture pillars** and toggle **Don't** vs. **Do** to see how each decision shifts reliability, token efficiency, and blast-radius safety:

<iframe src="assets/visuals/multi-agent-dos-donts.html" class="interactive-frame" height="310" title="Multi-Agent Production Do's and Don'ts Interactive Audit" loading="lazy"></iframe>

### Master Do's & Don'ts Reference Table

| Pillar | ✅ DO (Production-Grade) | ❌ DON'T (Common Failure Mode) |
| :--- | :--- | :--- |
| **Topology** | **Start with 1 well-tooled agent**; add agents only for **parallelism**, **context isolation**, or **permission boundaries**. | **Don't** build free-form "role-play" chat rooms (CEO/PM/Dev chatting freely)—they drift via telephone-game distortion. |
| **Control Flow** | **Use deterministic code** (state machines / DAGs) for the workflow spine and LLMs only for reasoning steps. | **Don't** let an LLM dynamically decide every next hop when the workflow already has fixed phases. |
| **Context & Sharing** | **Use Pass-by-Reference** (Git files, S3 URIs, typed JSON slices) so each agent sees only what it needs. | **Don't** copy Agent A's raw `messages[]` transcript and tool logs into Agent B (`O(N^2)` token cost + context rot). |
| **Tools & Security** | **Enforce Least Privilege in the Runtime** (omit forbidden tools from the schema) and enforce **Separation of Duties** (builder ≠ verifier). | **Don't** rely on a system prompt ("please don't edit `firestore.rules`") to enforce a security boundary, or let agents self-approve PRs. |
| **Reliability** | **Add hard Circuit Breakers** (max retries, max hops, token budget caps), **durable checkpoints**, and **idempotency keys** on side-effect tools. | **Don't** run unbounded Evaluator–Optimizer loops or retry non-idempotent tools (emails, refunds, deploys) on timeout. |
| **Concurrency** | **Isolate workspaces** (separate Git worktrees, branches, or sandboxes) when parallel coding agents run simultaneously. | **Don't** let parallel write-agents share one mutable filesystem or working tree without locks. |
| **Cost & Evals** | **Route by model tier** (frontier for planning; fast/cheap for extraction/triage) and trace every run with **OpenTelemetry** + automated trajectory evals. | **Don't** put your most expensive reasoning model on every sub-agent or ship prompt changes based on 2 manual "vibes" tests. |

> **The Architect's Golden Rule:** *Prompting is for guidance; deterministic code is for guarantees.* If breaking a rule would cause a security incident, data corruption, or a runaway bill, enforce it in the **Runtime Harness**—never in a prompt.

---

## 6. Quick Intuition Checks

> **Check 1 (Concurrency):** In **Pass-by-Reference**, if your `flutter-developer` and `firestore-rules-author` sub-agents run in parallel on the *same* Git working directory, what subtle bug can happen even though they edit completely different files?

<details>
<summary>Reveal Answer</summary>

**Git index and build-artifact race conditions.** Even when two agents edit disjoint files, `git add`, `git commit`, or `git status` lock `.git/index.lock` and stage each other's half-written changes, while parallel test runners collide on shared build caches. **Production fix:** Give each parallel write-agent its own isolated **Git worktree** or branch, and merge cleanly at the fan-in step.

</details>

> **Check 2 (Reliability):** An Evaluator–Optimizer loop rejects a code patch 3 times in a row with slightly different wording each time. What happens without a Circuit Breaker, and how do you fix it?

<details>
<summary>Reveal Answer</summary>

Without a Circuit Breaker, the loop burns tokens indefinitely while oscillating between two broken fixes. **Production fix:** Enforce a deterministic **max-attempt cap** (e.g., the **3-Attempt Circuit Breaker** in our [Agentic Software Factory](./agentic-software-factory.md)) and escalate to a human with the best-so-far diff and failure trace.

</details>

---

## 7. Original Papers & Authoritative References

1. **Reid G. Smith (1980)** — [*The Contract Net Protocol: High-Level Communication and Control in a Distributed Problem Solver*](https://www.reidgsmith.com/The_Contract_Net_Protocol_Dec-1980.pdf) *(IEEE Transactions on Computers)* — Foundational distributed Artificial Intelligence (AI) paper introducing task announcement, bidding, and delegation between autonomous agents.
2. **H. Penny Nii (1986)** — [*The Blackboard Model of Problem Solving and the Evolution of Blackboard Architectures*](https://ojs.aaai.org/aimagazine/index.php/aimagazine/article/view/537) *(AI Magazine)* — The classic computer science foundation for shared-state coordination among independent specialist agents.
3. **Shunyu Yao et al. (2022/2023)** — [*ReAct: Synergizing Reasoning and Acting in Language Models*](https://arxiv.org/abs/2210.03629) *(ICLR / arXiv)* — Introduced the interleaved Thought → Action → Observation loop powering modern agent runtimes.
4. **Qingyun Wu et al. (2023)** — [*AutoGen: Enabling Next-Gen LLM Applications via Multi-Agent Conversation*](https://arxiv.org/abs/2308.08155) *(Microsoft Research / arXiv)* — Popularized programmable multi-agent conversation patterns and human-in-the-loop orchestration for LLMs.
5. **Anthropic Engineering (Dec 2024)** — [*Building effective agents*](https://www.anthropic.com/research/building-effective-agents) — Industry-standard taxonomy separating composable workflows from autonomous agents.
6. **Anthropic Engineering (Jun 2025)** — [*How we built our multi-agent research system*](https://www.anthropic.com/research/multi-agent-research-system) — Production lessons on token economics, context isolation, parallel sub-agents, and LLM-as-a-Judge evaluation.
7. **Anthropic Engineering (Sep 2025)** — [*Effective context engineering for AI agents*](https://www.anthropic.com/research/effective-context-engineering-for-ai-agents) — Deep dive into context compaction, pass-by-reference retrieval, and sub-agent isolation.
8. **A2A Project / Google (2025)** — [*Agent2Agent (A2A) Protocol Specification*](https://a2a-protocol.org/latest/specification/) — Open standard defining `AgentCard` discovery, streaming tasks, and secure cross-framework agent interoperability.
9. **Related Notes:** [Building an Agentic Software Factory](./agentic-software-factory.md) · [Applying DORA Metrics to an Agentic Software Factory](./dora-metrics-for-agentic-sdlc.md)
