---
title: "Domain DORA Metrics & Performance Matrix"
date: 2026-12-20
updated: 2026-12-20
category: software-engineering
tags: [dora-metrics, devops, ci-cd, devex, delivery-performance]
status: evergreen
---

# Domain DORA Metrics & Performance Matrix

> **TL;DR:** DORA (DevOps Research and Assessment) measures software delivery health across **5 metrics** split into **Throughput (speed)** and **Instability (quality/risk)**—proving empirically that speed and stability improve *together*, not as a trade-off.

## Context / Problem

Engineering teams often argue *"shipping faster will break more things."* Without objective delivery metrics, organizations fall back on vanity metrics (lines of code, story points, utilization) that reward the wrong behaviors.

**ELI12 Analogy — The Pizza Shop:**  
Imagine a busy pizza shop (your software domain). If you pile up giant orders and bake once a month, ovens jam, pizzas burn, and fixing a burnt batch stops the whole kitchen. **Elite shops bake small slices constantly**—fast to deliver, rare to burn, and instant to swap if something goes wrong.

---

## Key Concepts

DORA started as the **"Four Keys"** (2014) and evolved into **5 metrics** (2024), grouped into two axes:

### 1. Throughput (Speed)
- **Deployment Frequency:** How often a domain ships code to production (proxy for small batch sizes).
- **Change Lead Time:** How long a change takes from code commit to running live in production.
- **Failed Deployment Recovery Time** *(renamed from MTTR in 2023)*: How fast service is restored after a *deployment-caused* failure (excluding external outages like a data-center failure).

### 2. Instability (Quality & Risk)
- **Change Fail Rate:** Percentage of deployments that cause an outage, rollback, or hotfix.
- **Deployment Rework Rate** *(5th metric, added in 2024)*: Percentage of deployments that are *unplanned* bug-fix emergencies triggered by production incidents.

---

## How It Works

### Interactive Simulator (Pizza Shop Pipeline)

<iframe src="assets/visuals/dora-pizza-simulator.html" class="interactive-frame" height="365" title="Interactive DORA Metrics Simulator" loading="lazy"></iframe>

> *Tip: Viewing on GitHub.com? Open the [interactive Learning Hub site](https://ishdbt.github.io/software_engineering/#/software-engineering/dora-metrics-matrix) to play with the live animation above.*

```mermaid
flowchart LR
    K["Kitchen (Code Commit)"] -->|"Change Lead Time"| O["CI/CD Oven (Small Batches)"]
    O -->|"Deployment Frequency"| U["Users (Production)"]
    U -->|"Change Fail Rate (%)"| B["Bad Deploy!"]
    B -->|"Failed Deployment Recovery Time"| F["Quick Rollback / Fix"]
    F -->|"Deployment Rework Rate (%)"| O
```

### Analogy → Engineering Map

| Pizza Shop Story | Real DORA Metric | Axis | What It Measures |
| :--- | :--- | :--- | :--- |
| How often pizzas leave the shop | **Deployment Frequency** | Throughput | Release cadence to production |
| Dough → customer's front door | **Change Lead Time** | Throughput | Commit → live in production |
| How fast you swap a burnt pizza | **Failed Deployment Recovery Time** | Throughput | Time to recover from a bad deploy |
| % of pizzas that arrive burnt | **Change Fail Rate** | Instability | % of deploys needing immediate fix |
| % of orders that are emergency remakes | **Deployment Rework Rate** | Instability | % of unplanned incident-driven deploys |

### The 4-Tier DORA Performance Matrix *(2024 Benchmarks)*

| Performance Tier | Deploy Frequency | Change Lead Time | Recovery Time | Change Fail Rate |
| :--- | :--- | :--- | :--- | :--- |
| **Elite** | On-demand (multiple/day) | < 1 day | < 1 hour | ~5% |
| **High** | Daily – Weekly | 1 day – 1 week | < 1 day | 10–15% |
| **Medium** | Weekly – Monthly | 1 week – 1 month | 1 day – 1 week | 15–30% |
| **Low** | Monthly – Every 6 mo | 1 – 6 months | 1 week – 1 month | 40–60% |

### Why Measure at the **Domain** Level?

In multi-team organizations, DORA works best when scoped to a **business domain or value stream** (e.g., *Payments*, *Checkout*, *Search*) rather than individual engineers:
- Software delivery is a **system property** (architecture, CI/CD, testing, review culture), not an individual score.
- Each domain should be compared against **its own historical trend**, not pitted against domains with totally different risk or regulatory constraints.

---

## Trade-offs & Gotchas

- **Pros:**
  - Evidence-backed predictors of organizational performance (profitability, reliability, lower burnout).
  - Balances speed and stability so teams cannot optimize one blindly.
  - Exposes hidden pipeline bottlenecks (e.g., fast coding + slow deploys = manual QA or CAB approval bottleneck).
- **Cons / Pitfalls:**
  - **Goodhart's Law:** *"When a measure becomes a target, it ceases to be a good measure."* Setting deployment quotas leads to meaningless micro-commits.
  - **AI Velocity Illusion:** AI coding tools can boost Deployment Frequency while silently inflating **Deployment Rework Rate** if automated testing lags behind.
  - **Incomplete Picture:** DORA measures *delivery*, not developer well-being or product impact (pair with **SPACE** or SLOs for the full picture).
- **When to use / avoid:**
  - **Use** to diagnose delivery bottlenecks per domain/team and track improvement over time.
  - **Avoid** using DORA for individual performance reviews or cross-domain leaderboards.

---

## Quick Intuition Check

> **Scenario:** A team adopts an AI coding assistant. Their **Deployment Frequency doubles**, **Change Lead Time drops by 50%**, and **Change Fail Rate stays at 5%**—but their **Deployment Rework Rate jumps from 8% to 35%**. What's happening?

<details>
<summary>Reveal Answer</summary>

Their deployments aren't crashing immediately on release (so Change Fail Rate looks fine), **but subtle bugs are slipping into production** and forcing a wave of unplanned follow-up bug-fix deployments. Without tracking **Deployment Rework Rate**, the team would mistakenly think AI doubled their true productivity.

</details>

---

## Key Takeaways

1. **Speed and stability are not trade-offs**—small, automated batches improve *both* Throughput and Stability.
2. **Always read all 5 metrics together** (Throughput + Instability) so fast shipping doesn't hide unplanned rework.
3. **Measure per domain/team over time**, never per individual developer.

---

## References

- **Foundational Book:** Nicole Forsgren, Jez Humble, and Gene Kim (2018) — *Accelerate: The Science of Lean Software and DevOps* (IT Revolution)
- **Official Metrics History:** [A history of DORA's software delivery metrics](https://dora.dev/insights/dora-metrics-history/) (DORA / Google Cloud)
- **2024 Benchmark Report:** [Accelerate State of DevOps Report 2024 (PDF)](https://services.google.com/fh/files/misc/2024_final_dora_report.pdf) (DORA / Google Cloud)
- **Open-Source Tooling:** [DORA Resources](https://dora.dev/resources/) (Apache DevLake, OpenDORA)
