---
name: finbaze-platform-consent-and-delegated-actions
description: Implement the parts of FinBaze for Platforms that only the partner platform can do — filing consent (tax authorisation), payment requests for tax, suppliers and wages, payment links, tax reservation, and step-up confirmation (biometrics/SCA) with signed assertions. Use when a developer asks how FinBaze files for their users, how to pay a VAT return, how to confirm high-risk actions, or hits TAX_AUTHORISATION_REQUIRED, STEP_UP_REQUIRED or FEATURE_NOT_ALLOWED.
---

# Filing consent and delegated actions

Some things only a partner can do (move money from its users' accounts, confirm that it really is the user), and one thing only the **user** can do (authorise FinBaze to file). Getting the split wrong is a legal and financial risk, so follow the rules below literally.

Look up exact shapes with the docs MCP (`get_page /concepts/filing-consent`, `/concepts/delegated-actions`, `get_error_code`). Never ask the developer to paste a secret key or private key into chat.

## A. Filing consent (tax authorisation)

FinBaze files returns (VAT, ICP, OSS, corporate income tax, annual accounts, wage tax and pension declaration, UK VAT and Income Tax) only with the **company's own authorisation**, given in the partner's app against a text that names **FinBaze B.V. as the filer** and the platform only as "via {platform}".

- FinBaze is a **software supplier**, not a tax intermediary; no intermediary (BECON) number. If the company has an accountant for that tax, **the accountant files it** instead (`delegated_to_firm`).
- **Who can grant:** only the company's own admin user, through an embed or headless session that includes the `onboarding` or `tax-authorisation` component. **Your server token cannot grant** (`FORBIDDEN_TOKEN_TYPE`), by design, and there is no `grant` in the server SDK. Do not build a back-end that "grants on the user's behalf". FinBaze staff never file for your companies either.
- **Who can revoke:** the user, your server (for example on offboarding), or FinBaze on written instruction. Revocation is effective on the next request: the next submit fails with `TAX_AUTHORISATION_REQUIRED`. Drafts stay.
- **Statement integrity.** `taxAuthorisationStatement(companyId, taxes, locale)` returns the exact text and a hash. Render `title` and `paragraphs` unmodified, and send the displayed `statementVersion` and `statementHash` back with the grant. Any difference fails with `TAX_AUTHORISATION_STATEMENT_OUTDATED`. Do not paraphrase, shorten or translate it yourself.
- **Re-confirmation.** A changed statement makes grants `reconfirmation_due`; they stay valid for a 60-day grace period.
- Read state with `taxAuthorisationStatus(companyId)`: `active`, `missing`, `reconfirmation_due`, `delegated_to_firm`. History is append-only (`taxAuthorisations`).
- A grant can only name taxes the company has an obligation for (`TAX_NOT_REGISTERED` otherwise).
- The onboarding requirement `tax_<tax>_authorisation` is `currently_due` while a tax is `missing` or `reconfirmation_due`; you get `company.requirements.updated`.
- Events: `tax_authorisation.granted`, `tax_authorisation.revoked`.

Error cheat-sheet: `TAX_AUTHORISATION_REQUIRED`, `TAX_AUTHORISATION_STATEMENT_OUTDATED`, `TAX_NOT_REGISTERED`, `STEP_UP_REQUIRED`, `FORBIDDEN_TOKEN_TYPE`, `FILING_DELEGATED_TO_FIRM`, `FIRM_NOT_AUTHORISED_FOR_TAX`, `FILER_MUST_BE_INTERMEDIARY` (a request only an intermediary may make; a blocked reason, not a failure; show that the accountant files it).

## B. Delegated actions: providers

You declare one **provider** per action with `upsertPlatformProvider(input: { action, mode, config })`, `mode` being `webhook`, `embed` or `both`.

| Action | Config | Needs feature |
|---|---|---|
| `payments` | `kinds` (`tax`, `supplier_batch`, `wages`), `includePain001`, `pain001Version` | `delegated.payment_requests` |
| `payment_links` | `allowedHosts`, `waitSeconds` (30), `replaceFinbazePsp` | `delegated.payment_links` |
| `tax_reservation` | `taxes`, `cadence`, `minAmountMinor` | `delegated.tax_reservation` |
| `step_up` | `actions`, `jwksUrl` (https) or `keys`, `maxAgeSeconds` | `delegated.step_up` |
| `camera` | none (embed only) | none |

Features are in the allowance per contract. Registering without one fails with `FEATURE_NOT_ALLOWED`.

### Payment requests (FinBaze asks you to pay)

FinBaze creates them when a VAT or wage-tax filing is accepted with an amount due, when a pay run batch is created, or on demand (`createTaxPaymentRequest`, `createPaymentRequestFromBatch`). You receive `payment_request.created`.

- **Pay exactly the lines given.** Creditor IBANs are fixed from verified data. Never edit a line; an edited request will not be matched.
- Put the line's `endToEndId` in the SEPA `EndToEndId`. For tax also use the `structuredReference` as the payment reference. Supplier and wage batches come with a signed `pain001Url`.
- Report progress with `reportPaymentRequestStatus`: `sent`, `accepted`, `scheduled`, `failed`, `cancelled`.
- **You can never report `paid`.** A request becomes `paid` / `partially_paid` only when the bank transaction appears in the company's books and is matched by end-to-end id (or, for tax, by the payment reference, the tax authority's IBAN and the exact amount). Push the bank feed and it happens by itself.
- `approvePaymentRequest` records which user confirmed it in your app (and the step-up, if required).
- In the embedded `vat-return`, the **Pay** button only exists if you supply `onPaymentRequested`.

### Payment links

With a `payment_links` provider FinBaze asks you for a link before sending an invoice (`payment_link.requested`). Answer within `waitSeconds` with `providePaymentLink(requestId, url)`. The URL must be `https` on one of your `allowedHosts`. Past the deadline the invoice goes out with FinBaze's own options.

### Tax reservation

`tax_reservation.advised` says how much to set aside for the open VAT or wage-tax period. Tell FinBaze what you actually reserved with `reportTaxReservation(adviceId, reservedMinor, accountRef)`. Do not report a figure you did not move.

### Step-up (confirm it is really the user)

With a `step_up` provider, high-risk actions need your confirmation: `tax_filing.submit`, `pay_run.approve`, `bank_details.change`, `payment_request.approve`, optionally `tax_authorisation.grant`. Server tokens are unaffected.

1. The user acts in the component. FinBaze answers `STEP_UP_REQUIRED` with a challenge (`id`, `nonce`, `action`, `summary`, valid **5 minutes**) and sends `step_up.required`.
2. Your page runs biometrics or SCA (`onStepUp`).
3. Your **backend** signs a JWS and returns it. Claims: `challenge_id`, `nonce`, `action`, `amr` (for example `["bio"]` or `["sca"]`); issuer your platform id; audience `finbaze`; subject the user's `externalUserId`; expiry at most `maxAgeSeconds` (about 120 s).
4. The component retries with `FinBaze-Step-Up: <challengeId>.<jws>`.

The SDK helper `finbaze.platform.stepUp.sign({ challenge, issuer, subject, privateKey, algorithm, keyId })` builds the header value (ES256, EdDSA or RS256; PEM PKCS#8 or JWK).

Hard rules:

- **The private key stays on your server.** Sign only after a real local biometric/SCA result for that user. Never auto-sign, and never sign for a challenge whose `action` or `summary` the user did not see.
- Never reuse a signed assertion; each is bound to one challenge and nonce.

## Checklist before go-live

- [ ] No code path grants consent without the user's own session.
- [ ] Statement rendered verbatim with version and hash returned.
- [ ] Payment code pays the given lines unchanged and never claims `paid`.
- [ ] Step-up private key in a secrets manager; assertion lifetime within `maxAgeSeconds`.
- [ ] Handles `FILING_DELEGATED_TO_FIRM` and `FILER_MUST_BE_INTERMEDIARY` as normal states in the UI.
- [ ] Tested in the sandbox with a test clock, including a `.13` rejected filing.
