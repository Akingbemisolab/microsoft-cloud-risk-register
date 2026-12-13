# Baseline Risk Summary

Eight scenarios were assessed using a 1–5 likelihood rating and a 1–5 impact rating. The baseline assumes no credit for unverified tenant controls. All eight entries start without verification evidence.

| ID | Risk | Baseline | First action | Suggested owner |
| --- | --- | ---: | --- | --- |
| CR-01 | Persistent privileged access | 20 / Critical | Review standing admin access and documented exceptions. | Identity lead |
| CR-02 | Unverified backup recovery | 20 / Critical | Agree on recovery targets and schedule a representative restore. | Service continuity owner |
| CR-03 | Azure Activity Log coverage | 16 / Critical | Confirm subscription inventory, log routing and required retention. | SOC lead |
| CR-04 | Unintended anonymous storage access | 16 / Critical | Verify approved storage access settings and exception ownership. | Cloud platform lead |
| CR-05 | Excessive application permissions | 15 / High | Review consent settings and sample high-impact grants. | Identity governance lead |
| CR-06 | Microsoft 365 audit evidence gaps | 12 / High | Compare available audit events with investigation and retention needs. | Compliance operations lead |
| CR-07 | Oversharing files | 12 / High | Compare tenant and site settings with approved sharing rules. | Collaboration service owner |
| CR-08 | External guest access retained too long | 12 / High | Assign guest sponsors and verify the review and removal process. | External access owner |

## Proposed priority sequence

1. **First 7 days after kickoff:** Triage privileged access and recovery. Identify control owners and request the evidence needed for an initial review.
2. **By day 14:** Check Azure logging and storage exposure coverage. Record any exception with an owner, justification, and review date.
3. **By day 30:** Address consent, Microsoft 365 audit evidence, external sharing and guest lifecycle. Reassess each risk separately as evidence becomes available.

These are planning windows, not completed actions or promises. If a team finds credible evidence of active misuse or unexpected exposure during authorized checks, use its incident response process rather than waiting for the register review.

The workbook is the editable source. This table is a snapshot of the starting assumptions and will not update when workbook inputs change.
