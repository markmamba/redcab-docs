---
title: "Add the provider reads that the money pages need"
sidebar_label: "API · Provider money reads"
issue: "https://github.com/markmamba/red-cab-api/issues/382"
repos:
  - red-cab-api
status: implemented
phase: 2
context: PAY
related:
  - "docs/30-49-domains/34-payments/payments-decisions.md"
  - "docs/60-69-initiatives/61-2026/implementation-specs/pay/web-227-provider-money-pages.md"
  - "docs/60-69-initiatives/61-2026/implementation-specs/pay/api-369-existing-account-and-endpoints.md"
---

## TL;DR

- Ships a read of the Stripe account state for Owner and Staff.
- Ships the current commission rate in the billing account response.
- Hides the Stripe invoice address from Staff.
- Checks the origin of the two Stripe onboarding return addresses.
- Corrects the Connect OAuth return path.
- Does NOT ship a web page, a migration or a new error code.
- Breaking change: Yes, in two places.
  - Staff receive `invoice_url: null`.
  - The onboarding refuses a return address on another website.

## Problem

The provider web pages of `red-cab-web` issue #227 cannot work with the current responses.

- No `GET` route returns `Payments::ProviderMerchantAccount` to a provider.
- `OAUTH_RETURN_PATH` starts with `/provider/`, and the web portal starts with `/providers/`.
- No provider response holds the current commission rate.
- `ProvidersCreateValidator` checks no origin on `return_url` and `refresh_url`.
- Both statement serializers send `invoice_url` to Staff.

## User stories

- US-1: As a provider Owner, I want to see my Stripe state, so I know the next step.
- US-2: As provider Staff, I want to see the Stripe state, so I can tell my Owner.
- US-3: As a provider Owner, I want to see the rate, so I know the cost first.
- US-4: As a provider Owner, I want a working Stripe return page, so I finish the setup.

## Governing docs

| Kind | Document | Why |
| --- | --- | --- |
| Decision | [Payments D19 — What a provider company reads and does about money](/docs/30-49-domains/payments/payments-decisions/#provider-money-reads) | The ruling that this spec implements. |
| Decision | [Payments D10 — A provider company needs Stripe and a card](/docs/30-49-domains/payments/payments-decisions/#provider-setup-gate) | Staff read, and only an Owner changes. |
| Decision | [Payments D15 — A return address must be on the Red Cab website](/docs/30-49-domains/payments/payments-decisions/#payment-return-url) | The origin rule. |
| Convention | `red-cab-api/app/domains/AGENTS.md` | Class patterns. |

## Design decisions

| # | Decision | Alternatives considered | Rationale |
| --- | --- | --- | --- |
| 1 | The read is `GET /providers/payments/merchant_accounts`. It answers `merchant_account: null` when no row exists. | A field on the company response. | The billing account read has the same shape. |
| 2 | The read has no Owner gate and no approval gate. | Gate it as the `POST` actions. | The billing account read has neither gate. |
| 3 | A new `ProvidersMerchantAccountDetailSerializer` inherits `ProvidersMerchantAccountBaseSerializer`. | Change the base serializer. | The `201` answer of `oauth_connections` stays the same. |
| 4 | `connection` is `"oauth"` when `provider_payload.connection` is `oauth`. It is `"created"` in every other case. | Send `provider_payload`. | The web needs one fact, and the payload is internal. |
| 5 | `has_requirements_due` is `true` when `requirements_currently_due` or `requirements_past_due` holds an item. | Send the Stripe keys. | The keys are not text for a person. The Owner reads the details on Stripe. |
| 6 | `commission_rate` sits beside `billing_account`, not inside it. | A field of the billing account. | The billing account is `null` before the first card setup. |
| 7 | `commission_rate` is a fraction with four decimals, such as `"0.1000"`, or `null` with no setting. | A percentage number. | A statement line uses the same format. |
| 8 | The two statement serializers read `context.fetch(:can_read_invoice)`. | A second serializer for Staff. | The card fields use this pattern, and a missing key fails closed. |
| 9 | `ProvidersCreateValidator` uses `Payments::ReturnUrls::OriginCheckService`, with the messages of the card setup validator. | A new check. | One rule has one home. |

## API contract

| Method | Path | Auth | Request body | Response | Notes |
| --- | --- | --- | --- | --- | --- |
| GET | `/providers/payments/merchant_accounts` | Provider session, Owner or Staff | None | `200` with `merchant_account` or `null` | The company of the caller only. |
| GET | `/providers/payments/billing_account` | Provider session, Owner or Staff | None | `200` with `billing_account` and `commission_rate` | Adds `commission_rate`. |
| GET | `/providers/payments/commission_statements` | Provider session, Owner or Staff | `page`, `page_size`, `status` | `200` | `invoice_url` is `null` for Staff. |
| GET | `/providers/payments/commission_statements/:statement_id` | Provider session, Owner or Staff | None | `200` | `invoice_url` is `null` for Staff. |
| POST | `/providers/payments/merchant_accounts` | Provider Owner session | `return_url`, `refresh_url` | `201` | Another origin gives `422` and no Stripe call. |

The merchant account read returns these fields.

| Field | Type | Value |
| --- | --- | --- |
| `uuid` | string | The row. |
| `status` | string | `onboarding`, `verified`, `restricted` or `disabled`. |
| `charges_enabled` | boolean | The column. |
| `details_submitted` | boolean | The column. |
| `payouts_enabled` | boolean | The column. |
| `connection` | string | `oauth` or `created`. |
| `has_requirements_due` | boolean | Design decision 5. |
| `requirements_disabled_reason` | string, null | The column, for example `application.deauthorized`. |
| `disabled_at` | instant, null | The column. |

The new return path is one constant.

```ruby
# app/domains/payments/provider_merchant_account.rb
OAUTH_RETURN_PATH = '/providers/payments/stripe/connected'
```

### Files to create or modify (API)

- `config/routes/providers_routes.rb`: add the `get ''` of `merchant_accounts`.
- `app/controllers/providers/payments/merchant_accounts_controller.rb`: add `show`.
  - The two `before_action` lines stay on `create` only.
- `app/domains/payments/provider_merchant_accounts/providers_show_manager.rb`: new.
- `app/domains/payments/serializers/providers_merchant_account_detail_serializer.rb`: new.
- `app/controllers/providers/payments/billing_accounts_controller.rb`: add `commission_rate`.
  - The rate comes from a Manager that calls `Payments::CommissionRateReads::FetchService`.
- `app/domains/payments/provider_billing_accounts/providers_show_manager.rb`: return the account and the rate together, as one DTO.
- `app/controllers/providers/payments/commission_statements_controller.rb`: pass `can_read_invoice: current_member_owner?`.
- `app/domains/payments/serializers/providers_commission_statement_base_serializer.rb`: read the context.
- `app/domains/payments/provider_merchant_accounts/providers_create_validator.rb`: check the origin.
- `app/domains/payments/provider_merchant_account.rb`: change the constant.
- `test/domains/payments/adapters/stripe_provider_oauth_test.rb`: use the new path.
- The other tests under `test/controllers/providers/payments/` and `test/domains/payments/`.

## Data / domain touchpoints

- Bounded context: PAY.
- No migration, no write and no new transaction.

## Worked example

1. Taro, an Owner, calls the merchant account read and gets `merchant_account: null`.
2. Taro connects his Stripe account, and Stripe sends him to `/providers/payments/stripe/connected`.
3. Taro calls the read again and gets `status: "verified"` and `connection: "oauth"`.
4. Taro reads the billing account and gets `billing_account: null` and `commission_rate: "0.1000"`.
5. Yuki, a Staff member, reads a failed statement and gets `invoice_url: null`.

## Out of scope

- An Owner action that charges a failed bill again.
- The field `net_payout_amount_jpy` of the provider booking responses.
- New codes for the `409` answers of the merchant account actions.

## Tasks

### API

- [x] Merchant account read.
- [x] Commission rate in the billing account response.
- [x] Invoice address hidden from Staff.
- [x] Origin check of the onboarding addresses.
- [x] Return path.

### Rollout

- [ ] Add `{web_base_url}/providers/payments/stripe/connected` to the Connect OAuth settings of each Stripe environment.

### Docs

- [x] Set spec `status: implemented` after merge.

## Acceptance criteria

- [x] Owner and Staff read the state of their own company, and `null` with no row.
- [x] The read of one company never returns the row of another company.
- [x] The read never returns `provider_ref` or `provider_payload`.
- [x] `commission_rate` is present when `billing_account` is `null`.
- [x] Staff get `invoice_url: null` on the list and on the detail.
- [x] A foreign `return_url` or `refresh_url` gives `422` with no Stripe call.
- [x] The authorize address holds the new path.

## Verification

```bash
bin/rails test test/controllers/providers/payments test/domains/payments
bundle exec srb tc
bundle exec rubocop
```

## Review record

| Date | Reviewer | Outcome |
| --- | --- | --- |
| 2026-12-08 | Opus review of the design claims | The plan holds, with six changes that the principal developer approved. |
| 2026-12-08 | Review of `red-cab-api` PR #383 | Merged. The tests pass, and no real Stripe call was made. |
