# EXP-004: investigation guide

## Risk and scope

Related expenses aggregate above approval while each remains below it.

Catalog severity: **High**. This is prioritization guidance, not a probability
of fraud, a finding of intent, or a disciplinary recommendation.

## Evidence required

`approval_threshold`, `combined_amount`, `expense_count`, `largest_expense`

Also obtain stable record references, legal entity, authorized dates, currency,
status, time zone, complete population boundaries, policy version/effective date,
and provenance for all inputs. Missing or invalid inputs mean **not assessed**
for the affected comparison; never silently coerce them into zero or false.

## Exact source-reference conditions

Require all of the following:

- `combined_amount` is strictly greater than `approval_threshold`.
- `largest_expense` is strictly less than `approval_threshold`.

All numbers above are source-reference parameters, not a claim about configured
D365 policy. Identify their source and units. For governed production policy,
record any approved parameter variation explicitly; do not silently substitute
values. Do not combine currencies or units without a governed comparison basis.

The source contextual detector also uses synthetic `signal_*` scenario gates. Those fixture selectors are not real-world evidence and are intentionally not required as user input here. Establish each substantive condition independently. This workflow is not advertised as byte-for-byte detector equivalence.

Where a condition requires a missing document, approval, or match, distinguish a
complete search establishing absence from an incomplete export. For Boolean
conditions, record the supporting facts rather than relying solely on the flag.

## Evidence to preserve

- expense report, line, itemization, receipt token, and corporate-card match.
- employee, approver, policy, category, project, and travel authorization evidence.
- submission, workflow, edit, recall, reimbursement, and posting audit.
- merchant category, tokenized merchant identity, date, currency, rate, and gratuity.
- duplicate, shared-receipt, and concentration analysis.
- documented exceptions, lost-receipt affidavits, and business purpose.

Retain the original read-only evidence, rule ID, run/assessment time, stable record
references, exact observed values, thresholds, policy version, calculations,
rationale, contradictory evidence, and data-quality limitations. Do not include
personal or full banking information in the report.

## False-positive review

- Separate attendees or travel legs can be valid when independently supported.
- documented lost-receipt or policy exception.
- approved relocation, event, weekend, or multi-time-zone travel.
- valid per diem, registration, group allocation, or service charge.
- card-network exchange-rate difference.
- end-of-trip batch entry with unique receipts.

Test explanations against contemporaneous source records, effective authorization,
and independent corroboration. Missing support is a data gap, not proof of intent.

## Native D365 control boundary

Classification: **Custom-detective**.

Source control guidance: Expense workflow and dates; Split aggregation and calendar context.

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

Adapted on 2026-12-02 from the FRAUDAGENT EXP-004 scenario documentation,
domain control matrix, and `detector_contextual.py` rule definition. No executable
source, fixture transaction identities, live data, or connection configuration
is distributed with this skill. Source examples are not independently verified
D365 records in this marketplace.

Claude performs this workflow using supplied evidence; no bundled program executes
or certifies the result. Document data gaps and calculation limitations. Every
result is a **risk indicator requiring human review**.
