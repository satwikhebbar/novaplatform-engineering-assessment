# Rebuilding trust after the four-hour outage

This week I’ll listen first, use a blameless postmortem to agree with the team on what needs to change, and ask leadership to make room for that work. By Friday, I want the team to see one improvement they can use on the next release.

## Days 1–2 — Listen and reset blame

- **Listen privately.** Hold 1:1s with key engineers from the release and recovery, including permanent staff, contractors, and partner engineers. Ask what made it hard to raise or act on risks and where the fallout is still affecting people.
- **Reset the tone in standups.** Treat the outage as a system failure. Make clear that people can raise concerns and speak candidly about mistakes without being singled out.
- **Check release confidence on Day 1.** Ask the release lead and team how ready they feel for any imminent rollout, what evidence or support they need before giving it the green light, and whether more time would help. Offer to buy that time with Product and Engineering if needed.
- **Prepare for the postmortem.** Form a provisional view from incident and release logs, available reviews, and customer support reports. Bring uncertainties to the group for validation.

## Day 3 — Run a blameless postmortem

- **Bring all three squads into the postmortem.** Include permanent staff, contractors, and partner engineers so the whole team can learn from the outage. Run the session even if an earlier review exists. Use it as a starting point, bring in fresh perspectives, and give the team a say in which ideas it will commit to.
- **Validate the timeline and choose two or three safeguards.** Focus on customer impact, detection gaps, release friction, and what slowed recovery. Use the evidence to choose a change the team can make within its manual release process, such as clarifying who can call for rollback and how to verify restoration. Agree on owners and pick one improvement to demonstrate by Friday.

## Day 4 — Ask for room to improve reliability

- **Brief the Director of Engineering and Head of Product.** Share what we learned, where customers remain exposed, and what I believe the team needs to release more safely.
- **Ask for a tentative capacity allocation.** Propose 15–20% of the affected squads’ next sprint as a starting point, pending a scoped plan and a discussion of trade-offs for renewal, DSAR, and other commitments. Align the reliability work with the AI enablement plan. The safeguards and faster feedback we build for releases will also give engineers a way to verify AI-assisted changes.

## Day 5 — Show a win the team can use

- **Demonstrate one safeguard.** For example, have someone outside the original response walk through the revised rollback instructions using a recent release record. Check that they can identify when to roll back, who makes the call, and how to confirm service is back. Credit the engineers who made the improvement and show what it makes easier on the next release.
- **Share the result with the squads and leadership.** In one page, capture what happened, what we learned, what changed this week, and what can wait. Show the team which concern led to a concrete improvement.

### Leadership Posture

- **Fix the conditions that call for heroics.** Give people time in the sprint to improve a fragile release step. Asking them to be more careful leaves the same conditions in place.
- **Keep safeguards lightweight.** Use repeatable checks that give the release owner evidence to act on. Extra sign-offs add delay when the underlying verification or recovery gap remains open.
- **Back candor with action.** Thank people who raise risks, follow up with a decision, and hold team members accountable for delivering the solutions they propose and commit to owning.
- **Make safe work part of the job.** Protect time for follow-through during working hours. Give the release owner clear authority to pause and a way to get support when a concern comes up.

## Assumptions and verification

**Working assumptions**

- A repeatable gap in verification, detection, or recovery contributed to the outage or its duration.
- The aftermath may be making it harder to raise concerns or leaving recovery work concentrated on a few people.
- A small safeguard can improve the next release, and the squads can make room for follow-up within existing sprint capacity.

**How I’ll verify them**

- **Week 1.** Test the provisional incident timeline at the postmortem. Use private 1:1s to ask for examples of how concerns were handled before and after the outage, and who is still carrying follow-up work.
- **By the end of Week 2.** Check whether the same failure mode exists across squads. Review open actions and support load with squad leads. Use Friday’s demonstration and the next release date to confirm where the safeguard fits, then size the remaining work against squad capacity with Product and Engineering.

[Situation Read appendix](appendix/situation-read-appendix.md) · [Engineering health metrics](engineering-metrics.md) · [AI-enabled engineering](ai-enabled-engineering.md)
