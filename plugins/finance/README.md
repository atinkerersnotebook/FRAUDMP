# Finance and general ledger fraud-risk investigation skills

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
| FIN-001 | [Manual control-account posting](skills/fin-001-manual-control-account-posting/SKILL.md) | Critical |
| FIN-002 | [Split-journal approval evasion](skills/fin-002-split-journal-approval-evasion/SKILL.md) | High |
| FIN-003 | [Duplicate journal](skills/fin-003-duplicate-journal/SKILL.md) | High |
| FIN-004 | [Round-dollar manual journal](skills/fin-004-round-dollar-manual-journal/SKILL.md) | Medium |
| FIN-005 | [Late period-end journal](skills/fin-005-late-period-end-journal/SKILL.md) | High |
| FIN-006 | [Rapid reversal](skills/fin-006-rapid-reversal/SKILL.md) | High |
| FIN-007 | [Backdated journal](skills/fin-007-backdated-journal/SKILL.md) | High |
| FIN-008 | [Aged suspense balance](skills/fin-008-aged-suspense-balance/SKILL.md) | High |
| FIN-009 | [Unsupported capitalization](skills/fin-009-unsupported-capitalization/SKILL.md) | Critical |
| FIN-010 | [Dimension anomaly](skills/fin-010-dimension-anomaly/SKILL.md) | High |
| FIN-011 | [Off-hours manual journal](skills/fin-011-off-hours-manual-journal/SKILL.md) | Medium |
| FIN-012 | [Journal self-approval](skills/fin-012-journal-self-approval/SKILL.md) | Critical |
| FIN-013 | [Dormant-account posting](skills/fin-013-dormant-account-posting/SKILL.md) | High |
| FIN-014 | [Short-lived account activity](skills/fin-014-short-lived-account-activity/SKILL.md) | Critical |
| FIN-015 | [Unmatched intercompany journal](skills/fin-015-unmatched-intercompany-journal/SKILL.md) | Critical |
| FIN-016 | [Exchange-rate override](skills/fin-016-exchange-rate-override/SKILL.md) | High |
| FIN-017 | [Missing source support](skills/fin-017-missing-source-support/SKILL.md) | High |
| FIN-018 | [Posting-profile redirection](skills/fin-018-posting-profile-redirection/SKILL.md) | Critical |
| FIN-019 | [Budget-dimension bypass](skills/fin-019-budget-dimension-bypass/SKILL.md) | High |
| FIN-020 | [Three-role GL collusion](skills/fin-020-three-role-gl-collusion/SKILL.md) | Critical |
