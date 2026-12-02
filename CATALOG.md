# D365 Fraud Skills - complete catalog

168 guided investigation skills; no executable detectors or connectors.

Every finding is a **risk indicator requiring human review**.

| Rule | Skill | Domain | Severity | Control boundary |
|---|---|---|---|---|
| PUR-001 | [Split-order approval evasion](plugins/procurement/skills/pur-001-split-order-threshold/SKILL.md) | Procurement | High | Custom-detective |
| PUR-002 | [Duplicate purchase order](plugins/procurement/skills/pur-002-duplicate-purchase-order/SKILL.md) | Procurement | High | Custom-detective |
| PUR-003 | [Inflated unit price](plugins/procurement/skills/pur-003-inflated-unit-price/SKILL.md) | Procurement | High | Native-primary |
| PUR-004 | [Unexpected vendor for item](plugins/procurement/skills/pur-004-unexpected-vendor/SKILL.md) | Procurement | Medium | Native-primary |
| PUR-005 | [Excessive order quantity](plugins/procurement/skills/pur-005-excessive-quantity/SKILL.md) | Procurement | High | Native-assisted |
| PUR-006 | [Delegated spend-limit breach](plugins/procurement/skills/pur-006-delegated-limit-breach/SKILL.md) | Procurement | High | Native-primary |
| PUR-007 | [Suspicious round-dollar order](plugins/procurement/skills/pur-007-round-dollar-order/SKILL.md) | Procurement | Medium | Custom-detective |
| PUR-008 | [Unusual receiving warehouse](plugins/procurement/skills/pur-008-unusual-receiving-location/SKILL.md) | Procurement | Medium | Native-assisted |
| PUR-009 | [Off-hours purchase creation](plugins/procurement/skills/pur-009-off-hours-creation/SKILL.md) | Procurement | Medium | Custom-detective |
| PUR-010 | [High-value order to a new vendor](plugins/procurement/skills/pur-010-new-vendor-high-value/SKILL.md) | Procurement | High | Native-assisted |
| PUR-011 | [Dormant vendor reactivation](plugins/procurement/skills/pur-011-dormant-vendor-reactivation/SKILL.md) | Procurement | Medium | Native-assisted |
| PUR-012 | [Buyer/approver conflict](plugins/procurement/skills/pur-012-buyer-approver-conflict/SKILL.md) | Procurement | High | Native-primary |
| PUR-013 | [Material purchase without contract](plugins/procurement/skills/pur-013-missing-contract/SKILL.md) | Procurement | Medium | Native-primary |
| PUR-014 | [Unit-of-measure mismatch](plugins/procurement/skills/pur-014-unit-of-measure-mismatch/SKILL.md) | Procurement | Medium | Native-primary |
| PUR-015 | [Excessive freight charge](plugins/procurement/skills/pur-015-excessive-freight/SKILL.md) | Procurement | High | Native-assisted |
| PUR-016 | [Material change after approval](plugins/procurement/skills/pur-016-post-approval-change/SKILL.md) | Procurement | High | Native-primary |
| PUR-017 | [Rapid purchase-order burst](plugins/procurement/skills/pur-017-rapid-order-burst/SKILL.md) | Procurement | Medium | Custom-detective |
| PUR-018 | [Buyer/vendor spend concentration](plugins/procurement/skills/pur-018-vendor-concentration/SKILL.md) | Procurement | Medium | Custom-detective |
| PUR-019 | [Shared vendor bank account](plugins/procurement/skills/pur-019-shared-bank-account/SKILL.md) | Procurement | High | Native-assisted |
| PUR-020 | [Employee-vendor conflict](plugins/procurement/skills/pur-020-employee-vendor-conflict/SKILL.md) | Procurement | High | Custom-detective |
| PUR-021 | [Confidential bid leakage and tailored award](plugins/procurement/skills/pur-021-bid-leakage-collusion/SKILL.md) | Procurement | High | Custom-detective |
| PUR-022 | [Vendor bank change approved without callback](plugins/procurement/skills/pur-022-bank-change-collusion/SKILL.md) | Procurement | Critical | Native-assisted |
| PUR-023 | [Buyer/receiver false receipt preparation](plugins/procurement/skills/pur-023-false-receipt-collusion/SKILL.md) | Procurement | Critical | Native-assisted |
| PUR-024 | [Buyer/approver split-order bypass](plugins/procurement/skills/pur-024-split-approval-collusion/SKILL.md) | Procurement | Critical | Custom-detective |
| PUR-025 | [Shell-vendor onboarding and directed spend](plugins/procurement/skills/pur-025-shell-vendor-collusion/SKILL.md) | Procurement | Critical | Native-assisted |
| PUR-026 | [Inflated freight and AP override](plugins/procurement/skills/pur-026-freight-ap-collusion/SKILL.md) | Procurement | Critical | Native-assisted |
| PUR-027 | [Failed quality test and hold-release preparation](plugins/procurement/skills/pur-027-quality-receipt-collusion/SKILL.md) | Procurement | Critical | Native-assisted |
| PUR-028 | [Three-role phantom procurement chain](plugins/procurement/skills/pur-028-three-role-phantom-procurement/SKILL.md) | Procurement | Critical | Custom-detective |
| SAL-001 | [Split sales-order review evasion](plugins/sales/skills/sal-001-split-order-review-evasion/SKILL.md) | Sales | High | Custom-detective |
| SAL-002 | [Duplicate sales orders](plugins/sales/skills/sal-002-duplicate-sales-orders/SKILL.md) | Sales | High | Custom-detective |
| SAL-003 | [Unauthorized discount or allowance](plugins/sales/skills/sal-003-unauthorized-discount/SKILL.md) | Sales | High | Native-primary |
| SAL-004 | [Sale prepared for a blocked customer](plugins/sales/skills/sal-004-blocked-customer/SKILL.md) | Sales | High | Native-primary |
| SAL-005 | [Excessive customer return quantity](plugins/sales/skills/sal-005-excessive-return-quantity/SKILL.md) | Sales | High | Native-assisted |
| SAL-006 | [Customer credit-limit override](plugins/sales/skills/sal-006-credit-limit-override/SKILL.md) | Sales | Critical | Native-primary |
| SAL-007 | [Suspicious round-dollar sales order](plugins/sales/skills/sal-007-round-dollar-order/SKILL.md) | Sales | Medium | Custom-detective |
| SAL-008 | [Unusual ship-to destination](plugins/sales/skills/sal-008-unusual-ship-to/SKILL.md) | Sales | High | Native-assisted |
| SAL-009 | [Off-hours sales-order creation](plugins/sales/skills/sal-009-off-hours-creation/SKILL.md) | Sales | Medium | Custom-detective |
| SAL-010 | [High-value order for a new customer](plugins/sales/skills/sal-010-new-customer-high-value/SKILL.md) | Sales | High | Native-assisted |
| SAL-011 | [Dormant customer reactivation](plugins/sales/skills/sal-011-dormant-customer-reactivation/SKILL.md) | Sales | Medium | Native-assisted |
| SAL-012 | [Salesperson and approver segregation conflict](plugins/sales/skills/sal-012-salesperson-approver-conflict/SKILL.md) | Sales | High | Native-primary |
| SAL-013 | [Sale without required agreement](plugins/sales/skills/sal-013-missing-sales-agreement/SKILL.md) | Sales | Medium | Native-primary |
| SAL-014 | [Sales unit-of-measure mismatch](plugins/sales/skills/sal-014-unit-of-measure-mismatch/SKILL.md) | Sales | High | Native-primary |
| SAL-015 | [Excessive customer allowance](plugins/sales/skills/sal-015-excessive-customer-allowance/SKILL.md) | Sales | High | Native-assisted |
| SAL-016 | [Material post-approval price reduction](plugins/sales/skills/sal-016-post-approval-price-reduction/SKILL.md) | Sales | High | Native-primary |
| SAL-017 | [Rapid sales-order creation burst](plugins/sales/skills/sal-017-rapid-order-burst/SKILL.md) | Sales | Medium | Custom-detective |
| SAL-018 | [Salesperson/customer revenue concentration](plugins/sales/skills/sal-018-customer-concentration/SKILL.md) | Sales | Medium | Custom-detective |
| SAL-019 | [Shared customer refund account](plugins/sales/skills/sal-019-shared-refund-account/SKILL.md) | Sales | Critical | Native-assisted |
| SAL-020 | [Employee/customer conflict of interest](plugins/sales/skills/sal-020-employee-customer-conflict/SKILL.md) | Sales | High | Custom-detective |
| FIN-001 | [Manual control-account posting](plugins/finance/skills/fin-001-manual-control-account-posting/SKILL.md) | Finance and general ledger | Critical | Native-primary |
| FIN-002 | [Split-journal approval evasion](plugins/finance/skills/fin-002-split-journal-approval-evasion/SKILL.md) | Finance and general ledger | High | Custom-detective |
| FIN-003 | [Duplicate journal](plugins/finance/skills/fin-003-duplicate-journal/SKILL.md) | Finance and general ledger | High | Custom-detective |
| FIN-004 | [Round-dollar manual journal](plugins/finance/skills/fin-004-round-dollar-manual-journal/SKILL.md) | Finance and general ledger | Medium | Custom-detective |
| FIN-005 | [Late period-end journal](plugins/finance/skills/fin-005-late-period-end-journal/SKILL.md) | Finance and general ledger | High | Native-assisted |
| FIN-006 | [Rapid reversal](plugins/finance/skills/fin-006-rapid-reversal/SKILL.md) | Finance and general ledger | High | Native-assisted |
| FIN-007 | [Backdated journal](plugins/finance/skills/fin-007-backdated-journal/SKILL.md) | Finance and general ledger | High | Native-assisted |
| FIN-008 | [Aged suspense balance](plugins/finance/skills/fin-008-aged-suspense-balance/SKILL.md) | Finance and general ledger | High | Native-assisted |
| FIN-009 | [Unsupported capitalization](plugins/finance/skills/fin-009-unsupported-capitalization/SKILL.md) | Finance and general ledger | Critical | Native-assisted |
| FIN-010 | [Dimension anomaly](plugins/finance/skills/fin-010-dimension-anomaly/SKILL.md) | Finance and general ledger | High | Custom-detective |
| FIN-011 | [Off-hours manual journal](plugins/finance/skills/fin-011-off-hours-manual-journal/SKILL.md) | Finance and general ledger | Medium | Custom-detective |
| FIN-012 | [Journal self-approval](plugins/finance/skills/fin-012-journal-self-approval/SKILL.md) | Finance and general ledger | Critical | Native-primary |
| FIN-013 | [Dormant-account posting](plugins/finance/skills/fin-013-dormant-account-posting/SKILL.md) | Finance and general ledger | High | Native-assisted |
| FIN-014 | [Short-lived account activity](plugins/finance/skills/fin-014-short-lived-account-activity/SKILL.md) | Finance and general ledger | Critical | Custom-detective |
| FIN-015 | [Unmatched intercompany journal](plugins/finance/skills/fin-015-unmatched-intercompany-journal/SKILL.md) | Finance and general ledger | Critical | Native-primary |
| FIN-016 | [Exchange-rate override](plugins/finance/skills/fin-016-exchange-rate-override/SKILL.md) | Finance and general ledger | High | Native-primary |
| FIN-017 | [Missing source support](plugins/finance/skills/fin-017-missing-source-support/SKILL.md) | Finance and general ledger | High | Native-assisted |
| FIN-018 | [Posting-profile redirection](plugins/finance/skills/fin-018-posting-profile-redirection/SKILL.md) | Finance and general ledger | Critical | Native-assisted |
| FIN-019 | [Budget-dimension bypass](plugins/finance/skills/fin-019-budget-dimension-bypass/SKILL.md) | Finance and general ledger | High | Native-primary |
| FIN-020 | [Three-role GL collusion](plugins/finance/skills/fin-020-three-role-gl-collusion/SKILL.md) | Finance and general ledger | Critical | Custom-detective |
| INV-001 | [Negative on-hand](plugins/inventory/skills/inv-001-negative-on-hand/SKILL.md) | Inventory | High | Native-assisted |
| INV-002 | [Unsupported adjustment](plugins/inventory/skills/inv-002-unsupported-adjustment/SKILL.md) | Inventory | Critical | Native-assisted |
| INV-003 | [Duplicate adjustment](plugins/inventory/skills/inv-003-duplicate-adjustment/SKILL.md) | Inventory | High | Custom-detective |
| INV-004 | [Off-hours movement](plugins/inventory/skills/inv-004-off-hours-movement/SKILL.md) | Inventory | Medium | Custom-detective |
| INV-005 | [Unusual transfer](plugins/inventory/skills/inv-005-unusual-transfer/SKILL.md) | Inventory | High | Native-assisted |
| INV-006 | [Capacity breach](plugins/inventory/skills/inv-006-capacity-breach/SKILL.md) | Inventory | High | Native-primary |
| INV-007 | [Expired lot issue](plugins/inventory/skills/inv-007-expired-lot-issue/SKILL.md) | Inventory | Critical | Native-primary |
| INV-008 | [FEFO bypass](plugins/inventory/skills/inv-008-fefo-bypass/SKILL.md) | Inventory | High | Native-assisted |
| INV-009 | [Blocked status use](plugins/inventory/skills/inv-009-blocked-status-use/SKILL.md) | Inventory | Critical | Native-primary |
| INV-010 | [Serial reuse](plugins/inventory/skills/inv-010-serial-reuse/SKILL.md) | Inventory | Critical | Native-primary |
| INV-011 | [Count variance](plugins/inventory/skills/inv-011-count-variance/SKILL.md) | Inventory | High | Native-assisted |
| INV-012 | [Count self-approval](plugins/inventory/skills/inv-012-count-self-approval/SKILL.md) | Inventory | Critical | Native-primary |
| INV-013 | [Dormant item movement](plugins/inventory/skills/inv-013-dormant-item-movement/SKILL.md) | Inventory | Medium | Native-assisted |
| INV-014 | [UOM anomaly](plugins/inventory/skills/inv-014-uom-anomaly/SKILL.md) | Inventory | High | Native-primary |
| INV-015 | [Value spike](plugins/inventory/skills/inv-015-value-spike/SKILL.md) | Inventory | High | Custom-detective |
| INV-016 | [Missing batch](plugins/inventory/skills/inv-016-missing-batch/SKILL.md) | Inventory | Critical | Native-primary |
| INV-017 | [Rapid movement chain](plugins/inventory/skills/inv-017-rapid-movement-chain/SKILL.md) | Inventory | High | Custom-detective |
| INV-018 | [Shrinkage concentration](plugins/inventory/skills/inv-018-shrinkage-concentration/SKILL.md) | Inventory | High | Custom-detective |
| INV-019 | [Employee/location conflict](plugins/inventory/skills/inv-019-employee-location-conflict/SKILL.md) | Inventory | High | Custom-detective |
| INV-020 | [Count/transfer collusion](plugins/inventory/skills/inv-020-count-transfer-collusion/SKILL.md) | Inventory | Critical | Custom-detective |
| AP-001 | [Duplicate invoice](plugins/accounts-payable/skills/ap-001-duplicate-invoice/SKILL.md) | Accounts payable | Critical | Native-primary |
| AP-002 | [Non-PO invoice](plugins/accounts-payable/skills/ap-002-non-po-invoice/SKILL.md) | Accounts payable | High | Native-primary |
| AP-003 | [Match variance](plugins/accounts-payable/skills/ap-003-match-variance/SKILL.md) | Accounts payable | Critical | Native-primary |
| AP-004 | [Split invoices](plugins/accounts-payable/skills/ap-004-split-invoices/SKILL.md) | Accounts payable | High | Custom-detective |
| AP-005 | [Blocked vendor](plugins/accounts-payable/skills/ap-005-blocked-vendor/SKILL.md) | Accounts payable | Critical | Native-primary |
| AP-006 | [Recent bank change](plugins/accounts-payable/skills/ap-006-recent-bank-change/SKILL.md) | Accounts payable | Critical | Native-assisted |
| AP-007 | [Round invoice](plugins/accounts-payable/skills/ap-007-round-invoice/SKILL.md) | Accounts payable | Medium | Custom-detective |
| AP-008 | [Off-hours entry](plugins/accounts-payable/skills/ap-008-off-hours-entry/SKILL.md) | Accounts payable | Medium | Custom-detective |
| AP-009 | [New-vendor invoice](plugins/accounts-payable/skills/ap-009-new-vendor-invoice/SKILL.md) | Accounts payable | High | Native-assisted |
| AP-010 | [Dormant vendor](plugins/accounts-payable/skills/ap-010-dormant-vendor/SKILL.md) | Accounts payable | High | Native-assisted |
| AP-011 | [Self-approval](plugins/accounts-payable/skills/ap-011-self-approval/SKILL.md) | Accounts payable | Critical | Native-primary |
| AP-012 | [Predated invoice](plugins/accounts-payable/skills/ap-012-predated-invoice/SKILL.md) | Accounts payable | High | Native-assisted |
| AP-013 | [Payment terms](plugins/accounts-payable/skills/ap-013-payment-terms/SKILL.md) | Accounts payable | Medium | Native-assisted |
| AP-014 | [Quantity/UOM mismatch](plugins/accounts-payable/skills/ap-014-quantity-uom-mismatch/SKILL.md) | Accounts payable | High | Native-primary |
| AP-015 | [Excess charges](plugins/accounts-payable/skills/ap-015-excess-charges/SKILL.md) | Accounts payable | High | Native-assisted |
| AP-016 | [Post-approval change](plugins/accounts-payable/skills/ap-016-post-approval-change/SKILL.md) | Accounts payable | Critical | Native-primary |
| AP-017 | [Entry burst](plugins/accounts-payable/skills/ap-017-entry-burst/SKILL.md) | Accounts payable | Medium | Custom-detective |
| AP-018 | [Vendor concentration](plugins/accounts-payable/skills/ap-018-vendor-concentration/SKILL.md) | Accounts payable | Medium | Custom-detective |
| AP-019 | [Shared bank token](plugins/accounts-payable/skills/ap-019-shared-bank-token/SKILL.md) | Accounts payable | Critical | Native-assisted |
| AP-020 | [Employee/vendor conflict](plugins/accounts-payable/skills/ap-020-employee-vendor-conflict/SKILL.md) | Accounts payable | Critical | Custom-detective |
| AR-001 | [Duplicate invoice](plugins/accounts-receivable/skills/ar-001-duplicate-invoice/SKILL.md) | Accounts receivable | Critical | Native-assisted |
| AR-002 | [Aged unapplied receipt](plugins/accounts-receivable/skills/ar-002-aged-unapplied-receipt/SKILL.md) | Accounts receivable | High | Native-assisted |
| AR-003 | [Unauthorized credit](plugins/accounts-receivable/skills/ar-003-unauthorized-credit/SKILL.md) | Accounts receivable | Critical | Native-primary |
| AR-004 | [Excess write-off](plugins/accounts-receivable/skills/ar-004-excess-write-off/SKILL.md) | Accounts receivable | Critical | Native-primary |
| AR-005 | [Wrong-customer application](plugins/accounts-receivable/skills/ar-005-wrong-customer-application/SKILL.md) | Accounts receivable | High | Native-primary |
| AR-006 | [Credit override](plugins/accounts-receivable/skills/ar-006-credit-override/SKILL.md) | Accounts receivable | Critical | Native-primary |
| AR-007 | [Round cash application](plugins/accounts-receivable/skills/ar-007-round-cash-application/SKILL.md) | Accounts receivable | Medium | Custom-detective |
| AR-008 | [Off-hours credit](plugins/accounts-receivable/skills/ar-008-off-hours-credit/SKILL.md) | Accounts receivable | Medium | Custom-detective |
| AR-009 | [New-customer credit](plugins/accounts-receivable/skills/ar-009-new-customer-credit/SKILL.md) | Accounts receivable | High | Native-assisted |
| AR-010 | [Dormant customer](plugins/accounts-receivable/skills/ar-010-dormant-customer/SKILL.md) | Accounts receivable | High | Native-assisted |
| AR-011 | [Collector self-approval](plugins/accounts-receivable/skills/ar-011-collector-self-approval/SKILL.md) | Accounts receivable | Critical | Native-primary |
| AR-012 | [Backdated settlement](plugins/accounts-receivable/skills/ar-012-backdated-settlement/SKILL.md) | Accounts receivable | High | Native-assisted |
| AR-013 | [Terms override](plugins/accounts-receivable/skills/ar-013-terms-override/SKILL.md) | Accounts receivable | Medium | Native-primary |
| AR-014 | [Settlement discount](plugins/accounts-receivable/skills/ar-014-settlement-discount/SKILL.md) | Accounts receivable | High | Native-primary |
| AR-015 | [Customer allowance](plugins/accounts-receivable/skills/ar-015-customer-allowance/SKILL.md) | Accounts receivable | High | Native-assisted |
| AR-016 | [Post-review change](plugins/accounts-receivable/skills/ar-016-post-review-change/SKILL.md) | Accounts receivable | Critical | Native-assisted |
| AR-017 | [Credit burst](plugins/accounts-receivable/skills/ar-017-credit-burst/SKILL.md) | Accounts receivable | Medium | Custom-detective |
| AR-018 | [Write-off concentration](plugins/accounts-receivable/skills/ar-018-write-off-concentration/SKILL.md) | Accounts receivable | High | Custom-detective |
| AR-019 | [Shared refund token](plugins/accounts-receivable/skills/ar-019-shared-refund-token/SKILL.md) | Accounts receivable | Critical | Native-assisted |
| AR-020 | [Employee/customer conflict](plugins/accounts-receivable/skills/ar-020-employee-customer-conflict/SKILL.md) | Accounts receivable | Critical | Custom-detective |
| CASH-001 | [Duplicate payment](plugins/cash-bank/skills/cash-001-duplicate-payment/SKILL.md) | Cash and bank | Critical | Native-assisted |
| CASH-002 | [Unsupported payment](plugins/cash-bank/skills/cash-002-unsupported-payment/SKILL.md) | Cash and bank | Critical | Native-primary |
| CASH-003 | [Reconciliation variance](plugins/cash-bank/skills/cash-003-reconciliation-variance/SKILL.md) | Cash and bank | High | Native-primary |
| CASH-004 | [Split payment](plugins/cash-bank/skills/cash-004-split-payment/SKILL.md) | Cash and bank | High | Custom-detective |
| CASH-005 | [Blocked beneficiary](plugins/cash-bank/skills/cash-005-blocked-beneficiary/SKILL.md) | Cash and bank | Critical | Native-primary |
| CASH-006 | [Recent beneficiary change](plugins/cash-bank/skills/cash-006-recent-beneficiary-change/SKILL.md) | Cash and bank | Critical | Native-assisted |
| CASH-007 | [Round manual payment](plugins/cash-bank/skills/cash-007-round-manual-payment/SKILL.md) | Cash and bank | Medium | Custom-detective |
| CASH-008 | [Off-hours payment](plugins/cash-bank/skills/cash-008-off-hours-payment/SKILL.md) | Cash and bank | High | Custom-detective |
| CASH-009 | [New beneficiary](plugins/cash-bank/skills/cash-009-new-beneficiary/SKILL.md) | Cash and bank | Critical | Native-assisted |
| CASH-010 | [Dormant account](plugins/cash-bank/skills/cash-010-dormant-account/SKILL.md) | Cash and bank | High | Native-assisted |
| CASH-011 | [Self-approval](plugins/cash-bank/skills/cash-011-self-approval/SKILL.md) | Cash and bank | Critical | Native-primary |
| CASH-012 | [FX override](plugins/cash-bank/skills/cash-012-fx-override/SKILL.md) | Cash and bank | High | Native-primary |
| CASH-013 | [Payment method](plugins/cash-bank/skills/cash-013-payment-method/SKILL.md) | Cash and bank | High | Native-primary |
| CASH-014 | [Stale instrument](plugins/cash-bank/skills/cash-014-stale-instrument/SKILL.md) | Cash and bank | Medium | Native-assisted |
| CASH-015 | [Unusual fee](plugins/cash-bank/skills/cash-015-unusual-fee/SKILL.md) | Cash and bank | High | Custom-detective |
| CASH-016 | [Post-approval change](plugins/cash-bank/skills/cash-016-post-approval-change/SKILL.md) | Cash and bank | Critical | Native-primary |
| CASH-017 | [Payment burst](plugins/cash-bank/skills/cash-017-payment-burst/SKILL.md) | Cash and bank | High | Custom-detective |
| CASH-018 | [Beneficiary concentration](plugins/cash-bank/skills/cash-018-beneficiary-concentration/SKILL.md) | Cash and bank | High | Custom-detective |
| CASH-019 | [Shared bank token](plugins/cash-bank/skills/cash-019-shared-bank-token/SKILL.md) | Cash and bank | Critical | Native-assisted |
| CASH-020 | [Treasury collusion](plugins/cash-bank/skills/cash-020-treasury-collusion/SKILL.md) | Cash and bank | Critical | Custom-detective |
| EXP-001 | [Duplicate claim](plugins/employee-expenses/skills/exp-001-duplicate-claim/SKILL.md) | Employee expenses | Critical | Native-assisted |
| EXP-002 | [Missing receipt](plugins/employee-expenses/skills/exp-002-missing-receipt/SKILL.md) | Employee expenses | High | Native-primary |
| EXP-003 | [Category limit](plugins/employee-expenses/skills/exp-003-category-limit/SKILL.md) | Employee expenses | High | Native-primary |
| EXP-004 | [Split expenses](plugins/employee-expenses/skills/exp-004-split-expenses/SKILL.md) | Employee expenses | High | Custom-detective |
| EXP-005 | [Nonworking-day expense](plugins/employee-expenses/skills/exp-005-nonworking-day-expense/SKILL.md) | Employee expenses | Medium | Custom-detective |
| EXP-006 | [Prohibited merchant](plugins/employee-expenses/skills/exp-006-prohibited-merchant/SKILL.md) | Employee expenses | High | Native-assisted |
| EXP-007 | [Round cash expense](plugins/employee-expenses/skills/exp-007-round-cash-expense/SKILL.md) | Employee expenses | Medium | Custom-detective |
| EXP-008 | [Off-hours submission](plugins/employee-expenses/skills/exp-008-off-hours-submission/SKILL.md) | Employee expenses | Medium | Custom-detective |
| EXP-009 | [New employee](plugins/employee-expenses/skills/exp-009-new-employee/SKILL.md) | Employee expenses | High | Native-assisted |
| EXP-010 | [Dormant card](plugins/employee-expenses/skills/exp-010-dormant-card/SKILL.md) | Employee expenses | High | Native-assisted |
| EXP-011 | [Self-approval](plugins/employee-expenses/skills/exp-011-self-approval/SKILL.md) | Employee expenses | Critical | Native-primary |
| EXP-012 | [Outside travel dates](plugins/employee-expenses/skills/exp-012-outside-travel-dates/SKILL.md) | Employee expenses | High | Native-assisted |
| EXP-013 | [Unusual category](plugins/employee-expenses/skills/exp-013-unusual-category/SKILL.md) | Employee expenses | Medium | Native-assisted |
| EXP-014 | [FX anomaly](plugins/employee-expenses/skills/exp-014-fx-anomaly/SKILL.md) | Employee expenses | High | Native-primary |
| EXP-015 | [Excess gratuity](plugins/employee-expenses/skills/exp-015-excess-gratuity/SKILL.md) | Employee expenses | Medium | Native-assisted |
| EXP-016 | [Post-approval change](plugins/employee-expenses/skills/exp-016-post-approval-change/SKILL.md) | Employee expenses | Critical | Native-primary |
| EXP-017 | [Submission burst](plugins/employee-expenses/skills/exp-017-submission-burst/SKILL.md) | Employee expenses | Medium | Custom-detective |
| EXP-018 | [Merchant concentration](plugins/employee-expenses/skills/exp-018-merchant-concentration/SKILL.md) | Employee expenses | Medium | Custom-detective |
| EXP-019 | [Shared receipt](plugins/employee-expenses/skills/exp-019-shared-receipt/SKILL.md) | Employee expenses | Critical | Custom-detective |
| EXP-020 | [Employee/merchant conflict](plugins/employee-expenses/skills/exp-020-employee-merchant-conflict/SKILL.md) | Employee expenses | Critical | Custom-detective |
