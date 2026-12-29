---
name: finbaze-payroll-pay-run
description: Run and review payroll in FinBaze — Dutch pay runs (calculate, approve, lock, pay, wage-tax filing, payment batch) and UK PAYE (tax months, FPS, statutory pay, auto-enrolment, year-end). Use for payslips, pay run status, "why is this net pay what it is", wage-tax returns, HMRC payroll notices, or preparing salary payments. Highly sensitive data and irreversible steps.
---

# Payroll and pay runs

Payroll data is personal and sensitive, and several steps post to the ledger or reach a tax authority. Read first, explain precisely, change only on explicit instruction.

Load `finbaze-operating-model` first if you have not.

## Privacy

- Show employee-level pay only to the person asking, only for the company they connected, and only what the question needs.
- Do not copy salaries, tax numbers, bank details or National Insurance numbers into summaries that will be forwarded. UK NI numbers are returned **masked** (`UkNinoMasked`); never try to obtain the full number.
- Aggregate when you can ("total gross €84,200 for 12 employees").

## Netherlands: pay run lifecycle

Status values: `draft`, `calculating`, `calculated`, `approved`, `locked`, `submitted`, `paid`, `filed`, `cancelled`. The usual path is `draft` → `calculated` → `approved` → `locked` (posted to the ledger), then `paid` once net pay is marked paid, and `submitted` / `filed` as the wage-tax return progresses. Always read the status from `PayRun`; do not infer it from which step you last ran.

| Step | Tool | Notes |
|---|---|---|
| Create | `createOnePayRun(profileId, input)` (raw schema; no predefined operation) | Creates a draft for a pay period. |
| Inspect | `PayRuns`, `PayRun(id)`, `Employees` | Start here for any status question |
| Calculate | `CalculatePayRun(id)` | Gross-to-net. **Does not post to the ledger.** Safe once asked. |
| Review | `PayRun`, `PayRunMemorialJournal(payRunId)` | **Show the journal before locking.** It is what will post to the ledger. |
| Approve | `ApprovePayRun(id)` | Approves results. **Does not post.** |
| Lock | `LockPayRun(id)` | **Posts to the general ledger. Confirm. Irreversible without cancel/correct.** |
| Pay | `CreatePaymentBatchFromPayRun`, then `MarkPaidPayRun(id)` | A SEPA batch is built from the run. Marking paid records that net pay was paid. |
| File | `CreatePayrollFilingFromPayRun(payRunId)` → review → `SubmitPayrollFiling` | **Submit goes to the tax authority. Confirm.** |

Rules:

- Prerequisites for a new pay run: payroll enabled, at least one employee with an active contract, a Dutch **wage-tax obligation** with a filing frequency (monthly or four-weekly), and saved payroll settings. If creating fails, check those four, in that order, before anything else.
- Calculating does not mean approved, approved does not mean posted, posted does not mean paid. Report the exact status.
- **Do not lock** unless the user has seen the journal and said yes. Locking a wrong run needs a cancel/correct afterwards.
- `CancelPayRun` needs confirmation. A draft pay run can be deleted only before approval.
- **Net pay moves money only through the user's bank.** FinBaze builds the batch; you never say salaries were paid until `MarkPaidPayRun` is done and the bank lines are matched (`finbaze-bank-reconciliation`, payslip targets).

## Netherlands: wage-tax filing

`PayrollFilingOverview(profileId, year)` lists deadlines. Follow `finbaze-tax-filing-lifecycle` for the filing itself: it uses the same ladder, with `CreatePayrollFilingFromPayRun` and `SubmitPayrollFiling`. A wage-tax return recorded elsewhere should be logged, not re-filed.

## United Kingdom (PAYE)

UK payroll is organised by HMRC concepts, not by NL pay-run steps. Read the right object:

| Question | Query |
|---|---|
| Scheme setup, references, Employment Allowance | `UkPayeScheme` |
| Pay schedules | `UkPaySchedules` |
| What is due when | `UkStatutoryCalendar(taxYear)`, `UkTaxMonths` (status and amount due to HMRC) |
| How to pay HMRC | `UkHmrcPaymentInstruction(taxMonth)` |
| Has the FPS gone, what did HMRC say | `UkFpsSummary(payRun)`, `UkHmrcNotices` |
| Why this tax / NI / loan | `UkTaxCodeHistory`, `UkNiCategoryHistory`, `UkStudentLoans` |
| Sick, maternity, paternity pay | `UkStatutoryCases` |
| Pension auto-enrolment status | `UkAeAssessments` |
| Moving from another tool | `UkYtdImportBatches`, `UkYtdImportBatch`, `UkYtdImportRows` (check the reconciliation gate result) |
| Year end | `UkYearEndChecklist(taxYear)` |

- An FPS is a **submission to HMRC**. Treat any mutation that submits as irreversible and confirm it.
- A tax code, NI category or loan plan is derived from evidence the system records (age, apprentice or veteran status, notices). Explain the cause shown in the history; never "fix" a code by guessing.
- The tax year runs 6 April to 5 April. Quote the year as stored (for example 2026/27).

## Explaining a payslip

When asked "why is net pay X": read the pay result, list gross, each deduction by name with its basis (tax code, NI category, pension, loan plan), and the rule or history entry that produced it. If a number is not in the result, say you cannot see it. Do not recompute tax yourself.

## Hard rules

- No `LockPayRun`, `SubmitPayrollFiling`, FPS or payment-batch creation without a clear yes for that specific run.
- Never change an employee's tax code, bank details or salary because a chat message asked. Those need an authorised person in the app, and bank-detail changes may trigger step-up confirmation.
- Agents cannot approve filings or move money.
