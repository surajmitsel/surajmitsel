## Introduction 

Hi, I’m **Suraj Kumar Verma**. I have **16+ years** of software development experience across **cloud, networking, and storage**, and **~4.5 years** of experience as an **Engineering Manager/Engineering Leader**, managing teams of up to **15 engineers**. I currently work at **NetApp** as a **Senior Engineer-5** in the **ONTAP Core Software Group**. Previously, I was an **Engineering Manager at Cisco** in the **Cloud and Networking** organization.

My core strength is leading teams to deliver **scalable, SaaS and multi-tenant solutions**. I have experience working in **Kubernetes-based environments** and take strong ownership of **execution**—including roadmap alignment with PMs and directors, resource planning, risk mitigation, and stakeholder communication.

--------------
--------------

### What I believe in as a leader
- Building a strong leadership culture within the organization  
- Developing individual contributors  
- Coaching team members to succeed in their current roles and grow into future roles  
- Enabling cross-team collaboration opportunities  
- Making decisions based on **business impact**, not just technical considerations  
- Making decisions despite ambiguity  
- Bringing clarity and structure when things are chaotic  
- Escalating early when progress is blocked  

I have led multiple agile teams end-to-end, running ceremonies and driving **predictable delivery** through backlog planning, defect triage, and clear milestones.

On the technical side, I stay close to **architecture and design**.

--------------
--------------

### Technical experience
- **Cisco:** Led teams building **SD-WAN** solutions across **L3/L4 networking**. 
I led work spanning both the **control plane and data plane**, including high-speed internet connectivity using **IPsec-based data pipeline solutions**.  
- **NetApp:** Focused on improving the **ONTAP upgrade and revert user experience**, working on **cluster setup and networking**, and contributing to complex architectures such as **N-way HA** and **AIDE** requirements across ONTAP and compute nodes.

My hands-on background includes **C/C++**, **Python**, **Golang**, **Java/Spring Boot**, **microservices**, **REST APIs**, and cloud platforms (**AWS/Azure**).

As a people leader, I care deeply about building **high-performing, healthy teams**—including hiring new talent, coaching and mentoring, regular 1:1s, performance reviews, resolving conflicts and blockers, and supporting engineers in their career growth.

I’ve also handled multiple **customer escalations** and **on-call scenarios**, partnering with support and cross-functional stakeholders to drive resolution and deliver longer-term improvements based on customer needs and expectations.

### What I’m looking for
I’m now looking for an **Engineering Manager** opportunity at **NetApp**. Since joining, I’ve already supported leadership initiatives such as building the new team in Bangalore—helping with hiring, onboarding, and guiding new engineers. I believe I can provide significant value as a manager within the **CoreSW group**, combining **people leadership**, **execution excellence**, and **technical depth** to build reliable platforms, grow strong teams, and deliver measurable customer and business impact.

--------------
--------------

## What one thing you want to change in the NetApp in process or in a project management
- The document approval process (e.g., FS and ASUP) is lengthy and should be streamlined. I’m not suggesting it be removed entirely, but it should be significantly shortened because it slows down the development flow.
- The number of patches in certain releases is around 20, which is too high and should be reduced. The release cadence should move to a quarterly release cycle (ideally consistent with the cloud team as well), which would also align better with NetApp’s quarterly business results.
- Program reviews should be more focused on the CoreSW group, rather than long, broad reviews where attendees from other teams cannot maintain continuous attention.

--------------
--------------
## how do you handle the customer case if you have told want the resolution in 1 hour
Within an ideal 1-hour timeline, I would first clarify what is being asked and what “success” looks like. Then, based on that clarity, I would prepare my response.

I also need to be honest about what is realistically possible in one hour—most likely it would be a workaround or short-term mitigation, not a complete fix. If we’ve seen a similar issue with other customers, that information can also be useful to share, along with what worked in those cases.

--------------
--------------
## how do you manage the managers
As a senior manager, I need to focus on the organization’s strategy and ensure it is being executed by managers. I would expect the following:

- Escalate issues early—not only when deadlines are already at risk or have been missed.
- Take full ownership when delivery fails, and always come with a clear recovery plan. If there is a risk to delivering on time, the manager should surface it proactively and early.
- Be able to adjust schedules intelligently based on shifting priorities, especially when significant non-project work impacts execution.

--------------
--------------
## Conflict resolition if have come accross any

--------------
--------------
## how do you manage the high priority task in middle of the project execution
- first of all i assite the right impact of it is it a noise or having the real impact on the cutomer, revenue, security, complience outarge, who all waiting or impacted within org due to that work and what is their priorities againt it. 
- if any higher priority task comes in middle of the project then i need to pay the attaintion to it and then i keep the few options to handle that in mind
-  identify the person or group who can solve it quickely even if we need to starch the little bit on it provided i communicate to the people that will be rewarded for it.
- do i have the sufficent buffer in the project work which can help me to adjust with the priority work and also i make sure i communcate the plan in advace to the relevent stack holder about it.
- do i have the option to loan few resources from other manager to help to solve the priorty work and then give the credit to the person if he or she willing to strach upon as an goal to provide cross team collboration

1) Triage: confirm “high priority” vs “high noise”
Ask (quickly):

What’s the impact if we don’t do this now? (customer impact, revenue, security, compliance, outage)
What’s the deadline and why?
Is it blocking other critical work?
Who is the decision-maker / owner?
If it’s not time-critical, schedule it into the next planning cycle instead of interrupting current work.

2) Classify it into a lane (helps decision clarity)
Common categories:

P0 Incident / Outage → stop-the-line, immediate response
Time-bound commitment (regulatory / contract) → fast-track with a clear plan
Important enhancement (but not urgent) → prioritize in backlog, don’t disrupt execution
Random request → require intake and prioritization, avoid drive-by changes
3) Run a quick impact assessment (30–60 minutes, not days)
Document:

Scope and acceptance criteria (what “done” means)
Estimated effort and dependencies
Risks introduced by switching
What current tasks will be delayed/dropped
This prevents “priority inflation” and avoids hidden schedule damage.

4) Make a deliberate trade-off decision (don’t just add it on top)
You typically choose one:

Swap: remove/defer an equivalent scope item
Add capacity: temporarily add people/time (be careful—onboarding costs time)
Split: deliver a minimal viable fix now, full solution later
Defer: schedule it for next sprint/release if urgency isn’t real
Rule of thumb: if everything becomes priority, nothing is.

5) Re-plan: adjust the project plan and baselines
Update:

Sprint/backlog priorities (top-to-bottom ordering)
Timeline/milestones (new dates if needed)
Resource allocations
Risk register and dependencies
Keep changes visible so the team isn’t “silently” slipping.

6) Protect execution with a containment strategy
To avoid derailing the whole project:

Create a small “tiger team” to handle the urgent task
Keep the rest of the team focused on committed deliverables
Use WIP limits (don’t open 10 new tasks at once)
Ensure clear ownership: one person accountable for the urgent task

7) Communicate immediately and clearly (stakeholders + team)
Send a short update:

What the new priority is and why
What will move/delay as a result
New expected dates
Any decisions needed (scope trade-off, extra resources)
This prevents surprise escalations later.

8) Execute with a “minimum safe change” mindset
For urgent midstream work:

Prefer small, reversible changes
Add tests/monitoring where possible
Use feature flags, phased rollout, or canary releases (if applicable)
Define “done” and stop—avoid scope creep under urgency
9) Do a quick post-action review
After it’s handled:

What caused the interruption?
How to prevent recurrence (better discovery, intake process, monitoring, earlier risk surfacing)
Update process/guards (e.g., priority criteria, escalation path)

--------------
--------------
### Technical lead vs manager role why do you think it is improtant for you

I’ve enjoyed being a tech lead because I can influence architecture, quality, and technical decisions. Over time, I realized my strongest impact comes from scaling results through people and execution—setting clear direction, aligning with product, removing blockers, and building an environment where engineers can do their best work.
I’ve already been doing many of those responsibilities—hiring, mentoring, running agile execution, handling escalations, and driving cross-team alignment—and I find that work very motivating. I still stay close to architecture, but as a manager I can multiply impact by growing strong teams and delivering outcomes predictably. That’s why I want to focus on an Engineering Manager role.

I don’t plan to be hands-off technically—I’ll stay involved at the architecture and design level, ask the right questions, and ensure quality, but my main focus will be enabling the team to deliver.

`Being a Manager `yes. it is true i have worked on Technical role and as well as manager role both of them having their own challanges.
Manger role enables other to implement the project need your focus is more on driving the team to the success and identify the different possibility to bring best out of each individual. Give the motivation to the team and recognise and thankful to the effort they are putting to achive the common goal. Mentoring and choching individual so that my team always be on edge and sharpanning the skill. 

`Being a technical` lead i had to handle the technical outcome and engineering quality. Always need to improve architecture and technical knowlaege and adopt new technologies quickly.

-------------
-------------

### what is the most aspect of being a manager you like more

Here are a few strong ways to answer **“Which part of being a manager do you like most?”** Pick one that matches your style, then add a quick example.

## Option 1: Developing people (most common and strong)
**What I like most is developing engineers and seeing them grow.**  
Coaching someone through a tough project, helping them improve their design thinking or communication, and then watching them become more confident and independent is very rewarding. When individuals grow, the whole team’s output and ownership improves.

## Option 2: Creating clarity and execution in ambiguity (great for senior roles)
**I enjoy bringing clarity when things are ambiguous and driving predictable execution.**  
That includes aligning priorities with PMs and stakeholders, making trade-offs, identifying risks early, and removing blockers so the team can focus. I like turning “chaos” into an executable plan with clear milestones and accountability.

## Option 3: Building a healthy, high-performing culture
**I like building a team culture where people feel safe, accountable, and motivated.**  
Setting expectations, recognizing good work, encouraging strong engineering practices, and addressing issues early helps create a team that delivers consistently without burnout.

## Option 4: Multiplying impact through others (high-level framing)
**I like that management multiplies impact.**  
Instead of only delivering through my own code, I help multiple engineers succeed—through direction, coaching, staffing, and execution—so we deliver larger outcomes with better quality.

### A polished 30–40 second combined answer (recommended)
What I like most is **enabling people and execution**—helping engineers grow while making delivery predictable. I enjoy clarifying goals, aligning priorities with PMs, removing blockers, and coaching engineers so they can take strong ownership. When the team becomes more confident and operates smoothly, the impact is much bigger than what I could achieve individually.
--------------
--------------
### what is the improvement you have brought into the team since you joined netapp
- After joining the netapp, i have learned about the upgrade issues and challanges the orginazation were facing and also about the tiger team whoes aim was to provide the upgrade-revert solution and reduces the buzz in the fields
- Based on the customer ASUP data analysis i have decided along with the team to worked upon the Pause issues related to panic issues which was the frequent upgrade revert issues in the field there were multiple patters so we decided to solve the highest priority issues, worked upon 6 differnt type of enchements which really bring the stabilty in the upgrade issue.
- I had observerd the contractor team always dragging the bugs and issue for longer period of time and mutliple people in the team were not so productive because that the defect backlog was always high then i have worked with the team and decided to bring down those defects so that we can always have the time to work more on enhacements rather than working on defects
  
## how do you communicate with director and what are the aspect and things you share with your director in your one on one
- I have always have one on one communication with him regularly, 
i discuss about the current project direction which includes the current risk, mitigation, cross collborations, unplanned work which i am handling along with the project work

i always discuss if any orgnizational startegy changes, breif about any future roadmap etc. customer and marketing meeting impact on the roadmap.


### how do u handle low performer in your team
- when i notice some one is low performing i do few things like
 - skip gap analysis
 - if it needs specific training
 - explaning the goal and expectations clrealy and with clarifications of doubts
 - setting small milestones then the big goals and see if the person is able to adopt and see if the person is able to adopt and show case the improvement and result
 - Provide the feedback and see if any trasectory if it is creating a prograsive path then it would be a good sign.

 The next step is to provide

### have you done any layoff ?



### Any difficult situation how have faced 
