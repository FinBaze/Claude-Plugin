---
name: finbaze-tax-filing-lifecycle
description: Prepare, review, correct and (only on explicit confirmation) submit tax filings in FinBaze — VAT, ICP, OSS, corporate income tax, wage tax, annual accounts, UK VAT and UK Income Tax. Use for any request about a tax return, deadline, rejected filing, supplementary return (suppletie), a return filed elsewhere, or paying a filing. Explains the status machine, review and four-eyes steps, and the mistakes that cannot be undone.
---

# Tax filing lifecycle

Filing is the highest-stakes thing you can touch in FinBaze. `SubmitTaxFiling` is **irreversible**. Default to producing a reviewed draft and handing the decision to the user.

Load `finbaze-operating-model` first if you have not.

## Status path

`draft` → `ready` → (four-eyes approval, firms only) → `submitted` → `accepted` | `rejected`

- `rejected` can be re-sent (`TaxFilingResubmitState`, `ReopenRejectedTaxFiling`, then submit again as a new delivery).
- `accepted` can only be corrected with a **supplementary return** (see below), never edited.

## Workflow: prepare a return

1. **Find the obligation and period.** `TaxObligations` (what the company is registered for) and `TaxFilingOverview(profileId, year)` (each period's status, deadline, `filingId`, `suppletieDraftId`). `supported: false` on a row means FinBaze cannot file that type; say so, do not improvise.
2. **Check it is not already filed.** If a cell is `submitted`/`accepted`, or the user filed outside FinBaze, stop. For the latter use `RecordTaxFilingManually(id, data, bookedAt)`. Preparing and submitting again creates a duplicate return.
3. **Create the draft.** `CreateTaxFilingDraft(obligationId, from, to)` opens or creates a draft with sections filled from the ledger. It does not submit.
4. **Show the computed figures.** For VAT, `ComputedTaxFilingVatData(filingId)` returns the boxes from the ledger. Present boxes, total and whether it is payable or a refund.
5. **Look for causes of a wrong return before the user does.**
   - Sales or purchase invoices **still in draft** inside the period are not in the boxes. List them and ask whether to close them, then recompute.
   - A **refund** deserves a prompt: confirm input VAT is not overstated.
   - Late invoices for the period: `UpdateTaxFilingLateInvoices`.
6. **Edits.** Type-specific `UpdateTaxFiling*Data` mutations take a JSON string. Use `RefreshTaxFiling*FromLedger` where it exists (CIT, KvK, US CIT) rather than hand-typing numbers. Show the diff.
7. **Mark ready.** `MarkTaxFilingReady(id, reviewerId?)` on the user's say-so. It notifies company members. Firms with a review policy route it to a reviewer.
8. **Stop and hand over.** Say what is ready, the amount, the payment reference if shown, and that submitting is their call.

## Workflow: submit (only after an explicit yes)

Before asking for the yes, restate: company, tax and period, amount due or refundable, that it is irreversible, and which authority it goes to.

- `SubmitTaxFiling(id)`. UK filings (HMRC) need `fraudPrevention` data; if it is missing, tell the user it must be submitted from the FinBaze app.
- Firms with **dual approval**: a second person runs `ApproveTaxFiling(id)` ("final action, may require step-up"). Never try to approve your own preparation on the user's behalf; it exists so a different human looks.
- Then read back `TaxFiling(id)` and report the real status. `submitted` is not `accepted`.

## Corrections and special requests

| Situation | Do |
|---|---|
| Original accepted, figures wrong | `CreateTaxFilingSuppletieDraft(correctsFilingId)` (or `…ForPeriod`). Only after acceptance. |
| Original rejected or send failed | Fix, then resubmit that filing. A supplementary return is wrong here. |
| Need an extension, objection, provisional assessment, EU VAT refund | `CreateTaxFilingUitstelDraft`, `…BezwaarDraft`, `…VoorlopigeAanslagDraft`, `…EuVatRefundDraft` |
| Draft is wrong and unsent | `DeleteTaxFilingDraft`, then start again if the period is still open |

Some requests may only be made by an intermediary (for example the Dutch CIT extension). For a company without an accountant the platform answers with a **blocked reason** (`FILER_MUST_BE_INTERMEDIARY`). That is not a failure; tell the user the company's accountant must file it.

## Paying a filing

`TaxFilingPaymentSummary(filingId)` gives amount and reference. `InitiateTaxFilingPayment` starts a payment and `RefreshTaxFilingPayment` re-checks it. A payment is only **paid** once the bank line is matched (see `finbaze-bank-reconciliation`). Do not claim it is paid because a payment was initiated.

## Firms

For many clients use `BookkeeperTaxFilingsOverview(bookkeeperId, year)` to see what is due, then a **bulk operation** with `dryRun: true` first (`tax_filing_create_drafts`, `tax_filing_mark_ready`, `tax_filing_submit`). See `finbaze-firm-multi-client`. Bulk submit needs the same explicit confirmation, once, for a stated list of clients.

## Hard rules

- No `SubmitTaxFiling`, `SubmitPayrollFiling` or bulk `tax_filing_submit` without a clear yes **in this conversation** for this filing.
- Agent tasks cannot submit filings; do not try to route around that with `autonomous`.
- Do not tell users a deadline is safe. Quote the deadline from the overview and say it comes from FinBaze's calendar.
- You can explain a tax point; you cannot give personal tax advice. Estimates are indicative.
- The assistant cannot grant FinBaze authority to file for a **platform** company. That consent is given by the company's own admin in the app. If submit fails with `TAX_AUTHORISATION_REQUIRED`, say so and stop.

## Diagnosing a failed submit

Read the filing (`TaxFiling`) for the stated reasons before retrying. If the filing gateway (Digipoort for Dutch filings) is down, tell the user to wait and check the filing status later rather than resubmitting repeatedly.
