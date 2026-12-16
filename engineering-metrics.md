# Engineering Health and Delivery Metrics

I would instrument **time to restore service**, **automated regression coverage of critical journeys**, and **manual release verification effort**. Recovery time is a lagging measure of customer impact. Regression coverage gives the team a leading signal before release. Verification effort shows whether automation returns engineering time while we maintain evidence that the important scenarios still work.

The [Engineering Health and Delivery Metrics appendix](appendix/engineering-metrics-appendix.md) contains the longlist, ranking rationale, and detailed assumptions and verification checks.

## 1. Time to restore service

**Read.** Last month’s failed release caused a four-hour customer-facing outage. I would use the incident review to identify where time was spent detecting, diagnosing, and mitigating the problem. That breakdown helps the team decide whether to invest first in alerting, tracing, or faster rollback.

**How I’d instrument it.** Calculate elapsed time from the start of customer impact to verified restoration for each customer-impacting incident. Use the incident tracker and linked monitoring evidence to capture impact start, detection, mitigation start, and restoration. Link deployment-triggered incidents to the release record so we can also report DORA’s failed deployment recovery time. Review individual durations and the incident count while the sample is small.

**Assumptions and how I’d verify them in the first two weeks**

| Assumption | How I’d verify it |
|---|---|
| Breaking the four-hour outage into detection, diagnosis, and mitigation will help identify which improvement to make first. | **Week 1.** Reconstruct the outage from the incident record, alerts, and release log. Use responders’ accounts to explain gaps in the timeline. |
| Customer-impacting incidents have a formally reviewed or audited record that can link to monitoring and deployments. | **Week 1.** Read the incident procedure and check the outage record for review history, timestamps, and links. |
| A customer-facing monitor can establish when a critical path recovered. | **Week 2.** Compare the monitor’s recovery timestamp with the incident timeline and support reports. Flag any timestamp that requires an estimate. |

## 2. Automated regression coverage of critical journeys

**Read.** Releases are manual and monthly, and the brief reports zero automated tests. The release conversation should make visible which critical scenarios have passing evidence and where the team still needs manual verification. That gives us a basis for deciding which tests to automate first.

**How I’d instrument it.** Divide the number of agreed critical scenarios with a passing automated check on the current release candidate by the total in scope. Keep the scenario list versioned and show both counts. Run the first checks from the existing release process and publish test-runner results by scenario and candidate version.

**Assumptions and how I’d verify them in the first two weeks**

| Assumption | How I’d verify it |
|---|---|
| Browser session recordings from manual regression testing in the test environment are available and can be linked to a release candidate. | **Week 1.** Check whether the web app’s analytics or the test-run records contain session recordings. Match a small sample to the test run and candidate version. |
| QA recordings can shorten the work of drafting the scenario list. | **Week 1.** Draft scenarios from a few recordings and compare the effort and findings with the corresponding scripts and defect history. |
| A short list of critical scenarios can cover the risks most likely to change a release decision. | **Week 2.** Review the draft with QA, squad leads, and Product to decide which missing or failing scenarios would change the decision to ship. |

**First instrumentation step.** Run one automated check against an identifiable candidate and publish the result against its scenario ID.

## 3. Manual release verification effort

**Read.** An automated test adds value if it protects a critical scenario or gives engineers time back. I would measure effort so the team can show the Director what capacity regression automation, including AI-assisted test authoring, actually returns. Compare effort alongside scenario coverage and the number of candidate rounds.

**How I’d instrument it.** Record total active person-hours per release across all manual verification. Start with the release checklist. If the test web app logs timestamped user actions, such as navigation and form submissions, and can link them to a tester and release candidate, estimate active time from the gaps between consecutive actions. Include short gaps, exclude longer idle periods, and count overlapping sessions once per tester. Use the checklist for verification outside the web app, including mobile, API, and data checks.

**Assumptions and how I’d verify them in the first two weeks**

| Assumption | How I’d verify it |
|---|---|
| Manual verification consumes enough engineering time for automation to return meaningful capacity. | **Week 1.** Use a recent release checklist, test results, and candidate history to estimate total manual verification effort. Time a representative run if effort was unrecorded. |
| The test web app’s activity logs can distinguish tester actions from automated traffic and link them to a tester and candidate or verification window. | **Week 1.** Perform a short test flow and check that its logged actions can be attributed to the tester and run. |
| Short gaps between web actions give a usable estimate of active testing, and a checklist can capture effort outside the web app. | **Week 2.** Compare a timed verification run with the browser estimate and checklist. Calibrate the idle threshold or use the checklist baseline if attribution is unreliable. |
