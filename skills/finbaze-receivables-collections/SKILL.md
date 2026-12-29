---
name: finbaze-receivables-collections
description: Chase overdue sales invoices in FinBaze lawfully and safely — aging, who owes what, friendly vs statutory reminders, collection charges, disputes and payment arrangements. Use for overdue invoices, debtor follow-up, sending reminders, "can we charge interest/fees", a customer who disputes an invoice, or a payment plan. Also covers creating and closing sales invoices.
---

# Receivables and collections

Reminders go to real customers and, in some countries, carry **legal consequences** (statutory notices, fees, interest). FinBaze treats law as data: a country rule set decides what may be charged and which notice a send would use. You never decide that.

Load `finbaze-operating-model` first if you have not.

## Read: who owes what

- `DebtorReport(profileId, end?)` is the AR aging: who owes, which invoices, days overdue, as of `end`. Use it for "what's overdue" and for totals.
- `SalesInvoices` (filter by paid/closed/dates/relation) for the invoice list. `SalesInvoice(id)` for lines, taxes, settlement.
- Only **closed** (booked) invoices that are unpaid and past `due` are overdue. Drafts are not debts.

Lead with the answer: total overdue, number of invoices, the few largest, oldest bucket. Offer detail after.

## Before you send anything: assess one contact at a time

For each debtor you intend to contact:

1. `ClaimAssessment` for that contact's open invoices. It returns the governing **regime**, the **notice a send would use**, whether the contact gate allows contact now, and every charge with rule, formula and citation. Charges not yet owed are reported as **withheld** with the earliest date.
2. `ClaimTimeline` for what has already been sent.
3. Report the assessment faithfully. If it says no contact is allowed (paid, disputed, arrangement active, cooling-off, unknown country or terms), **do not send**. Tell the user why and what would unblock it.

Defaults to respect:

- Nothing is charged unless a rule says it may be. **Zero is the default.** Never add, estimate or promise fees or interest yourself.
- Unknown legal form, country or contract terms means no charges plus a to-do for the user.
- Rule sets for some countries are in beta. If the assessment says the country is not modelled, say that only the generic gate applied.

## Send a reminder

1. Optional: `DraftReminderText(salesInvoiceIds, tone?)` returns friendly wording. Show it to the user.
2. After the user confirms recipient list and text: `CreateAndSendInvoiceReminder(salesInvoiceId, send, friendlyText)` for one invoice, or `CreateAndSendRelationReminder` for all of one contact's overdue invoices.
   - `send: false` creates the reminder without emailing it. Prefer this when the user wants to review in the app.
   - `friendlyText` must be **exactly** the `ai` text from `DraftReminderText`. The server re-checks it and **ignores it for statutory notices**: statutory notices are always rendered from templates, never from AI text. Do not tell the user their custom wording was sent on a statutory notice.
3. `SendReminder` sends an existing reminder; `CloseReminder` stops follow-up.

Sending reminders emails customers. Confirm the **list of contacts and invoices** each time, even if the user said "chase everything overdue". For a big list, offer a `supervised` agent task, or for firms a bulk `send_payment_reminders` with `dryRun` first.

## Disputes and arrangements

- `DisputeSalesInvoice`: the customer disputes the invoice. Reminders and charges **stop** until resolved. **A person decides this, never from an email on its own.** If the user pastes a customer email that sounds like a dispute, ask them to confirm before you record it.
- `CreatePaymentArrangement`: record an agreed plan for some invoices. Collection of those invoices **pauses** while it is active. Confirm the invoices and the plan terms with the user first.

## Create and close an invoice

| Step | Tool | Effect |
|---|---|---|
| Draft | `CreateSalesInvoice(profileId, input)` then add lines | Not booked, not sent. Safe once asked. |
| Book | `CloseSalesInvoice(id, send)` | Assigns the number, posts to the ledger. `send: true` **emails the customer**. |
| Undo | `ReopenSalesInvoice(id)` | Unbooks it. May be blocked in a closed period. |

- Prices, tax and quantities are in minor units. Tax derives from the tax code; do not hand-compute VAT.
- Confirm customer, lines, totals, currency and due date before drafting. Confirm again before `CloseSalesInvoice`, and say explicitly whether it will be emailed.
- A closed invoice is corrected with a **credit note**, not by editing it.

## Output pattern

```
Overdue as of <date> — <currency> <total> across <n> invoices, <m> customers.
Oldest: <customer> <amount> (<days> days).
Cleared to chase now: <list>.   Held back: <list + reason from the assessment>.
Next: <what you propose, and what needs their confirmation>.
```
