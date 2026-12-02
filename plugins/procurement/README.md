# Procurement fraud-risk investigation skills

28 skills for authorized, read-only Dynamics 365 evidence review.
These are model-guided workflows, not the executable FRAUDAGENT detector.
No Python installation, credentials, connector configuration, or live access is included.

Install this plugin from the D365 Fraud Skills marketplace, then describe a
risk question or select its skill. Provide authorized exports, effective
policy, and scope. No transaction or notification is performed automatically.

The plugin declares no external service connections. Supplied evidence is
handled by your Claude environment under your organization's settings.
Every result is a **risk indicator requiring human review**.

## Skills

| Rule | Investigation skill | Severity |
|---|---|---|
| PUR-001 | [Split-order approval evasion](skills/pur-001-split-order-threshold/SKILL.md) | High |
| PUR-002 | [Duplicate purchase order](skills/pur-002-duplicate-purchase-order/SKILL.md) | High |
| PUR-003 | [Inflated unit price](skills/pur-003-inflated-unit-price/SKILL.md) | High |
| PUR-004 | [Unexpected vendor for item](skills/pur-004-unexpected-vendor/SKILL.md) | Medium |
| PUR-005 | [Excessive order quantity](skills/pur-005-excessive-quantity/SKILL.md) | High |
| PUR-006 | [Delegated spend-limit breach](skills/pur-006-delegated-limit-breach/SKILL.md) | High |
| PUR-007 | [Suspicious round-dollar order](skills/pur-007-round-dollar-order/SKILL.md) | Medium |
| PUR-008 | [Unusual receiving warehouse](skills/pur-008-unusual-receiving-location/SKILL.md) | Medium |
| PUR-009 | [Off-hours purchase creation](skills/pur-009-off-hours-creation/SKILL.md) | Medium |
| PUR-010 | [High-value order to a new vendor](skills/pur-010-new-vendor-high-value/SKILL.md) | High |
| PUR-011 | [Dormant vendor reactivation](skills/pur-011-dormant-vendor-reactivation/SKILL.md) | Medium |
| PUR-012 | [Buyer/approver conflict](skills/pur-012-buyer-approver-conflict/SKILL.md) | High |
| PUR-013 | [Material purchase without contract](skills/pur-013-missing-contract/SKILL.md) | Medium |
| PUR-014 | [Unit-of-measure mismatch](skills/pur-014-unit-of-measure-mismatch/SKILL.md) | Medium |
| PUR-015 | [Excessive freight charge](skills/pur-015-excessive-freight/SKILL.md) | High |
| PUR-016 | [Material change after approval](skills/pur-016-post-approval-change/SKILL.md) | High |
| PUR-017 | [Rapid purchase-order burst](skills/pur-017-rapid-order-burst/SKILL.md) | Medium |
| PUR-018 | [Buyer/vendor spend concentration](skills/pur-018-vendor-concentration/SKILL.md) | Medium |
| PUR-019 | [Shared vendor bank account](skills/pur-019-shared-bank-account/SKILL.md) | High |
| PUR-020 | [Employee-vendor conflict](skills/pur-020-employee-vendor-conflict/SKILL.md) | High |
| PUR-021 | [Confidential bid leakage and tailored award](skills/pur-021-bid-leakage-collusion/SKILL.md) | High |
| PUR-022 | [Vendor bank change approved without callback](skills/pur-022-bank-change-collusion/SKILL.md) | Critical |
| PUR-023 | [Buyer/receiver false receipt preparation](skills/pur-023-false-receipt-collusion/SKILL.md) | Critical |
| PUR-024 | [Buyer/approver split-order bypass](skills/pur-024-split-approval-collusion/SKILL.md) | Critical |
| PUR-025 | [Shell-vendor onboarding and directed spend](skills/pur-025-shell-vendor-collusion/SKILL.md) | Critical |
| PUR-026 | [Inflated freight and AP override](skills/pur-026-freight-ap-collusion/SKILL.md) | Critical |
| PUR-027 | [Failed quality test and hold-release preparation](skills/pur-027-quality-receipt-collusion/SKILL.md) | Critical |
| PUR-028 | [Three-role phantom procurement chain](skills/pur-028-three-role-phantom-procurement/SKILL.md) | Critical |
