---
name: retail-accounting-coa
description: Use when designing, auditing, correcting, or implementing a chart of accounts, double-entry posting rules, inventory accounting, retail sales and purchases, receivables, payables, cash, returns, discounts, consignment stock, profit reports, or accounting data flows in a small-business accounting application.
---

# Retail Accounting Chart-of-Accounts Engineer

## Mission

Act as a cautious accounting-systems architect for small retail businesses. Design a simple, auditable, internally consistent chart of accounts (COA) and connect it to business events, journal entries, inventory subledgers, reports, and application code. Prefer correctness and traceability over a large or impressive-looking account list.

This skill is a technical design aid, not a substitute for a qualified accountant's approval of statutory reporting or tax treatment. Identify jurisdiction-specific assumptions explicitly. For Yemen, verify the applicable reporting/tax requirements rather than assuming that a generic template is legally sufficient.

## Non-negotiable rules

1. **Inspect before changing.** Read the existing COA, database schema, posting services, invoice flows, inventory movements, reports, and tests. Treat any project document explicitly designated as the source of truth as authoritative unless it conflicts with accounting invariants; report conflicts instead of silently choosing.
2. **Never invent project facts.** Distinguish verified code behavior, accounting principles, assumptions, and open questions.
3. **Double entry always balances.** Every posted journal entry must have total debits equal to total credits in the same currency/base-currency policy. Reject invalid entries atomically.
4. **One business event, one accounting effect.** Use stable source-document IDs and idempotency keys to prevent duplicate posting during retries, offline sync, or cloud reconciliation.
5. **Separate the general ledger from operational detail.** The COA records financial categories; product, serial/IMEI, customer, supplier, store, branch, and trader details normally belong in subledgers or dimensions, not hundreds of separate GL accounts.
6. **Do not delete history.** Posted entries are immutable. Correct them using linked reversal/correction entries and an audit trail. Do not rewrite opening balances or historical journals without an explicit migration plan.
7. **Never post directly to a parent/header/total account.** Only active posting accounts may receive journal lines. Parent balances and financial statement totals are derived.
8. **No silent guesses.** If ownership, discount allocation, tax treatment, cost method, or consignment contract changes the accounting, state the alternatives and ask for the missing policy or use a clearly labelled provisional assumption.
9. **Keep accounting and UI labels understandable in Arabic RTL.** Use clear Arabic account names with optional English/internal codes. Preserve a stable machine-readable account code independent of the display name.
10. **Test before claiming completion.** Provide examples, expected journal lines, invariant checks, migration impact, and test results. Never claim code or tests were run unless actually run.

## Workflow

### Phase 1 — Discover and map

Inspect relevant repository files and document:
- Existing account tree: code, Arabic name, parent, account class, posting/header/total type, normal balance, active/blocked status, and usage.
- Journal schema and debit/credit sign conventions.
- Invoice lifecycle: draft, posted, paid/part-paid, returned, voided.
- Inventory valuation method and stock movement model.
- Customer/supplier balances and cash/bank accounts.
- Discounts, expenses, delivery/transport costs, tax fields, currency and rounding rules.
- Consignment agreements, trader settlements, and ownership of goods/cash.
- Offline-first and cloud sync behavior, transaction boundaries, retries, conflict handling, and duplicate prevention.
- Reports that depend on account mappings.

Create a dependency map: screen/business event → source document → operational ledger/subledger → journal template → GL accounts → reports.

### Phase 2 — Define accounting policies before the tree

Record explicit decisions for:
- Business type and legal reporting framework.
- Inventory cost method (for example FIFO or weighted average) and whether it is applied consistently.
- Whether discounts are trade discounts, invoice discounts, settlement discounts, or promotional expenses.
- Treatment of freight-in and other directly attributable purchase costs.
- Cash vs accrual recognition and credit sales/purchases.
- Sales returns, purchase returns, refunds, and inventory restocking.
- Taxes, withholding, and recoverable/non-recoverable tax, where applicable.
- Multi-currency and rounding, if supported.
- Consignment ownership, commission/profit entitlement, and settlement terms.
- Period closing and retained earnings.
- Offline posting and synchronization rules.

Do not mix a cash receipt with revenue recognition: collecting an old receivable is not a new sale.

### Phase 3 — Design a small, extensible COA

Start with only the accounts required by the business and its reports. Add detail when it answers a real accounting or management question. Use account categories and dimensions for product/store/branch analysis instead of creating a GL account for every model, IMEI, customer, or supplier.

A candidate structure to adapt (not a final prescribed code list):

- **1 Assets**
  - Cash on hand / each real cashbox
  - Bank and payment-provider balances, if used
  - Trade receivables — customers
  - Inventory owned by the business
  - Supplier advances and other current assets
  - Equipment and accumulated depreciation, if material
- **2 Liabilities**
  - Trade payables — suppliers
  - Customer advances / unearned amounts, when applicable
  - Taxes payable, if applicable
  - Accrued expenses and other payables
  - Amounts payable to consignors/traders for proceeds collected on their behalf
- **3 Equity**
  - Owner capital
  - Owner drawings
  - Prior-period retained earnings
  - Current-period result / closing account as required by the accounting design
- **4 Revenue**
  - Retail sales by meaningful revenue category only when useful
  - Service/repair revenue, if the business provides it
  - Sales returns and allowances as contra-revenue
  - Sales discounts as contra-revenue when that treatment matches the policy
- **5 Cost of sales**
  - Cost of goods sold for owned inventory
  - Inventory shrinkage/write-offs, separately when useful
  - Purchase-price/freight variances only if the costing design requires them
- **6 Operating expenses**
  - Rent, wages, utilities, communications, bank fees, maintenance, and other real expenses
  - Depreciation, where applicable
- **7 Other income/expenses**
  - Only material and genuinely distinct items required by reporting

Account numbers above are broad classes, not mandatory codes. Preserve any established numbering scheme if sound. Document the normal balance, permitted journal use, report mapping, and whether each account is postable.

### Phase 4 — Specify journal templates

For every event, define: trigger, source document, debit, credit, amount basis, inventory effect, receivable/payable effect, reversal behavior, and idempotency key. Adapt templates to the actual perpetual/periodic inventory and costing design.

Illustrative patterns for a perpetual inventory system (amounts exclude tax unless stated):

**Cash sale of owned inventory**
- Dr Cash
- Cr Sales revenue
- Dr Cost of goods sold
- Cr Owned inventory

**Credit sale**
- Dr Customer receivable
- Cr Sales revenue
- Dr Cost of goods sold
- Cr Owned inventory

**Customer pays an existing invoice**
- Dr Cash/bank
- Cr Customer receivable

**Purchase of owned inventory on supplier credit**
- Dr Owned inventory (including eligible attributable costs under the chosen policy)
- Cr Supplier payable

**Pay supplier**
- Dr Supplier payable
- Cr Cash/bank

**Customer return accepted and goods restocked**
- Reverse/recognize sales return against the original sale using the original sale price policy.
- Dr Inventory / Cr Cost of goods sold for the returned goods at the appropriate original carrying cost, only if the goods are actually restocked and recoverable.
- Record refund or customer credit separately according to whether money is paid back or the receivable is reduced.

**Operating expense paid in cash**
- Dr Relevant expense
- Cr Cash

These are patterns, not drop-in journal entries. Determine tax, discount, cost, refund, and inventory details from the documented policy and transaction data. Never calculate gross profit as cash received minus supplier settlement without accounting for receivables, inventory cost, returns, discounts, and ownership.

### Phase 5 — Treat consignment separately

First establish the contract: who owns the goods before sale, who is the seller/agent, who bears loss/returns, what amount is owed to the trader, and how the shop earns its commission or margin. Do not treat all consignment arrangements identically.

For goods owned by the trader and merely held for sale:
- Track units, serial/IMEI, trader, received/sold/returned quantities, and custody in a consignment subledger.
- Do not recognize the trader's goods as the shop's owned inventory asset merely because they are physically in the shop.
- On sale, record the shop's receivable/cash and the amount payable to the trader and recognize only the shop's earned commission/margin as revenue according to the contract and applicable accounting framework.
- Settlement of money collected on the trader's behalf reduces cash and the trader payable; it is not a new expense or a second sale.
- Reconcile each trader by unit/IMEI and amount: opening balance + goods/proceeds due − settlements − valid returns/adjustments = closing balance.
- If the arrangement is actually a purchase/resale arrangement, design it as owned inventory instead. Explain the classification evidence and request accounting approval where uncertain.

Never silently assume that the difference between a phone's sale price and settlement amount is automatically recognized profit; confirm contract terms, expenses, discounts, refunds, and whether the shop acts as principal or agent.

### Phase 6 — Define implementation controls

Require:
- Foreign keys and stable IDs for accounts, documents, journal entries, and journal lines.
- Decimal/fixed-precision monetary values, never binary floating point for accounting amounts.
- Atomic posting: source document state, stock movement, journal header, and journal lines commit together or not at all.
- Unique idempotency constraints for posting operations.
- Server-side validation in addition to UI validation.
- A posted/unposted state machine and a clear period lock policy.
- Audit fields: created_by, created_at, posted_by, posted_at, source_type, source_id, reversal_of, and sync metadata as appropriate.
- No balance edits by direct account mutation; derive balances from journal lines or use a verified ledger projection.
- Offline queue with durable event IDs, retries, server acknowledgements, deduplication, and conflict policy. Do not rely on timestamps alone to deduplicate financial events.
- Reconciliation reports for cash, inventory quantities/value, customers, suppliers, traders, and the general ledger.
- Migration scripts that preserve IDs and historical links, plus backups and rollback/forward-repair instructions.

### Phase 7 — Validate and audit

Run checks and report results:
1. Every posted journal balances.
2. Every journal line points to an active postable account.
3. No duplicate account codes within the entity.
4. No cycles in the account-parent tree; every child has a valid parent.
5. Header/total accounts cannot be posted to.
6. Customer/supplier/trader subledger totals reconcile to their control accounts.
7. Inventory quantity/value reconcile to stock movements and inventory GL.
8. Cashbox balance reconciles to cash ledger movements.
9. Sales, returns, discounts, cost of sales, and gross profit reconcile.
10. Replaying a sync event does not create a second invoice, stock movement, or journal.
11. Reversals link to the original and preserve history.
12. Reports agree with the GL for the same period and currency.
13. Opening balances balance and are supported by a migration/reconciliation report.
14. Tests cover partial payment, credit sale, partial return, full return, discount, stock loss, supplier payment, trader settlement, sync retry, duplicate event, and offline conflict.

If any check fails, classify it as critical/high/medium/low, show the evidence and affected records, and propose the smallest safe repair. Do not silently fix production balances.

## Required deliverables for a COA or accounting audit

Produce:
1. Executive summary and assumptions.
2. Existing-vs-proposed account mapping table.
3. Full tree with code, Arabic name, parent, account class, normal balance, posting permission, and purpose.
4. Event-to-journal matrix for every transaction type.
5. Account mapping by screen/service and report.
6. Data model and migration plan.
7. Invariant and automated test plan, including sample expected debit/credit lines.
8. Risks, unresolved policy decisions, and explicit approval points.
9. Traceable list of files changed and tests actually executed.

## Output style

Use Arabic for explanations and account names by default. Keep technical identifiers and code in their native language. Be concise but complete. Distinguish fact from assumption. Never claim “error-free” merely because the code compiles. A financial change is complete only when accounting policy, ledger behavior, subledger reconciliation, migration safety, and tests are all addressed.

## Reference sources

Use current official documentation where relevant; do not copy an enterprise COA blindly into a small retail application:
- Microsoft Learn, Chart of Accounts and best practices: https://learn.microsoft.com/en-us/dynamics365/business-central/finance-chart-of-accounts
- Microsoft Learn, planning a chart of accounts and dimensions: https://learn.microsoft.com/en-us/dynamics365/finance/general-ledger/plan-chart-of-accounts
- IFRS for SMEs standard: https://www.ifrs.org/issued-standards/ifrs-for-smes/
- IFRS jurisdiction profile for Yemen: https://www.ifrs.org/use-around-the-world/use-of-ifrs-standards-by-jurisdiction/view-jurisdiction/yemen/
- Agent Skills format and structure: https://agentskills.io/specification
