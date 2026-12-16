# AI-enabled engineering

With a 60-minute manual build and zero automated tests, generating code faster sends more unverified changes into already large monthly releases, where outages and rework can consume the time saved writing code. I’d build fast feedback and release safeguards in Q1, then use them to deliver more work concurrently in Q2, targeting **25% more accepted delivery per team engineering hour** while protecting release quality.

## Q1 — Build the safety checks and shorten feedback

| Priority | How it improves delivery | Proposed Q1 target |
|---|---|---|
| **Stand up CI and shorten the build.** Profile the build in Week 1, set up a shared runner, and put fast local checks in PR CI. Verify the exact build artifact before release. | Engineers and agents get an actionable result earlier and spend less time waiting on full verification. | **60 → 30 minutes** for a comparable full build and **P75 ≤10 minutes** for fast feedback, including queue time. |
| **Build the test pyramid with two-agent test authoring and review.** One agent writes unit tests from approved examples. A second independently reviews the assertions and failure cases. Engineers verify that the tests catch the intended failures. Add contract, integration, and critical journey checks. | Trustworthy checks support faster iteration and let the release owner retire equivalent manual checks. | **≥70% changed-code branch coverage** in pilot modules where measurable and **≥80% passing automation** for agreed critical release scenarios. |
| **Build feedback into each stage.** Version shared skills for spec and design verification, implementation, testing, code review, observability, and release in the repos. Check that major changes produce useful telemetry. | Engineers steer early runs and turn recurring corrections into reusable checks or instructions. Review starts with better evidence. | **20% lower median PR pickup-to-merge time** for comparable pilot changes, with change failure and deployment rework at or below baseline. |

Start one pilot across the 16-person team. **Policy Admin** owns domain tests, **Customer Portal** the first critical browser journey, and **Platform & Integration** shared CI and release evidence. Give each workflow a maintainer and backup, with permanent-staff architectural review and role-specific access for contractors and partners. Use roadmap item #13 and the next monthly release to put the checks to work. Protect capacity for **Week 8 renewal** and the **12-week DSAR deadline**, using the pilot to develop identity contract tests and synthetic cases for Compliance-approved outcomes. [Pilot scope and delivery constraints](appendix/ai-enabled-engineering-appendix.md#pilot-scope-and-ownership)

## Q2 — Run more work concurrently and expand what agents can handle

| Priority | How it improves delivery | Proposed Q2 target |
|---|---|---|
| **Build our AI-driven development lifecycle on an open-source orchestration base.** Use the runtime to build our own repo-versioned workflows, approval gates, and recovery and spend controls. | Independent changes progress in parallel from approved spec to review-ready evidence, with a named engineer approving merge. | **All three squads use it for live delivery.** In the final four weeks, **≥50% of eligible low-risk changes** go through team-built workflows. |
| **Extend to medium-risk work.** A named engineer approves design, failure cases, merge, and rollout. Agents prepare the change, tests, and telemetry. | Engineers retain consequential decisions while agents handle repeatable work. | A **defined medium-risk workflow in live use**, **≥80% changed-code branch coverage** in adopting modules where measurable, and **≥95% passing automation** for critical release scenarios. |
| **Enrich live alerts and route straightforward fixes.** Page on-call immediately while an agent gathers telemetry, deployment history, and runbook context. Allow approved reversible runbook actions and send code fixes through human review. | On-call gets usable evidence sooner and can focus on diagnosis and mitigation. | **25% lower median alert-to-usable-context time** for comparable live alerts. |
| **Scale against delivery and quality.** Check review queues and rework before increasing concurrency. | Faster implementation translates into accepted work instead of a larger queue. | **25% more accepted delivery per team hour** and **35% lower median PR pickup-to-merge time** in comparable adopting workflows. **No increase** in change failure, deployment rework, or 14-day escaped regression rates. |

## How I’d demonstrate the 25%

- **Count accepted outcomes per 100 team engineering hours.** Count each outcome once when it is live and the intended owner accepts it. Weight comparable work by baseline effort and include all permanent, contractor, and partner hours, including review, incidents, and upkeep. Moving from **8 to 10 units per 100 hours** is a 25% gain.
- **Size the opportunity in the first two weeks.** At the same work mix, delivering the baseline workload in **80 hours instead of 100** raises productivity by 25%. For example, if eligible workflows account for 50 of those hours and take 45% less effort, they free 22.5 hours. After 2.5 hours of added upkeep, the team gets 20 hours back. This is an illustrative case. Sample actual work and effort across squads, compare like tasks with and without agent assistance, and check that release capacity and ready work can turn the time returned into accepted outcomes.
- **Judge the result at the end of Q2.** Compare with a pre-rollout baseline covering comparable release windows and explain staffing and work-mix shifts. Faster checks and shorter PR times are early signals. Claim the gain if accepted delivery per hour rises by at least 25% and change failure, deployment rework, and the share of outcomes with a confirmed regression within 14 days stay at or below baseline. Show counts and severity because monthly releases give few observations. Compare AI and CI spend with net hours returned, and keep the team-level result provisional if the baseline or quality evidence is too thin. [Metric definitions](appendix/ai-enabled-engineering-appendix.md#metric-definitions-and-instrumentation) · [Assumptions and verification](appendix/ai-enabled-engineering-appendix.md#assumptions-and-first-two-week-verification)

## How I’d lead the initiative

I’d show useful results early, then let engineers closest to the work choose what to improve next. Making shared workflows better is first-class sprint work. We’ll celebrate each step a teammate can now reliably delegate. I’ll set priorities and safety boundaries, use delivery and quality evidence to steer toward business needs, and sponsor larger investments with an explicit roadmap trade-off. Squad and release owners make the day-to-day scenario and evidence decisions.

## What I would not do

- **Reward commits, PR counts, generated lines, or seat utilization** → Activity can rise while customer delivery stalls and review queues grow.
- **Scale concurrency ahead of reliable checks** → Failures accumulate across changes and erase the time gained.
- **Commit early to a hosted orchestrator** → Unproven approval and workflow choices become costly to change or migrate.
- **Treat coverage as proof of test quality** → Weak assertions can clear a gate while critical behavior stays unprotected.
- **Remove human approval before both risk tiers have proved their loops** → Unresolved decisions can reach production. Any relaxation starts with a narrowly approved low-risk class, and medium-risk rollout stays with a named engineer.
- **Use unvetted AI tools on regulated data without Security and Compliance sign-off** → Sensitive data can leave approved handling boundaries, triggering investigations and disrupting delivery.
- **Use identical rollout and review arrangements across engagement types** → Shorter exposure to architectural decisions can multiply inconsistent patterns. Use shared repo guardrails, role-specific access, and permanent-staff architectural review.
- **Let alert agents improvise production actions or delay paging** → A mistaken diagnosis can compound customer impact and slow recovery.
