## Technical Lead vs Engineering Manager: roles and why it matters (especially in storage/networking)

### Technical Lead (TL) — “Solve the hardest technical problems and multiply engineers”
A TL is primarily accountable for **technical direction and execution quality**.

**Typical focus**
- Architecture/design for complex systems (replication, failover, routing, congestion control, IO path performance)
- Making key technical decisions and trade-offs (latency vs durability, throughput vs cost, consistency vs availability)
- Code reviews and setting engineering standards (testing, rollout safety, observability)
- Debugging severe issues and leading RCAs
- Mentoring engineers technically; raising the technical bar
- Driving technical alignment across teams (APIs, protocols, design contracts)

**Success looks like**
- Better designs, fewer regressions, faster root-cause, scalable architecture, strong technical culture.

---

### Engineering Manager (EM) — “Deliver outcomes through people and systems”
An EM is primarily accountable for **execution through the team**: delivery, reliability, prioritization, and people growth.

**Typical focus**
- Staffing, hiring, performance management, career development
- Planning and prioritization; capacity management; roadmap execution
- Managing cross-team dependencies and stakeholder expectations
- On-call health, incident process, operational excellence
- Creating clarity: goals, ownership boundaries, ways of working
- Removing blockers (process, resourcing, alignment)

**Success looks like**
- Predictable delivery, healthier team, sustainable on-call, clear priorities, strong retention, reduced operational risk.

---

## Why the distinction is important for *you*
Because mixing them up creates failure modes:

### 1) Clarity prevents gaps and duplication
If you behave like a TL while being the EM:
- Architecture may improve, but **people issues, delivery planning, and stakeholder alignment** suffer.

If you behave like an EM while no one is TL:
- Team may ship, but **technical debt and reliability risk** accumulate until incidents spike.

In storage/networking, those risks show up quickly as outages, data durability concerns, or performance regressions.

### 2) Your director evaluates you differently depending on role
- TL is measured by **technical outcomes** and engineering quality.
- EM is measured by **team outcomes**: execution, stability, growth, and org leverage.

Knowing which “game” you’re playing helps you invest time in the right activities.

### 3) It changes how you spend your time (and what to say yes/no to)
A practical time split:
- **TL-heavy:** design reviews, deep debugging, critical path code, architecture alignment.
- **EM-heavy:** 1:1s, hiring, planning, stakeholder syncs, incident process, coaching, performance.

If you don’t choose intentionally, urgent technical fires will consume your calendar and you’ll underinvest in team systems.

### 4) It improves decision-making under pressure
In infra, priorities shift due to incidents or capacity constraints.
- TL ensures the **right technical fix** (safe rollout, observability, correct trade-off).
- EM ensures the **right organizational response** (who works on it, what gets deprioritized, comms, postmortem follow-through).

### 5) It supports career growth and scalability
To grow beyond managing one team, you must increase leverage:
- As TL: leverage via architecture patterns and technical standards.
- As EM: leverage via leaders you develop, processes you build, and cross-org influence.

---

## When it’s important to be “both” (common in infra)
Many storage/networking groups need a **Tech Lead Manager (TLM)**—especially with small teams or high complexity.
If that’s you, be explicit:
- “I’ll own people + delivery, and I’ll still be the technical decision-maker for X areas.”
- Delegate or rotate technical ownership where possible (DRIs per subsystem).

---

## Quick self-check: which role do you need more *right now*?
You need more **TL focus** if:
- You’re seeing repeated incidents/regressions
- Designs are inconsistent or reviews are weak
- Technical debt is growing fast
- Performance/capacity issues are not understood

You need more **EM focus** if:
- Roadmap is slipping due to dependencies/confusion
- Team morale/on-call burn is rising
- Roles/ownership are unclear
- Hiring and talent development are lagging
- Stakeholders escalate often due to surprise/misalignment

---

If you tell me your current situation—team size, how much on-call load you carry, and whether you have a strong TL—I can recommend an ideal split of responsibilities and a weekly schedule that fits storage/networking realities.