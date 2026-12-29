---
name: finbaze-firm-multi-client
description: Work across many client companies as an accountancy firm in FinBaze — what is due across all clients, bulk operations with dry-run, filing review queues and four-eyes approval, practice jobs, client assignment and capacity. Use when the user is a bookkeeper or accountant, mentions "clients", "my firm", "all clients", "bulk", "review queue", or needs the same action across many companies.
---

# Firm and multi-client work

A firm (`bookkeeperId`) manages many client companies (`profileId`). The risks change with scale: one wrong click becomes forty, and one assistant session can see many people's financial data. Slow down, preview everything, and keep clients strictly separate.

Load `finbaze-operating-model` first if you have not.

## Ground rules

- **Keep clients separate.** Never merge, compare or leak figures between clients unless the user is the firm asking for firm-level reporting. Label every figure with the client.
- The connection is fenced per company and topic. A client that is not ticked in the grant cannot be opened, even if the user can open it in FinBaze. Say so; do not hunt for another route.
- Work done inside a client company appears in **that client's** audit log under the firm user.
- Prefer a firm-level operation (one call, whole portfolio) over looping through companies.

## See the portfolio

| Question | Operation |
|---|---|
| Who are my clients | `BookkeeperClientProfiles(bookkeeperId)` |
| What filings are due across clients | `BookkeeperTaxFilingsOverview(bookkeeperId, year)`, multi-year: `BookkeeperTaxFilingsMultiYearOverview` |
| Work to review | `BookkeeperFilingReviewQueue(bookkeeperId, mine?)` |
| Who owns which client | `ClientAssignments`, `ClientAssignmentSummaries`, `ClientsWithoutLeadCount` |
| Practice jobs and deadlines | `PracticeJobs`, `PracticeJobBoard`, `PracticeJobCalendar`, `ProfilePracticeJobs` |

Summarise into an action list ranked by deadline and risk: overdue first, then due soonest, then needs review. Include client name and the id of what to open.

## Bulk operations: always dry-run first

`BulkOperationCapabilities(bookkeeperId)` tells you which types are available to this user, why one is not (`reasonCode`), whether it is **irreversible**, and what it targets.

Types: `tax_filing_create_drafts`, `tax_filing_mark_ready`, `tax_filing_submit`, `send_payment_reminders`, `send_document_request`, `create_document_request_schedule`, `send_engagement_letter`, `apply_setup_template`, `assign_client_role`, `update_jobs`, `run_agent`.

`CreateBulkOperation(input)`: `bookkeeperId`, `type`, `targetKind` (`profile`, `job` or `tax_filing`), `targetIds` or `targetFilter`, `params`, `dryRun`.

Procedure:

1. Call with **`dryRun: true`**. It returns a per-target pre-check (`ok`, `code`, `message`, `label`) and changes nothing.
2. Show the user: how many targets pass, how many fail and why, and the exact list. Do not say "all good" if any failed.
3. Ask for confirmation **of that list** when the type is customer-facing (reminders, document requests, engagement letters) or irreversible (`tax_filing_submit`).
4. Call again with `dryRun: false`, **same targets and params**. "Final when dryRun is false."
5. Poll `BulkOperation(id)` sparingly for `status`, `progress` and `results`. Report successes and failures per target. `CancelBulkOperation` only when asked.

Needs `client:bulk` plus the permission for the type. If unavailable, report the `reasonCode`.

**Bulk submit** (`tax_filing_submit`) is the highest-risk action in the product. One explicit, specific confirmation per run: list the clients, taxes and periods, and the total amounts payable and refundable, and say it is irreversible. Never infer consent from earlier approvals.

## Review and four-eyes

Firms can require a second pair of eyes before filings go out.

- `FirmFilingReviewPolicy` / `ClientFilingReviewOverride` show the rules.
- A preparer runs `MarkTaxFilingReady(id, reviewerId)`. A reviewer can `RequestTaxFilingChanges(id, note)`, `AddTaxFilingReviewNote`, `ResolveTaxFilingReviewNote`, and finally `ApproveTaxFiling(id)`.
- **You never approve on behalf of a person.** `ApproveTaxFiling` is a final action that may require step-up. If the user asks you to approve something you prepared, explain that the policy exists so a different human reviews it, and give them the review link.
- When you review as an assistant, read `TaxFilingReviewStatus` and the computed figures, then leave **notes and change requests**, not approval.

## Agent tasks at firm scale

Use `run_agent` in a bulk operation, or `CreateAgentTask` with `bookkeeperId` and an explicit `targetProfileIds` list. Keep to `read_only` or `draft`. See `finbaze-agent-tasks`.

## Practice management

- `SetClientAssignment`, `BulkSetClientAssignment`, `SetMembershipClientScope` change who can see and own clients. These alter **access**; confirm, and never widen scope on a vague request.
- `UpdatePracticeJob` / `BulkUpdatePracticeJobs` change assignee, reviewer, due date and status. Show before/after.
- Engagement letters and client onboarding templates exist for onboarding new clients; sending them is customer-facing and needs confirmation.

## Output pattern for a portfolio answer

```
<Firm> — <year> — <n> clients in scope
Overdue (<n>):  client · filing · was due · amount
Due ≤14 days (<n>): …
Waiting for review (<n>): …  [mine: <n>]
Blocked (<n>): client · reason from pre-check/blocker
Proposed next action: <one bulk op or agent task, dry-run first>
```
