# Accounts receivable fraud-risk investigation skills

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
| AR-001 | [Duplicate invoice](skills/ar-001-duplicate-invoice/SKILL.md) | Critical |
| AR-002 | [Aged unapplied receipt](skills/ar-002-aged-unapplied-receipt/SKILL.md) | High |
| AR-003 | [Unauthorized credit](skills/ar-003-unauthorized-credit/SKILL.md) | Critical |
| AR-004 | [Excess write-off](skills/ar-004-excess-write-off/SKILL.md) | Critical |
| AR-005 | [Wrong-customer application](skills/ar-005-wrong-customer-application/SKILL.md) | High |
| AR-006 | [Credit override](skills/ar-006-credit-override/SKILL.md) | Critical |
| AR-007 | [Round cash application](skills/ar-007-round-cash-application/SKILL.md) | Medium |
| AR-008 | [Off-hours credit](skills/ar-008-off-hours-credit/SKILL.md) | Medium |
| AR-009 | [New-customer credit](skills/ar-009-new-customer-credit/SKILL.md) | High |
| AR-010 | [Dormant customer](skills/ar-010-dormant-customer/SKILL.md) | High |
| AR-011 | [Collector self-approval](skills/ar-011-collector-self-approval/SKILL.md) | Critical |
| AR-012 | [Backdated settlement](skills/ar-012-backdated-settlement/SKILL.md) | High |
| AR-013 | [Terms override](skills/ar-013-terms-override/SKILL.md) | Medium |
| AR-014 | [Settlement discount](skills/ar-014-settlement-discount/SKILL.md) | High |
| AR-015 | [Customer allowance](skills/ar-015-customer-allowance/SKILL.md) | High |
| AR-016 | [Post-review change](skills/ar-016-post-review-change/SKILL.md) | Critical |
| AR-017 | [Credit burst](skills/ar-017-credit-burst/SKILL.md) | Medium |
| AR-018 | [Write-off concentration](skills/ar-018-write-off-concentration/SKILL.md) | High |
| AR-019 | [Shared refund token](skills/ar-019-shared-refund-token/SKILL.md) | Critical |
| AR-020 | [Employee/customer conflict](skills/ar-020-employee-customer-conflict/SKILL.md) | Critical |
