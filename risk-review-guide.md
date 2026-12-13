# Review and Closure Guide

## Start a review

1. Open **Overview** for the portfolio counts.
2. On **Register**, confirm the in-scope asset, risk scenario, owner and rating rationale. Set a consistent period for likelihood and agree on impact criteria with the risk owner. The baseline ratings illustrate planning, not a tested tenant risk posture.
3. On **Treatment**, review the proposed action and independent test. Assign an actual owner and translate the proposed time window into an agreed date in the team's tracker.
4. On **Sources**, use the linked Microsoft product guidance to identify available controls. Check licensing and scope before assuming a capability can be enabled.

## Verify the treatment

Keep the evidence in an approved internal system, not in a public GitHub repo. Record a short reference with the artifact ID, date, reviewer, scope and result. Protect information that could identify a customer tenant or disclose security settings.

| Review result | What to do |
| --- | --- |
| Evidence missing or control not verified | Keep the evidence state **Unverified**. Leave residual ratings blank. |
| Control tested successfully but residual ratings missing | Set the evidence state to **Verified**, record the reference, then assess the remaining likelihood and impact. |
| Residual score above 9 | Record the authorized owner's decision: continue mitigation, revise the design, or formally accept a time-limited exception. Until then it needs a decision. |
| Residual score 9 or below | Send the entry for closure review. Approval is not implied by the score. |

A risk decision record should include the risk ID, scope, evidence reference, current score, selected treatment, rationale, accountable approver, decision date, and next review date. A formal exception should also have an expiry date and a stated condition that triggers earlier review. This project does not contain any signed decisions.

## Example: restoration evidence

CR-02 starts at 20 because the availability impact of an unproven restore is high under the planning assumptions. A backup status report is worth collecting, but it does not establish that an application can recover within its target. The proposed closeout evidence is a representative restore result showing what was restored, elapsed time, how much data could be recovered, and whether the agreed recovery targets were met. If that evidence is unavailable, leave the residual score blank.

## Reassessment cadence

Review critical risks weekly while treatments are open, other open items monthly, and accepted risks by their expiry or next review date. Reassess sooner after meaningful platform or scope changes, a control failure, an incident, or new evidence. This cadence is a portfolio recommendation.
