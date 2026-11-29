---
title: "Add a Stripe adapter and connect a provider Stripe account"
sidebar_label: "API · Stripe adapter"
issue: "https://github.com/markmamba/red-cab-api/issues/356"
repos:
  - red-cab-api
status: approved
phase: 2
context: PAY
related:
  - "docs/30-49-domains/34-payments/payments-decisions.md"
  - "docs/30-49-domains/31-catalog/catalog-decisions.md"
  - "docs/60-69-initiatives/61-2026/implementation-specs/pay/api-246-terms-of-use-current-version.md"
---

## TL;DR

- Ships `Payments::Adapters::StripeProvider` and the registry key `stripe`.
- Ships provider onboarding with a Stripe Accounts v2 account and a hosted onboarding link.
- Ships a webhook check for the header `Stripe-Signature`, with one URL and two signing secrets.
- Ships a new rule for `Payments::ProviderMerchantAccount` status `verified`: card payments are `active`.
- Ships a migration that removes the column `payments_provider_merchant_accounts.account_type`.
- Does NOT ship a tourist payment, a refund, a card on file or a monthly bill.
- Does NOT ship a way to connect a Stripe account that a provider already has.
- Breaking change: No for the API routes.
- Breaking change: Yes for the rule of status `verified`, which no provider company uses yet.

## Problem

Red Cab has no class that talks to Stripe.

- `Payments::Adapters::Registry::ADAPTERS` holds one key, `fake_provider`.
- Red Cab cannot onboard a real provider company or read a real Stripe event.

Three parts of the existing code follow the old payout model, so they block the new direction.

- The handler `Payments::ProviderEvents::Handlers::MerchantAccountUpdatedManager` sets `verified` only when payouts are enabled.
  - The sandbox test provider can take cards while its payouts are still off.
- The database check `payments_provider_connected_accounts_verified_gate` also needs payouts enabled and `transfers_capability` `active`.
- The boot check `Payments::Adapters::ComplianceAssertion` accepts only the settlement model `deferred_platform_release`.
  - A direct charge has no platform release, so the app would not start with `PAYMENT_ADAPTER=stripe`.

Evidence: `app/domains/payments/adapters/registry.rb:9-12`, `app/domains/payments/provider_events/handlers/merchant_account_updated_manager.rb:128-141`, `db/schema.rb:809`, `app/domains/payments/adapters/compliance_assertion.rb:107`, issue #356.

## User stories

- US-1: As a provider Owner, I want to start Stripe onboarding, so my company takes card payments.
- US-2: As a provider Owner, I want to restart onboarding, so I get a working link and no second account.
- US-3: As a provider Owner, I want to see the Stripe state, so I know when my listings go live.
- US-4: As a team admin, I want a wrong signature rejected, so nobody can fake a state change.

## Words used in this spec

| Word | Meaning |
| --- | --- |
| connected account | The Stripe account of one provider company. It is linked to the Red Cab platform account. |
| Accounts v2 | The new Stripe API for connected accounts at `/v2/core/accounts`. It has no account types. |
| account link | A Stripe page where the provider fills in the company data and accepts the Stripe terms. The API call is `POST /v2/core/account_links`. |
| snapshot event | A Stripe event that holds the full object, for example `account.updated`. |
| platform endpoint | A Stripe webhook endpoint for events about the Red Cab platform account. It has its own signing secret. |
| Connect endpoint | A Stripe webhook endpoint for events about connected accounts. Each event has the field `account`, and the endpoint has its own signing secret. |
| `Payments::Adapters::CanonicalEvent` | The one shape that the Red Cab handlers read. The adapter turns a Stripe event into it. |

## Governing docs

Read these before design, and do not invent behavior that contradicts them.

| ID | Document | Why |
| --- | --- | --- |
| Payments D1 | [The provider is the seller](/docs/30-49-domains/payments/payments-decisions/#provider-is-seller) | The tourist pays the Stripe account of the provider company. |
| Payments D2 | [Providers use Standard Stripe accounts](/docs/30-49-domains/payments/payments-decisions/#standard-connected-accounts) | Each provider owns a full-dashboard account, and Red Cab stores no account type. |
| Payments D6 | [Stripe takes the loss of a negative balance](/docs/30-49-domains/payments/payments-decisions/#negative-balance-loss) | The setting `losses_collector: stripe` matches it. |
| Payments D10 | [A provider company needs Stripe and a card before its listings go live](/docs/30-49-domains/payments/payments-decisions/#provider-setup-gate) | Only an Owner connects the Stripe account. |
| Catalog D27 | [Payments setup and unpaid bills hide a listing](/docs/30-49-domains/catalog/catalog-decisions/#payments-discoverable-tests) | `verified` means card payments are `active`. |
| Catalog D12 | [Listing publication](/docs/30-49-domains/catalog/catalog-decisions/#listing-publication) | The verified Stripe account is a publish gate. |
| Spike | `redcab-docs/scratchpad/bookings-and-cancellation/stripe-spike-results-2026-11-28.md` | The sandbox findings of S1, S2 and S11. |
| Issue | [red-cab-api#356](https://github.com/markmamba/red-cab-api/issues/356) | The tasks and acceptance criteria. |

## What the sandbox check found

The principal developer ran read-only commands on 2026-11-29 in the sandbox "RedCab Marketplace sandbox" (`acct_1UgHYn7iN0oi2LEt`).
The test provider is `acct_1Uglxp7iN05D4raO`.

| Finding | Result |
| --- | --- |
| Snapshot events | A v2 account sends the v1 snapshot events `account.updated` and `capability.updated`. They carry the field `account` and the API version `2026-11-18.endive`. |
| Payload shape | The `account.updated` object has `charges_enabled`, `payouts_enabled`, `details_submitted`, `capabilities`, `requirements` and `controller`. |
| Test provider state | `charges_enabled: true`, `details_submitted: true`, `payouts_enabled: false`, and `capabilities.card_payments: "active"`. |
| Trap | The same account has `requirements.disabled_reason: "requirements.past_due"`, because a payout document is still due. It can take cards. |
| Controller | `controller.stripe_dashboard.type` is `full`, `losses.payments` is `stripe`, and `requirement_collection` is `stripe`. |
| Thin events | Stripe also sends v2 thin events. This spec does not use them. |
| Real run, account | On 2026-11-29 the adapter created `acct_1Ugxbc7iN0lN0SqU`. Stripe stored `dashboard: full`, the three collectors as `stripe`, `jp`, `company`, `jpy` and the metadata `provider_company_uuid`. |
| Real run, link | The account link expires about 5 minutes after creation. A second call made a new link for the same account. |
| Real run, events | After the hosted form, 39 events passed the signature check and gave `verified` with `payouts_enabled: false`. |

- The adapter must not set `restricted` for any `disabled_reason`.
- It sets `restricted` only when `charges_enabled` is false.

## Design decisions

| # | Decision | Alternatives considered | Rationale |
| --- | --- | --- | --- |
| 1 | `verified` means card payments are `active`: `details_submitted` and `charges_enabled`. Payouts do not count. | Also payouts on. Any row. | Payouts are manual and off at first, so a listing would stay hidden for a long time. |
| 2 | Add the official gem `stripe` 21.1.0. The gem has `client.v2.core.accounts`, `client.v2.core.account_links` and `Stripe::Webhook.construct_event`. | `Net::HTTP`. `faraday`. | The gem checks the signature and the age of `t` (300 seconds). |
| 3 | Pin the Stripe API version to `2026-11-18.endive` in the client and in each webhook endpoint. | The account default. | The API version sets the shape of the payload. |
| 4 | One webhook URL, `POST /shared/payments/provider_events/stripe`. The adapter checks both secrets. The secret that matches tells the endpoint kind. When both match, the field `account` tells it. | A second URL with a pseudo header. | No route change, no controller change, and no change of the abstract `Adapter` signature. The Stripe CLI signs every event with one secret, so both secrets match in local tests. |
| 5 | The adapter reads the account again from Stripe on every account event and maps the fresh data. | Map the event body. | `OrderingGuard` drops an event with the same second. A fresh read gives the newest state. |
| 6 | `occurred_at` of the canonical event is the time of the fresh read. | The Stripe field `created`. | The time rises with the request order, so `OrderingGuard` keeps the newest state. |
| 7 | A valid event of an unused type raises `Payments::Adapters::UnusedEventError`. `SharedCreateManager` rescues it, writes one log line and returns `nil`. The controller answers `202`. | Return a special object. Store the event as `ignored`. Answer `422`. | It follows the pattern of `InvalidEventPayloadError`. Stripe stops retrying. A new event type never breaks the endpoint. |
| 8 | A wrong signature, a missing header and a bad body make the adapter return `nil`. | Raise. | `SharedCreateManager` already answers `401` for `nil`. The gem raises, so the adapter catches `Stripe::SignatureVerificationError` and `JSON::ParserError`. |
| 9 | `StripeProvider.new(client:, secrets:)` takes the client and the secrets. `Registry.build` calls `new` with no arguments, and the adapter reads the credentials when it first needs them. | Read the credentials in `initialize`. | Boot and the registry test work with no Stripe key. Tests inject a fake client, because minitest 6 has no `Object#stub`. |
| 10 | The adapter raises adapter errors for Stripe failures. `ProvidersCreateManager` maps them to `Errors::*`. | Raise `Errors::*` in the adapter. | `AGENTS.md` allows `Errors::*` from Managers only. |
| 11 | `capabilities` returns a new settlement model value for the direct charge. `ComplianceAssertion` accepts it and keeps the old value for `FakeProvider`. | Declare the old value. Skip the check. | The declared fact must be true, and the check still blocks platform custody. |
| 12 | The adapter method `initiate_merchant_onboarding` gets the optional keyword `existing_provider_ref`. | Search Stripe by `metadata`. Keep the fixed key. | One company has one Stripe account, and the owner always gets a fresh link. |
| 13 | Remove the column `account_type` and its enum. Replace the database check `verified_gate` with `details_submitted AND charges_enabled`. | Keep the column. Rename it. | No code reads the column, and its default `express` is false. |

## API contract

The existing route receives the Stripe events, so no route changes.

| Method | Path | Auth | Request body | Response | Notes |
| --- | --- | --- | --- | --- | --- |
| POST | `/shared/payments/provider_events/stripe` | Stripe signature | The raw Stripe event | `202` with `{ "received": true }` | A wrong signature gives `401`. An unused event type gives `202` and no row. |
| POST | `/providers/payments/provider_merchant_accounts` | Provider Owner session | `return_url`, `refresh_url` | The onboarding handoff | Unchanged. The manager passes `existing_provider_ref`. |

### Onboarding calls

`initiate_merchant_onboarding` makes two Stripe calls.

- It creates the account only when `existing_provider_ref` is empty.
  - Request: `POST /v2/core/accounts` with the key `merchant_onboarding:{company.id}:account`.
  - The body has `dashboard: full`, `identity.country: jp`, `identity.entity_type: company`, and the `metadata` key `provider_company_uuid`.
  - The body sets `fees_collector` and `losses_collector` to `stripe`.
  - The gem has no request field for `requirements_collector`.
  - With `dashboard: full`, Stripe sets it to `stripe`.
  - The body asks for the merchant configuration with `card_payments`.
- It creates an account link on every call, with a key that changes on each call.
  - Request: `POST /v2/core/account_links` with the use case `account_onboarding`, the `return_url` and the `refresh_url`.
  - The result is a `Payments::Adapters::MerchantOnboardingHandoff` with the hosted link and the account id.
- The exact field names follow the gem `stripe` 21.1.0.
- The first run in the sandbox confirms them.

### Webhook calls

`verify_and_normalize_event` runs these steps.

1. Read the header `Stripe-Signature`.
   - A missing header gives `nil`.
2. Check the signature with the platform secret and with the Connect secret.
   - When only one secret matches, that secret tells the endpoint kind.
   - When both match, an event with the field `account` is a Connect event.
   - The value `v1` is the HMAC-SHA256 of `t`, a dot and the raw body.
   - The gem refuses a `t` older than 300 seconds.
3. Refuse an event when `livemode` does not match the mode of the key.
4. Refuse a Connect event that has no field `account`.
5. For `account.updated` and `capability.updated`, read the account again with `GET /v1/accounts/{id}` and map it.
6. Raise `UnusedEventError` for any other event type.

| Canonical field | Value |
| --- | --- |
| `event_type` | `merchant_account_updated` |
| `event_ref` | The Stripe event id, for example `evt_...` |
| `operation_ref` | The account id, for example `acct_1Uglxp7iN05D4raO` |
| `occurred_at` | The time of the fresh read |
| `event_data.details_submitted` | `details_submitted` of the account |
| `event_data.charges_enabled` | `charges_enabled` of the account |
| `event_data.payouts_enabled` | `payouts_enabled` of the account |
| `event_data.transfers_capability` | `active` when `capabilities.transfers` is `active`, else `inactive` or `pending` |
| `event_data.requirements_*` | `disabled_reason`, `currently_due` and `past_due` of the account |
| `event_data.status` | `disabled` when `disabled_reason` starts with `rejected.`. `restricted` when `charges_enabled` is false and `disabled_reason` is set. Else empty. |

### Files to create or modify (API)

- `Gemfile` and `Gemfile.lock`: add `stripe` 21.1.0.
- `sorbet/rbi/gems/stripe@21.1.0.rbi`: generate with `bundle exec tapioca gem stripe`.
  - The file is 16.7 MB.
- `sorbet/rbi/shims/stripe_v2_amount.rbi`: a shim for `Stripe::V2::Amount`, which tapioca does not write.
- `app/domains/payments/adapters/stripe_provider.rb`: new class.
- `app/domains/payments/adapters/unused_event_error.rb`: new error, like `invalid_event_payload_error.rb`.
- `app/domains/payments/adapters/provider_request_error.rb`: new error with a `reason` for each kind of Stripe failure.
- `app/domains/payments/adapters/registry.rb`: add the key `stripe`.
- `app/domains/payments/adapters/adapter.rb` and `fake_provider.rb`: add `existing_provider_ref` to `initiate_merchant_onboarding`.
- `app/domains/payments/adapters/capability_values.rb` and `compliance_assertion.rb`: add the direct charge settlement model.
- `app/domains/payments/provider_events/shared_create_manager.rb`: rescue `UnusedEventError`.
- `app/domains/payments/provider_events/handlers/merchant_account_updated_manager.rb`: new `derive_status`.
- `app/domains/payments/provider_merchant_accounts/providers_create_manager.rb`: pass `existing_provider_ref`, map adapter errors.
- `app/domains/payments/provider_merchant_account.rb`: remove the enum `account_type`.
- `db/migrate/`: one migration for the column, the check and the column comments.
- `db/schema.rb`, `docs/db/payments.dbml`, `docs/db/redcab.dbml`: match the migration.
- `config/credentials.example.yml`: the names `stripe.secret_key`, `stripe.platform_webhook_secret` and `stripe.connect_webhook_secret`.
- `sorbet/rbi/dsl/payments/provider_merchant_account.rbi`: regenerate with `bin/tapioca dsl Payments::ProviderMerchantAccount`.
- `test/domains/payments/adapters/`: the adapter tests and recorded Stripe payloads.
- Test helpers that create a `verified` account now set `charges_enabled: true`:
  - `test/support/payments_provider_events_test_helper.rb`
  - `test/domains/payments/payout_capability_reads/fetch_service_test.rb`
  - `test/domains/catalog/listings/providers_publish_manager_test.rb`
  - `test/domains/catalog/payout_capability_reads/fetch_service_test.rb`
  - `test/integration/providers/member_on_records_integration_test.rb`
  - `merchant_account_updated_manager_test.rb`

## Data / domain touchpoints

- Bounded context: PAY, with one read in CAT (the publish gate test helpers).
- Transaction boundaries: `ProvidersCreateManager` calls Stripe before its transaction, and the transaction saves the row.
  - The adapter never opens a transaction.
- Snapshots: none, because this issue reads no booking snapshot.
- Order of events: an `account.updated` event can arrive before the row exists.
  - The handler raises and the event is marked `failed`.
  - The next account change sends a new event, and the fresh read fixes the row.

## Out of scope

- A tourist payment and a refund.
  - The methods `initiate_payment`, `release_settlement` and `refund` raise `Errors::UnimplementedError`.
- The card on file, the billing account and the monthly bill.
- A provider that already has a Stripe account, which the open questions list.
- Any web page.
- Removing the column `payments_provider_merchant_accounts.transfers_capability`, which is also an old payout field.
  - A later issue decides it.
- Changes to a ruling.

## Tasks

### API

- [ ] Add the gem `stripe` 21.1.0 and pin the API version.
- [ ] Add `StripeProvider`, `UnusedEventError` and the registry key.
- [ ] Add the direct charge settlement model to `CapabilityValues` and `ComplianceAssertion`.
- [ ] Add `existing_provider_ref` to the adapter, `FakeProvider` and `ProvidersCreateManager`.
- [ ] Rescue `UnusedEventError` in `SharedCreateManager`.
- [ ] Change `derive_status` of the handler.
- [ ] Write the migration, and update `db/schema.rb`, both DBML files and the RBI.
- [ ] Add the credential names to `config/credentials.example.yml`.
- [ ] Add the tests, and fix the six test helpers.
- [ ] Register the platform endpoint and the Connect endpoint in the sandbox, with the events `account.updated` and `capability.updated`.

### Docs

- [ ] Set this spec to `status: implemented` after the merge.

## Acceptance criteria

- [ ] A provider Owner starts onboarding and reaches a Stripe sandbox page (US-1).
- [ ] A second call for the same company returns a new link and no second Stripe account (US-2).
- [ ] After onboarding, `Payments::ProviderMerchantAccount` shows `verified` when card payments are `active` and payouts are off (US-3).
- [ ] A webhook with a wrong signature gets `401` and changes no row (US-4).
- [ ] A repeated webhook changes nothing, because the event ledger absorbs it.
- [ ] A valid event of an unused type gets `202` and stores no row.
- [ ] The app starts with `PAYMENT_ADAPTER=stripe` and with `PAYMENT_ADAPTER=fake_provider`.
- [ ] No key or secret is in the repository.
- [ ] Tests make no network call.

## Verification

```bash
# API (from red-cab-api/)
bin/rails test test/domains/payments
bin/rails test
bundle exec srb tc
bundle exec rubocop
bundle exec brakeman
```

- CI runs only `rubocop` and `brakeman`.
  - The tests and `srb tc` run on the machine of the developer.

## Open questions

These items are proposed, not agreed, and no page may treat them as rules.

| Question | Proposed default | Blocks |
| --- | --- | --- |
| Can a provider company connect a Stripe account that it already has? | Not tested. A later issue decides it. | The D2 build |
| Which setting holds the key `stripe` in production? | The setting `PAYMENT_ADAPTER` with the value `stripe`. | Launch |
| Does Stripe send several `v1` values in the header when the secret changes? | Yes. The gem accepts a match with any of them. | Secret change |
| Does `SharedCreateManager` need a log line with the event type? | Yes. One line, with no payload. | None |

## Review record

| Date | Reviewer | Outcome |
| --- | --- | --- |
| 2026-11-29 | Mark Henson Bautista | Approved |
