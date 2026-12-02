# PUR-004: investigation guide

## Risk and scope

A purchaser may direct an established item to a vendor outside the approved or historically credible supplier set, potentially bypassing sourcing controls or favoring a connected party.

Catalog severity: **Medium**. This is prioritization guidance, not a probability
of fraud, a finding of intent, or a disciplinary recommendation.

## Evidence required

Use the named comparison fields in the rule below, plus - Approved-vendor list and effective dates
- Vendor onboarding, qualification, ownership, and category assignments
- Requisition, bids, sourcing event, contract, and emergency exception
- Buyer, creator, workflow history, and vendor changes

Also obtain stable record references, legal entity, authorized dates, currency,
status, time zone, complete population boundaries, policy version/effective date,
and provenance for all inputs. Missing or invalid inputs mean **not assessed**
for the affected comparison; never silently coerce them into zero or false.

## Exact source-reference conditions

Require a configured approved-vendor set for the item. Flag when vendor_account_number is outside that set. An empty configured set permits no vendors; an absent set is not an assessment.

All numbers above are source-reference parameters, not a claim about configured
D365 policy. Identify their source and units. For governed production policy,
record any approved parameter variation explicitly; do not silently substitute
values. Do not combine currencies or units without a governed comparison basis.

Context flags are summaries of evidence, not independent proof. Establish their underlying facts and effective dates. Do not manufacture defaults for missing inputs.

Where a condition requires a missing document, approval, or match, distinguish a
complete search establishing absence from an incomplete export. For Boolean
conditions, record the supporting facts rather than relying solely on the flag.

## Evidence to preserve

- Approved-vendor list and effective dates
- Vendor onboarding, qualification, ownership, and category assignments
- Requisition, bids, sourcing event, contract, and emergency exception
- Buyer, creator, workflow history, and vendor changes

Retain the original read-only evidence, rule ID, run/assessment time, stable record
references, exact observed values, thresholds, policy version, calculations,
rationale, contradictory evidence, and data-quality limitations. Do not include
personal or full banking information in the report.

## False-positive review

Consider newly approved suppliers, acquisitions, alternate items, emergency buys, stale master data, and approvals not yet synchronized to D365.

Test explanations against contemporaneous source records, effective authorization,
and independent corroboration. Missing support is a data gap, not proof of intent.

## Native D365 control boundary

Classification: **Native-primary**.

Source control guidance: Approved vendor lists and approved-vendor checking can warn or prohibit purchasing; Verify enforcement mode/effective dates and identify repeated overrides or stale approved lists

Native-primary means D365 should supply the main preventive control.
Native-assisted means D365 supplies important controls or evidence but correlation
is still useful. Custom-detective means cross-record, historical, behavioral, or
relationship analysis is required. None proves a control is configured or
effective in the selected entity. Verify configuration, overrides, and operating
effectiveness with authorized evidence. These instructions never authorize a hold,
workflow change, payment block, or other transaction action.

## Reviewer procedure

1. Establish scope and data quality; list unsupported or unavailable inputs.
2. Reperform every source-reference condition and retain calculations.
3. Resolve grouping, identity, status, timeline, and policy effective dates.
4. Trace related records and audit history through the applicable business stages.
5. Test the legitimate explanations and preserve contradictory evidence.
6. Prepare a conditional case note and route it for authorized human review.
   Do not modify records, automatically notify anyone, or recommend discipline.

## Provenance and limitations

Adapted on 2026-12-02 from the FRAUDAGENT PUR-004 scenario documentation,
domain control matrix, and `detector.py` rule definition. No executable
source, fixture transaction identities, live data, or connection configuration
is distributed with this skill. Source examples are not independently verified
D365 records in this marketplace.

Claude performs this workflow using supplied evidence; no bundled program executes
or certifies the result. Document data gaps and calculation limitations. Every
result is a **risk indicator requiring human review**.
