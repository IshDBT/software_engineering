---
title: "1:1s, Coaching & Career Growth"
date: 2026-12-21
updated: 2026-12-21
category: leadership-and-teams
tags: [engineering-management, one-on-ones, coaching, career-growth, feedback]
status: evergreen
---

# 1:1s, Coaching & Career Growth

> **TL;DR:** One-on-ones are an Engineering Manager's highest-leverage operating mechanism. Done well, 30–60 minutes of structured coaching, candid feedback, and deliberate career planning compounds the output and retention of an engineer across months of work. Done poorly, they decay into redundant status updates that erode trust.

---

## 1. Why 1:1s Exist: Managerial Leverage

In *High Output Management* (1983), former Intel CEO Andy Grove defined a manager's output as:

$$\text{Manager's Output} = \text{Output of Your Team} + \text{Output of Neighboring Teams You Influence}$$

Because you no longer scale primarily through your own pull requests, your job is **high-leverage interventions**—small investments of time that raise the quality, speed, and clarity of dozens of hours of engineering work. Grove estimated that a focused 90-minute 1:1 every two weeks can meaningfully improve the quality of roughly 80 hours of a report's work.

**Core principle:** A 1:1 is **the direct report's meeting**, not the manager's status check. Project status belongs in asynchronous channels (Jira, Linear, Slack, PRs). Synchronous 1:1 time is reserved for high-context work that does not translate well to text:
- Unblocking organizational or cross-team friction
- Delivering timely, direct feedback (both positive and corrective)
- Coaching technical judgment, communication, and leadership skills
- Aligning daily work with long-term career goals

---

## 2. Matching Management Style to Task-Relevant Maturity

A common mistake among new managers is applying one fixed style—either micromanaging everyone or staying hands-off with everyone. Grove introduced **Task-Relevant Maturity (TRM)**: how experienced, capable, and confident an individual is *for a specific task or domain* (not their job title).

An experienced Staff Engineer moving into an unfamiliar compliance domain may have **low TRM** on that project and need structured guidance early, while a mid-level engineer who built the billing service may have **high TRM** on billing changes and need full autonomy.

### Interactive Simulator: Task-Relevant Maturity × 1:1 Style

<iframe src="assets/visuals/em-1on1-coaching-simulator.html" class="interactive-frame" height="390" title="Task-Relevant Maturity and 1:1 Style Simulator" loading="lazy"></iframe>

> *Tip: Viewing on GitHub.com? Open the [interactive Learning Hub site](https://ishdbt.github.io/software_engineering/#/leadership-and-teams/one-on-ones-coaching-career-growth) to use the live simulator above.*

| Task-Relevant Maturity | Recommended Style | What You Do in the 1:1 | Failure Mode if Mismatched |
| :--- | :--- | :--- | :--- |
| **Low** (new to domain or role) | **Structured Guidance** | Clarify "what good looks like," break down milestones, review early drafts | Hands-off delegation turns into sink-or-swim anxiety and rework |
| **Medium** (capable, growing scope) | **Coaching via Questions** | Ask probing questions about trade-offs, risks, and stakeholder alignment | Over-directing caps their growth and creates dependency |
| **High** (domain expert / Staff+) | **Outcome Delegation** | Agree on business goals and constraints, clear org blockers, stay out of implementation | Prescribing details signals distrust and triggers attrition |

---

## 3. Planning & Running a 30-Minute 1:1

### Before, During, and After Workflow
| Phase | Direct Report Owns | Engineering Manager Owns |
| :--- | :--- | :--- |
| **Before (24h prior)** | Adds 2–4 topics to the shared doc (blockers, decisions, friction, wins) | Reviews last week's action items, PR/project context, and notes 1–2 feedback or org-context items |
| **During (30 min)** | Leads the first half of the agenda; brings options/context, not just raw status | Listens actively (aim for ~70% report / 30% manager talk time), coaches via questions, removes blockers |
| **After (same day)** | Executes agreed experiments/decisions; updates career evidence log when milestones land | Follows through on every promised unblock before the next 1:1 (follow-through is how trust compounds) |

### Minute-by-Minute 30-Minute Breakdown
| Time | Block | Purpose |
| :--- | :--- | :--- |
| **0–3 min** | **Check-in & Triage** | Gauge energy/workload and pick the single highest-priority topic on the shared doc first. |
| **3–18 min** | **Report's Agenda & Coaching** | Deep-dive into 1–2 real challenges using coaching questions (GROW) rather than jumping straight to solutions. |
| **18–26 min** | **Manager Context & Feedback** | Share org/roadmap updates they cannot see, deliver timely SBI feedback, and check in on 1 quarterly growth goal. |
| **26–30 min** | **Commitments & Close** | Summarize 1–3 concrete action items with explicit owners and due dates in the shared doc. |

### Separate Cadence for Career Growth
Weekly 1:1s get consumed by immediate fires. Schedule a **dedicated 45–60 minute Career Conversation once per quarter** (or monthly for engineers actively targeting a promotion) with zero tactical project talk allowed.

---

## 4. Coaching Mechanics: GROW & Avoiding the Advice Trap

Engineers promoted into management often default to solving problems themselves because that is what made them successful as individual contributors. Effective coaching develops the engineer's own judgment instead of making them dependent on yours.

### The GROW Coaching Framework (Sir John Whitmore, 1992)
Use **GROW** as a flexible structure during the middle 15 minutes of a 1:1 when an engineer brings a hard problem:
1. **Goal:** Clarify what outcome they actually want (*"What does a good outcome look like by Friday?"*).
2. **Reality:** Spend the most time here—surface facts, constraints, and hidden assumptions (*"What have you tried so far? What is actually slowing this down?"*).
3. **Options:** Push past the first idea (*"What are 2–3 different ways you could approach this? What else?"*).
4. **Will (Way Forward):** Lock in commitment (*"Which option will you take, what is the first step, and how can I support?"*).

### Practical Coaching Rules for EMs
- **Hold a 3-second pause:** After asking a tough question, stay silent for 3–5 seconds. Let the engineer think instead of filling the quiet with your own answer.
- **Offer advice last—and lightly:** If you have a strong suggestion, ask first (*"Want my take, or do you want to talk through your options first?"*) and frame it as one option among several.
- **Know when to stop coaching:** Switch to direct guidance during active production incidents, hard security/compliance boundaries, or when the engineer genuinely lacks baseline context to reason toward an answer.

---

## 5. Tools for Running High-Leverage 1:1s

The tool matters far less than the habit of keeping **one persistent, chronological shared document** per direct report.

| Tool Category | Examples | Best For | Trade-off |
| :--- | :--- | :--- | :--- |
| **Simple Shared Docs** | Google Docs, Notion, Confluence | Most teams (zero friction, instant reverse-chronological history, easy search) | No automated reminders or HR review-cycle integration |
| **Dedicated 1:1 / Meeting Apps** | Fellow, Range, Hypercontext | Managers with 6–10+ reports who want automatic action-item carryover and agenda nudges | Extra SaaS tool and budget to maintain |
| **Performance Platforms** | Lattice, Culture Amp, 15Five | Linking 1:1 notes directly to OKRs, quarterly reviews, and promotion packets | Can feel overly "HR-monitored" if not framed around trust |
| **Async Status Links** | Linear, Jira, GitHub Projects | Keeping sprint/ticket updates *out* of the 1:1 so live time stays focused on coaching | Requires discipline not to read dashboards aloud in the meeting |

**Recommended minimal setup:** One pinned Notion or Google Doc per report with three top sections: **(1) Quarterly Growth Goals**, **(2) Open Action Items**, and **(3) Reverse-Chronological Weekly Notes** (newest date at the top).

---

## 6. 10 Meaningful Questions & Conversations for 1:1s

Rotate 1–2 of these depending on what the engineer needs most—never run them like an interrogation checklist.

### Coaching & Problem-Solving
1. *"What is the hardest problem on your plate right now, and what options have you weighed so far?"*
2. *"If you had to make this call without me in the room, which direction would you choose and why?"*
3. *"What is one thing slowing you or the team down this week that we have started accepting as normal?"*

### Clarity, Priorities & Focus
4. *"If you say yes to this new request, what are you implicitly saying no to?"*
5. *"Where do you feel the most ambiguity right now—technical scope, product priority, or team ownership?"*

### Career Growth & Stretch
6. *"Looking at the next level's expectations, which specific skill do you want a real project to practice this quarter?"*
7. *"What part of your work over the past month gave you energy, and what part drained it?"*

### Team Health & Relationships
8. *"Is there any friction with a teammate, PM, or partner team that you are hesitant to bring up?"*
9. *"Who on the team has been doing great work lately that deserves recognition?"*

### Upward Feedback (Manager Effectiveness)
10. *"What is one thing I could start doing, stop doing, or do differently to support you better this month?"*

---

## 7. Feedback Architecture: Radical Candor & SBI

Feedback fails in two predictable directions. Kim Scott's *Radical Candor* (2017) maps feedback along two axes: **Care Personally** and **Challenge Directly**.

| | Low Challenge | High Challenge |
| :--- | :--- | :--- |
| **High Care** | **Ruinous Empathy** — Withholding hard feedback to stay "nice"; blindsides the engineer later | **Radical Candor** — Honest, specific, kind, and timely feedback aimed at helping them succeed |
| **Low Care** | **Manipulative Insincerity** — Political praise or talking behind their back | **Obnoxious Aggression** — Blunt criticism without investment in the person's growth |

### Delivering Feedback Cleanly (SBI Framework)
Keep feedback concrete, observable, and close in time to the event:
1. **Situation:** Anchor in a specific time and place (*"In yesterday's architecture review..."*).
2. **Behavior:** Describe observable actions, not character traits (*"...you interrupted Priya twice while she was walking through the latency trade-offs"* — never *"you're arrogant"*).
3. **Impact:** Explain the concrete effect (*"...it shut down discussion and we missed a valid concern about database contention"*).
4. **Next Step:** Align on what changes next time.

---

## 8. Defining 1:1 Success: Leading & Lagging Signals

A 1:1 is **not** successful simply because both people felt comfortable. Measure 1:1 effectiveness by concrete behavioral outcomes:

| Signal Type | What Success Looks Like | Warning Sign (Broken 1:1) |
| :--- | :--- | :--- |
| **Talk Ratio & Ownership** | Report brings real agenda items and talks ~65–75% of the time | Manager talks >60% of the time or scrambles to invent topics |
| **Early Bad News** | Risks, interpersonal friction, and burnout signals surface *weeks* before they blow up | You learn about problems only when a deadline slips or an engineer resigns |
| **Decision Quality** | Engineer progressively brings trade-off analyses and recommendations instead of raw problems | Engineer waits for your approval on every medium-sized decision |
| **Follow-Through** | Action items from last week are visibly completed by both sides | Same blockers reappear three weeks in a row |
| **No-Surprise Reviews** | Performance reviews and promotion outcomes contain zero surprises | Formal review triggers shock or defensiveness |
| **Upward Candor** | Report occasionally challenges your decisions or gives you constructive feedback | Report agrees with everything you say |

---

## 9. Turning Career Aspirations into a Promotion System

Vague encouragement (*"keep doing great work!"*) does not get engineers promoted. Effective EMs treat career growth as an explicit feedback loop tied to the company's engineering career ladder.

```mermaid
flowchart LR
    A["1. Clarify Goal & Target Level"] --> B["2. Gap Analysis vs. Career Rubric"]
    B --> C["3. Assign Real Stretch Scope"]
    C --> D["4. Bi-Weekly Coaching & Calibration"]
    D --> E["5. Document Evidence (Brag Doc / Promo Packet)"]
    E -->|"Not ready yet"| B
    E -->|"Consistent at next level"| F["6. Calibration & Promotion"]
```

### Practical Mechanics
1. **Run a transparent gap analysis:** Compare the engineer's current work against the next level's rubric across **technical scope, execution autonomy, communication, and org impact**. Pick 1–2 gaps to focus on per quarter.
2. **Engineer the opportunity, don't just give advice:** Promotions require evidence of operating at the next level. You cannot promote someone to Senior or Staff if you only assign them isolated bug fixes—you must intentionally route ambiguous, cross-team, or high-visibility projects to them.
3. **Keep a living evidence log:** Have the engineer maintain a running document of shipped projects, design docs, incident leadership, and mentorship impact. This removes recency bias during review cycles.
4. **Calibrate early with peers and your manager:** Share the promotion case with peer EMs and your Director 1–2 quarters *before* the formal cycle so hidden expectations surface while there is still time to close them.

---

## 10. 10 Real-World 1:1 Scenarios & Conversation Playbooks

These ten situations arise repeatedly in day-to-day engineering management. Each playbook lays out a **step-by-step EM play** paired with realistic phrasing you can adapt to your own voice.

### Scenario 1: A Strong Engineer Misses Promotion
- **Situation:** A senior-track engineer expected a promotion this cycle, but calibration concluded they lacked cross-team scope.
- **Step-by-Step EM Play:**
  1. **Prepare exact evidence before the meeting:** Pull the calibration feedback and map it directly to specific lines in the engineering career rubric so the explanation is objective, not vague.
  2. **Deliver the outcome in the first 60 seconds:** State the decision plainly without burying it under 10 minutes of praise, and never deflect blame onto "the committee" or "upper management."
  3. **Create space for emotion, then name the gap:** Pause and let them react without getting defensive. Once they are ready, distinguish what *is* already at the next level from the 1–2 concrete gaps that held the case back.
  4. **Engineer the opportunity immediately:** Do not leave them with generic advice like "be more visible." Assign a specific upcoming project that directly exercises the missing rubric criterion and put monthly checkpoints on the calendar.
- **Example conversation:**
  > **EM:** *"I want to be direct with you—you were not promoted to Senior this cycle. I know you worked hard for this and that's frustrating to hear."*  
  > **Engineer:** *"I shipped the whole checkout refactor on time. What else did they want?"*  
  > **EM:** *"Your execution inside our team is already at the Senior bar—nobody questioned that. The specific gap was leading ambiguous work across teams. In Q2, the payments migration needs an owner across Billing and Core API. If you lead that design and alignment, it directly closes that gap. How does that feel as a plan for next cycle?"*

### Scenario 2: A High Performer Showing Early Burnout
- **Situation:** Your most reliable engineer is shipping late-night PRs, sounding curt in code reviews, and saying *"I'm fine"* when asked.
- **Step-by-Step EM Play:**
  1. **Lead with concrete observations, not labels:** Cite specific facts (late commits, high interrupt load, clipped tone) rather than diagnosing them as "burned out," which often triggers denial.
  2. **Separate systemic overload from personal weakness:** Explicitly own the staffing or scope imbalance so they feel safe admitting the workload is unsustainable.
  3. **Cut scope yourself before suggesting rest:** Telling a conscientious engineer to "take a breather" while leaving their sprint queue full only increases guilt. Actively deprioritize or reassign 1–2 workstreams right in the meeting.
  4. **Eliminate the single point of failure:** Pair a second engineer on their critical systems or on-call rotation, then schedule real time off once the handoff is complete.
- **Example conversation:**
  > **EM:** *"I noticed you pushed commits at 11 PM three nights this week and sounded exhausted in standup. You don't have to carry the whole release alone—what's creating the biggest pressure right now?"*  
  > **Engineer:** *"Nobody else knows the indexing pipeline, so every alert lands on me."*  
  > **EM:** *"That's a staffing failure on my part, not yours. Let's pause the secondary dashboard work for two weeks, pair Sam with you on on-call handoffs starting Monday, and get you a real week off once the handoff is live."*

### Scenario 3: A Quietly Underperforming Engineer
- **Situation:** A mid-level engineer has missed sprint commitments for three consecutive weeks and delivers PRs requiring heavy rework.
- **Step-by-Step EM Play:**
  1. **Gather objective examples early:** Collect 2–3 recent, specific instances of missed expectations (dates, PR review cycles, quality gaps) before the pattern becomes entrenched.
  2. **Diagnose root cause before prescribing fixes:** Ask open questions to distinguish between four different causes: unclear expectations, a technical skill gap, an environmental/tooling blocker, or an outside personal issue.
  3. **Define explicit, observable 30-day standards:** Translate "improve velocity" into concrete weekly behaviors (e.g., smaller PRs, flagging blockers within two hours, writing a brief design note before coding).
  4. **Document and tighten the feedback loop:** Write the agreed expectations in the shared 1:1 doc, review progress every week, and recognize early wins—or escalate to formal HR-backed coaching if no progress appears after 30 days.
- **Example conversation:**
  > **EM:** *"I want to check in candidly on delivery over the past three sprints. Three stories slipped past our agreed dates and needed major rework during review. Help me understand what's getting in your way."*  
  > **Engineer:** *"The legacy auth module has no tests, and I get stuck trying not to break things."*  
  > **EM:** *"Got it—that's a real constraint, and waiting until Friday to flag it makes it harder for us to help. Over the next four weeks, let's set two clear habits: break tasks into 1–2 day PRs, and ping the channel whenever you're blocked for more than two hours. Let's review progress together every Tuesday."*

### Scenario 4: High Technical Output, Toxic Collaboration
- **Situation:** A top technical contributor writes fast, clean code but leaves dismissive PR comments and talks over teammates in design reviews.
- **Step-by-Step EM Play:**
  1. **Prepare specific SBI evidence:** Document the exact **S**ituation, observable **B**ehavior (exact words or actions), and concrete **I**mpact on teammates and system quality—never rely on vague hearsay like "people find you abrasive."
  2. **Separate technical value from behavioral impact:** Acknowledge their engineering judgment first so they hear that high technical standards are still valued, while making clear that *how* they communicate is actively hurting team output.
  3. **State the standard as non-negotiable:** Frame respectful collaboration and multiplying teammates as core expectations of their level—not optional "soft skills."
  4. **Agree on observable behavioral changes and monitor live:** Ask them to commit to 1–2 specific habits in upcoming reviews/PRs, observe the next two sessions directly, and reinforce or course-correct immediately afterward.
- **Example conversation:**
  > **EM:** *"In yesterday's API design review, you cut Maya off twice and called the caching proposal 'amateur.' The impact was that the junior engineers stopped contributing for the rest of the meeting, and we missed a real edge case on cache invalidation."*  
  > **Engineer:** *"I was just trying to save us from shipping a bad design."*  
  > **EM:** *"Your technical instincts are valuable, and I want you challenging weak designs—the problem is how it's landing. High standards and respectful delivery are both non-negotiable at your level. Next review, what's one concrete way you can raise technical concerns while keeping the room open?"*

### Scenario 5: An Engineer Stuck on an Ambiguous Technical Decision
- **Situation:** A capable mid-level engineer keeps coming to your 1:1 asking you to pick between two architecture approaches.
- **Step-by-Step EM Play:**
  1. **Hand ownership back explicitly:** State clearly that they are closest to the problem and you want *them* to make the recommendation.
  2. **Walk through Goal and Reality (GROW):** Ask what failure mode, scale target, or user constraint matters most—most indecisiveness comes from fuzzy constraints, not lack of coding skill.
  3. **Force explicit trade-off comparison (Options):** Have them articulate the cost of *each* option (build time, operational burden, reversibility) and ask which risk they would rather carry.
  4. **Define a lightweight commitment (Will):** Agree on a concrete artifact (e.g., a 1-page RFC with a clear recommendation) and a deadline so they build decision-making confidence.
- **Example conversation:**
  > **Engineer:** *"Should we use a message queue or a cron job for the notification retries? Just tell me which one you prefer."*  
  > **EM:** *"You're closer to the traffic pattern than I am, so I want you to make the call. What's the main failure mode we're protecting against, and what trade-offs did you see between the two options?"*  
  > **Engineer:** *"Cron is faster to build, but if traffic spikes 5x it'll pile up. A queue handles spikes cleanly, though it adds operational setup."*  
  > **EM:** *"Given our 6-month roadmap, which risk would you rather carry—and what would you need to see in a 1-page RFC to feel confident shipping it?"*

### Scenario 6: Persistent Friction Between Two Engineers
- **Situation:** Two strong engineers are deadlocked in PR reviews and escalating disagreements to you separately.
- **Step-by-Step EM Play:**
  1. **Listen privately without taking sides:** Hear each person's technical and interpersonal perspective in separate 1:1s; avoid validating personal characterizations of the other engineer.
  2. **Coach direct resolution first:** Ask if they have spoken live (not over async PR comments) to clear up misunderstandings—healthy teams resolve routine friction without managerial arbitration.
  3. **Facilitate a criteria-based decision if stalled:** If they remain deadlocked, run a 20-minute joint session where both parties first agree on the top 2–3 evaluation criteria (e.g., latency, operational simplicity, delivery date) *before* debating implementations.
  4. **Close with clear ownership and team norms:** Confirm who owns the final call (the designated DRI/tech lead) and establish a team norm for time-boxing PR debates (e.g., move to a 10-minute huddle after 3 comment rounds).
- **Example conversation:**
  > **EM:** *"I hear how frustrating this back-and-forth with Alex has been. Before I step in, have you two talked live for 15 minutes instead of trading PR comments?"*  
  > **Engineer:** *"We tried once and just talked past each other."*  
  > **EM:** *"Okay—let's get the three of us in a room for 20 minutes tomorrow. I'll ask both of you to write down the top two criteria that matter most for this service, and we'll pick the approach that best satisfies those criteria so we can move forward."*

### Scenario 7: A Senior Engineer Pushes Back on a Leadership Priority
- **Situation:** Product and executive leadership shift Q3 priorities to an enterprise compliance feature; your tech lead believes it's a distraction from core platform reliability.
- **Step-by-Step EM Play:**
  1. **Listen fully and validate the engineering risk:** Never dismiss technical pushback as resistance to change. Confirm that you understand the long-term reliability or tech-debt cost they are flagging.
  2. **Share the complete business context:** Explain the *why* behind the priority shift (revenue impact, customer commitments, strategic window) rather than saying "leadership told us to."
  3. **Separate fixed constraints from negotiable execution:** Be explicit about what is locked (the business outcome and deadline) and where the engineer has full autonomy (architecture, phasing, leanest compliant scope).
  4. **Protect minimum technical guardrails and align on execution:** Agree on what reliability work must stay protected in parallel, record the deferred debt explicitly for Q4, and align on *disagree and commit*.
- **Example conversation:**
  > **Engineer:** *"Pausing the storage refactor for enterprise audit logs feels short-sighted. We're going to pay for this later."*  
  > **EM:** *"You're right about the reliability risk, and I don't want to brush that off. Here is the context from leadership: three enterprise renewals worth 30% of our ARR depend on audit logs landing by September. The deadline is fixed, so the question for us is: what is the leanest compliant scope we can ship, and which reliability guardrails must we keep in parallel so we don't degrade uptime?"*

### Scenario 8: An Engineer Wants to Move Into Management (or Back to IC)
- **Situation:** A senior engineer tells you they want to become an Engineering Manager next year—or a newer lead realizes they miss hands-on engineering.
- **Step-by-Step EM Play:**
  1. **Unpack the underlying motivation without judgment:** Ask what attracts them to the change—people development, broader influence, compensation, or escaping frustration in their current role (some of those are better solved on the Staff IC track).
  2. **Demystify the day-to-day reality:** Be transparent about what the role actually involves (ambiguity, performance management, hiring, less coding, indirect feedback loops).
  3. **Design a low-risk, reversible trial:** Before making a formal title change, assign bounded leadership responsibilities for one quarter (e.g., mentoring a new hire, owning onboarding, co-leading sprint/quarterly planning with PM).
  4. **Debrief honestly and commit to the right track:** After 90 days, review what gave them energy vs. what drained them, then either build a formal transition plan or pivot cleanly back to a high-leverage IC path with zero stigma.
- **Example conversation:**
  > **EM:** *"I'm glad you brought this up early. When you picture being an EM six months in, which parts of the day-to-day sound energizing—and which parts sound draining?"*  
  > **Engineer:** *"I want more influence over roadmap decisions and I enjoy helping newer devs ramp up."*  
  > **EM:** *"Before we commit to a formal track change, let's test-drive both sides next quarter: you can own onboarding for our new hire and co-run Q3 planning with our PM. That gives you real signal on whether you love people leadership or whether a Staff IC path fits better."*

### Scenario 9: An Engineer Feels Micromanaged
- **Situation:** A senior engineer tells you in a 1:1 that your frequent Slack check-ins feel like you don't trust their work.
- **Step-by-Step EM Play:**
  1. **Thank them immediately and avoid defensiveness:** Upward candor is rare and fragile; do not justify or minimize how your check-ins landed.
  2. **Own the impact plainly:** Acknowledge that frequent ad-hoc pings signal distrust regardless of your intent.
  3. **Expose the underlying operational need:** Share *why* you were checking in (e.g., executive visibility, cross-team dependency risk) so they see the system need rather than personal scrutiny.
  4. **Co-design a lightweight communication contract:** Agree on a predictable, async update cadence calibrated to their Task-Relevant Maturity—and then strictly honor it so they see your behavior actually change.
- **Example conversation:**
  > **Engineer:** *"When you ping me daily asking where the migration stands, it feels like you're hovering over my shoulder."*  
  > **EM:** *"Thank you for telling me that directly—I can see how that came across as a lack of trust, and that's on me. What I actually need is a reliable signal before Friday's leadership sync so I can clear blockers early. Would a brief async bullet update every Wednesday afternoon work for you so I stay out of your day-to-day?"*

### Scenario 10: A Key Engineer Signals Flight Risk
- **Situation:** A valued engineer mentions they are taking external recruiter calls or feeling stagnant in their current role.
- **Step-by-Step EM Play:**
  1. **Stay calm and reward the honesty:** Thank them for raising it early instead of handing in a surprise resignation; panic or guilt-tripping shuts down trust immediately.
  2. **Diagnose the true root driver:** Ask open questions to pinpoint what is missing—technical challenge, career ceiling, compensation, team culture, or manager friction.
  3. **Be ruthlessly honest about what you can vs. cannot change:** Never make vague promises you cannot keep (like unapproved off-cycle raises). Clearly separate fixed constraints from real levers you control (project scope, domain ownership, internal mobility, promotion timeline).
  4. **Move fast on concrete options and respect their agency:** Deliver tangible options within days, follow up on commitments aggressively, and support their career decision professionally even if they ultimately choose to move on.
- **Example conversation:**
  > **EM:** *"First, thank you for trusting me enough to say that out loud rather than keeping it quiet. I want you to have a great career—ideally here, because your impact on this team is huge. What's pulling your attention right now that you feel isn't happening in your current role?"*  
  > **Engineer:** *"Honestly, I feel like I've solved the same class of problems for 18 months and I'm not learning anymore."*  
  > **EM:** *"That's completely fair. Let's be concrete: I can't change our comp band mid-cycle, but I *can* put you as lead on the new real-time data pipeline starting next month, or help you explore an internal transfer to the ML Infra team. Let's map out both options this week so you can make a clear-eyed decision."*

---

## 11. Foundational References

1. **Andrew S. Grove (1983)** — *High Output Management* (Random House) — Introduces managerial leverage, Task-Relevant Maturity (TRM), and the Intel 1:1 operating format.
2. **Sir John Whitmore (1992)** — [*Coaching for Performance*](https://www.performanceconsultants.com/resources/the-grow-model/) — Popularized the **GROW** coaching framework (Goal, Reality, Options, Will).
3. **Camille Fournier (2017)** — [*The Manager's Path*](https://www.oreilly.com/library/view/the-managers-path/9781491973882/) (O'Reilly) — Practical chapters on 1:1 cadence, mentoring, career ladders, and transitioning from Tech Lead to EM.
4. **Kim Scott (2017)** — [*Radical Candor: Be a Kick-Ass Boss Without Losing Your Humanity*](https://www.radicalcandor.com/our-approach) — Defines the Care Personally × Challenge Directly feedback framework.
5. **Michael Bungay Stanier (2016)** — [*The Coaching Habit: Say Less, Ask More & Change the Way You Lead Forever*](https://www.mbs.works/tch10-hub/) — Distills everyday managerial coaching into seven high-leverage questions.
6. **Julie Zhuo (2019)** — [*The Making of a Manager*](https://www.juliezhuo.com/book/manager.html) (Portfolio) — Tactical guidance on building trust, running 1:1s, and giving candid feedback as a new manager.
