# Cash and bank fraud-risk investigation skills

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
| CASH-001 | [Duplicate payment](skills/cash-001-duplicate-payment/SKILL.md) | Critical |
| CASH-002 | [Unsupported payment](skills/cash-002-unsupported-payment/SKILL.md) | Critical |
| CASH-003 | [Reconciliation variance](skills/cash-003-reconciliation-variance/SKILL.md) | High |
| CASH-004 | [Split payment](skills/cash-004-split-payment/SKILL.md) | High |
| CASH-005 | [Blocked beneficiary](skills/cash-005-blocked-beneficiary/SKILL.md) | Critical |
| CASH-006 | [Recent beneficiary change](skills/cash-006-recent-beneficiary-change/SKILL.md) | Critical |
| CASH-007 | [Round manual payment](skills/cash-007-round-manual-payment/SKILL.md) | Medium |
| CASH-008 | [Off-hours payment](skills/cash-008-off-hours-payment/SKILL.md) | High |
| CASH-009 | [New beneficiary](skills/cash-009-new-beneficiary/SKILL.md) | Critical |
| CASH-010 | [Dormant account](skills/cash-010-dormant-account/SKILL.md) | High |
| CASH-011 | [Self-approval](skills/cash-011-self-approval/SKILL.md) | Critical |
| CASH-012 | [FX override](skills/cash-012-fx-override/SKILL.md) | High |
| CASH-013 | [Payment method](skills/cash-013-payment-method/SKILL.md) | High |
| CASH-014 | [Stale instrument](skills/cash-014-stale-instrument/SKILL.md) | Medium |
| CASH-015 | [Unusual fee](skills/cash-015-unusual-fee/SKILL.md) | High |
| CASH-016 | [Post-approval change](skills/cash-016-post-approval-change/SKILL.md) | Critical |
| CASH-017 | [Payment burst](skills/cash-017-payment-burst/SKILL.md) | High |
| CASH-018 | [Beneficiary concentration](skills/cash-018-beneficiary-concentration/SKILL.md) | High |
| CASH-019 | [Shared bank token](skills/cash-019-shared-bank-token/SKILL.md) | Critical |
| CASH-020 | [Treasury collusion](skills/cash-020-treasury-collusion/SKILL.md) | Critical |
