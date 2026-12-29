---
name: finbaze-period-close
description: Month-end and year-end close in FinBaze — find what blocks closing a period, clear the blockers, close or reopen a period or financial year, and set opening balances. Use for "can we close March", "what is left before year end", suspense balances, unprocessed bank lines before close, or reopening a closed period.
---

# Period and year-end close

Closing locks the books for that period. It is deliberate, auditable and **always done by a person**: closing and reopening a period or financial year always waits for a human, even when an agent runs at `autonomous`. Your job is to make the decision easy and safe, not to take it.

Load `finbaze-operating-model` first if you have not.

## Workflow

1. **Locate the period.** `FinancialYears(profileId)` lists years and their periods with status. Confirm which year and period the user means.
2. **Ask FinBaze why it cannot close.** `PeriodCloseBlockers` returns the reasons the period cannot be closed yet. That is the authoritative list; do not invent your own.
3. **Add the judgement checks FinBaze does not block on.** Read, never change, while you do this:
   - Sales and purchase invoices still in **draft** with dates in the period.
   - **Unprocessed bank lines** (`MonetaryAccountPayments` with `processed: { is: false }`) for the period (`finbaze-bank-reconciliation`).
   - **Open document requests** to customers or clients.
   - **P&L lines that jump**: compare each cost and revenue line with the average of the previous three months. A swing above about 40% deserves a question ("is this real?"). Negative revenue is a flag. A **suspense balance that is not zero** is a flag.
   - VAT or other filings for the period that are still draft (`finbaze-tax-filing-lifecycle`).
4. **Report a checklist**, grouped as *Blocks closing* (from `PeriodCloseBlockers`) and *Worth checking* (your checks), with counts and amounts and the id of each item, so the user can act.
5. **Offer to clear blockers one class at a time**, each with its own confirmation (closing invoices, matching bank lines).
6. **Re-run `PeriodCloseBlockers`.** Only when it is empty and the user has reviewed the checklist, ask for explicit confirmation to close.

## Closing and reopening

| Action | Tool | Say before doing it |
|---|---|---|
| Close a period | `ClosePeriod` | Which company, year, period; blockers empty; that it locks postings |
| Close a financial year | `CloseFinancialYear` | Same, plus that annual accounts and opening balances for the next year depend on it |
| Reopen | `ReopenPeriod`, `ReopenFinancialYear` | Why it is needed; that filings and reports already produced from that period may now differ |

- `ClosePeriod` descriptions say "Confirm. Check PeriodCloseBlockers first." Follow that literally.
- Reopening is a write with downstream effect (VAT figures, filed returns, annual accounts). Ask what changed and whether a **supplementary return** may be needed afterwards.
- Do not close several periods in one go from a single "yes". Confirm each, or confirm an explicit list.

## Opening balances

`SuggestedOpeningBalances` proposes balances from the previous year. `SaveOpeningBalances` writes them and **debits must equal credits**. Show the totals and the difference (it should be zero) before saving. Never plug a difference into a suspense or equity account to make it balance.

## Automation

For a monthly routine, install the catalog agent **Month-end close check** (read-only) rather than polling by hand. It runs on the 3rd of the month by default, checks last month and returns the checklist above. It cannot close the period. See `finbaze-agent-tasks`.

## Annual accounts

Annual accounts are produced from the closed year and have their own filing path (`finbaze-tax-filing-lifecycle`). Do not generate or file them for a year that still has blockers.
