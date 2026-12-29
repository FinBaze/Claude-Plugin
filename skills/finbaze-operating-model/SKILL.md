---
name: finbaze-operating-model
description: How FinBaze works and how to use its GraphQL MCP tools correctly. Load first whenever you are connected to FinBaze (mcp.finbaze.com/mcp) and are about to read or change books, invoices, tax, bank, payroll or reports. Covers company vs firm vs group ids, minor-unit money, the draft-then-close-then-submit ladder, finding the right operation, permissions and when to stop and ask.
---

# FinBaze operating model

FinBaze is a bookkeeping, tax and payroll platform. The tools you have read and write **live books** as the signed-in person. Nothing here is a sandbox unless the user says so. Every successful write lands in that company's audit log under the person who approved the connection.

If the FinBaze tools are missing or ask for authentication, the user has not signed in yet. In Claude Code they run `/mcp`, choose **finbaze** and sign in; on claude.ai they connect FinBaze under **Connectors**. Never ask for a password, token or API key in chat.

## 1. Know whose books you are in

| Id | Means | Notes |
|---|---|---|
| `profileId` | one **company** (administration) | The unit almost every query and mutation runs in |
| `bookkeeperId` | a **firm** (accountancy practice) | Firm-wide views: client lists, filing queues, bulk operations |
| `enterpriseId` | a **group** of companies | Group reporting and group-level agent tasks |

- Pass them **explicitly**. Inside the FinBaze app `profileId` may be auto-filled; over MCP it is not.
- A connection is granted per company and per topic (`sales_invoices:read`, `tax:write`, …). `:write` implies `:read`. The person's role still applies on top. If a call is refused, say which company/topic is missing and tell the user to reconnect and tick it. Do not look for a workaround.
- Work in one company at a time. Never mix figures from two companies in one answer without labelling each.

## 2. Find the operation, in this order

1. `list_predefined_operations` with **no arguments** returns the domains. Then call it again with `domain` or a search term. Each operation has a plain-language description of what it really does.
2. `get_predefined_operation` for the document and variables.
3. Run reads with `graphql_execute_named_query`, writes with `graphql_execute_named_mutation`.
4. Only if nothing named fits: `search_graphql_schema` → `get_graphql_operation` / `get_graphql_type` → `graphql_execute_query` / `graphql_execute_mutation`. Raw mutations skip the guard rails in the descriptions, so tell the user when you use one.

Read the description before every write. These words are instructions, not decoration:

- **"Confirm"** → stop and get an explicit yes from the user first, naming the company and what will change.
- **"Irreversible"**, **"Permanent"**, **"Final"** → same, and say that it cannot be undone from chat.
- **"Draft"** → safe to do after the user asked for it; nothing is booked or sent.
- **"Read-only"** → safe.

## 3. The ladder: draft → close → submit

Money-moving work in FinBaze has three separate steps. Never collapse them.

| Step | Examples | What happens |
|---|---|---|
| **Create / draft** | `CreateSalesInvoice`, `CreateTaxFilingDraft`, `CalculatePayRun` | A draft exists. Nothing is booked, sent or filed. |
| **Close / book** | `CloseSalesInvoice` (`send=true` emails the customer), `LockPayRun`, `ClosePeriod` | Posts to the ledger, can email people. Undo needs a `Reopen*` / cancel and may be blocked. |
| **Submit / file** | `SubmitTaxFiling`, `SubmitPayrollFiling` | Goes to the tax authority. Irreversible. |

Doing a later step because the user asked for an earlier one is the most expensive mistake available. "Prepare the VAT return" means stop at a reviewed draft.

## 4. Numbers

- All money is **integer minor units** (cents, pence). `124000` is €1,240.00. Convert for the user and state the currency.
- Do not invent, estimate or round figures. If a figure is not in a tool result, say you do not have it.
- Dates are ISO. A period or `year` is the **calendar** year unless the operation says otherwise.
- State "as of" when a number is a snapshot (bank balances, aging).

## 5. Lists and large results

- Most list operations are cursor-paginated (`first` / `after`, or `paging: { first, after }`). Check the variables from `get_predefined_operation`.
- Ask for a page, summarise, and say how many exist (`totalCount`) rather than dumping hundreds of rows.
- For work over many records (every client, a whole year of bank lines, a filing run) do not loop by hand. Use an **agent task** (`finbaze-agent-tasks`) or, for firms, a **bulk operation** (`finbaze-firm-multi-client`).

## 6. Things you do not do unless the user clearly asked

Billing and subscription changes, API keys and OAuth app connections, membership and role changes, deleting anything, emailing customers, filing anything, paying anything. If the request is vague ("sort out the invoices"), propose the specific steps and wait.

## 7. What to say when you are done

Report: which company, what you read or changed, the ids of anything you created, and the **next step that still needs a person** (review, send, file). Never say something was sent, booked or filed unless the tool result shows that status.

## Related skills

`finbaze-tax-filing-lifecycle`, `finbaze-bank-reconciliation`, `finbaze-receivables-collections`, `finbaze-payroll-pay-run`, `finbaze-period-close`, `finbaze-agent-tasks`, `finbaze-firm-multi-client`.
