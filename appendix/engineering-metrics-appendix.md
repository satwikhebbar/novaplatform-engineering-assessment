# Engineering Health and Delivery Metrics appendix

This longlist supports the engineering health and delivery metrics task in the assessment brief. Problem references (P01–P08) and roadmap item numbers refer to the [Situation Read appendix](situation-read-appendix.md). Week 1 and Week 2 refer to the first two weeks in the role. All checks are pending. Start with source records, telemetry, or direct observation. Use conversations to interpret gaps, uncover undocumented context, and make decisions. Record the date, evidence source, and outcome as Supported, Contradicted, or Still open. Verify the data sources and the decision each metric would inform before selecting the three metrics to instrument immediately.

## Metric longlist

| Metric | Signal | Initial collection approach |
|---|---|---|
| [Time to restore service](#time-to-restore-service) | Lagging reliability outcome | Incident record and monitoring timestamps, with a DORA view for failed deployments |
| [Deployment frequency](#deployment-frequency) | Lagging delivery outcome | Count from the existing release log |
| [Change failure rate](#change-failure-rate) | Lagging release outcome | Tag failed deployments in the release log |
| [Change lead time](#change-lead-time) | Lagging delivery outcome | Sample now and automate once cadence increases |
| [Deployment rework rate](#deployment-rework-rate) | Lagging release outcome | Tag incident-driven deployments in the release log |
| [Automated regression coverage of critical journeys](#automated-regression-coverage-of-critical-journeys) | Leading release readiness indicator | Read results from the test runner as checks are added |
| [Age of open delivery blockers](#age-of-open-delivery-blockers) | Leading delivery risk indicator | Sample manually and test whether the work tracker can produce a reliable cross-squad view |
| [Forecast slack for dated commitments](#forecast-slack-for-dated-commitments) | Leading delivery risk indicator | Capture weekly forecasts and calculate days to spare |
| [Build feedback time](#build-feedback-time) | Leading delivery constraint indicator | Time the existing build command |
| [Manual release verification effort](#manual-release-verification-effort) | Lagging effort measure for a release | Estimate active web testing time and capture work outside the browser |
| [Customer journey success rate](#customer-journey-success-rate) | Lagging customer experience outcome | Validate a journey and its outcome events with Product and the owning squad |
| [Endpoint latency percentiles](#endpoint-latency-percentiles) | Lagging service performance outcome | Use request duration metrics by endpoint, starting with policy search |

## Near-term ranking rubric

Score each metric for the next **four to six weeks**, including the next monthly release and the near-term decisions on renewal and DSAR. Score the uses of the measurement separately from the return on setting it up. A good metric can be useful in a team conversation and still earn little near-term return from new instrumentation if an existing record already answers the question.

| Dimension | 0 | 1 | 2 | 3 |
|---|---|---|---|---|
| **Team culture** | No clear behaviour to reinforce | Raises awareness but gives the team little agency | Reinforces a specific practice in one part of the work | Makes a specific behaviour visible and gives the team a recurring opportunity to act on it |
| **Visible progress** | No interpretable baseline or repeat observation in the window | Isolated observations or a change the team is unlikely to see yet | Repeat observations show movement, with context needed to interpret it | Repeated, comparable observations can show whether planned work is helping |
| **Stakeholder case** | No named audience or decision | Provides background for a related decision | Supports a named decision alongside other evidence | Directly connects a current investment or trade-off to customer impact, capacity, or a dated commitment |
| **Near-term ROI** | New instrumentation adds little in this window | Useful to log or sample now; the case for recurring instrumentation depends on a later change | Feasible effort buys a useful baseline or sharper prioritization in this window | A lightweight setup or clear operational need makes the evidence worth collecting ahead of an imminent, material decision |

**Score out of 15** = Culture + Progress + Stakeholder case + 2 × Near-term ROI. Each of the three intended uses gets 20% of the available points. Near-term ROI gets 40% because this ranking decides where to put the first instrumentation effort. Break ties by ROI, stakeholder case, culture, then progress. Treat the scores as provisional until the first-two-week checks establish source quality and the next decision date.

### Provisional ranking

| Rank | Metric | Culture | Progress | Stakeholders | ROI | Score / 15 |
|---:|---|---|---|---|---|---:|
| 1 | [Time to restore service](#time-to-restore-service) | **3.** Centers incident reviews on what helped or delayed verified customer recovery. | **1.** The four-hour outage provides a baseline case. Incident volume may be too low to show a trend soon. | **3.** Time spent detecting, diagnosing, and mitigating can substantiate the case for targeted observability or rollback work. | **3.** Capture reliable timestamps and links ahead of the next release. Missing evidence is difficult to reconstruct after an incident. | **13** |
| 2 | [Automated regression coverage of critical journeys](#automated-regression-coverage-of-critical-journeys) | **3.** Reinforces protecting the scenarios that matter before shipping. | **3.** Candidate runs can show concrete progress from zero automated tests as the first checks land. | **3.** Shows Engineering and Product which customer risks the regression investment addresses and where safeguards are still needed. | **2.** QA recordings could speed up drafting the scenario list. The metric still depends on quick agreement about what is critical and time to implement the first checks. | **13** |
| 3 | [Manual release verification effort](#manual-release-verification-effort) | **3.** Makes shared, often invisible release work visible and focuses improvement on reducing it collectively. | **2.** A baseline and subsequent releases can show movement. Compare releases with similar verification scope. | **3.** Engineer-hours give the Director a capacity case for automation and an outcome for an AI-assisted test pilot. | **2.** A checklist can establish the baseline cheaply. A reliable web-activity estimate needs calibration and supplemental capture. | **12** |
| 4 | [Endpoint latency percentiles](#endpoint-latency-percentiles) | **2.** Encourages squads to look at slow requests customers experience and check performance after changes. | **2.** Telemetry can provide repeated observations quickly. The policy search fix is unstarted and the target definition needs confirmation. | **3.** Ties #9 directly to complaints and helps Product prioritize the improvement once the 500 ms target is defined. | **2.** A baseline is quick if gateway or service distributions already exist. Its first use is to size and diagnose a specific problem. | **11** |
| 5 | [Build feedback time](#build-feedback-time) | **2.** Encourages shorter feedback loops and surfaces waiting the team may have normalized. | **3.** Comparable builds run often enough to show movement quickly if the team makes a targeted improvement. | **2.** Repeated build timings can justify CI or build work once paired with how often engineers wait. | **2.** Timing the current build is cheap. The return depends on whether the reported 60 minutes is a frequent bottleneck. | **11** |
| 6 | [Forecast slack for dated commitments](#forecast-slack-for-dated-commitments) | **2.** Reinforces making forecasts and trade-offs explicit early. | **1.** The team can review it weekly, but shifts may reflect revised estimates or scope before they show a delivery improvement. | **3.** Gives Product and Privacy/Compliance a concrete basis to protect capacity or make a scope or date decision. | **2.** A weekly snapshot helps once the forecasts are credible. The plan walkthrough and blocker review already cover much of the immediate decision. | **10** |
| 7 | [Age of open delivery blockers](#age-of-open-delivery-blockers) | **3.** Reinforces raising dependencies early and giving them an owner. | **2.** A weekly view shows what has cleared and what is aging. Read changes with blocker disposition and milestone slack. | **3.** Gives Product and Engineering a named dependency for escalation, capacity changes, or phasing. | **1.** Reliable cross-squad reporting may require workflow changes, cleanup, and consistent recording of start dates and deferrals. A manual view supports the immediate milestone decisions while we test setup effort. | **10** |
| 8 | [Change failure rate](#change-failure-rate) | **3.** Gives the team a reason to review release failures together and improve safeguards. | **1.** A monthly denominator makes the rate swing sharply. The raw counts are more informative in the near term. | **2.** A release record adds context to the case for safer rollout or verification. | **1.** A manual tally answers the immediate question. The next few releases add little volume for automated reporting. | **8** |
| 9 | [Customer journey success rate](#customer-journey-success-rate) | **2.** Connects service health to whether customers complete a workflow. | **2.** Journey telemetry could show changes quickly once the team can distinguish eligible attempts and outcomes. | **2.** Product and Customer Experience could use it to size degradation once they agree which journey decision it informs. | **1.** Coverage and ownership need confirmation. A targeted customer-facing check can support the immediate recovery work. | **8** |
| 10 | [Deployment frequency](#deployment-frequency) | **2.** Reinforces the direction of smaller, safer releases. | **1.** A monthly release cadence yields few observations until the delivery process changes. | **2.** Establishes the baseline for discussing release automation and smaller batches. | **1.** The release log already gives the team the count it needs now. | **7** |
| 11 | [Change lead time](#change-lead-time) | **2.** Encourages looking at time to reach customers, including queues outside coding. | **1.** The monthly release window obscures progress in earlier stages. | **2.** A sample can show how much time is spent waiting for release and inform investment in a better release process. | **0.** Sample a few changes now. A recurring commit-to-production feed earns its setup once deployment cadence increases. | **5** |
| 12 | [Deployment rework rate](#deployment-rework-rate) | **2.** Makes incident-driven deployments visible as unplanned work. | **1.** Few releases and potentially fewer remedial deployments limit the trend. | **1.** Adds context to the release picture. Incident timelines and failed release records support more immediate decisions. | **0.** An incident tag in the existing log captures the evidence; dedicated instrumentation adds little at this cadence. | **4** |

The first three cover recovery, release readiness, and verification capacity. Use recovery timelines after incidents to choose between improvements to detection, diagnosis, and mitigation. Review passing evidence for critical scenarios before release, then compare manual hours across candidate runs with comparable scope to see whether automation returns capacity.

The two testing measures inform different decisions from the same release evidence. If a timed run shows low manual effort or a weak baseline, manual verification effort drops. If the tracker already supports reliable cross-squad reporting and squads record blockers consistently, reassess blocker age for immediate instrumentation. If the outage timeline shows that recovery timestamps are already captured reliably, lower the incremental ROI of new recovery instrumentation.

## Time to restore service

**Definition and use.** Elapsed time from the start of customer impact to verified restoration for each customer-impacting incident, including failures unrelated to a release. Capture detection and mitigation timestamps to see where time went. Show each incident and the observation count before relying on a mean. Last month's four-hour outage is one observation (P04, P05, #10).

**Instrumentation.** Use the incident tracker as the record for impact start, detection, mitigation start, and verified restoration. Link the monitoring events and use their timestamps where they capture the customer impact. Have the incident lead confirm the timeline and flag any estimated timestamps. Calculate duration in the tracker report or from its export. For the DORA view, link deployments that caused impairment and required intervention, and measure from the failed production deployment timestamp to verified restoration. Keep the impact-start timestamp separate so the customer-impact clock is also available. [DORA’s software delivery performance metrics](https://dora.dev/guides/dora-metrics/)

| Assumption | Verification within two weeks |
|---|---|
| Detection, diagnosis, or mitigation took enough time during the outage for a breakdown to change what we fix. | Week 1. Reconstruct the timeline from the incident tracker, alerts, and release log. Ask responders about delays the records leave unexplained. |
| Customer-impacting incidents are logged and formally reviewed or audited, with accessible records that can link to monitoring and releases. | Week 1. Read the incident procedure and inspect the outage record for review history and links to alerts and releases. |
| A customer-facing signal can establish when service recovered. | Week 2. Compare a representative alert or journey check with support reports and the responders’ restoration timestamp. |

## Deployment frequency

**Definition and use.** Count production deployments per application or service over a consistent period, including hotfixes. At monthly cadence, start with counts from the release log and use them to see whether the verified release process supports smaller, more frequent changes (P04).

**Instrumentation.** Count distinct production deployment IDs in the existing release record. If it is a checklist or spreadsheet, use a manual tally. Apply the same counting rule to coordinated rollouts and retries each time. Reuse production deployment events for automatic reporting when a pipeline exists.

| Assumption | Verification within two weeks |
|---|---|
| The monthly cadence applies to the services in scope, with possible exceptions for hotfixes. | Week 1. Compare recent rollout records for the three squads and identify any off-cycle releases. |
| The release log identifies which changes actually reached production. | Week 1. Reconcile a recent scheduled deployment and an off-cycle change, if available, against production rollout evidence. |

## Change failure rate

**Definition and use.** Production deployments requiring immediate intervention because of a deployment-caused impairment divided by total production deployments in the same scope and period. Publish the numerator and denominator alongside the rate. Use the failures to review verification and rollback gaps (P04).

**Instrumentation.** Have the release owner mark the failed deployment and link the incident, rollback, or hotfix record in the existing release log. Calculate the ratio from that log. Where the link is missing, compare the incident timeline with the production rollout and rollback records. Use the release owner's judgment if attribution remains ambiguous.

| Assumption | Verification within two weeks |
|---|---|
| Deployment-caused impairments requiring intervention can be distinguished from unrelated incidents. | Week 1. Trace last month's outage and one other intervention, if available, from incident to release and mitigation. |
| The release log captures failed rollouts as well as successful ones. | Week 1. Compare the available deployment history with the release log and rollback records. |

## Change lead time

**Definition and use.** Elapsed time from a code commit to the first successful production deployment containing it. Sample now to distinguish time spent waiting for the monthly release from other delivery delays. Start recurring reporting once deployment cadence increases (P04, P06).

**Instrumentation.** Join Git commit timestamps to the first successful production rollout by release tag, artifact manifest, or deployed commit SHA. Trace a small sample manually. Use the same join for automation when deployment metadata is reliable and reporting cadence warrants it.

| Assumption | Verification within two weeks |
|---|---|
| The monthly release window accounts for a meaningful share of current lead time. | Week 1. Trace several shipped changes and compare time waiting for release with time spent in build and verification. |
| Production rollout records can be mapped back to the commits they contain. | Week 1. Take a recent production version and trace it to a tag, manifest, or deployed SHA. |

## Deployment rework rate

**Definition and use.** Unplanned production deployments made in response to production incidents divided by total production deployments in the same scope and period. This counts the remedial deployment. Change failure rate counts the deployment that caused the impairment. Use the two counts to discuss how incidents disrupt planned release work (P04, P05).

**Instrumentation.** Tag an off-cycle deployment as incident-driven in the existing release log and link the incident ID. Use the same denominator as change failure rate. Publish raw counts while volume is low.

| Assumption | Verification within two weeks |
|---|---|
| Some production incidents lead to unplanned deployments that are distinguishable from scheduled releases. | Week 1. Check how recent incidents were mitigated and whether release records show the reason for any resulting hotfix. |

## Automated regression coverage of critical journeys

**Definition and use.** Critical scenarios with a passing automated check on the current release candidate divided by the scenarios agreed for the release scope. Version the scenario list and show the count alongside the percentage. Use missing or failing checks to decide where to add coverage or retain manual verification before release (P04, #13).

**Instrumentation.** Give each critical scenario an ID and map it to the automated checks that exercise it. Start with one check in the test environment and capture its result against the scenario ID and candidate version. Run the suite from the current release process and publish results before a CI pipeline exists. Count missing, failing, and unrun checks as scenarios without passing evidence. Record exceptions in the release checklist.

**Drafting the scenario list.** If browser session recordings are available from pre-release manual regression testing in the test environment, locate a small sample tied to a test run and candidate version. Use the recordings to extract flows, variants, and visible outcomes. Cross-check with test scripts and defect history for expected assertions and risk cases that were skipped, uncommon, or outside the web app. Give QA, squad leads, and Product a draft to review and ask them to resolve which scenarios would change a release decision. Use scripts and defect records to draft the list if recordings are unavailable or too hard to attribute.

| Assumption | Verification within two weeks |
|---|---|
| Browser session recordings are available and can be linked to manual regression runs and release candidates. | Week 1. Check the web app’s analytics and test-run records for recordings, then match a sample to a run and candidate version. |
| A small recording sample can reduce the effort to produce a reviewable scenario list. | Week 1. Extract scenarios from a few sessions and compare the effort and findings with the corresponding scripts and defects. |
| A short list of high-risk scenarios can cover the most important release decisions. | Week 2. Review the evidence-backed draft with QA, squad leads, and Product to resolve which omitted or failing scenarios would change a release decision. |

## Age of open delivery blockers

**Definition and use.** Calendar days since a dependency first prevented progress on an active commitment. Measure each underlying blocker once and review open blockers by squad and milestone, ordered by age with delivery slack visible. Use the view to decide who can unblock work and when it needs escalation (P01–P03).

**Instrumentation.** Start with a small manual view for renewal and DSAR. The engineer who encounters the blocker records when it began impeding work. The delivery owner confirms the milestone, assigns a dependency owner, and links other affected tickets to the same blocker. Record when the blocker is resolved or its work is deferred. Exclude deferred work from the active view and preserve its history. Open a new linked active period if the work resumes and is still blocked. Automate the weekly view if existing fields and history can support these rules. Estimate setup effort first if a new workflow, custom reporting, or a backfill would be needed.

| Assumption | Verification within two weeks |
|---|---|
| Shared or external dependencies are blocking work early enough for escalation to improve the outcome. | Week 1. Trace renewal and DSAR dependencies in the roadmap and work tracker. Check dated handoffs and where a decision can still change delivery. |
| The tracker may lack consistent fields and queryable history across squads for blocked-since date, owner, shared dependency, milestone, and deferral. | Week 1. Inspect each squad's tracker configuration and try a read-only query or export for active and deferred issues linked to the same milestone. |
| Existing history may record when work was marked blocked later than when progress actually stopped. | Week 1. Compare a few blocker transitions with dated issue comments and dependency updates. |
| A common workflow and cross-squad report may require more setup and adoption than the initial manual view. | Week 2. Test whether a saved query can deduplicate shared blockers, exclude deferred work, and handle resumed work. Estimate configuration, cleanup, and recurring upkeep for any gaps. |

## Forecast slack for dated commitments

**Definition and use.** Calendar days from forecast production readiness to the agreed commitment date. Negative slack signals a forecast miss. Include verification, sign-off, and the first feasible production release window in the forecast. Start with Week 8 renewal and the 12-week DSAR deadline. Use the trend to decide when to phase scope, move capacity, or escalate a date decision (P01–P03).

**Instrumentation.** Store commitment and forecast dates on the milestone record. Have the delivery owner update the forecast weekly and after material changes. Calculate slack in the tracker or a spreadsheet export and retain dated snapshots. Record agreed changes to the commitment date so prior forecasts remain interpretable.

| Assumption | Verification within two weeks |
|---|---|
| The renewal and DSAR dates refer to agreed outcomes with documented scope and acceptance criteria. | Week 1. Read the renewal launch commitment and DSAR compliance record. Ask Product or Privacy/Compliance to resolve gaps that affect the forecast. |
| Squad leads can make a forecast that includes dependencies, approvals, and a feasible release window. | Week 2. Work backward from both dates and compare the forecast with vendor readiness, test time, and the release calendar. |

## Build feedback time

**Definition and use.** Elapsed minutes from starting a representative build to a usable artifact or an actionable failure. Compare like builds and show the run count. Use the measured delay and its frequency to decide how much to invest in faster build feedback (P04, P06).

**Instrumentation.** Wrap the existing build command to record start, finish, outcome, build type, and whether the cache was warm. Write a structured local record or send it to the existing build log. Keep local and shared builds identifiable. Reuse the same fields in CI when available.

| Assumption | Verification within two weeks |
|---|---|
| The reported 60 minutes is representative of builds engineers wait for frequently. | Week 1. Check build logs for duration and frequency, then observe a normal build to see which steps block progress. |
| A shared build entry point can emit timestamps and outcome with little setup. | Week 1. Time one run through the existing script and check that a failed run also produces a measurement. |

## Manual release verification effort

**Definition and use.** Total active person-hours spent on manual verification across all candidates for a release. Use the figure to estimate capacity returned by automation, alongside which scenarios were verified and how many candidate rounds ran (P04, P06, #13).

**Instrumentation.** Use an automated estimate if the test web app already logs timestamped user actions, such as clicks, form submissions, and user-triggered navigation. Use a release verification run ID or a defined test window and tester roster to isolate verification work. Link the actions to the release candidate and a stable tester ID. Filter out automated runs and background activity.

1. Sort each tester's events by time. Group by session if a session ID exists. Within a session, credit the elapsed time between adjacent actions only when the gap is at or below an initial five-minute idle threshold. A longer gap starts a new activity interval. Include short idle periods inside an interval because they can represent reading or checking a result.
2. Merge overlapping intervals for the same tester across tabs or sessions, then sum across testers and divide by 60 to get person-hours from person-minutes. Two testers active for 30 minutes contribute one person-hour. Single-event intervals contribute zero measured minutes. Use explicit verification start and stop events to cover the edges of an interval if those events are available.
3. Record verification away from the web app in the release checklist. Examples include mobile checks, API calls, database reconciliation, and reviewing evidence. Count only time outside the measured web intervals. If events lack reliable tester or candidate attribution, use the checklist for the baseline and pilot the telemetry estimate on one verification run.

Report the browser estimate and supplemental effort as separate inputs so changes in telemetry coverage are visible. Calibrate the idle threshold against observed verification before comparing releases. Report at release level for team planning. The tester identifier is needed to deduplicate activity.

| Assumption | Verification within two weeks |
|---|---|
| Manual verification consumes enough engineering time for automation to return meaningful capacity. | Week 1. Inspect the last release checklist, test results, and candidate history for total verification effort. Time a representative run if effort was unrecorded. |
| Activity logs for the test web app can identify human actions, tester, and candidate or verification window. | Week 1. Perform a short test flow and check that its logged actions can be attributed to the tester and run and distinguished from automation. |
| Short-gap session estimates capture web verification reasonably well and the checklist can cover other work. | Week 2. Compare the estimate with one observed, timed verification run and adjust the gap rule or capture method. |

## Customer journey success rate

**Definition and use.** Successful eligible journey attempts divided by all eligible attempts. Start with one workflow where Product or the owning squad would act on the number. For policy search, agree what constitutes a valid search and count a correctly returned empty result as success if that is expected behavior. Product and Customer Experience can use the measure to assess customer impact, and the squad can use it to verify recovery (P04, #9).

**Instrumentation.** Join journey start and outcome events using an attempt ID, or derive the outcome from service telemetry if a single request represents the whole attempt. Define how to count retries, timeouts, and attempts with missing outcomes. Compare with support reports. Use a synthetic check for a controlled journey where it helps verify recovery, while keeping synthetic results distinct from customer attempt counts.

| Assumption | Verification within two weeks |
|---|---|
| An owner can name a critical journey and a decision that its success rate would change. | Week 1. Use support tickets and roadmap evidence to identify a candidate, then agree with Product and the service owner what action a drop would trigger. |
| Telemetry can distinguish successful outcomes, failures, and eligible attempts. | Week 2. Trace sample successful, empty, and failed searches through the available events or service logs. |

## Endpoint latency percentiles

**Definition and use.** Report p50, p95, and p99 request duration per production endpoint over a consistent window, with request count and error rate. Start with policy search because #9 sets an under-500 ms goal and links it to recurring complaints. Use the percentile distribution to assess common and slow requests and decide which endpoints merit investigation. Confirm which percentile and measurement boundary the 500 ms goal applies to before scoring performance against it (#9a, #9b).

**Instrumentation.** Use existing gateway or application performance telemetry to collect request-duration histograms or queryable request durations by service and normalized route. Choose one timing boundary, such as the gateway, for comparisons. Merge histograms or query the underlying durations across instances before calculating percentiles. Include request volume and flag thin samples, especially for p99. Show error rate alongside duration so quick failures do not give the appearance of faster service. Use traces or, if available, browser timing to investigate slow searches and check whether the server measurement captures what users experience.

| Assumption | Verification within two weeks |
|---|---|
| Policy search complaints reflect response delay, and the 500 ms goal has an agreed measurement definition. | Week 1. Compare support tickets with request telemetry and read #9’s acceptance criteria. Ask Product to resolve any unspecified target boundaries. |
| Existing gateway or service telemetry has route labels, usable distributions, and sufficient samples. | Week 1. Query policy search and two other endpoints for request count and p50, p95, and p99 over a representative period. |
| Traces or user-side measurements can help locate time spent outside the endpoint. | Week 2. Follow a slow representative search across the gateway, application, and available browser timing. |
