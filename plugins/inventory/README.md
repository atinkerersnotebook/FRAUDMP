# Inventory fraud-risk investigation skills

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
| INV-001 | [Negative on-hand](skills/inv-001-negative-on-hand/SKILL.md) | High |
| INV-002 | [Unsupported adjustment](skills/inv-002-unsupported-adjustment/SKILL.md) | Critical |
| INV-003 | [Duplicate adjustment](skills/inv-003-duplicate-adjustment/SKILL.md) | High |
| INV-004 | [Off-hours movement](skills/inv-004-off-hours-movement/SKILL.md) | Medium |
| INV-005 | [Unusual transfer](skills/inv-005-unusual-transfer/SKILL.md) | High |
| INV-006 | [Capacity breach](skills/inv-006-capacity-breach/SKILL.md) | High |
| INV-007 | [Expired lot issue](skills/inv-007-expired-lot-issue/SKILL.md) | Critical |
| INV-008 | [FEFO bypass](skills/inv-008-fefo-bypass/SKILL.md) | High |
| INV-009 | [Blocked status use](skills/inv-009-blocked-status-use/SKILL.md) | Critical |
| INV-010 | [Serial reuse](skills/inv-010-serial-reuse/SKILL.md) | Critical |
| INV-011 | [Count variance](skills/inv-011-count-variance/SKILL.md) | High |
| INV-012 | [Count self-approval](skills/inv-012-count-self-approval/SKILL.md) | Critical |
| INV-013 | [Dormant item movement](skills/inv-013-dormant-item-movement/SKILL.md) | Medium |
| INV-014 | [UOM anomaly](skills/inv-014-uom-anomaly/SKILL.md) | High |
| INV-015 | [Value spike](skills/inv-015-value-spike/SKILL.md) | High |
| INV-016 | [Missing batch](skills/inv-016-missing-batch/SKILL.md) | Critical |
| INV-017 | [Rapid movement chain](skills/inv-017-rapid-movement-chain/SKILL.md) | High |
| INV-018 | [Shrinkage concentration](skills/inv-018-shrinkage-concentration/SKILL.md) | High |
| INV-019 | [Employee/location conflict](skills/inv-019-employee-location-conflict/SKILL.md) | High |
| INV-020 | [Count/transfer collusion](skills/inv-020-count-transfer-collusion/SKILL.md) | Critical |
