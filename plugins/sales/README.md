# Sales fraud-risk investigation skills

20 skills for authorized, read-only Dynamics 365 evidence review.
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
| SAL-001 | [Split sales-order review evasion](skills/sal-001-split-order-review-evasion/SKILL.md) | High |
| SAL-002 | [Duplicate sales orders](skills/sal-002-duplicate-sales-orders/SKILL.md) | High |
| SAL-003 | [Unauthorized discount or allowance](skills/sal-003-unauthorized-discount/SKILL.md) | High |
| SAL-004 | [Sale prepared for a blocked customer](skills/sal-004-blocked-customer/SKILL.md) | High |
| SAL-005 | [Excessive customer return quantity](skills/sal-005-excessive-return-quantity/SKILL.md) | High |
| SAL-006 | [Customer credit-limit override](skills/sal-006-credit-limit-override/SKILL.md) | Critical |
| SAL-007 | [Suspicious round-dollar sales order](skills/sal-007-round-dollar-order/SKILL.md) | Medium |
| SAL-008 | [Unusual ship-to destination](skills/sal-008-unusual-ship-to/SKILL.md) | High |
| SAL-009 | [Off-hours sales-order creation](skills/sal-009-off-hours-creation/SKILL.md) | Medium |
| SAL-010 | [High-value order for a new customer](skills/sal-010-new-customer-high-value/SKILL.md) | High |
| SAL-011 | [Dormant customer reactivation](skills/sal-011-dormant-customer-reactivation/SKILL.md) | Medium |
| SAL-012 | [Salesperson and approver segregation conflict](skills/sal-012-salesperson-approver-conflict/SKILL.md) | High |
| SAL-013 | [Sale without required agreement](skills/sal-013-missing-sales-agreement/SKILL.md) | Medium |
| SAL-014 | [Sales unit-of-measure mismatch](skills/sal-014-unit-of-measure-mismatch/SKILL.md) | High |
| SAL-015 | [Excessive customer allowance](skills/sal-015-excessive-customer-allowance/SKILL.md) | High |
| SAL-016 | [Material post-approval price reduction](skills/sal-016-post-approval-price-reduction/SKILL.md) | High |
| SAL-017 | [Rapid sales-order creation burst](skills/sal-017-rapid-order-burst/SKILL.md) | Medium |
| SAL-018 | [Salesperson/customer revenue concentration](skills/sal-018-customer-concentration/SKILL.md) | Medium |
| SAL-019 | [Shared customer refund account](skills/sal-019-shared-refund-account/SKILL.md) | Critical |
| SAL-020 | [Employee/customer conflict of interest](skills/sal-020-employee-customer-conflict/SKILL.md) | High |
