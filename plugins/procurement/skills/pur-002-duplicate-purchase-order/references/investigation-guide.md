# PUR-002: investigation guide

## Risk and scope

An identical purchase may be entered more than once, intentionally or accidentally. If both orders proceed, the organization could receive excess goods or process duplicate invoices and payments.

Catalog severity: **High**. This is prioritization guidance, not a probability
of fraud, a finding of intent, or a disciplinary recommendation.

## Evidence required

Use the named comparison fields in the rule below, plus - Both order headers and lines
- Requisition, quotation, contract-release, and external reference numbers
- Creator, buyer, timestamps, workflow events, and attachments
- Product receipts, invoices, and matching results if processing later occurs

Also obtain stable record references, legal entity, authorized dates, currency,
status, time zone, complete population boundaries, policy version/effective date,
and provenance for all inputs. Missing or invalid inputs mean **not assessed**
for the affected comparison; never silently coerce them into zero or false.

## Exact source-reference conditions

Require a nonempty duplicate window and line_amount strictly below approval_threshold multiplied by near_threshold_ratio. Group by vendor, item, quantity, unit price, site, warehouse, and duplicate window. Require more than one order in a group. Source defaults: approval_threshold = 10000 and near_threshold_ratio = 0.90. The below-band restriction is part of this source rule, not a general duplicate-order requirement.

All numbers above are source-reference parameters, not a claim about configured
D365 policy. Identify their source and units. For governed production policy,
record any approved parameter variation explicitly; do not silently substitute
values. Do not combine currencies or units without a governed comparison basis.

Context flags are summaries of evidence, not independent proof. Establish their underlying facts and effective dates. Do not manufacture defaults for missing inputs.

Where a condition requires a missing document, approval, or match, distinguish a
complete search establishing absence from an incomplete export. For Boolean
conditions, record the supporting facts rather than relying solely on the flag.

## Evidence to preserve

- Both order headers and lines
- Requisition, quotation, contract-release, and external reference numbers
- Creator, buyer, timestamps, workflow events, and attachments
- Product receipts, invoices, and matching results if processing later occurs

Retain the original read-only evidence, rule ID, run/assessment time, stable record
references, exact observed values, thresholds, policy version, calculations,
rationale, contradictory evidence, and data-quality limitations. Do not include
personal or full banking information in the report.

## False-positive review

Scheduled releases, recurring replenishment, split delivery dates, and separate cost centers can legitimately create identical lines. Compare the commercial purpose rather than relying only on field equality.

Test explanations against contemporaneous source records, effective authorization,
and independent corroboration. Missing support is a data gap, not proof of intent.

## Native D365 control boundary

Classification: **Custom-detective**.

Source control guidance: D365 has duplicate vendor-invoice controls and invoice matching, but these do not inherently prove that two similar POs are duplicates; Fingerprint POs before receipt/invoice and trace both to originating demand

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

Adapted on 2026-12-02 from the FRAUDAGENT PUR-002 scenario documentation,
domain control matrix, and `detector.py` rule definition. No executable
source, fixture transaction identities, live data, or connection configuration
is distributed with this skill. Source examples are not independently verified
D365 records in this marketplace.

Claude performs this workflow using supplied evidence; no bundled program executes
or certifies the result. Document data gaps and calculation limitations. Every
result is a **risk indicator requiring human review**.
