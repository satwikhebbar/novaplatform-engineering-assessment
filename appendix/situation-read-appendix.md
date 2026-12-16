# Situation Read appendix

This working analysis supports the [Situation Read](../situation-read.md). It draws on the assessment brief’s Background, Assessment Tasks, and Appendices A–C. Week 1 and Week 2 refer to the first two weeks in the Engineering Manager role. All verification checks are pending. Record the date, evidence source, and outcome as Supported, Contradicted, or Still open, then note what changes in the ranking or delivery plan.

- [Situation Read scorecard and assumptions](#situation-read-scorecard)
- [Roadmap review and Product discussion](#quarterly-roadmap-review)
- [Weighted roadmap order](#provisional-roadmap-order)

The scorecard ranks the underlying team problems. The roadmap review gives separate evidence about commitments, dependencies, and proposed fixes. Shared findings can inform both.

## Situation Read scorecard

Rate each dimension from 0 to 3. Use **2 × severity + urgency + breadth** for a score out of 12. Severity carries half the available points so a serious compliance or customer problem can rank highly even when it affects a single workflow.

| Dimension | 0 | 1 | 2 | 3 |
|---|---|---|---|---|
| Severity | No credible harm identified | Inconvenience or limited rework with a routine workaround | Meaningful customer delays, lost engineering capacity, or a missed delivery outcome | Serious consequences such as a multi-hour customer outage, a material hit to renewals, or failure to meet a binding compliance obligation |
| Urgency | No time pressure identified | Can wait until a later planning cycle | A decision or intervention is warranted in the next two weeks | A two-week delay could materially narrow viable options or leave material harm running |
| Breadth | No affected scope identified | One commitment, workflow, or service | Several workflows or squads | A shared constraint across the team's delivery or operations |

Judge severity by the consequence if the problem materializes or persists, using realized harm where available and a credible, specific scenario otherwise. Judge urgency by what changes if action waits two weeks, and breadth by which workflows, services, or squads are affected. The assumption IDs below point to the verification tables. On ties, prefer higher severity, then stronger direct evidence. For related problems, identify the distinct consequence and first management decision before giving both a top-three slot. For example, P04 covers the ability to ship and recover safely, while P05 covers repeat production faults and time lost diagnosing them. If the checks reveal a shared cause and intervention, treat that evidence as part of one ranked problem.

| Rank | Problem | Severity and basis | Urgency and basis | Breadth and basis | Score / 12 |
|---:|---|---|---|---|---:|
| 1 | P04 Release reliability | **3.** A failed release caused a four-hour customer outage. Assume gaps in verification or rollback could expose customers to similar harm (P04a). | **2.** Assume the next release needs a verification or rollback decision during onboarding (P04a). | **3.** Assume manual release and test constraints are shared across all three squads (P04b). | **11** |
| 2 | P03 DSAR compliance deadline | **3.** Assume missing the deadline could breach a binding obligation with material consequences and that the manual process offers no acceptable fallback (P03a). | **2.** With automation unstarted, clarify scope and capacity now. How much a two-week delay would cost depends on the latest safe start (P03b). | **1.** Score the stated DSAR workflow. Check whether Privacy/Compliance expects any other processes to be in scope (P03a). | **9** |
| 3 | P01 Roadmap versus capacity | **2.** Assume contention for specialists would delay committed work or displace reliability improvements (P01c). | **2.** Assume confirming the quarter position and squad loads now can change which work receives capacity (P01a, P01c). | **3.** Assume commitments and shared specialists constrain allocation across all three squads (P01c). | **9** |
| 4= | P02 Week 8 renewal at risk | **2.** A miss would be a meaningful delivery failure. Assume a later or phased launch and existing renewal channels may limit customer and business harm (P02b, P02c). | **2.** Waiting two weeks could use up time to agree on a later date or smaller scope. Reassess once vendor lead times, test slack, and any agreed extension are clear (P02a, P02b). | **2.** Assume the launch needs cross-squad handoffs across portal, identity, and policy work. Recheck against the agreed scope (P02b). | **8** |
| 4= | P05 Recurring incidents and slow diagnosis | **2.** Assume the three ETL-linked incidents and diagnosis delays consume meaningful response capacity (P05a, P05b). | **2.** Assume repeat failure modes remain open and need a mitigation decision now (P05b). | **2.** Assume multiple service paths or squads incur diagnosis or recovery work (P05a, P05b). | **8** |
| 4= | P08 Morale and risk escalation | **2.** Assume low morale is delaying escalation enough to affect delivery or release decisions (P08a). | **2.** Assume follow-through or support issues from the outage are still affecting the team and warrant action now (P08b). | **2.** Assume the effects on speaking up or recovery workload extend to several squads (P08a, P08b). | **8** |
| 7= | P06 AI and verification bottlenecks | **2.** Assume more AI-assisted changes could add meaningful review, test, and rework time (P06a). | **1.** Assume a two-week delay has limited consequence because no rollout or measurement decision is due in that window (P06b). | **2.** Assume verification bottlenecks affect multiple squads where AI-assisted changes would be introduced (P06a, P06b). | **7** |
| 7= | P07 Concentrated ownership | **2.** Assume coverage gaps could stall changes or recovery for critical workflows (P07a). | **1.** Assume no known rotation or absence will expose a critical gap in the next two weeks (P07a, P07b). | **2.** Assume coverage gaps span multiple critical workflows or squads (P07a). | **7** |

P03 and P01 tie on points. P03 leads on severity because a material compliance failure is the consequence being tested. An acceptable DSAR interim process could lower P03, and verified contention for the same specialists across commitments could raise P01. Capture those changes before finalizing the assessment's top three.

## P01 — Roadmap commitments may conceal capacity trade-offs

**Evidence.** Sixteen engineers across three squads have 14 commitments. Nine items are unstarted, #5 awaits legal sign-off, and the Android portion of #12 awaits design. Appendix A leaves squad ownership, allocations, and priority order unspecified. Platform work for gateways, tracing, ETL retirement, and automated regression tests is unstarted.

**Second-order problem.** If several commitments draw on the same people, the portfolio can appear on track while squads are already competing for capacity. Platform improvements can repeatedly lose time to feature commitments, preserving the same constraints that make the next quarter harder to deliver.

| Assumption | Verification within two weeks | What the result changes |
|---|---|---|
| P01a. Week 2 or 3 is a plausible planning scenario. Progress on #2 and #3 may include carryover. | Week 1. Check the quarter calendar and prior-quarter plan with Product. Compare the start dates for #2 and #3 with the quarter boundary. | Use the verified time remaining and carryover when assessing feasibility. |
| P01b. Reported completion may precede production availability. | Week 1. Ask a senior engineer what “done” means and check #3 against the latest production release record. | Distinguish work finished by a squad from commitments already delivered to customers. |
| P01c. Shared specialists, support work, and blocked work constrain the quarter plan. | Week 1. Map owners, contributors, and actual availability with each squad lead. Ask Product when the next allocation decisions are due. Week 2. Compare remaining effort and dependency dates with capacity, including support and planned leave. | Elevate this if demand exceeds capacity in a named squad or skill. Lower it if the commitments fit with room for support and platform work. |

## P02 — The Week 8 renewal promise may force a late scope or date decision

**Evidence.** The brief names the launch as at risk. The third-party identity integration has yet to start and appears as a dependency in #1’s notes. Appendix C also puts identity, policy data, and other downstream calls in the proposed renewal flow.

**Second-order problem.** If vendor lead times or squad handoffs surface late, Product has fewer credible choices about what to ship by Week 8, and verification time can get squeezed.

| Assumption | Verification within two weeks | What the result changes |
|---|---|---|
| P02a. The unstarted identity integration and verification are on the critical path, so the full Week 8 scope is likely to slip on the current plan. | Week 1. Walk the dependency plan and child tickets with the integration lead. Confirm ownership, vendor readiness dates, integration effort, and security and end-to-end test windows. Use the quarter date from P01a. | Confirm the forecast and when viable options begin to narrow. |
| P02b. The promised scope requires cross-squad handoffs. The commitment owner may accept a later date or a smaller Week 8 release. | Week 1. Map handoffs with the squad leads. Ask the Head of Product and Director of Engineering who received the promise, what scope it covers, who can change it, and which phased options are viable. | Confirm who needs to coordinate and whether the agreed date or scope provides enough slack to lower urgency. |
| P02c. Existing renewal channels may absorb a short delay. A material loss of renewals or breach of a customer promise is possible but unverified. | Week 1. Ask Product to review renewal volumes in the affected period, expected completion lift, any customer commitments, and what renewal options customers would have if launch slipped. | Raise severity if even a later or phased launch leaves a material customer or renewal consequence. |

## P03 — The DSAR deadline may leave too little time to establish a compliant path

**Evidence.** GDPR data subject access request (DSAR) automation (#6) is unstarted and carries a 12-week compliance deadline in Appendix A.

**Second-order problem.** If automation is required by a fixed date and there is no acceptable interim process, continued delay reduces room for implementation, verification, and Compliance sign-off. That can force a late reshuffle of other commitments while the deadline remains fixed.

| Assumption | Verification within two weeks | What the result changes |
|---|---|---|
| P03a. The date is fixed, and the existing manual process may be insufficient. | Week 1. Ask Privacy/Compliance and the current DSAR process owner for the exact date, source of the obligation, processes in scope, required outcome, sign-off criteria, consequences of missing it, and any acceptable interim process. | Keep this a strong top-three candidate if there is a firm near-term obligation and no viable interim path. Reassess the urgency if Compliance accepts an interim process. |
| P03b. The work lacks protected capacity or has unresolved prerequisites. | Week 1. Ask Product and the likely engineering owner why #6 has remained unstarted. Week 2. Walk backward from sign-off through data access, implementation, end-to-end verification, and named squad capacity. | Identify the latest safe start and whether a capacity or ownership decision is needed now. |

## P04 — A slow release process may compound the cost of each failure

**Evidence.** Releases are manual and monthly. Builds take 60 minutes, there is no CI/CD pipeline, and Appendix A reports zero automated tests. Last month’s failed release caused a four-hour customer-facing outage.

**Second-order problem.** If the monthly cadence batches changes and makes fixes hard to ship, each failure can leave more customers exposed for longer and consume capacity planned for the next release.

| Assumption | Verification within two weeks | What the result changes |
|---|---|---|
| P04a. Release batches are large, and manual verification or rollback contributes to release risk. | Week 1. Review the failed release and recent release records with a release owner. Trace batch size, candidate cutoffs, test coverage and effort, incidents, and time to roll back or ship a fix. Check the next candidate cutoff and when verification and rollback plans must be agreed. | Use the observed failure and recovery constraints and next release decisions to judge urgency. |
| P04b. Testing relies heavily on engineers, and improvements have repeatedly lost capacity. | Weeks 1–2. Map each squad's release path and ask engineers who tests releases, including contractors and partner staff. Walk one recent release and check prior CI and test proposals against planning decisions. | Establish which squads share the constraints and whether the bottleneck is staffing, prioritization, tooling, or another constraint. |

## P05 — Recurring incidents may keep draining capacity while diagnosis stays slow

**Evidence.** Distributed tracing (#10) is unstarted and described as needed for incident investigation. Legacy batch ETL (#11) is linked to three recurring incidents.

**Second-order problem.** If investigation remains slow and the ETL failures keep recurring, responders lose time that could go toward fixing the recurring faults. This can keep the team in a cycle of restoring service and deferring prevention.

| Assumption | Verification within two weeks | What the result changes |
|---|---|---|
| P05a. Gaps in production visibility materially slowed recent investigations. | Week 1. Reconstruct incident timelines with responders. Week 2. Walk an investigation using current logs, metrics, and tracing capabilities, and compare available features with what is configured. | Determine whether the main gap is instrumentation, access, adoption, or something outside observability. |
| P05b. The ETL incidents have a shared unresolved cause and create meaningful repeat support work. | Weeks 1–2. Review the three incident records with the ETL owner. Compare failure modes, customer impact, time spent, affected services and responding squads, and the status of corrective actions. | Establish whether repeat incidents justify elevating the risk and whether retirement or a smaller correction addresses it. |

## P06 — AI-generated work may add pressure at review and release

**Evidence.** Leadership is targeting a 25% engineering productivity improvement in two quarters. The build, test, and release constraints in P04 apply to AI-assisted changes too.

**Second-order problem.** If AI speeds up code authoring while review and verification are already constrained, the extra work can build up in queues or require more rework. Reported productivity can rise while fewer improvements reach customers safely per unit of effort.

| Assumption | Verification within two weeks | What the result changes |
|---|---|---|
| P06a. Review, testing, and release are material bottlenecks relative to authoring. | Week 1. Sample recently shipped changes across squads and compare authoring time, review wait, rework, test effort, and time to production. | Identify where extra output could create a queue and where AI could remove existing work. |
| P06b. The 25% target may lack an agreed baseline or quality measure, and there may be time to set both before expanding adoption. | Week 1. Ask the Director which outcome and baseline define the target, which squads are in scope, and when rollout or measurement decisions are due. Week 2. Check whether the definition accounts for rework and release quality. | Establish whether the target captures gains that survive review and release, and whether a decision is needed during onboarding. |

## P07 — Concentrated ownership may make delivery and support brittle

**Evidence.** The team has six permanent engineers, seven contractors, and three outsourcing partner engineers. Every squad has two permanent engineers. The brief gives no ownership or contract coverage details.

**Second-order problem.** If only a few people can explain key policy rules, approve changes, or restore services, routine absence or staff rotation can stall delivery and incident response. The engineers filling those gaps may then have less time to build backup ownership.

| Assumption | Verification within two weeks | What the result changes |
|---|---|---|
| P07a. Some critical workflows have single-person dependencies or limited backup coverage. | Week 1. Ask each squad lead who can independently change, approve, and recover critical workflows. Week 2. Check that map against recent reviews, on-call coverage, documentation, and handoffs. | Elevate where specific gaps are verified. Staffing mix alone gives no measure of coverage. |
| P07b. Engagement terms or planning incentives limit time for maintenance and knowledge transfer. | Weeks 1–2. Ask the Director how the staffing mix evolved and review scope and continuity expectations with the partner and contractor leads. Check upcoming rotations or planned leave against critical workflow coverage and maintenance work. | Identify the source of any gaps and whether one needs immediate coverage. |

## P08 — Low morale may make delivery and release risks surface later

**Evidence.** The brief explicitly links low morale to the failed release and reports no flagged attrition risk.

**Second-order problem.** If engineers feel less safe raising concerns or less confident that concerns will be acted on, managers can discover blockers later, even while reported progress appears healthy. Repeated late surprises can further damage trust.

| Assumption | Verification within two weeks | What the result changes |
|---|---|---|
| P08a. The outage or its aftermath has changed how engineers escalate concerns. | Week 1. In individual check-ins across the three squads, ask for examples of how concerns were raised before and after the outage. Compare accounts with the incident timeline and recent decisions about release risks. | Establish whether low morale is undermining escalation or release decisions, and which squads are affected. |
| P08b. Unresolved incident actions or uneven recovery work are prolonging the morale impact. | Weeks 1–2. Review post-incident actions and support workload with squad leads. Ask engineers which follow-through they have seen and what still gets in their way. | Determine whether the drag is ongoing and how it relates to P04 and P05. |

## Quarterly roadmap review

The item numbers match Appendix A of the brief. Each entry records the assumption to test, the evidence to gather within two weeks, and the decision it would inform.

### Stack-ranking session with Product

In Week 1, Engineering and Product build a common view of commitments, remaining work, squad capacity, and dependencies. Start the deadline checks for the [Week 8 renewal journey (#1)](#p02--the-week-8-renewal-promise-may-force-a-late-scope-or-date-decision) and [DSAR automation (#6)](#p03--the-dsar-deadline-may-leave-too-little-time-to-establish-a-compliant-path) in parallel. Confirm whether [premium payment integration (#3)](#p01--roadmap-commitments-may-conceal-capacity-trade-offs) is live or still needs release capacity. Share the evidence as it arrives so decisions with limited slack can happen promptly.

In Week 2, the Engineering Manager and Product counterpart review the [provisional roadmap order](#provisional-roadmap-order) and jointly order the remaining commitments:

1. Classify each commitment using the table below. Confirm its scope, date, who can approve changes, and latest safe start. Capture decisions that need the Director of Engineering, Privacy/Compliance, or a business sponsor.
2. Agree on the weights and revisit the five ratings below in light of the Week 1 evidence. Check whether changes to the least certain ratings would change the order, and record why the two leads resolve ties as they do.
3. Translate the weighted order into a delivery sequence using dates, remaining effort, team availability, and cross-squad dependencies. Make enabling work visible where it must start before a higher-priority outcome can ship.
4. Assign a rank and disposition to each remaining item: proceed, phase, defer, or escalate. Record the owner, date or decision trigger, smallest useful scope, and any unresolved assumption. Identify the items that move out if urgent work moves in.

The output is a single agreed roadmap order with delivery sequencing and explicit trade-offs. Use the evidence from that exercise when scoring the Situation Read candidates. For example, several items may substantiate the same release reliability problem, and #6 remains a provisional top-three situation concern until checked.

### Commitment

Commitment measures the strength of the obligation. Record the category, promised outcome, audience or authority, date, and who can approve a change. The category contributes to the weighted score. Use actual dates to schedule the work.

| Rating | Commitment | Roadmap application |
|---:|---|---|
| 3 | Mandatory obligation | Provisional for #6. The brief gives a 12-week compliance deadline. Confirm with Privacy/Compliance whether automation itself is required by that date and whether an interim path is acceptable. |
| 2 | Specific dated promise | #1 is promised for Week 8. Confirm the audience, scope, and who can agree to a change. |
| 1 | Quarterly plan commitment | Apply to the other open items until a stronger obligation is established. |
| 0 | No commitment identified | Use for proposed work outside the committed plan. |

### Provisional roadmap order

The proposed weights for discussion with Product are 25% topline, 20% direct cost savings, 15% engineering capacity, 15% risk reduction, and 25% commitment. Together, growth and direct savings account for 45%, and engineering capacity and avoided downside account for 30%. The four impact ratings carry forward from the first pass so the effect of the weighting is visible.

**Score out of 100** = (25 × topline + 20 × direct cost savings + 15 × capacity + 15 × risk reduction + 25 × commitment) ÷ 3. Each rating ranges from 0 to 3. Sort by the unrounded score. Dates, effort, and progress to date inform delivery sequencing.

| Rank | Appendix A item | Topline | Direct savings | Capacity | Risk reduction | Commitment | Score / 100 |
|---:|---|---:|---:|---:|---:|---:|---:|
| 1 | #6 GDPR DSAR automation | 0 | 0 | 1 | 3 | 3 | **45.0** |
| 2 | #1 Customer portal renewal journey | 3 | 0 | 0 | 0 | 2 | **41.7** |
| 3 | #11 Decommission legacy batch ETL | 0 | 1 | 2 | 2 | 1 | **35.0** |
| 4 | #13 Automated regression test suite | 0 | 0 | 3 | 2 | 1 | **33.3** |
| 5 | #10 Distributed tracing | 0 | 0 | 2 | 2 | 1 | **28.3** |
| 6 | #9 Policy search under 500 ms | 2 | 0 | 0 | 0 | 1 | **25.0** |
| 7 | #14 Cloud cost review and right-sizing | 0 | 2 | 0 | 0 | 1 | **21.7** |
| 8 | #7 API gateway consolidation | 0 | 0 | 1 | 1 | 1 | **18.3** |
| 9= | #12 Mobile app policy view | 1 | 0 | 0 | 0 | 1 | **16.7** |
| 9= | #4 Multi-language support | 1 | 0 | 0 | 0 | 1 | **16.7** |
| 9= | #8 Customer notification preferences | 1 | 0 | 0 | 0 | 1 | **16.7** |
| 9= | #5 Policy endorsement workflow | 1 | 0 | 0 | 0 | 1 | **16.7** |
| 13 | #2 Policy document generation v2 | 0 | 0 | 0 | 0 | 1 | **8.3** |

#3 premium payment integration is reported done. Verify production status and include any outstanding rollout in the delivery plan.

**Check the assumptions that could change the order.** The brief gives concrete incident and release pain, while several product initiatives have no stated commercial estimates. The earlier ratings also assume large engineering gains from regression automation and distinct benefits from tracing and ETL retirement. If ETL's direct savings rating drops from 1 to 0, its score drops to 28.3 and it falls behind regression tests. Validate the outcome of each investment against the same baseline. Where tracing and ETL cutover address the same incidents, score the additional benefit of doing both before committing to both.

### Provisional impact ranking

This table preserves the original unweighted impact baseline and the rationale for each of the four ratings used above. Use **0** when there is no basis yet to credit impact, **1** for limited impact or an early signal, **2** for meaningful impact on a customer segment, workflow, team, or service, and **3** for major impact on a core business outcome or across the platform or team. A 0 can change when evidence arrives.

Credit growth, retention, and customer reach under topline, direct savings in expected operating spend under bottom line, and engineering time returned under capacity. Credit avoided service, customer, or compliance harm under risk reduction, including the financial and reputational consequences of that exposure. For a single incident, responder time and customer downtime are distinct outcomes. Count each outcome once.

| Impact rank | Appendix A item | Topline | Bottom line | Capacity | Risk reduction | Total | Rationale for discussion |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | #13 Automated regression test suite | 0 | 0 | 3 | 2 | **5** | Starting from zero automated tests gives all three squads a potential source of recurring test capacity. Credit risk reduction on the assumption that the suite covers failure-prone customer flows. |
| 2 | #11 Decommission legacy batch ETL | 0 | 1 | 2 | 2 | **5** | Three linked incidents support the reliability case. The direct savings point assumes a net drop in recurring cloud spend after cutover. Verify it in the #14 cloud cost review (11c). |
| 3 | #6 GDPR DSAR automation | 0 | 0 | 1 | 3 | **4** | Assumes automation closes a material compliance gap and reduces engineering support for manual requests. Verify both with Privacy/Compliance and the process owner. |
| 4 | #10 Distributed tracing | 0 | 0 | 2 | 2 | **4** | Faster diagnosis could return responder time and reduce customer downtime if telemetry gaps materially delayed recovery. |
| 5 | #1 Customer portal renewal journey | 3 | 0 | 0 | 0 | **3** | Assumes the portal journey can materially improve renewal completion and retention. Product should validate the baseline volume and expected lift. |
| 6 | #9 Policy search under 500 ms | 2 | 0 | 0 | 0 | **2** | Recurring complaints show customer friction. Meaningful customer experience and retention impact depends on how widespread the affected searches are. |
| 7 | #14 Cloud cost review and right-sizing | 0 | 2 | 0 | 0 | **2** | Assumes the review can lead to meaningful net savings. Validate with billing and usage data, and count savings from adopted changes. |
| 8 | #7 API gateway consolidation | 0 | 0 | 1 | 1 | **2** | Fewer configurations may reduce engineering overhead and configuration failures. Check release and incident records. |
| 9 | #12 Mobile app policy view | 1 | 0 | 0 | 0 | **1** | Extends policy access to Android users. Confirm the affected audience and the value of a narrower release. |
| 10 | #4 Multi-language support | 1 | 0 | 0 | 0 | **1** | Regional growth is plausible. Confirm which users or market opportunities the languages unlock. |
| 11 | #8 Customer notification preferences | 1 | 0 | 0 | 0 | **1** | Better controls may reduce dissatisfaction. Check the complaint themes and the impact of a few categories. |
| 12 | #5 Policy endorsement workflow | 1 | 0 | 0 | 0 | **1** | Additional endorsement types could serve more customer needs. Verify demand, current workarounds, and any operational or compliance impact. |
| 13 | #2 Policy document generation v2 | 0 | 0 | 0 | 0 | **0** | The brief gives completion progress. Check the PRD and v1 support history for customer, cost, capacity, or risk outcomes to score. |

**Delivery discussion.** Confirm #6’s latest safe start and whether an approved interim path exists. Validate #1’s Week 8 scope, integration lead time, and verification window in parallel. Either could require action ahead of a higher-scoring item. Sequence tracing and gateway work based on the technical dependency check. #3 premium payment integration is reported done and is outside this forward-work ranking. Confirm whether it is live and account for any residual rollout work in the plan.

### Roadmap item verification references

| Roadmap item | Assumptions and first-two-week checks |
|---|---|
| #1 Customer portal renewal journey | [P02](#p02--the-week-8-renewal-promise-may-force-a-late-scope-or-date-decision) covers vendor and test lead times, phasing and approval, and the impact of moving the date. |
| #3 Premium payment integration | [P01b](#p01--roadmap-commitments-may-conceal-capacity-trade-offs) covers the definition of done and how to check production release records. |
| #6 GDPR DSAR automation | [P03](#p03--the-dsar-deadline-may-leave-too-little-time-to-establish-a-compliant-path) covers the deadline, any acceptable interim path, and the latest safe start. |

The remaining items have their own assumption and verification tables below.

### 2. Policy document generation v2

Appendix A reports v2 as approximately 70% complete.

| Assumption | Verification within two weeks | Decision it informs |
|---|---|---|
| 2a. v1 serves current needs well enough to defer the remaining v2 scope. | Week 1. Review the v2 PRD with Product for urgent v1 defects, customer commitments, or operational workarounds. Check support and incident records for corroboration. | Advance v2 if there is material exposure in v1. Otherwise compare its remaining value and cost with more urgent work. |
| 2b. The squad can pause or narrow v2 with tolerable restart cost, and engineers would see a switch to incident follow-up as worthwhile. | Weeks 1–2. Roundtable with the squad on incidents, escalations, and improvements they would back. Ask the v2 owner what remains, what could ship safely in a smaller slice, and what would be lost in a pause. | Decide whether to finish a slice, defer, or reassign capacity and agree how to explain the trade-off to the team. |

### 4. Multi-language support (3 languages)

The work is unstarted and was requested by regional markets.

| Assumption | Verification within two weeks | Decision it informs |
|---|---|---|
| 4a. Translations are available and string resources are sufficiently isolated for a small release. | Week 1. Inspect one representative flow with an engineer for string extraction, formatting, layout and fallback behavior. Confirm translation availability, ownership, and language QA effort with Product. | Judge whether the work can fit without taking capacity from higher-impact commitments. |
| 4b. The three languages mainly support regional growth, with fewer near-term consequences than core market needs. | Week 1. Ask Product about users affected, regional launch commitments, and expected growth. Compare the cost of delay with core-market and platform-wide items. | Keep the provisional lower position or move it up if market timing or customer commitments warrant it. |

### 5. Policy endorsement workflow

The item is in flight and legal sign-off for new endorsement types is blocking progress.

| Assumption | Verification within two weeks | Decision it informs |
|---|---|---|
| 5a. This extends an existing workflow, and current endorsements are adequately served. | Week 1. Review the request with Product and Policy Admin. Confirm which flows work today, who needs the new types, and any dated commitment or manual workaround. | Decide whether the extension can move down or needs protection in the plan. |
| 5b. Legal has the inputs it needs from Product and Engineering. | Week 1. Read the latest sign-off exchange and ask Legal what remains, who owns it, and when a decision is expected. | Supply missing inputs or plan around the confirmed sign-off date. |

### 7. API gateway consolidation

The platform runs three gateway configurations. Consolidation is unstarted.

| Assumption | Verification within two weeks | Decision it informs |
|---|---|---|
| 7a. Multiple configurations add deployment and diagnosis work, with larger constraints elsewhere in the release process. | Week 1. Ask senior engineers why the three configurations exist. Sample rollout and incident records for gateway-specific steps, delays, failures, and diagnosis gaps. | Move consolidation up if it materially limits release improvements or recovery. |
| 7b. Tracing can start across the current gateways with modest effort and reusable work. | Week 2. Review propagation support, integration effort, ingestion costs, and what survives consolidation with the observability owner. Trace a representative request if existing tooling permits. | Decide whether to start #10 before #7 or sequence a targeted gateway change first. |

### 8. Customer notification preferences

Customer Experience requested this item. It is unstarted.

| Assumption | Verification within two weeks | Decision it informs |
|---|---|---|
| 8a. The request is driven primarily by excess notifications, and a few categories could address most complaints. | Week 1. Review complaint themes and volumes with Product and Customer Experience. Compare two or three preference categories and changes to optional defaults with the most common requests. Confirm which messages must continue to reach customers. | Determine whether a small first iteration would provide enough value and where it ranks. |
| 8b. Even a small release needs a clear preference UX and consistent enforcement at send time. | Week 2. Walk the current notification flows with Design and Engineering. Identify the senders, where preferences would be stored and checked, and how the team would verify existing and required messages still behave correctly. | Estimate the real scope and choose categories and channels for a first release. |

### 9. Policy search under 500 ms

Appendix A links the unstarted item to recurring complaints.

| Assumption | Verification within two weeks | Decision it informs |
|---|---|---|
| 9a. Complaints may be narrower or less urgent than the recurring volume suggests. | Week 1. Review support and escalation tickets with Product. Check frequency, affected workflows and customer groups, severity, and current latency against the intended measurement for the 500 ms goal. | Rank the work based on business impact and customer friction. |
| 9b. The cause may need additional instrumentation, and the fix could range from tuning to a storage change with migration. | Weeks 1–2. Check prior diagnosis and current telemetry with the owning engineer. Follow a slow query through the request path and data store to see what evidence is missing and what changes are plausible. | Decide whether to rank a known fix, a short investigation, or a larger change with migration risk. |

### 10. Distributed tracing

Appendix A links tracing to incident investigations. It is unstarted. The [recurring incident hypothesis](#p05--recurring-incidents-may-keep-draining-capacity-while-diagnosis-stays-slow) covers the broader capacity impact.

| Assumption | Verification within two weeks | Decision it informs |
|---|---|---|
| 10a. Missing request visibility materially slowed recovery, and reducing investigation friction could ease the load on responders. | Week 1. Walk the four-hour outage and recent incidents with responders. Identify time lost to diagnosis versus mitigation or rollback, and ask what made the response harder on the team. | Rank tracing by the delay it could address and distinguish it from other recovery work. |
| 10b. The current observability setup can support tracing and a few incident-prone paths are clear first targets. | Weeks 1–2. Review installed tooling, enabled features, service coverage, and propagation with the platform owner. Map incident frequency and impact to likely starting paths. | Define the smallest useful pilot and any prerequisites from #7. |

### 11. Decommission legacy batch ETL

Appendix A links the unstarted decommissioning work to three recurring incidents.

| Assumption | Verification within two weeks | Decision it informs |
|---|---|---|
| 11a. Legacy ETL causes recurring incidents, and some entities may account for most of the failure and recovery effort. | Week 1. Compare incident records by entity, job, failure mode, and recovery effort. | Identify where retiring a subset would deliver the greatest reliability benefit. |
| 11b. A replacement may already be live for some workloads. Remaining cutover could involve migrations, application changes, or a maintenance window. | Weeks 1–2. Review the architecture and deployed jobs with pointers from senior engineers. Establish which workloads run where, whether the replacement is batch or streaming, and what readiness, reconciliation, rollback, and scheduling work remains. | Decide whether phased cutover is viable and what should be sequenced first. |
| 11c. Decommissioning legacy ETL will save money by reducing recurring cloud spend after cutover. | Week 1. Use the [#14 cloud cost review](#14-cloud-cost-review-and-right-sizing) to identify legacy ETL charges that will stop and subtract any added recurring costs from the replacement handling that workload. | Keep the direct savings point if billing and usage data support net savings. Drop it to 0 if the review finds no savings. |

### 12. Mobile app policy view

iOS is reported done. Android is waiting on design.

| Assumption | Verification within two weeks | Decision it informs |
|---|---|---|
| 12a. Some shared behavior or Android screens are stable enough to build while remaining designs are open. | Week 1. Review the iOS implementation and Android design gaps with Design and a senior Customer Portal engineer. Mark which screens and components can proceed with low rework risk. | Keep safe work moving where it fits the stack rank. |
| 12b. A smaller Android release can provide value while some design-dependent details follow later. | Week 1. Ask Product and Design which flows are essential and whether a smaller iteration meets the release commitment and user needs. | Choose a phased release or retain the full scope and replan when design is available. |

### 13. Automated regression test suite

Appendix A reports zero automated tests. Regression coverage can support the [release reliability hypothesis](#p04--a-slow-release-process-may-compound-the-cost-of-each-failure).

| Assumption | Verification within two weeks | Decision it informs |
|---|---|---|
| 13a. Existing manual scripts, recent regressions, and engineers' knowledge can seed a shared list of tests. AI can help draft cases and implementations from approved inputs. | Week 1. Find test scripts and defect records, and observe a manual release check as part of onboarding. Ask the Director which AI tools and inputs are permitted, including any use of test recordings. Week 2. Pair with an engineer to try a small test using approved inputs and review its result. | Select the first tests based on customer and release risk. Confirm where AI saves time after human review. |
| 13b. Unit tests can establish a fast feedback loop, with targeted higher-level regression tests covering critical user flows. | Week 2. As an onboarding contribution, pair on one critical flow. Map what can be exercised at unit level and where integration or end-to-end tests are needed. Check how to report coverage, runtime, and test reliability. | Build the first test slice and decide what signal would justify enabling gates later. |

### 14. Cloud cost review and right-sizing

The CFO requested the unstarted review.

| Assumption | Verification within two weeks | Decision it informs |
|---|---|---|
| 14a. Cost review is reactive, and recurring spend contains opportunities with different savings and effort. | Week 1. Look for previous reviews, then compare several months of bills, usage and anomaly reports, and existing reservations or prepaid commitments. Ask engineers for known opportunities and check the CFO's target and timing with Finance. Use an approved AI tool for synthesis if the inputs are permitted. | Establish an evidence-backed shortlist and whether an ongoing review cadence is warranted. |
| 14b. Some changes may fit the next maintenance window, while others require code or service changes and their own delivery slots. | Week 2. Validate estimated net savings and performance headroom with service owners. Split configuration changes from migrations and confirm rollout, rollback, and window availability. | Put ready, low-risk changes forward for the next suitable window and bring larger changes into the Product stack rank. |
