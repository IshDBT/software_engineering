---
title: "Product Metrics: DAU/MAU, Retention & Conversion Funnels"
date: 2026-12-30
updated: 2026-12-30
category: software-engineering
tags: [product-metrics, analytics, retention, conversion-funnels, dau-mau, telemetry]
status: evergreen
---

# Product Metrics: DAU/MAU, Retention & Conversion Funnels

> **TL;DR:** Vanity metrics like total sign-ups or page views hide whether a product actually delivers value. **Conversion funnels** show where users drop off, **cohort retention** proves whether they come back, and **Daily Active Users / Monthly Active Users (DAU/MAU)** measures whether the product has become a recurring habit.

## The 30-Second Mental Model: A Neighborhood Coffee Shop

**The Problem:** Counting total sign-ups or raw traffic hides whether your product works—you can spend millions on ads to fill a store while customers walk right back out the door.

**The Core Idea:** Product metrics measure three distinct physical flows in a neighborhood coffee shop:

1. **Conversion Funnel:** Out of 100 people walking past the window, how many step inside, order, and pay—and *which exact step* loses them?
2. **Retention:** Out of 100 first-time Monday customers (a **cohort**), how many still return 7 or 30 days later?
3. **Daily Active Users / Monthly Active Users (DAU/MAU):** Out of all unique customers who visit at least once this month, what share shows up on an average day?

---

## Watch It Work

Toggle between **Healthy Habit**, **Leaky Bucket**, and **Broken Checkout** to see how a funnel bottleneck or collapsing retention immediately reshapes the other metrics:

<iframe src="assets/visuals/product-metrics-simulator.html" class="interactive-frame" height="365" title="Interactive Product Metrics Simulator" loading="lazy"></iframe>

> *Tip: Viewing on GitHub.com? Open the [interactive Learning Hub site](https://ishdbt.github.io/software_engineering/#/software-engineering/product-metrics-dau-mau-retention-funnels) to interact with the live simulation above.*

```mermaid
flowchart LR
    V["Visit (100%)"] --> S["Sign Up"]
    S --> A["Activate (Core Value)"]
    A --> P["Pay / Convert"]
    A -->|"Track Monday Cohort"| R["Cohort Retention (D1 / D7 / D30)"]
    R -->|"Flattens > 0% (PMF)"| D["Stickiness (DAU / MAU)"]
```

---

## Mental Model → Real Engineering Map

| In Our Coffee Shop Model | Real Engineering / Product Term | What It Actually Measures (1 Line) |
| :--- | :--- | :--- |
| Walk-by → Enter → Order → Pay | **Conversion Funnel** | Sequential step-by-step completion rates (e.g., `Visit → Sign Up → Activate → Pay`) to pinpoint drop-off friction. |
| Monday's 100 first-time buyers | **Cohort** | A group of users who share a starting event (e.g., signed up in Week 12) tracked separately over time. |
| % of Monday's group back on Day 30 | **Cohort Retention (`D1`, `D7`, `D30`)** | Share of a cohort still performing a core value action *N* days after signup; a flattening curve signals **Product-Market Fit (PMF)**. |
| Daily regulars ÷ Monthly visitors | **Stickiness (`DAU/MAU`)** | `DAU / MAU` (0%–100%); multiplying by 30 approximates average active days per user per month. |
| "Bought a coffee" vs. "Used Wi-Fi" | **Active User Definition** | The exact telemetry event (e.g., `message_sent`, not just `app_opened`) that qualifies a user as truly active. |

---

## Architect's Cheat Sheet (Trade-offs & Pitfalls)

### When to Use vs. Avoid `DAU/MAU`
- **Use `DAU/MAU` for daily-habit products:** Messaging, social feeds, and workplace chat (WhatsApp, Slack, Discord) where 50%+ stickiness (~15+ days/month) signals a strong daily loop.
- **Avoid `DAU/MAU` for low-frequency products:** Marketplaces, travel booking, or tax software (Airbnb, TurboTax, recruiting platforms) naturally have low daily usage—use **Weekly Active Users / Monthly Active Users (WAU/MAU)** or annual repeat-booking retention instead.

### Common Analytical & Data-Engineering Traps
- **Blended totals hide churn:** A viral marketing campaign can double `MAU` while masking a dying product. Always segment retention by **signup cohort** and inspect the **Power User Curve** (distribution of active days per month, also called **L-ness**, e.g., `L5+/7`) so averages don't hide a polarized user base.
- **Identity stitching gaps:** Conversion funnels silently break if anonymous `device_id` events before signup aren't linked to `user_id` after login.
- **Passive noise & bot inflation:** Aggressive push notifications or counting background Application Programming Interface (API) pings artificially inflates `DAU` without delivering user value.
- **Late-arriving mobile events:** Offline mobile clients flush telemetry batches hours or days late, causing `D1` retention to shift retroactively unless your analytics pipeline handles late-arriving data cleanly.

---

## Original Papers & Authoritative References

1. **Kerry Rodden, Hilary Hutchinson, and Xin Fu (Google Research, CHI 2010)** — [*Measuring the User Experience on a Large Scale: User-Centered Metrics for Web Applications*](https://research.google/pubs/measuring-the-user-experience-on-a-large-scale-user-centered-metrics-for-web-applications/) ([PDF](https://static.googleusercontent.com/media/research.google.com/en//pubs/archive/36299.pdf)) — Introduced Google's **HEART** framework (Happiness, Engagement, Adoption, Retention, Task Success) for tying User Experience (UX) goals to measurable behavioral signals.
2. **Dave McClure (Ignite Seattle, 2007)** — [*Startup Metrics for Pirates: AARRR!*](https://www.youtube.com/watch?v=irjgfW0BIrw) — Popularized the canonical five-stage conversion funnel: **Acquisition, Activation, Retention, Referral, Revenue**.
3. **Sequoia Capital Data Science Team (2018)** — [*Measuring Product Health*](https://articles.sequoiacap.com/measuring-product-health) & [*Retention*](https://articles.sequoiacap.com/retention) — Industry-standard handbook on cohort retention curves, L-ness distributions, and separating the "new user effect" from core engagement.
4. **Andrew Chen (2018)** — [*DAU/MAU is an important metric to measure engagement, but here's where it fails*](https://andrewchen.com/dau-mau-is-an-important-metric-but-heres-where-it-fails/) & [*The Power User Curve*](https://andrewchen.com/power-user-curve/) — Explains why `DAU/MAU` breaks down for non-daily Software as a Service (SaaS) and marketplace products and how to diagnose engagement distributions instead.

---

## Quick Intuition Check

**Scenario:** Your team launches a viral campaign that brings in 50,000 new users in a single week. Suddenly, your `DAU/MAU` ratio **drops** from `45%` to `22%`, even though your existing users haven't changed their habits at all. **Why did `DAU/MAU` fall—and which metric should you check first to see if the product is actually broken?**

<details>
<summary>Show Answer</summary>

A sudden spike of new sign-ups immediately inflates the **denominator (`MAU`)**, while most curious first-time visitors only show up for 1–2 days (barely moving average `DAU`). This is the classic **"new user dilution effect."** To check if the product is actually healthy, inspect **cohort retention (`D1`/`D7`)** for the new cohort separately and check **existing-user (`14+ days old`) stickiness**—if existing users are steady, the core product isn't broken.

</details>
