---
title: "Building an Agentic Software Factory: End-to-End Spec-to-Production Delivery"
date: 2026-12-21
updated: 2026-12-21
category: ai-and-agentic-dev
tags: [agentic-sdlc, software-factory, multi-agent, governance, ci-cd, dora-metrics, stride]
status: evergreen
---

# Building an Agentic Software Factory: End-to-End Spec-to-Production Delivery

> **TL;DR:** An **Agentic Software Factory** turns ad-hoc AI coding into a repeatable, spec-to-production delivery system using **version-controlled contracts** (`AGENTS.md` + executable SDLC skills), **Separation of Duties** across specialized subagents, **two mandatory human Approval Gates**, a **3-Attempt Circuit Breaker**, and **deterministic CI/CD + DORA proof**.

> **Project:** **TogCraft** (Cross-platform Flutter + Firebase photography app & Web Admin Portal)  
> **Stack:** Flutter / Dart 3, Riverpod, Firebase (Auth, Firestore, Storage, Hosting), GitHub Actions  
> **Track Record:** 7+ full end-to-end features shipped through this factory—including offline ephemeris, passwordless auth, Gear Locker overhaul, Photography Academy & CMS Challenges, Web Admin Portal & Subscription Feature Gating (PR #44), Multi-Environment Flavors + DORA CI/CD (PR #53), and a full Material 3 rebrand & domain migration (PR #59).

---

## 1. Philosophy: Treating AI Agents Like a Disciplined Engineering Org

Most ad-hoc AI coding fails at scale for three predictable reasons: **vague prompts**, **unbounded autonomy**, and **self-grading**.

**Mental Model — The Custom House Construction Site:**  
Imagine hiring one person to design your house, build the walls, install the security locks, *and* sign off on their own safety inspection—you'd end up with unlocked doors and crooked rooms. Instead, a real construction site makes the **owner sign the blueprints first (Gate 1)**, puts a **separate locksmith on the doors (Separation of Duties)**, brings in **independent city inspectors (QA, Accessibility, DoD)**, and hits an **emergency stop if a repair fails 3 times (Circuit Breaker)**.

| Construction Site Story | Real Factory Component | What It Actually Enforces |
| :--- | :--- | :--- |
| Building Codes & Safety Manual | **`AGENTS.md` & `SKILL.md`** | Non-negotiable architecture, design system, security, and 7-phase SDLC contracts in git |
| Owner Signs Blueprints First | **Approval Gate 1 (Spec & DoD)** | Locks requirements, out-of-scope boundaries, and security invariants *before* coding |
| Builder ≠ Locksmith | **`flutter-developer` ≠ `firestore-rules-author`** | App coder is strictly forbidden from editing `firestore.rules` |
| Independent City Inspectors | **`qa-engineer`, `flutter_a11y_agent`, `dod-reviewer`** | Diff-scoped, read-only / test-only verification; no agent grades its own work |
| Emergency Stop Button | **3-Attempt Circuit Breaker** | Stops runaway fix loops at 3 tries, labels `status:blocked`, and escalates to Human |
| Final Walkthrough for Keys | **Approval Gate 2 + Trunk CI/CD** | Human approves DoD report & dry-run before squash-merge → `dev` → `prod` + DORA |

To solve this, I designed and built an **Agentic Software Factory** directly inside the repository. Instead of asking a single general-purpose AI prompt to "build a feature," the factory encodes engineering standards, security guardrails, and the delivery lifecycle into version-controlled contracts:

- **Constitutional Rules (`AGENTS.md`):** Non-negotiable architecture, design system, security, CLI, and environment-safety rules loaded into every session.
- **Executable Delivery Playbook (`.agents/skills/feature-delivery-lifecycle/SKILL.md`):** A structured 7-phase SDLC skill with modular templates for specs, GitHub issues, and subagent prompts.
- **Separation of Duties:** Specialized subagents own distinct responsibilities (Research, Design, App Development, Security Rules, QA, Accessibility, and Independent DoD Review). The agent that writes application code is **forbidden** from editing `firestore.rules` and cannot approve its own Definition of Done.
- **Human-in-the-Loop Governance:** Two mandatory human Approval Gates (before coding and before merge/deploy) plus a hard **3-Attempt Circuit Breaker** on every automated retry loop.
- **Automated Proof to Production:** Every PR passes deterministic CI checks, Firebase Security Rules emulator tests, secret scanning, an AI STRIDE security reviewer, continuous `dev` deployment, gated `prod` promotion, and automated DORA metrics.

---

## 2. End-to-End Factory Architecture (Prompt to Production)

### Interactive Simulator: Watch the Factory Execute Live

Toggle between **Track L (Full 7-Phase)** and **Track S (≤ 3 files)**, or inject defects and trip the **3-Attempt Circuit Breaker** to see how every gate and subagent responds:

<iframe src="assets/visuals/agentic-factory-simulator.html" class="interactive-frame" height="410" title="Agentic Software Factory Interactive Lifecycle Simulator" loading="lazy"></iframe>

> *Tip: Viewing on GitHub.com? Open the [interactive Learning Hub site](https://ishdbt.github.io/software_engineering/#/ai-and-agentic-dev/agentic-software-factory) to run the live factory simulator above.*

### Complete Workflow Diagram (Track S & Track L)

The factory begins by sizing the work into **Track S** (Fast Track for `<= 3` files, bug fixes, or UI polish with no schema/architecture changes) or **Track L** (Full 7-Phase Lifecycle for new features, schema/rules changes, or multi-screen work).

```mermaid
flowchart TD
    U(["Human Feature Request / Bug"]) --> T{"Track Selection"}

    %% Track S
    T -->|"Track S: <= 3 files, no schema/arch change"| TS1["1 GitHub Issue + Branch fix/slug"]
    TS1 --> TS2["Implement + Regression Test + Diff-Scoped A11y"]
    TS2 --> TS3["PR with 6/6 STRIDE Pre-Check"]
    TS3 --> G2

    %% Track L
    T -->|"Track L: Feature / Schema / Multi-Screen"| P1["Phase 1: Research & Spec<br/>(docs/specs/slug.md + ACs + DoD)"]
    P1 --> G1{"🛑 APPROVAL GATE 1<br/>Human approves Spec & DoD"}
    G1 -->|"Revisions requested"| P1
    G1 -->|"Approved"| P2["Phase 2: GitHub Issues<br/>Epic + Design, Dev, QA, DoD Sub-Tickets"]

    P2 --> P3["Phase 3: Feature Designer<br/>docs/specs/slug-design.md"]
    P3 --> P4_SPLIT["Phase 4: Parallel Implementation<br/>Branch feat/slug"]

    P4_SPLIT --> DEV["flutter-developer<br/>App Code, Tests, Docs/ADRs"]
    P4_SPLIT --> RULES["firestore-rules-author<br/>firestore.rules ONLY"]
    DEV --> PR["Single PR to main<br/>Closes all sub-tickets + 6/6 STRIDE"]
    RULES --> PR

    PR --> P5_SPLIT["Phase 5: Parallel Diff-Scoped Verification"]
    P5_SPLIT --> QA["qa-engineer (flash)<br/>Tests, 320x640 Overflow, Edge Cases"]
    P5_SPLIT --> A11Y["flutter_a11y_agent (flash)<br/>WCAG AA Contrast, Touch Targets, Semantics"]

    QA --> P6["Phase 6: Independent DoD & STRIDE Review<br/>dod-reviewer (read-only)"]
    A11Y --> P6

    P6 -->|"Defects / Gaps Found"| BUG["Log type:bug Ticket -> Fix -> Re-Verify"]
    BUG --> CB{"Circuit Breaker:<br/>Attempts <= 3?"}
    CB -->|"Yes"| P6
    CB -->|"No (> 3 attempts)"| ESC(["⚠️ STOP: Label status:blocked<br/>Escalate to Human"])

    P6 -->|"100% DoD PASS & 0 Open Bugs"| G2{"🛑 APPROVAL GATE 2<br/>Human approves DoD Report & Deploy Plan"}
    G2 -->|"Approved"| P7["Phase 7: Squash & Merge to main"]

    P7 --> CI["CI/CD: Auto-Deploy dev (togcraft-dev)"]
    CI --> PROMO{"Verify dev + Tag vX.Y.Z<br/>+ GitHub 'production' Approval"}
    PROMO --> PROD["Deploy prod (togcraft-prod)<br/>+ GitHub Release + DORA Metrics"]
```

---

## 3. Multi-Agent Roster, Isolation & Token Economics

Rather than running one monolithic context window that degrades over time, the orchestrator delegates to specialized subagents with strict **tool permissions**, **model tiering**, and **diff-scoped context**:

```mermaid
flowchart LR
    ORCH["Orchestrator Agent<br/>(Lifecycle, Tickets, Gates)"]

    subgraph BUILD ["Deep Reasoning Tier (inherit model)"]
        DES["feature-designer<br/>Write: Design Docs Only"]
        DEV["flutter-developer<br/>Write: App + Tests<br/>Blocked: firestore.rules"]
        SEC["firestore-rules-author<br/>Write: firestore.rules Only"]
        DOD["dod-reviewer<br/>Read-Only Auditor<br/>DoD + 6/6 STRIDE"]
    end

    subgraph VERIFY ["Fast Scanning & Verification Tier (flash model)"]
        RES["research<br/>Read-Only Codebase Map"]
        QA["qa-engineer<br/>Diff-Scoped Tests & 320x640"]
        A11Y["flutter_a11y_agent<br/>Diff-Scoped WCAG AA Audit"]
    end

    ORCH --> RES
    ORCH --> DES
    ORCH --> DEV
    ORCH --> SEC
    ORCH --> QA
    ORCH --> A11Y
    ORCH --> DOD
```

| Role | Model Tier | Write Access | Key Guardrail / Responsibility |
| :--- | :--- | :--- | :--- |
| **`research`** | `flash` | Read-only | Maps affected `lib/features/`, providers, ADRs, and Firebase impact before drafting the spec. |
| **`feature-designer`** | `inherit` | Docs only | Produces `docs/specs/<slug>-design.md` (states, widget tree, Riverpod contracts, schema plan). Never writes app code. |
| **`flutter-developer`** | `inherit` | App & Tests | Implements feature, `320×640` narrow-screen widget tests, and updates `README.md` / `docs/adr/`. **Strictly forbidden from editing `firestore.rules`.** |
| **`firestore-rules-author`** | `inherit` | `firestore.rules` | Specialist security rules agent running **in parallel** with `flutter-developer` so access control is authored cleanly and independently. |
| **`qa-engineer`** | `flash` | Tests only | Receives only `git diff main...HEAD --name-only`. Verifies every Acceptance Criterion, offline/error states, and adds missing regression tests. |
| **`flutter_a11y_agent`** | `flash` | Read-only | Runs **in parallel** with QA (never nested inside QA) on changed UI files only. Enforces WCAG AA contrast, `>= 48dp` touch targets, `Semantics`, and `2.0x` text scaling. |
| **`dod-reviewer`** | `inherit` | Read-only | Independent Principal Engineer / Security Auditor. Audits git diff, test output, rules, ADRs, and 6/6 STRIDE checks. Emits `DOD_PASSED` or structured `P0/P1/P2` bug list. |

**Why this scales cleanly:**
- **Tool Hygiene:** Worker subagents run with unused MCP and subagent tools disabled, keeping context lean.
- **Diff-Scoped Auditing:** QA, Accessibility, and DoD reviewers inspect `git diff main...HEAD --name-only` instead of re-scanning the entire repo.
- **Context Hygiene:** The workflow explicitly resets/compacts context between Epics so every new feature starts clean.

---

## 4. Steering & Governance: How I Keep the Agent Aligned

### A. Two Mandatory Human Approval Gates
1. **Approval Gate 1 (Spec & DoD Sign-Off):** After codebase research, the agent writes `docs/specs/<slug>.md` with Functional Requirements, Non-Functional Requirements, explicit Out-of-Scope boundaries, Given/When/Then Acceptance Criteria, and a 15+ item Definition of Done. **No GitHub issues, branches, or code are created until I approve Gate 1.** Catching a flawed data model or missing security constraint in a 2-page Markdown spec takes 2 minutes instead of refactoring 20 files later.
2. **Approval Gate 2 (Release Sign-Off):** Before merging or deploying, the agent presents the Epic link, PR link, item-by-item DoD verification report, resolved bug tickets, and exact Firebase deployment plan. **No merge to `main` or deployment happens without explicit approval.**

### B. The 3-Attempt Circuit Breaker
Autonomous fix loops are powerful—until an agent gets stuck thrashing on a flaky test or a misunderstood requirement. Every loop in the factory (analyze/test fixes, DoD bug-fix cycles, CI/STRIDE fixes) enforces a strict **3-Attempt Circuit Breaker**:

```mermaid
stateDiagram-v2
    [*] --> Attempt1: Defect / Test Failure
    Attempt1 --> Verified: Fix Passes
    Attempt1 --> Attempt2: Still Failing (1/3)
    Attempt2 --> Verified: Fix Passes
    Attempt2 --> Attempt3: Still Failing (2/3)
    Attempt3 --> Verified: Fix Passes
    Attempt3 --> CircuitTripped: Still Failing (3/3)
    CircuitTripped --> HumanReview: Label status#58;blocked<br/>Report all 3 attempts & root cause
    HumanReview --> Attempt1: Human guidance resets counter
    Verified --> [*]
```

---

## 5. Concrete Example Built Agentically: Web Admin Portal & Subscription-Tier Feature Gating (Epic #39 / PR #44)

To make this concrete, here is how a complex, full-stack feature moved through the factory from a short instruction to production.

### 1. The Specification I Wrote & Approved (`docs/specs/admin-feature-gating.md`)
**Problem:** The app had a single hardcoded compile-time feature flag, a visual-only `isPro` badge that did not enforce access, and no Admin Portal—meaning every rollout or pricing change required a new app release.

**What the Spec Locked Down Before Any Code Was Written:**
- **11 Functional Requirements (`FR-1` to `FR-11`):**
  - Firestore schemas for `app_features/{featureKey}` (global kill switch + `enabledForAll` + tier allowlist), `pricing_plans/{tierId}` (`free` / `pro` / `max`), and `users/{uid}` entitlement metadata.
  - Strict anti-privilege-escalation `firestore.rules` so users could edit their own profile (`displayName`, `bio`) while being **cryptographically blocked** from creating or mutating `subscriptionTier`, `subscriptionStatus`, `accountStatus`, or `adminNotes`.
  - A hosted **Web Admin Portal (`/admin`)** gated by Firebase custom claims (`claims.admin === true`) supporting CRUD for Features, Pricing Plans, Users, Academy Courses/Lessons, and Community Challenges/Moderation.
  - Offline-first Flutter entitlement evaluation (`SharedPreferences` cache + bundled defaults + live Firestore snapshots) and an in-app Pricing & Upgrade flow.
- **Explicit Out of Scope:** Payment gateway webhooks (Stripe/RevenueCat) deferred to a future iteration so scope stayed tight.
- **Test-Ready Acceptance Criteria (Given/When/Then)** and a **15-item Definition of Done** covering architecture, `320×640` overflow tests, WCAG AA accessibility, `test/firebase/rules.test.mjs`, STRIDE 6/6, and a new Architecture Decision Record (`docs/adr/0004-admin-portal-feature-gating-and-pricing.md`).

### 2. How I Steered the Agent (Execution Sequence for Epic #39 / PR #44)

```mermaid
sequenceDiagram
    actor Human as Human Architect
    participant Orch as Orchestrator
    participant Des as feature-designer
    participant Dev as flutter-developer
    participant Sec as firestore-rules-author
    participant Ver as qa-engineer + a11y (flash)
    participant DoD as dod-reviewer (read-only)

    Human->>Orch: Feature request (Admin Portal + Feature Gating)
    Orch->>Human: Gate 1: Present docs/specs/admin-feature-gating.md
    Human-->>Orch: Steer FR-4 (block client self-upgrade to max) & Approve Gate 1
    Orch->>Des: Phase 3: Produce widget tree, Riverpod & schema design
    Des-->>Orch: docs/specs/admin-feature-gating-design.md

    par Phase 4: Parallel Implementation (Separation of Duties)
        Orch->>Dev: Build entitlements/, /admin, seeds, tests & ADR-0004
    and
        Orch->>Sec: Author field-level immutability in firestore.rules
    end
    Dev-->>Orch: App + tests ready
    Sec-->>Orch: firestore.rules ready

    Orch->>Ver: Phase 5: Parallel diff-scoped QA + WCAG AA A11y on PR #44
    Ver-->>Orch: Regression tests + A11y report
    Orch->>DoD: Phase 6: Independent 15-item DoD + 6/6 STRIDE audit
    DoD-->>Orch: DOD_PASSED (0 open type:bug tickets)
    Orch->>Human: Gate 2: DoD Sign-Off Report + dry-run deploy output
    Human-->>Orch: Approve squash-merge of PR #44
```

1. **Gate 1 Steering:** During spec review, I caught and enforced the critical security invariant on `users/{uid}`: the existing rule allowed `write: if isOwner(userId)`, which would have let any client self-upgrade to `max`. Adding explicit field-level immutability rules into `FR-4` before coding prevented a P0 Elevation of Privilege vulnerability.
2. **Design Before Code (Phase 3):** `feature-designer` produced `docs/specs/admin-feature-gating-design.md` mapping every widget state (loading, empty, offline, error, populated), reusing shared primitives (`AppBottomSheet`, `AppFilterChipStrip`, `AppActionCard`), and defining the exact Riverpod provider graph.
3. **Parallel Specialist Execution (Phase 4):** `firestore-rules-author` authored `firestore.rules` in parallel while `flutter-developer` built `lib/features/entitlements/`, `hosting/public/admin/`, idempotent seed scripts (`scripts/seed_features_and_pricing.mjs`, `scripts/set_admin_claim.mjs`), tests, and `ADR-0004`.
4. **Parallel Verification & Bug-Fix Loop (Phases 5–6):** `qa-engineer` and `flutter_a11y_agent` ran in parallel against the PR diff, followed by `dod-reviewer` auditing every DoD checkbox and all 6 STRIDE categories. Any findings were logged as `type:bug` issues linked to Epic `#39`, fixed on `feat/admin-feature-gating`, and re-verified until `DOD_PASSED` with 0 open bugs.
5. **Gate 2 Steering:** I reviewed the final DoD Sign-Off Report and dry-run deploy output before approving the squash-merge of PR `#44`.

### 3. How I Proved the Result (6-Layer Deterministic Verification Funnel)

Proof was never "the agent said it works." Every layer produced deterministic, inspectable artifacts before Gate 2:

```mermaid
flowchart LR
    L1["1. Static Quality<br/>flutter analyze (0 err)<br/>dart format clean"]
    L2["2. App & UI Tests<br/>flutter test<br/>320x640 layout tests"]
    L3["3. Rules Emulator<br/>rules.test.mjs<br/>Blocks self-upgrade"]
    L4["4. A11y Audit<br/>flutter_a11y_agent<br/>0 Crit / 0 High WCAG AA"]
    L5["5. Security Gates<br/>Gitleaks full scan<br/>stride_agent.py (6/6)"]
    L6["6. Safe Deploy<br/>firebase --dry-run<br/>dev-default seeds"]
    L1 --> L2 --> L3 --> L4 --> L5 --> L6
```

- **Static Quality:** `flutter analyze --no-pub` (0 errors, 0 warnings) and `dart format` clean.
- **Automated App Tests:** `flutter test --no-pub` covering entitlement evaluation logic, offline fallback behavior, and `320×640` narrow-screen widget layout tests.
- **Security Rules Emulator Suite:** `test/firebase/rules.test.mjs` running against the real Firebase Emulator proving that non-admin users are **denied** when attempting to self-elevate `subscriptionTier` or write `app_features`/`pricing_plans`, while admins and legitimate owner profile edits succeed.
- **Accessibility Proof:** `flutter_a11y_agent` diff-scoped audit passing with **0 Critical / 0 High** WCAG AA findings.
- **Automated Security & Secret Gates:** Gitleaks full-history secret scan + `scripts/stride_agent.py` (an automated CI security agent that analyzes every PR diff across all 6 STRIDE threat categories and upserts a structured review comment).
- **Safe Deployment Proof:** `firebase deploy --only firestore:rules,storage --dry-run` verified before live deployment, plus idempotent CLI seed scripts defaulting safely to `dev`.

---

## 6. From Merge to Production: Trunk-Based CI/CD & DORA Metrics

To ensure the agentic factory ships safely all the way to production (built via Epic `#46` / PR `#53`, documented in `docs/RELEASE_PROCESS.md` and `ADR-0005`), the repo enforces a strict **trunk-based promotion pipeline** (`PR → main → dev → prod`) with isolated Firebase environments (`togcraft-dev` as the safe default, `togcraft-prod` requiring explicit opt-in and approval).

```mermaid
flowchart LR
    PR["Pull Request -> main"] --> CI["ci.yml (Read-Only, Zero Deploy Secrets)<br/>Format, Analyze, Flutter Tests, Rules Emulator,<br/>Gitleaks, AI STRIDE Agent, Dev Builds"]

    CI -->|"Gate 2 + Squash & Merge"| DEV["deploy-dev.yml<br/>Re-run Tests -> Dry-Run -> Deploy togcraft-dev<br/>Build Dev Artifacts + Record GitHub 'dev' Deployment"]

    DEV -->|"Tag vX.Y.Z or workflow_dispatch"| GATE{"release-prod.yml Guardrails<br/>1. Verify 'dev' Deploy == success<br/>2. GitHub 'production' Reviewer Approval<br/>3. Rules Dry-Run on togcraft-prod"}

    GATE -->|"Approved"| PROD["Deploy togcraft-prod<br/>Build Prod APK/AAB/Web/iOS<br/>Create GitHub Release + Record 'production' Deployment"]

    PROD --> DORA["dora-metrics.yml<br/>Compute 30d/90d DF, LTFC, CFR, MTTR<br/>Update docs/dora-metrics.md"]

    PROD -.->|"Regression / Incident"| RB["rollback-prod.yml<br/>Open type:incident -> Prod Approval<br/>Checkout Prev Tag -> Rollback + Record MTTR"]
    RB --> DORA
```

### Defense-in-Depth Production Safeguards
1. **Least-Privilege Secret Isolation:** `ci.yml` runs on PRs with **zero access** to `dev` or `production` deploy secrets. `FIREBASE_SERVICE_ACCOUNT_DEV` and `FIREBASE_SERVICE_ACCOUNT_PROD` are scoped strictly to their respective GitHub Environments.
2. **No Bypassing `dev`:** `release-prod.yml` includes a `verify_dev_gate` job that queries the GitHub Deployments API and **fails fast** if the target commit SHA does not have a verified `success` deployment in `dev`.
3. **One-Click Audited Rollback:** `rollback-prod.yml` links directly to a `type:incident` issue (starting the MTTR clock), requires `production` Environment approval, redeploys the previous known-good tag, and automatically feeds recovery metrics into `dora-metrics.yml`.
4. **Objective Delivery Measurement:** `scripts/dora_metrics.mjs` (zero external dependencies, unit-tested) tracks rolling 30-day and 90-day **Deployment Frequency**, **Lead Time for Changes**, **Change Failure Rate**, and **MTTR**, classifying the factory against Elite/High/Medium/Low DORA benchmarks.

---

## 7. Leading a Team Through This Way of Working

When scaling agentic engineering from an individual workflow to a team, the bottleneck is rarely model capability—it is **engineering discipline, shared conventions, and trust**.

### Incremental Team Adoption Path

```mermaid
flowchart LR
    S1["Stage 1: Track S First<br/>Small bug fixes + CI gates<br/>Diff-scoped tests & STRIDE"]
    S2["Stage 2: Codify Factory<br/>Version-control AGENTS.md<br/>Design System & ADRs in git"]
    S3["Stage 3: Full Track L<br/>Parallel subagents + Gate 1/2<br/>3-Attempt Circuit Breaker"]
    S4["Stage 4: Measure Outcomes<br/>DORA (DF, LTFC, CFR, MTTR)<br/>& bug-escape calibration"]
    S1 --> S2 --> S3 --> S4
```

Here is how I would lead a team through adopting this model:

1. **Shift the Engineer's Role from "Typist" to "Spec Author, Architect & Verifier":**
   - Code generation is cheap; **clarity of intent and proof of correctness** are expensive. Train engineers to invest deeply in Phase 1 (crisp specs, explicit out-of-scope boundaries, security invariants, and measurable Given/When/Then ACs) because spec quality is the single biggest multiplier on agent output.
2. **Version-Control the Factory Alongside the Code:**
   - Keep `AGENTS.md`, `docs/DESIGN_SYSTEM.md`, ADRs, and delivery skills in git—reviewed via PR just like production code. Whenever an agent makes a recurring mistake (e.g., forgetting `320×640` layouts or leaking a client-writable field), **fix the guardrail in the factory**, not just the one-off PR.
3. **Adopt Incrementally (Track S First, Then Track L):**
   - Don't force a 7-phase process on day one. Start the team with **Track S** (small bug fixes with diff-scoped tests, lint, and STRIDE pre-check) so engineers build intuition for steering agents and trusting automated verification. Graduate to **Track L** and parallel subagents once CI gates and shared UI primitives are solid.
4. **Enforce Governance in Infrastructure, Not Just Prompts:**
   - Prompts are guidance; **CI/CD, emulator suites, branch protection, and GitHub Environment approvals are enforcement**. A team can move at agentic speed *safely* only when the pipeline mechanically blocks unverified code, leaked secrets, or unapproved production deploys.
5. **Measure Outcomes With DORA, Not Lines of Code Generated:**
   - AI makes it trivially easy to inflate PR volume while quietly degrading Change Failure Rate. Ground the team in DORA metrics (Lead Time, Deployment Frequency, CFR, MTTR) and bug-escape rates so speed never comes at the expense of reliability or maintainability.

---

## Quick Intuition Check

> **Scenario:** You ask `flutter-developer` to add a new `isBetaTester` flag to `users/{uid}` and update the Firestore rules so only admins can change it. Why does the factory **block** `flutter-developer` from touching `firestore.rules` and hand that file to `firestore-rules-author` instead?

<details>
<summary>Reveal Answer</summary>

**Separation of Duties prevents self-grading and silent privilege escalation.** A coding agent optimizing to "make the feature work quickly" is incentivized to loosen security rules (e.g., leaving `write: if isOwner(userId)` open so its client code succeeds). Isolating `firestore.rules` in a dedicated security agent—verified by `test/firebase/rules.test.mjs` and an independent read-only `dod-reviewer`—ensures access control is authored adversarially rather than as a shortcut.

</details>

---

## Key Takeaways

1. **Specs and guardrails beat bigger prompts:** Locking requirements at **Gate 1** and encoding rules in `AGENTS.md` prevents expensive downstream rework.
2. **Isolation scales quality and cuts token waste:** Pairing `inherit` specialists with diff-scoped `flash` verifiers keeps context sharp and prevents self-grading.
3. **Infrastructure enforces what prompts suggest:** Deterministic CI checks, Firebase Rules emulators, the **3-Attempt Circuit Breaker**, and **DORA metrics** keep agentic velocity safe all the way to production.

---

## References

- **Multi-Agent Architecture Patterns:** [Building effective agents](https://www.anthropic.com/research/building-effective-agents) — Anthropic (Dec 2024) — Canonical breakdown of routing, parallelization, orchestrator-workers, and evaluator-optimizer loops.
- **DORA & AI Delivery Governance:** [DORA AI Capabilities Model Report](https://dora.dev/ai/capabilities-model/report/) & [State of AI-assisted Software Development 2025](https://dora.dev/dora-report-2025/) — DORA / Google Cloud (2025).
- **Threat Modeling (STRIDE):** [Microsoft Threat Modeling Tool Threats (SDL)](https://learn.microsoft.com/en-us/azure/security/develop/threat-modeling-tool-threats) — Microsoft Security Development Lifecycle.
- **Trunk-Based Delivery:** [Patterns for Managing Source Code Branches](https://martinfowler.com/articles/branching-patterns.html) — Martin Fowler (2020) & Nicole Forsgren, Jez Humble, Gene Kim (2018), *Accelerate*.
- **Related Notes:** [Multi-Agent Architectures: Topologies, Internals, State Sharing & Production Do's and Don'ts](./multi-agent-architectures.md) · [Applying DORA Metrics to an Agentic Software Factory](./dora-metrics-for-agentic-sdlc.md)
