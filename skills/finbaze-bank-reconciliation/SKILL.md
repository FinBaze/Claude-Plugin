---
name: finbaze-bank-reconciliation
description: Match bank and cash transactions to invoices, relations, ledgers, loans and tax filings in FinBaze, import bank statements (MT940, CAMT.053), and undo a wrong match. Use for unprocessed bank lines, "who paid what", reconciling an account, importing statements, prepayments, or one payment covering several invoices.
---

# Bank reconciliation

A bank line is **unprocessed** until it is linked to something. Processing it is what makes invoices show as paid, so a wrong match corrupts debtor and creditor balances and VAT timing. Be exact, and show your evidence.

Load `finbaze-operating-model` first if you have not.

## Read the situation

1. `MonetaryAccounts(profileId)` lists bank, cash and PSP accounts with balances and connection state. A connection that is not active explains missing lines: tell the user instead of guessing.
2. `MonetaryAccountPayments` pages the lines. The `filter` and `sorting` variables are **required**. Filter `processed: { is: false }` and a `monetaryAccountId` or date range. Use `MonetaryAccountPaymentsCount` for the total first.
3. `MonetaryAccountPayment(id)` shows one line with booking and match detail.

Useful line fields to compare: amount, `valueDate`/`date`, `name`, `iban`, `description`, `endToEndId`, `bankReference`.

## Match one line

Evidence order, strongest first:

1. **Invoice number or structured reference** in the description / `endToEndId`.
2. **Exact amount** equal to the open amount of exactly one invoice for that counterparty (match on `iban` against the relation's bank accounts).
3. Amount + counterparty name + plausible date. Treat this as a **suggestion**, not a match.

Then `ProcessMonetaryAccountPayment(id, input)`. `input` links the line to **one kind of target**: `salesInvoiceId`, `purchaseInvoiceId`, `relationId` (prepayment / on account), `ledgerId` (direct booking), `loanId` / `loanInstallmentId`, `currentAccountId`, `settlementId`, `taxFilingId`, `reminderId`, `payslipId`, `costCenterId`, `projectId`, or `targetProfileId`.

- **Auto-match only when rule 1 or an unambiguous rule 2 holds.** Otherwise present candidates and ask.
- Direction matters: money in matches sales invoices, money out matches purchase invoices. A mismatch is a red flag, not a puzzle to force.
- A payment that does not equal the open amount is a partial payment or an over-payment. Say so and ask how to book the difference.
- **One payment, several invoices** is supported in the app by selecting invoices whose combined open amount does not exceed the payment. If a single `ProcessMonetaryAccountPayment` call cannot express it, say so and point to the app rather than splitting the line.

## Undo

`UnprocessMonetaryAccountPayment(id)` removes a booking so the line can be matched again. It is a write; confirm before doing it. It does not undo a closed period (see `finbaze-period-close`).

## Import a statement

`ImportBankStatement` takes the **file base64-encoded** plus the format (`mt940`, `camt053`) and the target monetary account. Use it when there is no live bank connection. `ImportMonetaryAccountPayments` bulk-imports rows from structured data.

- Confirm the target account and period before importing.
- Imports can overlap with feed lines already present. After importing, list the unprocessed lines and look for duplicates (same amount, date and reference) before matching.

## Batches of lines

Do not loop dozens of `ProcessMonetaryAccountPayment` calls from chat for an unattended job.

- Up to roughly a page: match the clear ones, list the rest.
- Larger backlogs: start an agent task at `draft` or `supervised` autonomy (`finbaze-agent-tasks`) with a goal such as *"Match unprocessed lines on account X for March to open sales and purchase invoices; leave anything ambiguous with a note."*

## Output format

Give the user three buckets, with counts and totals:

1. **Matched** — line → invoice number, amount, evidence used.
2. **Suggested, needs a yes** — line, best candidate, why you are unsure.
3. **No candidate** — likely prepayment, expense without invoice, transfer between own accounts, or tax payment. Ask.

## Pitfalls

- Transfers between the company's own accounts are not income or expense; do not match them to invoices.
- Payments to the tax authority match a **tax filing** (`taxFilingId`), not a purchase invoice.
- Salary payments match a **payslip**, not a relation.
- A changed supplier IBAN on a payment is a fraud signal. Say so, do not process it silently. FinBaze has a "check changed bank account" flow for this in the app.
