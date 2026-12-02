# AP-002: investigation guide

## Risk and scope

A material invoice that requires procurement support has no purchase order reference.

Catalog severity: **High**. This is prioritization guidance, not a probability
of fraud, a finding of intent, or a disciplinary recommendation.

## Evidence required

`invoice_amount`, `po_required`, `purchase_order_id`

Also obtain stable record references, legal entity, authorized dates, currency,
status, time zone, complete population boundaries, policy version/effective date,
and provenance for all inputs. Missing or invalid inputs mean **not assessed**
for the affected comparison; never silently coerce them into zero or false.

## Exact source-reference conditions

Require all of the following:

- `po_required` is explicitly true.
- `purchase_order_id` is absent/null or an empty string; establish absence from complete evidence.

All numbers above are source-reference parameters, not a claim about configured
D365 policy. Identify their source and units. For governed production policy,
record any approved parameter variation explicitly; do not silently substitute
values. Do not combine currencies or units without a governed comparison basis.

The source contextual detector also uses synthetic `signal_*` scenario gates. Those fixture selectors are not real-world evidence and are intentionally not required as user input here. Establish each substantive condition independently. This workflow is not advertised as byte-for-byte detector equivalence.

Where a condition requires a missing document, approval, or match, distinguish a
complete search establishing absence from an incomplete export. For Boolean
conditions, record the supporting facts rather than relying solely on the flag.

## Evidence to preserve

- vendor invoice header, lines, charges, tax, and accounting distributions.
- purchase order, receipt, invoice matching, and tolerance results.
- vendor master, block, payment terms, onboarding, and bank-change history.
- workflow, preparer, approver, recall, and edit audit.
- invoice image, source document, contract, and credit/rebill lineage.
- proposed payment evidence without exposing full bank details.

Retain the original read-only evidence, rule ID, run/assessment time, stable record
references, exact observed values, thresholds, policy version, calculations,
rationale, contradictory evidence, and data-quality limitations. Do not include
personal or full banking information in the report.

## False-positive review

- Approved non-PO categories may be valid under policy.
- approved non-PO or emergency category.
- documented credit-and-rebill or corrected invoice.
- supported freight, tax, price, quantity, or unit variance.
- verified vendor or beneficiary change.
- sole-source, seasonal, factoring, or payment-factory arrangement.

Test explanations against contemporaneous source records, effective authorization,
and independent corroboration. Missing support is a data gap, not proof of intent.

## Native D365 control boundary

Classification: **Native-primary**.

Source control guidance: Duplicate invoice, invoice policy, and three-way match controls; Consolidated exception evidence.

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

Adapted on 2026-12-02 from the FRAUDAGENT AP-002 scenario documentation,
domain control matrix, and `detector_contextual.py` rule definition. No executable
source, fixture transaction identities, live data, or connection configuration
is distributed with this skill. Source examples are not independently verified
D365 records in this marketplace.

Claude performs this workflow using supplied evidence; no bundled program executes
or certifies the result. Document data gaps and calculation limitations. Every
result is a **risk indicator requiring human review**.
