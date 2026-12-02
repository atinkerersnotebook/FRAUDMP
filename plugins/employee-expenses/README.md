# Employee expenses fraud-risk investigation skills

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
| EXP-001 | [Duplicate claim](skills/exp-001-duplicate-claim/SKILL.md) | Critical |
| EXP-002 | [Missing receipt](skills/exp-002-missing-receipt/SKILL.md) | High |
| EXP-003 | [Category limit](skills/exp-003-category-limit/SKILL.md) | High |
| EXP-004 | [Split expenses](skills/exp-004-split-expenses/SKILL.md) | High |
| EXP-005 | [Nonworking-day expense](skills/exp-005-nonworking-day-expense/SKILL.md) | Medium |
| EXP-006 | [Prohibited merchant](skills/exp-006-prohibited-merchant/SKILL.md) | High |
| EXP-007 | [Round cash expense](skills/exp-007-round-cash-expense/SKILL.md) | Medium |
| EXP-008 | [Off-hours submission](skills/exp-008-off-hours-submission/SKILL.md) | Medium |
| EXP-009 | [New employee](skills/exp-009-new-employee/SKILL.md) | High |
| EXP-010 | [Dormant card](skills/exp-010-dormant-card/SKILL.md) | High |
| EXP-011 | [Self-approval](skills/exp-011-self-approval/SKILL.md) | Critical |
| EXP-012 | [Outside travel dates](skills/exp-012-outside-travel-dates/SKILL.md) | High |
| EXP-013 | [Unusual category](skills/exp-013-unusual-category/SKILL.md) | Medium |
| EXP-014 | [FX anomaly](skills/exp-014-fx-anomaly/SKILL.md) | High |
| EXP-015 | [Excess gratuity](skills/exp-015-excess-gratuity/SKILL.md) | Medium |
| EXP-016 | [Post-approval change](skills/exp-016-post-approval-change/SKILL.md) | Critical |
| EXP-017 | [Submission burst](skills/exp-017-submission-burst/SKILL.md) | Medium |
| EXP-018 | [Merchant concentration](skills/exp-018-merchant-concentration/SKILL.md) | Medium |
| EXP-019 | [Shared receipt](skills/exp-019-shared-receipt/SKILL.md) | Critical |
| EXP-020 | [Employee/merchant conflict](skills/exp-020-employee-merchant-conflict/SKILL.md) | Critical |
