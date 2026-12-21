---
title: "Applying DORA Metrics to an Agentic Software Factory (Human vs. Agentic SDLC)"
date: 2026-12-21
updated: 2026-12-21
category: ai-and-agentic-dev
tags: [dora-metrics, agentic-sdlc, software-factory, devops, ai-engineering, evals]
status: evergreen
---

# Applying DORA Metrics to an Agentic Software Factory

> **TL;DR:** In an Agentic Software Factory, AI makes coding nearly instant—**moving the SDLC bottleneck from writing code to specs, automated verification, and review gates.** DORA's 5 metrics still measure delivery health, but **Deployment Rework Rate** becomes the #1 alarm bell against the *"AI Velocity Illusion."*

## Context / Problem

In a **human bakery**, the slowest part is mixing dough and baking by hand—so you measure how fast the bakers work.

Replace the bakers with **10 super-fast robot chefs** (an **Agentic Software Factory**). Suddenly, dough is instant—**the bottleneck moves to the recipe (Spec) and the food inspector (Automated Tests & Review Gates)**. Turn off the inspector, and robots flood customers with burnt cookies 5× faster.

DORA's 2025 research confirmed this exact pattern: **AI acts as an amplifier**—it magnifies the strengths of disciplined delivery pipelines and the dysfunctions of weak ones.

---

## How It Works

### Interactive Simulator: Human SDLC vs. Agentic Factory Race

<iframe src="assets/visuals/dora-human-vs-agentic.html" class="interactive-frame" height="395" title="Human SDLC vs Agentic Software Factory DORA Simulator" loading="lazy"></iframe>

> *Tip: Viewing on GitHub.com? Open the [interactive Learning Hub site](https://ishdbt.github.io/software_engineering/#/ai-and-agentic-dev/dora-metrics-for-agentic-sdlc) to toggle between **Unchecked Agents** and **Guardrailed Factory** live.*

### Where the Bottleneck Moves

```mermaid
flowchart LR
    subgraph HUMAN ["Traditional Human SDLC"]
        H1["Human Coding (Slow)"] --> H2["Manual PR Review (Queue)"] --> H3["Deploy to Prod"]
    end

    subgraph AGENTIC ["Guardrailed Agentic Software Factory"]
        A1["Approved Spec (Gate 1)"] --> A2["AI Agents (5x Fast)"] --> A3["Auto-QA + Independent DoD + 3-Try Breaker"] --> A4["Deploy to Prod"]
    end
```

---

## Key Concepts: Human SDLC vs. Agentic SDLC (All 5 DORA Metrics)

| DORA Metric | Traditional Human SDLC | Agentic Software Factory SDLC | What Changes & Why It Matters |
| :--- | :--- | :--- | :--- |
| **Deployment Frequency** *(Throughput)* | Limited by human typing & sprint batches | **Much higher** — agents open PRs continuously | Measure **verified** deploys, not raw PR volume (avoid "PR spam") |
| **Change Lead Time** *(Throughput)* | Bottleneck = **coding + waiting for PR review** | Bottleneck = **spec clarity + CI/CD & approval gates** | Measure from **Approved Spec → Prod**, not just Commit → Prod |
| **Failed Deploy Recovery Time** *(Throughput)* | Humans dig through logs & write hotfixes | **Minutes** — agents triage logs, bisect commits & prep rollbacks | Agents excel at incident triage + automated rollback drafting |
| **Change Fail Rate** *(Instability)* | Bugs from human typos or missed edge cases | **Drops ONLY with guardrails**; spikes without independent checks | Never let the coding agent grade its own work (**Separation of Duties**) |
| **Deployment Rework Rate** *(Instability — 5th Metric)* | Usually moderate | **The #1 Agentic Alarm Bell** | Exposes the **"AI Velocity Illusion"**: fast merges forcing unplanned bug-fix deploys |

---

## Applying DORA to Your Agentic Factory (Architect's Cheat Sheet)

How the guardrails in [Building an Agentic Software Factory](./agentic-software-factory.md) map directly to DORA's **2025 AI Capabilities Model**:

1. **Enforce Small Batches (`Track S` vs. `Track L`):** Small, diff-scoped PRs keep human approval fast (low **Lead Time**) and rollbacks painless (low **Recovery Time**).
2. **Separation of Duties (`dev` ≠ `dod-reviewer` ≠ `security-rules`):** Independent verification stops hallucinated code from inflating **Change Fail Rate**.
3. **Hard 3-Attempt Circuit Breaker:** Bounds runaway agent fix-loops before they burn tokens or leak unstable code into production (**Rework Rate**).
4. **Pair DORA with 3 Agentic Companion Metrics:**
   - **First-Pass Gate Rate:** % of agent PRs passing CI + DoD review on Attempt 1 (measures *spec quality*).
   - **Circuit-Breaker / Human-Escalation Rate:** How often agents get stuck and require human rescue.
   - **Cost per Verified Deploy:** Token + CI compute cost per *clean* production release (not per raw line of code).

---

## Trade-offs & Gotchas

- **Pros:**
  - Proves objectively whether your Agentic Factory delivers real production reliability—not just more generated code.
  - Pinpoints whether slowdowns are caused by vague specs, slow CI suites, or overloaded human approvers.
- **Cons / Pitfalls:**
  - **The AI Velocity Illusion:** Tracking only Throughput (PRs merged / Deployment Frequency) while ignoring **Rework Rate** hides waves of subtle production bugs.
  - **Approval Fatigue:** If agents flood humans with giant PRs, reviewers rubber-stamp them—turning a Guardrailed Factory into an Unchecked one.
- **When to use / avoid:**
  - **Use** across every agentic domain/repo to tune batch size, test coverage, and approval gates.
  - **Avoid** measuring "lines of AI code generated" or "prompt acceptance rate" as productivity KPIs.

---

## Quick Intuition Check

> **Scenario:** Your Agentic Software Factory achieves **Elite Deployment Frequency (15/day)** and **1% Change Fail Rate**, *but* **Change Lead Time jumps from 2 hours to 4 days** even though agents write the code in 3 minutes. Where did the bottleneck just move?

<details>
<summary>Reveal Answer</summary>

The bottleneck moved to **human approval / PR review queues (or slow CI/CD gates)**. Agents are generating code far faster than humans can review and approve it—causing PRs to pile up waiting at Gate 2. Fix it by shrinking batch sizes, automating deterministic checks (tests, lint, STRIDE, A11y), and scoping human review to high-risk decisions.

</details>

---

## Key Takeaways

1. **AI is an amplifier:** Without automated tests, small batches, and independent review, agents accelerate *instability* as fast as they accelerate code.
2. **Deployment Rework Rate is your #1 safety signal** in an Agentic SDLC.
3. **Combine DORA (delivery outcomes) + Agentic Companion Metrics** (First-Pass Gate Rate, Escalation Rate, Cost per Verified Deploy) for the complete picture.

---

## References

- **DORA 2025 Flagship Report:** [State of AI-assisted Software Development 2025](https://dora.dev/dora-report-2025/) ([PDF](https://services.google.com/fh/files/misc/2025_state_of_ai_assisted_software_development.pdf)) — DORA / Google Cloud (Sept 2025)
- **DORA AI Capabilities Model:** [DORA AI Capabilities Model Report](https://dora.dev/ai/capabilities-model/report/) — DORA / Google Cloud (Nov 2025)
- **Agentic SDLC Metrics Paper:** [AI-driven Software Development: A Pragmatic Path to Agentic Software Engineering](https://arxiv.org/html/2606.15283v1) — arXiv:2606.15283 (June 2026)
- **Foundational Book:** Nicole Forsgren, Jez Humble, and Gene Kim (2018) — *Accelerate: The Science of Lean Software and DevOps* (IT Revolution)
- **Related Note:** [Domain DORA Metrics & Performance Matrix](../software-engineering/dora-metrics-matrix.md)
