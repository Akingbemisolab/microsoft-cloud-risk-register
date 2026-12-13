# Microsoft 365 and Azure Cyber Risk Register

An enterprise risk management portfolio project by Dickson Akingbemisola. It shows how to turn public cloud-security guidance into a risk register that an IT team can assign, review, and verify.

**The takeaway:** The baseline prioritizes privileged access, backup recovery, Azure logging, and unintended storage exposure. Those four scenarios score Critical under the stated planning assumptions. None is a finding about an actual tenant.

| File | What it contains |
| --- | --- |
| [Excel risk register](Microsoft_Cloud_Risk_Register.xlsx) | Eight risk scenarios with editable ratings, suggested owners, treatment, verification criteria, and formula-driven review outcomes |
| [Risk summary](risk-summary.md) | A GitHub-readable view of the initial priorities and proposed next steps |
| [Review and closure guide](risk-review-guide.md) | Instructions for validating evidence, reassessing residual risk, and recording an approved disposition |

## What the workbook separates

- **Baseline risk:** How serious the scenario would be under the documented assumptions, before credit for controls.
- **Treatment:** The action, responsible role, target window, and independent validation test.
- **Residual risk:** An updated estimate after controls are verified. This is intentionally blank until a reviewer records evidence and enters both ratings.
- **Disposition:** A verified residual score at or below the project threshold is ready for closure review, not automatically closed. Higher scores need an authorized risk decision.

**Scope:** Microsoft Entra ID, Azure Activity Log, Azure Storage, Azure Backup, SharePoint and OneDrive, and Microsoft Purview Audit. No customer systems, logs, accounts or internal records were accessed. Role assignments, ratings, thresholds and timeframes are proposed, not actual company facts or policy.

**Prepared December 12, 2026.** Method reference: [NIST IR 8286A Rev. 1](https://csrc.nist.gov/pubs/ir/8286/a/r1/final). Control references are linked in the workbook. The scoring scale and response timeframes are project choices, not NIST requirements.
