---
name: finbaze-platform-integration
description: Build a backend integration with FinBaze for Platforms (the partner API) — credentials and tokens, sandbox vs live, sending data with idempotent upserts and bulk jobs, getting reports/documents/exports out, webhooks and event replay, rate limits and test clocks. Use when a developer wants to push invoices, relations or bank transactions into FinBaze, receive events, verify webhooks, or test a month of activity in the sandbox. For browser UI components use finbaze-embed-nextjs instead.
---

# FinBaze for Platforms: backend integration

A platform creates **companies** for its users, sends their data in with a **server key**, and reads results back or listens to events. FinBaze keeps the books and does the filing. Every call is scoped to one platform and one company.

**Never guess the API.** Look it up:

- Docs MCP: `https://mcp.finbaze.com/docs/mcp` — tools `search_docs`, `get_page`, `get_operation` (ready document + snippets for Node, Kotlin, PHP, Python), `get_graphql_type`, `get_webhook_event`, `get_error_code`, `list_components`, `get_component`.
- `https://developers.finbaze.com/llms.txt` (index), `/llms-full.txt`, any page as Markdown by adding `.md`.
- If neither is reachable, say so; do not fill gaps from memory. Names, scopes and error codes here are checked against the docs.

## 1. Credentials: what goes where

| Credential | Looks like | Where it may live |
|---|---|---|
| Secret key | `fb_sk_test_…` / `fb_sk_live_…` | **Server only.** Exchanged for a short server token. |
| Restricted key | `fb_rk_…` | Server only; limited to chosen scopes (use for least privilege). |
| Publishable key | `fb_pk_…` | Browsers; identifies the platform, grants nothing. |
| Server token | JWT | Server; call GraphQL with it. |

`POST /v2/oauth2/token`, `grant_type=client_credentials`, `client_secret=<key>`. A restricted key may request a subset with `scope`.

Rules:

- **Never ask the user to paste a secret key into chat or a tool.** Read it from an environment variable (`FINBAZE_SECRET_KEY`) and say where to set it.
- A secret key must never be in a `NEXT_PUBLIC_` variable, a repo, a log line or client code.
- Request only the scopes the job needs, for example `relations:write`, `sales_invoices:write`, `monetary_accounts:write`.

## 2. Sandbox first, always

| | Sandbox | Live |
|---|---|---|
| API | `https://sandbox.api.platform.finbaze.com/graphql` | `https://api.platform.finbaze.com/graphql` |
| Keys | `fb_sk_test_…` | `fb_sk_live_…` |
| Data | fake, may reset nightly | real |

A test key can never reach live data. Nothing in the sandbox is filed, paid or emailed to a real party. `seedTestCompany(input: { template, testClockId })` creates a populated demo company.

**Test clocks** (sandbox only) move a company through months in minutes: `createTestClock`, then `advanceTestClock(id, to, options: { submitFilings, closeFinancialYear })`. Each simulated day runs bank-feed postings, recurring invoices, matching, reminders, batches, depreciation, automations and more. Max 10 clocks per platform, at most 400 days ahead, one advancing at a time (`TEST_CLOCK_BUSY`). In the simulated Digipoort, a filing whose amount due ends in `.13` is **rejected**; all others are accepted, so you can test both paths.

## 3. Sending data in

- Every object keeps **your id** as `externalId` (unique per company and type) plus up to 50 string `metadata` values. Find it again with `platformObjectByExternalId`.
- **Upserts**: `upsertRelation`, `upsertSalesInvoice`, … create or update. Result is `created`, `updated`, `unchanged` (nothing written, no event) or `deleted` (add `restore: true` to bring it back). Make them safe to retry.
- A **finalised** invoice (`finalise: true` numbers and books it) accepts `metadata` only. Correct it with a **credit note**: an invoice with `creditOf: { externalId }` and no lines.
- Send `expectedTotalMinor` so a price or tax-code mistake fails with `TOTAL_MISMATCH` instead of booking a wrong invoice. Tax is derived from the tax code, never from the line.
- Money is integer **minor units** with an explicit currency.
- Module hidden: still accepts data. Module **off** for the company: `FEATURE_DISABLED`.
- **Bulk**: `POST /v2/platform/bulk-jobs?object=relations` with an `Idempotency-Key` header and an NDJSON body (gzip optional). Answered `202`; lines apply independently, so one bad line fails alone. Poll `platformBulkJob(id)` for per-line results. Same file + same key = same job.
- **Bank data**: push transactions through the bank-feed ingestion path and statement files through the statement import. FinBaze matches them to invoices; you do not mark anything paid yourself.

## 4. Getting data out

- `platformReport(company, input)`: `profit_loss`, `balance_sheet`, `trial_balance`, `vat_position` (needs a `taxFilingId`), `cashflow`, `aged_receivables`, `aged_payables`, `kpis`, `general_ledger`, `forecast`. Minor units.
- `companyDocument(company, kind, object, params)`: invoice/quote/reminder/filing/payslip PDFs, UBL, XAF. `downloadUrl` works 15 minutes; files kept 24 hours. Needs the `data_export` feature.
- `requestXafExport(company, financialYear, version)`: audit file (XAF 4.0 default; the only version the Belastingdienst accepts from 1 January 2027).
- Scheduled exports to your own bucket: `createPlatformExportDestination` → `createPlatformExportSchedule` (`parquet`, `csv`, `ndjson`; cron at most hourly) → `runPlatformExportNow`.
- `bankTransactionBookings(company, externalIds)` (max 100) says what happened to each transaction: `unbooked`, `suggested`, `booked`, `needs_review`.

## 5. Webhooks and events

- Create with `finbaze.platform.webhookEndpoints.create({ url, eventTypes })`. The `signingSecret` is shown **once**; store it in a secrets manager.
- Every delivery carries `X-FinBaze-Signature: t=<unix>,v1=<hex HMAC-SHA256 of "<t>.<raw body>">`.
  - Verify against the **raw body** (not re-serialised JSON) with `finbaze.webhooks.constructPlatformEvent(rawBody, header, secret)`.
  - Reject stale timestamps. During secret rotation the header carries two `v1` values; pass `[new, old]`.
- Delivery is **at-least-once and unordered**. Dedupe on the event id (`evt_…`). Order by `sequence`. Return `2xx` fast and process asynchronously.
- Retries: 8 attempts, 30 s growing to 24 h. `410 Gone` disables the endpoint immediately. `failoverUrl` is tried if the main URL fails.
- Catch up after downtime with `platformEvents(after: <sequence>)`; events are kept 30 days. Replay with `replayPlatformWebhookDelivery(ies)` / `resendPlatformEvent`; `pingPlatformWebhookEndpoint` sends a test.
- `platformEventCatalog` lists events; entries marked `planned` are not sent yet.

## 6. Rate limits and errors

600 GraphQL requests/minute per key (server/user tokens) and per platform user (embed/headless); `createPlatformCompany` 30/min; token endpoint 60/min. Over a limit: HTTP `429` with `RATE_LIMITED`. Back off to the next minute; do not retry in a tight loop. Look up any other code with `get_error_code` rather than guessing its meaning.

## 7. Done checklist

- [ ] Secret in env, never client-side; restricted key with minimal scopes.
- [ ] Works end to end in the sandbox, including a test-clock run and a rejected filing (`.13`).
- [ ] Upserts keyed by `externalId`; `expectedTotalMinor` set; credit notes for corrections.
- [ ] Webhook verified on the raw body, deduped, ordered by `sequence`, replay-tested.
- [ ] 429 handling with backoff.
- [ ] Nothing in the code tells a user a return was filed or a payment made before the corresponding event arrives.

## Related

`finbaze-platform-consent-and-delegated-actions` for filing consent, payments and step-up. `finbaze-embed-nextjs` for embedded UI components.
