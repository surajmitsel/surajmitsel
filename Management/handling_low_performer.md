## Handling a low performer (as an Engineering Manager)

The goal is to be **fair, fast, and documented**: confirm there’s a real performance gap, remove obstacles, set clear expectations with a timeline, and decide quickly whether improvement is happening.

---

## 1) Diagnose first (don’t jump straight to “performance issue”)
Separate **capability** from **context**:

- **Expectations unclear?** Role mismatch, unclear definition of “done”, ambiguous ownership.
- **Skill gap?** Lacking distributed systems fundamentals, debugging, networking/storage concepts, coding quality.
- **Execution gap?** Poor follow-through, missed deadlines, weak communication, low initiative.
- **Behavior/collaboration issue?** Conflict, not responsive on incidents, blame, toxicity.
- **Health/personal issue or burnout?** Impacts output but may be temporary.
- **Team/system issue?** Bad tooling, too much on-call, flaky CI, unclear priorities.

In storage/networking, also check: are they struggling specifically in **on-call/incident handling**, **root-cause analysis**, **change safety**, or **cross-team coordination**?

---

## 2) Set expectations in concrete, observable terms
Avoid “be more proactive.” Use measurable behaviors:

Examples:
- “For every ticket you own, post **daily updates** until resolved.”
- “Deliver PRs with **tests** and pass review within **2 iterations**.”
- “During on-call, acknowledge Sev2+ pages within **X minutes**, drive to mitigation, and write the first draft postmortem.”
- “Lead one RCA per month with clear corrective actions.”

Tie expectations to the level: mid-level vs senior vs staff.

---

## 3) Give direct feedback early (and in private)
Use a simple structure:

- **Observation:** “In the last 4 weeks, 3 deliverables slipped and required rework after review.”
- **Impact:** “This delayed the rollout and increased on-call load.”
- **Expectation:** “I need you to deliver changes with test coverage and predictable ETAs.”
- **Support:** “Here’s what I’ll do to help.”
- **Timeline:** “We’ll review progress weekly for the next 4–6 weeks.”

Be calm, factual, and specific.

---

## 4) Create an improvement plan (short, supportive, structured)
Even before a formal PIP, run a clear plan:

### A) 30/60/90 (or 2–6 weeks) plan with goals
- **Near-term goals** should be achievable and relevant (not huge projects).
- Mix **delivery**, **quality**, and **communication** goals.

Example (infra):
- Week 1–2: close 3 small bugs end-to-end with tests + clear status updates
- Week 3–4: own one operational improvement (alert tuning, runbook, automation)
- Week 5–6: lead an RCA and deliver 2 preventive fixes

### B) Provide support (remove excuses, enable success)
- Pair with a strong engineer on a contained area (not your highest-risk project)
- Provide a checklist (testing, rollout, monitoring, rollback plan)
- Offer targeted learning: networking basics, storage IO path, packet captures, perf tools
- Reduce thrash: narrow scope, stable priorities
- Coaching on communication: daily written updates, risk calls early

### C) Increase check-in cadence
- Weekly (or twice-weekly) 1:1 on progress against goals
- Require written status: “done / next / blocked”

---

## 5) Document everything
Keep notes of:
- Examples of the gap (dates, impact)
- Expectations you set
- Support offered
- Progress (or lack of it)

This protects fairness and helps HR/legal if needed.

---

## 6) Decide quickly: improving vs not improving
Signs of real improvement:
- Predictable delivery on small commitments
- Fewer review cycles and less rework
- Better incident behavior (ownership, calm execution, learning)
- Proactive communication of risks and blockers

If there’s **no meaningful improvement** by the agreed checkpoints, move to a **formal performance process** (PIP) with HR guidance.

---

## 7) Use the right outcome: develop, re-scope, or exit
Possible outcomes:
- **Develop in place:** skill gap closes with coaching; increase scope gradually.
- **Role adjustment:** move to a better-fit area (e.g., less on-call heavy, more tooling, or vice versa).
- **Exit:** if expectations aren’t met despite support and time.

The worst option is letting it drag on—this is unfair to the team and the individual.

---

## 8) Team impact management (important)
While managing the situation:
- Don’t overload top performers quietly—acknowledge and rebalance work
- Keep standards consistent and avoid public blame
- Protect critical projects by scoping the low performer to safer work until they improve

---

## Questions to tailor this to your case
1) Is the gap mainly **delivery**, **quality**, or **on-call/ops behavior**?  
2) Level of engineer (L3/L4/L5 etc.)?  
3) How long has the underperformance been visible (weeks vs months)?  

If you answer those, I can draft a concrete 4–6 week improvement plan and a script for the initial feedback conversation.