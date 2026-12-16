# Design review — Customer Portal Renewal Journey API

## Reviewer Summary & Intent Validation

One customer-facing submission keeps the initial release simple. I’d keep it and **return once Policy Admin saves the quote and its follow-up work**. In the proposed five-call chain, a PDF or email failure can make a saved quote look like a failed submission.

Appendix C describes pricing and fulfillment. It leaves binding and payment capture unspecified. I’d treat the endpoint as **quote preparation** and confirm that boundary with Product in Week 1.

## Risk & Failure-Mode Matrix

| Step / Concern | What Breaks in Production | Recommended Fix |
|---|---|---|
| Five serial calls | A slow step stalls the request. Retries amplify load. | **Per-step timeouts** within one request deadline. Retry only safe calls. |
| Third-party IdP | Slow calls exhaust capacity. Integration is unstarted. | Reuse sufficient session assurance. **Strict timeout + circuit breaker** for live checks. |
| Quote write | Lost responses duplicate work. Endorsements can stale quotes. | **Idempotency key + 409 conflict** on changed input. **Atomic transactional outbox**. |
| PDF generation | Slow rendering holds up the response and email. | **Async PDF job**. Mark failed and alert when retries run out. |
| Email delivery | Retries can duplicate sends. Delay prompts resubmission. | **Async email after PDF readiness**. Deduplicate sends and show delays. |
| Correlation | Support cannot locate stalled quotes before tracing #10. | **Request, quote and job IDs** in logs. Alert on backlog age. |

- **Identity contingency.** Use the approved portal session if it satisfies quote requirements. For required fresh verification, fail closed on timeout or open breaker and show a temporary-unavailable message. Offer an existing assisted renewal channel only if it can verify the customer independently.
- **Document failure.** Give each render and send attempt a timeout and cap retries. If PDF retries run out, the quote stays saved, the portal shows the document is unavailable, and Policy Admin can replay the failed job. Confirmation email waits for successful rendering.

## Proposed Decomposed Flow

**Target architecture.** Start with the design we’d choose with time and capacity. Use it to make the launch trade-offs explicit.

- Relay the transactional outbox to a **managed queue with at-least-once delivery**. Deduplicate redelivery and make failed jobs replayable.
- **Autoscale PDF and email workers independently** within downstream rate limits. Trace submission through delivery.
- **Cache versioned reference data** where it reduces measured latency. Recheck authoritative policy state at commit.

**Launch sequence**

```text
Portal ── POST + Idempotency-Key ──▶ Platform session check ──▶ Policy Admin
Portal ◀── 201 Created + status URL ──────────── after atomic quote + outbox commit
Outbox ── queue or direct poller ──▶ PDF worker
PDF ready ── durable email job ──▶ Email worker
```

1. **Customer Portal + Platform & Integration.** Submit `POST /policies/{policyId}/renewal-quotes` with a stable `Idempotency-Key`. Platform validates the existing session and owns the IdP adapter for any required step-up.
2. **Policy Admin.** Authorize policy access. Atomically save the version-checked quote, job and unique caller-scoped key with its request fingerprint. Return `201` and a status URL. Same key and inputs resolve to the same quote. Changed inputs return `409`.
3. **Policy Admin.** Process one durable job per quote revision and action. Reuse the PDF reference on replay. Once the PDF is available, record readiness and enqueue the confirmation email atomically. Deduplicate email with the provider where supported and reconcile ambiguous sends before retrying.
4. **Customer Portal.** Read the authorized `GET /renewal-quotes/{quoteId}`. Subject to Product approval, confirm the quote is saved and show document and email status separately. Once Engineering validates the sending target, say “We expect to send your confirmation email within X minutes of saving your quote.”

## Launch Scope and Follow-Up

**Delivery constraints.** The team has 16 engineers, 10 external, a 60-minute build, monthly manual releases and no automated regression suite. A direct poller trades broker-managed buffering and independent scaling for fewer components to operate.

**Launch.** Reuse a supported queue if ready. Otherwise run one outbox poller with safe job claims, bounded retries, visible failures and a named replay owner. Both preserve the atomic handoff. Confirm quote and identity rules, verify whether the existing renderer covers launch without roadmap item #2, and rehearse lost responses, concurrent retries, policy changes, IdP outage and worker replay before the manual release cutoff.

Verify that abandoned claims can be reclaimed and accepted jobs can drain if new submissions are disabled.

**Harden next.** Use backlog age and delivery latency to justify a broker or autoscaling. Use measured bottlenecks to prioritize caching. Adopt tracing #10 when available.

## Assumptions and first-two-week verification

| Assumption | Verification | Decision it informs |
|---|---|---|
| **C1. The endpoint prepares a quote.** Appendix C describes premium calculation, PDF and email. Binding, endorsement and payment are unspecified. | **Week 1.** Walk the portal copy and a representative renewal with Product and Policy Admin. Identify what records change and how the customer accepts coverage. | Confirm the contract. If the endpoint binds coverage or initiates payment, establish the commit conditions and ambiguous-outcome recovery before launch. |
| **C2. The confirmation email waits for the PDF.** Both can follow the saved quote. | **Week 1.** Review the confirmation email template with Product and the document owner. Verify whether it attaches or links to the PDF, or tells the customer the document is ready. Confirm issuance and delivery obligations and test the current renderer. | Confirm the email gate, what the portal can promise immediately, and whether #2 gates the cohort. |
| **C3. The existing session may cover quote creation.** | **Week 1.** Confirm session requirements and trace sign-in with the identity owner. Check vendor readiness if required. Ask the assisted channel owner about independent verification. | Decide whether vendor readiness limits launch and what recovery route is available. |
| **C4. Product accepts saved-quote confirmation while email is pending.** | **Week 1.** Review portal states with Product. **Week 2.** Measure quote-to-provider acceptance under load, including PDF generation, queue wait and retries. | Validate a send target before showing it. Promise inbox arrival only if we can measure and meet it. |
| **C5. A supported worker can run at launch.** | **Week 1.** Inspect the transaction and worker runtime. **Week 2.** Demonstrate atomic commit and replay. | Choose a queue or direct poller and name the replay owner. |

## How I’d give this feedback to the engineer

- **Start with their intent.** Acknowledge that one submission keeps the customer journey simple. Ask what they wanted to protect by keeping all five operations in one request.
- **Ask where squad handoffs shaped the design.** A single endpoint can feel simpler when the portal, identity and notification contracts or shared worker tooling are unsettled. Ask which handoffs were unclear and where I can help get owners to agree.
- **Agree on what success means.** Ask what the customer can rely on once the quote is saved, and what a live IdP call adds for someone already signed in. Identify what we need to verify with Product and the identity owner.
- **Walk a failure together.** Use a quote that saves successfully just before the response is lost. Ask what happens when the customer retries, then explore where we’d put the durable handoff so PDF and email can recover independently.
- **Use Socratic questions to surface options.** Ask “What has to finish before we reply?” and “What would we need to save so the rest can resume?” Give the engineer room to propose and compare options before I share my recommendation.
- **Choose the launch trade-off together.** Compare the managed queue and direct outbox poller against what the team can operate. Agree on the smallest safe design and one test we can pair on to prove it.
