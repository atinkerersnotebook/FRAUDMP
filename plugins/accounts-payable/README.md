# Accounts payable fraud-risk investigation skills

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
| AP-001 | [Duplicate invoice](skills/ap-001-duplicate-invoice/SKILL.md) | Critical |
| AP-002 | [Non-PO invoice](skills/ap-002-non-po-invoice/SKILL.md) | High |
| AP-003 | [Match variance](skills/ap-003-match-variance/SKILL.md) | Critical |
| AP-004 | [Split invoices](skills/ap-004-split-invoices/SKILL.md) | High |
| AP-005 | [Blocked vendor](skills/ap-005-blocked-vendor/SKILL.md) | Critical |
| AP-006 | [Recent bank change](skills/ap-006-recent-bank-change/SKILL.md) | Critical |
| AP-007 | [Round invoice](skills/ap-007-round-invoice/SKILL.md) | Medium |
| AP-008 | [Off-hours entry](skills/ap-008-off-hours-entry/SKILL.md) | Medium |
| AP-009 | [New-vendor invoice](skills/ap-009-new-vendor-invoice/SKILL.md) | High |
| AP-010 | [Dormant vendor](skills/ap-010-dormant-vendor/SKILL.md) | High |
| AP-011 | [Self-approval](skills/ap-011-self-approval/SKILL.md) | Critical |
| AP-012 | [Predated invoice](skills/ap-012-predated-invoice/SKILL.md) | High |
| AP-013 | [Payment terms](skills/ap-013-payment-terms/SKILL.md) | Medium |
| AP-014 | [Quantity/UOM mismatch](skills/ap-014-quantity-uom-mismatch/SKILL.md) | High |
| AP-015 | [Excess charges](skills/ap-015-excess-charges/SKILL.md) | High |
| AP-016 | [Post-approval change](skills/ap-016-post-approval-change/SKILL.md) | Critical |
| AP-017 | [Entry burst](skills/ap-017-entry-burst/SKILL.md) | Medium |
| AP-018 | [Vendor concentration](skills/ap-018-vendor-concentration/SKILL.md) | Medium |
| AP-019 | [Shared bank token](skills/ap-019-shared-bank-token/SKILL.md) | Critical |
| AP-020 | [Employee/vendor conflict](skills/ap-020-employee-vendor-conflict/SKILL.md) | Critical |
