# Situation Read

My first three priorities are release reliability, the DSAR compliance deadline, and the fit between the quarterly roadmap and squad capacity. This is my initial ranking based on the brief. In the first two weeks, I would test the assumptions that could change it.

The [Situation Read appendix](appendix/situation-read-appendix.md) contains the assumptions and verification checks for each problem and roadmap item, along with the scoring rationale.

## 1. The release process leaves customers exposed to another outage

**Read.** Last month’s failed release caused a **four-hour customer-facing outage** and damaged team morale. Releases are manual and monthly, builds take 60 minutes, and the team has neither a CI/CD pipeline nor automated tests. I rank this first because customers have already experienced serious harm and every squad depends on a safe way to ship and recover. A slow recovery can also consume capacity planned for the next release. This is also directly linked to the team's morale, which is key to them bringing their best everyday to work. Interestingly, this can also be linked to improving the team's productivity through the use of AI.

**How I’d verify in the first two weeks**

- **Week 1.** Review the failed release and recent release records with the release owner. Check batch size, test coverage, rollback time, and what must be in place before the next release.
- **Weeks 1–2.** Walk each squad’s release process. Confirm who tests and how long testing takes, and ask where earlier improvement proposals stalled. Use the findings to prioritize safeguards for the next release.

## 2. The unstarted DSAR work could leave too little time to meet a compliance deadline

**Read.** GDPR data subject access request (DSAR) automation is **unstarted, with a 12-week compliance deadline**. I rank it second because missing a binding obligation could have serious financial and reputational consequences, and the exact obligation still needs confirmation. A late start could compress implementation, verification, and sign-off while forcing other commitments to move at short notice.

**How I’d verify in the first two weeks**

- **Week 1.** Ask Privacy/Compliance and the DSAR process owner to confirm the exact date, the required outcome, the sign-off criteria, and whether an interim process could satisfy the obligation.
- **By the end of Week 2.** Work backward from sign-off with Product and Engineering to identify the **latest safe start**, dependencies, and available squad capacity. Protect the capacity if automation is required by the deadline. Reassess urgency if Compliance accepts an interim process.

## 3. The quarterly roadmap may exceed the capacity available across squads

**Read.** Three squads with **16 engineers have 14 quarterly commitments**, and nine items have yet to start. Others are waiting on decisions or dependencies. I rank this third because shared specialists and support work may prevent several commitments from fitting together. If we discover that late, we could lose time for reliability work or have fewer options for renegotiating customer commitments.

**How I’d verify in the first two weeks**

- **Week 1.** Confirm the quarter calendar and carryover with Product. Check whether the completed payment integration is live, and map owners, dependencies, and availability with the squad leads. In parallel, raise the Week 8 renewal dependency with Product and Engineering to validate its scope and date.
- **Week 2.** Compare remaining work with capacity after support, incident follow-up, and planned absences. Bring the **first-cut roadmap stack ranking** to Product and the relevant stakeholders. It uses the brief and verifiable assumptions to rate topline impact, direct cost savings, engineering capacity returned, risk reduction, and the strength of each commitment. Test those assumptions, confirm what has been promised, and agree what to protect, phase, or defer.

### Provisional roadmap ranking for stakeholder discussion

| Rank | Roadmap item | Score / 100 |
|---:|---|---:|
| 1 | #6 GDPR DSAR automation | **45.0** |
| 2 | #1 Customer portal renewal journey | **41.7** |
| 3 | #11 Decommission legacy batch ETL | **35.0** |
| 4 | #13 Automated regression test suite | 33.3 |
| 5 | #10 Distributed tracing | 28.3 |
| 6 | #9 Policy search under 500 ms | 25.0 |
| 7 | #14 Cloud cost review and right-sizing | 21.7 |
| 8 | #7 API gateway consolidation | 18.3 |
| 9 (tie) | #12 Mobile app policy view | 16.7 |
| 9 (tie) | #4 Multi-language support | 16.7 |
| 9 (tie) | #8 Customer notification preferences | 16.7 |
| 9 (tie) | #5 Policy endorsement workflow | 16.7 |
| 13 | #2 Policy document generation v2 | 8.3 |

Premium payment integration (#3) is reported complete. I would confirm its production status in Week 1.
