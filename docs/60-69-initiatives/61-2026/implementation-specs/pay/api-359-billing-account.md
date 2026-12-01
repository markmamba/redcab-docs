---
title: "Add the billing account, the card on file and the setup gate"
sidebar_label: "API · Billing account"
issue: "https://github.com/markmamba/red-cab-api/issues/359"
repos:
  - red-cab-api
status: implemented
phase: 2
context: PAY
related:
  - "docs/30-49-domains/34-payments/payments-decisions.md"
  - "docs/30-49-domains/31-catalog/catalog-decisions.md"
  - "docs/60-69-initiatives/61-2026/implementation-specs/pay/api-356-stripe-adapter.md"
  - "docs/60-69-initiatives/61-2026/implementation-specs/pay/api-358-remove-payout-flow.md"
---

## TL;DR

- Adds the table `payments_provider_billing_accounts`, one row for each provider company.
- Adds a card flow.
  - The Owner saves a card on a Stripe page.
  - A Stripe event sets the card state.
- Adds two Owner and Staff routes under `/providers/payments/billing_account`.
- Adds two tests to `Catalog::Listing.discoverable`: a `verified` Stripe account and an `active` card.
- Adds the setup state to the team company read.
- Sets the card as the default payment method of the Stripe customer.
- Rewrites the publish message "Set up payouts before publishing."
- Does NOT ship the monthly bill, the charge of the card, the unpaid bill test or any web page.
- Breaking change: Yes for tourists and providers, because a listing of a company with no card is hidden.
- Deploy order: issue #369 first, so Stripe can send the card event.
  - The rollout section gives the steps.
- No production database exists, so no data moves.

## Problem

A provider company can show live listings before Red Cab can bill it.

- [Payments D10](/docs/30-49-domains/payments/payments-decisions/#provider-setup-gate) says a company needs Stripe and a card before its listings go live.
- No record keeps a Stripe customer or a card state.
- `Catalog::Listing.discoverable_apart_from_packages` tests the approved company, and it does not test Stripe or a card.
- The team company read shows approval and permits only.

Evidence: `app/domains/catalog/listing.rb:98-104`, `app/domains/providers/team_company_detail_serializer.rb:4-19`, issue #359.

## User stories

- US-1: As a provider Owner, I want to save a card, so Red Cab can bill my company.
- US-2: As a provider Owner, I want to change the card, so a new card pays the next bill.
- US-3: As a provider Staff member, I want to see the setup state, so I know why a listing hides.
- US-4: As a tourist, I want to find only listings that take payment, so no booking fails.
- US-5: As a team admin, I want to see the Stripe and card states, so I can help the Owner.

## Words used in this spec

| Word | Meaning |
| --- | --- |
| billing account | A row of `payments_provider_billing_accounts`. It belongs to one `Providers::Company` and keeps the Stripe customer reference and the card state. |
| Stripe customer | A Stripe record of the payer. Its id starts with `cus_`. It lives on the Red Cab platform account, not on the provider account. |
| card on file | A card that the Owner saves for the monthly bill. Stripe stores it. |
| setup page | A Stripe Checkout Session with `mode: "setup"`. It is a Stripe page where the Owner enters the card, and no money moves. |
| payment method | The Stripe record of a saved card. Its id starts with `pm_`. |
| `card_status` | The column `payments_provider_billing_accounts.card_status`. It is `pending` or `active`. |
| setup gate | The rule that a listing is hidden until Stripe is `verified` and the card is `active`. |
| platform endpoint | The Stripe webhook endpoint for events of the Red Cab platform account. Events have no `account` field. |

## Governing docs

Read these before design.

| Kind | Document | Why |
| --- | --- | --- |
| Decision | [Payments D10 — A provider company needs Stripe and a card before its listings go live](/docs/30-49-domains/payments/payments-decisions/#provider-setup-gate) | Only an Owner changes the card. Staff see the state and not the card. |
| Decision | [Payments D3 — Red Cab bills the commission to the provider each month](/docs/30-49-domains/payments/payments-decisions/#commission-monthly-bill) | The card exists to pay the monthly bill. |
| Decision | [Catalog D27 — Payments setup and unpaid bills hide a listing](/docs/30-49-domains/catalog/catalog-decisions/#payments-discoverable-tests) | The two tests of this spec, and the rule that a Stripe event sets the card state. |
| Decision | [Payments D15 — A return address must be on the Red Cab website](/docs/30-49-domains/payments/payments-decisions/#payment-return-url) | The `return_url` of the setup page follows the same origin rule. |
| Spec | [api-356 — Stripe adapter](./api-356-stripe-adapter.md) | The adapter, the signature check and the onboarding pattern. |
| Schema | `red-cab-api/docs/db/payments.dbml` | Column truth. |
| Convention | `red-cab-api/db/AGENTS.md` | Migration rules. |

## Design decisions

| # | Decision | Alternatives considered | Rationale |
| --- | --- | --- | --- |
| 1 | The Owner saves the card on a Stripe Checkout Session with `mode: "setup"`, on the platform account. | An embedded card form with Stripe Elements. | The principal developer chose the hosted page on 2026-12-01. Red Cab never sees a card number, and the flow matches the payment page. |
| 2 | The adapter reads the saved card from Stripe while it receives the webhook. The brand, the last four digits, the expiry and the `pm_` id travel in `event_data`. The handler stores them and makes no network call. | The handler reads the card in the background job. Or read the card from Stripe on each request. | The principal developer chose to store the card on the row on 2026-12-01. A failed read in a background job cannot retry, because `ProcessManager` marks the event `failed` and Stripe has the answer `202`. A failed read in the webhook gives an error answer, so Stripe sends the event again. |
| 3 | One new row of `payments_provider_billing_accounts` for each provider company. A unique index on `providers_company_id` holds this. | A column on `payments_provider_merchant_accounts`. | The merchant account is the Stripe account of the provider. The billing account is a Stripe customer of Red Cab. They are two Stripe objects with two states. |
| 4 | `card_status` has two values: `pending` and `active`. A new row is `pending`. | A third value `failed`. | [Catalog D27](/docs/30-49-domains/catalog/catalog-decisions/#payments-discoverable-tests) says a failed card on the bill starts the grace days. A second path from the card state would give one cause two paths. |
| 5 | A change of card keeps `card_status: "active"` and the old card until a new `billing_card_saved` event replaces it. | Set `pending` while the Owner changes the card. | The listings stay visible while the Owner changes the card, so a change never hides a listing. |
| 6 | One route starts the first save and every later change: `POST /providers/payments/billing_account/card_setups`. | Two POST routes. | The principal developer chose this on 2026-12-01. The Manager creates the Stripe customer on first use. |
| 7 | The setup page may start before the Stripe account is `verified`. The two steps can run in any order. | Block the card until Stripe is `verified`. | No technical link exists between them. The setup gate tests both, so one order gives no extra safety. |
| 8 | The event handler finds the billing account by `provider_customer_ref`, not by the setup page id. | Find it by the setup page id. | An Owner may start the page twice and finish the first one. The customer is the same for both. |
| 9 | The Stripe adapter reads `checkout.session.completed` from the platform endpoint when the session has `mode: "setup"`, a `customer` and the metadata `providers_company_uuid`. It ignores every other platform event, including `checkout.session.expired` and every session with `mode: "payment"`. | A new event type such as `setup_intent.succeeded`. | The `checkout.session.completed` event is already on the endpoint list of `stripe listen` and of the issue #369. Its `mode` tells the two uses apart. |
| 10 | A Stripe event on the Connect endpoint with `mode: "setup"` is ignored. | Accept it. | A setup page of a provider account is not a Red Cab billing card. |
| 11 | The `return_url` check of [Payments D15](/docs/30-49-domains/payments/payments-decisions/#payment-return-url) moves to one service, `Payments::ReturnUrls::OriginCheckService`. The charge validator and the new validator both call it. | Copy the check. | One rule must have one home. |
| 12 | Staff and Owner read the same route. The serializer shows the brand, the last four digits and the expiry only to an Owner. | A second route for Staff. | [Payments D10](/docs/30-49-domains/payments/payments-decisions/#provider-setup-gate) says Staff cannot see the card. |
| 13 | The start of the setup page needs an Owner and an approved company. Staff get `403` with the existing code `provider_owner_required`. No new code is added. | A new code for Staff. | `require_company_owner!` already gives this answer. |
| 14 | `Catalog::Listing.discoverable_apart_from_packages` gets two scopes: `with_verified_merchant_account` and `with_active_billing_account`. Each scope embeds a query object that `Payments` owns. `Catalog::Listings::HiddenReasonsService` gets two codes. | One scope for both tests. Or scopes that name the `Payments` tables. | One scope for each test is the rule of the file. Another domain never names a table that it does not own, as `Providers::Companies::ApprovedCompaniesQuery` shows. |
| 15 | The team company read shows `billing_setup`, which holds the two states. The controller reads them through `Payments::ProviderBillingAccounts::SetupStateRead`, inside `render_company`, and passes them in the serializer context. | A `has_one` on `Providers::Company`. | `Providers` keeps no link to a `Payments` table. |
| 16 | The Stripe customer holds the company name and `providers_company_uuid` in its metadata. It holds no email. | Copy the Owner email. | The bill issue #362 decides what Stripe sends by email. An email now would copy a value that can change. |
| 17 | When the handler stores a new card, it enqueues a job after the commit. The job sets the card of the row as `invoice_settings.default_payment_method` of the Stripe customer, and it retries when Stripe fails. The row also keeps `provider_payment_method_ref`. | Name the payment method on each invoice only. | An open invoice that names card A keeps failing after the Owner saves card B. The default of the customer makes the retries use card B. |
| 18 | A later charge that needs a bank confirmation is a failed charge of the monthly bill. The bill issue #362 handles it. | Test it in the sandbox now. | The principal developer chose this on 2026-12-01. See the open questions. |
| 19 | The Manager works in this order. It creates the Stripe customer with the key `billing_customer:{providers_company.uuid}`. It then finds or inserts the row and commits. It then starts the setup page with a random key. It sets `card_setup_started_at` only after the page exists. | Create the row first. Or use one transaction around the Stripe calls. | The customer key makes a retry return the same customer. A second setup page is harmless, because no money moves. |
| 20 | Two Owners who start at the same moment get one row. The Manager uses `create_or_find_by` and rescues `ActiveRecord::RecordNotUnique`. | Let the unique index raise a `500`. | Several Owners can exist in one company. The unique index is the last guard, and the Manager handles it. |
| 21 | The adapter reason `REASON_PAYMENT_PREPARING` becomes `Errors::ConflictError` with the title "Please wait a few seconds, then try again." | Show a `500`. | Stripe gives that reason when the same key is in use. It is a state, not a failure. |
| 22 | The setup page uses these Stripe parameters: `mode: "setup"`, `customer`, `currency: "jpy"`, `payment_method_types: ["card"]`, `success_url`, `cancel_url`, and the metadata `providers_company_uuid` on the session and on `setup_intent_data`. | Let Stripe offer every method. | A method such as Link gives a payment method with no `card` object, so the card columns stay empty. |
| 23 | `fetch_saved_card(setup_ref:)` takes the SetupIntent id of the session. It reads the SetupIntent with `expand: ["payment_method"]` and returns the card, or `nil` when the method is not a card. The adapter raises `InvalidEventPayloadError` for `nil`. | Read the card of the customer. | After a card change, a customer holds two cards, so "the card of the customer" is not one card. |
| 24 | The handler checks that the metadata uuid of the event is the uuid of the company of the row. A mismatch ends the event as `failed`. | Trust the customer id only. | A setup page made outside Red Cab must not set a card on a company. |
| 25 | `Catalog::Listings::ProvidersPublishValidator` calls `with_verified_merchant_account`, and the message changes to "Connect your Stripe account before publishing." The check of the payment start stays as it is. | Leave the old message. | The fact "Stripe is `verified`" then has one home. Catalog D27 names the new wording. A later issue can remove the second check. |
| 26 | The shared test helpers give a company a `verified` merchant account and an `active` billing account by default, with a flag to turn each off. | Fix each test file. | About 40 test files read `discoverable`, and the helpers are the one place that builds the company. |
| 27 | The rollout order is: issue #369 registers `checkout.session.completed` on the platform endpoint, then the code deploys, then each Owner saves a card. | Deploy first. | Before the Owner saves a card, no listing is discoverable. Without the event, no card can become `active`. |
| 28 | A Stripe event that holds a payment method that is not a card is stored, and the handler ends it as `failed`. | Refuse the event in the adapter. | A refused event leaves no row, so an operator cannot see it. A `failed` event shows in `payments_provider_events`. |
| 29 | The adapter turns a Connect checkout event into a payment event only when the session has `mode: "payment"`. | Test the payment status only. | A setup page of a provider account is not a charge. An expired setup page must not become `payment_failed`. |
| 30 | The two gate queries count only rows of the configured payment provider. | Count every row. | A row of another provider, for example `fake_provider`, must never open the gate in a Stripe environment. |
| 31 | The Stripe setup page asks for an email and saves it on the customer. The API sends no email. | Send the Owner email. | Decision 16 keeps the customer free of a copied email. Issue #362 decides which email the invoice uses. |

## API contract

| Method | Path | Auth | Request body | Response | Notes |
| --- | --- | --- | --- | --- | --- |
| GET | `/providers/payments/billing_account` | Provider session, Owner or Staff | None | `200` with `billing_account`. It is `null` when no row exists. | Staff get `card_status` and `card_saved_at` only. |
| POST | `/providers/payments/billing_account/card_setups` | Provider session, Owner, approved company | `return_url` | `201` with `card_setup_handoff`: `kind: "redirect"`, `url` and `expires_at`. | Staff get `403`. A `return_url` on another origin gives `422`. |

The `billing_account` object:

```json
{
  "uuid": "…",
  "card_status": "active",
  "card_brand": "visa",
  "card_last4": "4242",
  "card_exp_month": 12,
  "card_exp_year": 2030,
  "card_saved_at": "2026-12-01T12:34:07Z"
}
```

- The keys `card_brand`, `card_last4`, `card_exp_month` and `card_exp_year` are `null` for Staff.
  - The serializer reads the key `can_read_card` with `context.fetch`, so a missing key fails closed.
  - The controller sets `can_read_card` from `current_member_owner?`.
- The response never holds `provider_customer_ref` or `provider_payment_method_ref`.
- The same four keys are `null` for an Owner while `card_status` is `pending`.

### Files to create or modify (API)

Create these files:

- `app/domains/payments/provider_billing_account.rb` (the model, with enums and associations, with no validation).
- `app/domains/payments/provider_billing_accounts/providers_show_manager.rb`.
  - The read has no parameters, so it has no Request.
- `app/domains/payments/provider_billing_accounts/providers_card_setup_create_request.rb`, `providers_card_setup_create_validator.rb`, `providers_card_setup_create_manager.rb`.
- `app/domains/payments/provider_events/handlers/billing_card_saved_manager.rb`.
  - It enqueues the job after the commit.
- `app/jobs/payments/provider_billing_accounts/set_default_payment_method_job.rb`.
  - It sets the default payment method of the customer through the adapter call `set_default_payment_method`.
- `app/domains/payments/adapters/card_setup_handoff.rb` and `app/domains/payments/adapters/saved_card.rb` (plain data objects).
- `app/domains/payments/return_urls/origin_check_service.rb`.
- `app/domains/payments/provider_billing_accounts/setup_state_read.rb` and `setup_state_reads/fetch_service.rb`.
  - The service builds on `Payments::MerchantReadinessReads::FetchService`.
- `app/domains/payments/provider_merchant_accounts/verified_companies_query.rb`.
- `app/domains/payments/provider_billing_accounts/active_card_companies_query.rb`.
- `app/domains/payments/serializers/providers_billing_account_serializer.rb` and `providers_card_setup_handoff_serializer.rb`.
- `app/controllers/providers/payments/billing_accounts_controller.rb` and `app/controllers/providers/payments/billing_accounts/card_setups_controller.rb`.
- `db/migrate/…_create_payments_provider_billing_accounts.rb`.
- Tests for each class above, and a migration test.

Change these files:

- `config/routes/providers_routes.rb`: add the two routes.
- `app/domains/payments/adapters/adapter.rb`: add `create_billing_customer`, `initiate_card_setup`, `fetch_saved_card` and `set_default_payment_method`, with the signatures below.
- `app/domains/payments/adapters/stripe_provider.rb`: implement the four calls, and read the platform `checkout.session.completed` event with `mode: "setup"`.
  - The event uses `event.created` as `occurred_at`.
- `app/domains/payments/adapters/fake_provider.rb` and `fake_providers/store.rb`: implement the four calls and `simulate_billing_card_saved!`.
  - The event holds the same card fields in `event_data`.
- `app/controllers/shared/payments/fake_provider/hosted_pages_controller.rb`: add a fake setup page.
- `app/domains/payments/adapters/capability_values.rb`: add the event type `billing_card_saved`.
- `app/domains/payments/provider_events/handler_registry.rb`: add the new entry.
- `app/domains/payments/charges/tourists_create_validator.rb`: call `Payments::ReturnUrls::OriginCheckService`.
- `app/domains/payments/provider_events/shared_create_manager.rb`: check that a failed card read gives an answer other than `202`.
- `app/domains/catalog/listing.rb`: add the two scopes, each with its `Payments` query object, and the two tests.
- `app/domains/catalog/listings/providers_publish_validator.rb`: call `with_verified_merchant_account` and change the message.
- `app/domains/catalog/listings/hidden_reasons_service.rb`: add the codes `merchant_account_not_verified` and `billing_card_not_active`.
- `app/domains/providers/team_company_detail_serializer.rb`: add `billing_setup`.
- `app/controllers/team/providers/companies_controller.rb`: pass the setup state in the context.
- `docs/db/payments.dbml`, `docs/db/redcab.dbml`, `db/schema.rb`: match the migration.
  - The two `dbdiagram` files are exports, and nobody edits them by hand.
  - The comment of `payments_provider_events.canonical_event_type` lists `billing_card_saved`.
- `test/support/catalog_geography_test_helper.rb`: build a `verified` merchant account and an `active` billing account by default.
- `docs/30-49-domains/31-catalog/models/listings-and-packages.md` (in `redcab-docs`): list the two new hidden-reason codes.

## Data / domain touchpoints

- Bounded contexts: PAY, with reads in CAT and a changed serializer in PRV.
- Transaction boundaries:
  - The Manager of the card setup follows decision 19: customer, then row, then setup page.
  - The event handler updates the row in one transaction and makes no Stripe call inside it.
  - The job sets the default payment method after the commit.
  - No Service opens a transaction.
- Snapshots: no snapshot changes.
- Events: no domain event is published, because no consumer exists yet.

### The adapter calls

```ruby
# app/domains/payments/adapters/adapter.rb (shape)
create_billing_customer(company_reference:, name:, idempotency_key:)  # returns String, the cus_ id
initiate_card_setup(customer_ref:, company_reference:, return_url:)    # returns CardSetupHandoff
fetch_saved_card(setup_ref:)                                           # returns T.nilable(SavedCard)
set_default_payment_method(customer_ref:, payment_method_ref:)        # returns OperationResult
```

- `CardSetupHandoff` holds `kind`, `url`, `provider_ref` and `expires_at`.
- `SavedCard` holds `payment_method_ref`, `brand`, `last4`, `exp_month` and `exp_year`.
- The adapter reads the saved card in `verify_and_normalize_event`, so a failed Stripe read raises before the answer `202`.
- The handler enqueues the job `SetDefaultPaymentMethodJob` after it commits the row.
- The job reads the card from the row and retries when Stripe fails.
- So the last run always moves Stripe to the card that the row shows.

### The table

```ruby
# db/migrate/…_create_payments_provider_billing_accounts.rb (shape)
create_table(:payments_provider_billing_accounts) do |t|
  t.string      :uuid, null: false
  t.references  :providers_company, null: false, foreign_key: { to_table: :providers_companies }
  t.string      :payment_provider, null: false, default: 'stripe'
  t.string      :provider_customer_ref, null: false
  t.string      :card_status, null: false, default: 'pending'
  # nullable card columns, then the timestamptz columns
end
```

| Column | Type | Rule |
| --- | --- | --- |
| `providers_company_id` | bigint | Foreign key to `providers_companies.id`. Unique. |
| `payment_provider` | string | `rails_enum(:stripe, :fake_provider)`. |
| `provider_customer_ref` | string | The `cus_` id. Not null. Unique. |
| `card_status` | string | `rails_enum(:pending, :active)`. Default `pending`. |
| `provider_payment_method_ref` | string, null | The `pm_` id. |
| `card_brand` | string, null | The brand that Stripe reports, for example `visa`. |
| `card_last4` | string, null | Four digits. This is not a card number. |
| `card_exp_month`, `card_exp_year` | integer, null | The expiry. It is not a test of the setup gate. |
| `card_setup_started_at` | timestamptz, null | Set when the Manager starts the setup page. |
| `card_saved_at` | timestamptz, null | Set by the event handler. |
| `last_provider_event_at` | timestamptz, null | The `OrderingGuard` reads it, as for the merchant account. |

The migration gives every column a comment and adds a unique index on `uuid`.

The association is `belongs_to :providers_company`, with `class_name:` and `foreign_key:`.

Check constraints:

- `card_status <> 'active'` or all of `provider_payment_method_ref`, `card_last4` and `card_saved_at` are present.
- `card_last4` is four digits when present.
- `card_exp_month` is from 1 to 12 when present.
- `card_exp_year` is present whenever `card_exp_month` is present.

## Worked example

Taro is the Owner of a bus company, and the team approved it and its Stripe account is `verified`.

1. Taro calls `POST /providers/payments/billing_account/card_setups` with a `return_url` on the Red Cab website.
2. The Manager finds no billing account, so it creates a Stripe customer `cus_123` with the company name.
3. The Manager saves a row with `card_status: "pending"` and commits.
4. The Manager starts a setup page, sets `card_setup_started_at` and answers `201` with its address.
5. Taro enters a test Visa card on the Stripe page.
6. Stripe sends `checkout.session.completed` with `mode: "setup"` and `customer: "cus_123"` to the platform endpoint.
7. The adapter reads the card from Stripe with `fetch_saved_card`, and it makes a `billing_card_saved` event with the card in `event_data`.
8. The handler sets `card_status: "active"`, `card_brand: "visa"`, `card_last4: "4242"` and the expiry.
   - After the commit, a job sets the card as the default payment method of `cus_123`.
9. The listings of the company are now discoverable, and before step 8 a tourist finds none of them.
10. A Staff member calls `GET /providers/payments/billing_account` and sees `card_status: "active"` and no card data.

## Rollout

The setup gate hides every listing of a company with no `active` card.

1. Issue #369 registers `checkout.session.completed` on the platform endpoint of the hosted environment.
2. The code deploys.
3. Each Owner of a demo company saves a sandbox card.

- In development no Sidekiq worker runs, so a person processes the event with `Payments::ProviderEvents::ProcessManager`.
- The command `stripe listen` uses the events `checkout.session.completed`, `account.updated` and `capability.updated`.
- A follow-up issue in `red-cab-web` adds the two hidden-reason codes to `catalog-listing-constants.js`.
  - Until then the provider sees the general label.

## Out of scope

- The monthly bill and the charge of the card (issue #362).
- The unpaid bill test of Catalog D27 (issue #363).
- A domain event for the card, and any email.
- Any web page.
- A removal of the old card from Stripe, and the Stripe event `payment_method.automatically_updated`.
- A card or a customer that someone deletes in the Stripe dashboard.
- The registration of the platform endpoint in the Stripe dashboard (issue #369).
- A removal of the card.

## Tasks

### API

- [x] Write the DBML, the migration and the migration test.
- [x] Add the model `Payments::ProviderBillingAccount`.
- [x] Add the four adapter calls to the interface, `StripeProvider` and `FakeProvider`.
- [x] Make `StripeProvider` read the platform setup event and the saved card.
- [x] Add the event type, the handler and the registry entry.
- [x] Extract `Payments::ReturnUrls::OriginCheckService`.
- [x] Add the two query objects, and let the scopes use them.
- [x] Change the shared test helpers, and update `hidden_reasons_service_test.rb` for 8 queries and the new codes.
- [x] Rewrite the publish message, and add the Catalog model page codes.
- [x] Check that `SharedCreateManager` does not answer `202` when the adapter raises a provider error.
- [x] Run `bundle exec srb tc` on `main` and write the count here before coding.
- [x] Add the two routes, the controllers and the Managers.
- [x] Add the two scopes, the two tests and the two hidden-reason codes.
- [x] Add `billing_setup` to the team company read.
- [x] Run a sandbox card setup, and check the row and the listing.

### Docs

- [x] Set this spec to `status: implemented` after the merge.

## Acceptance criteria

- [x] An Owner saves a sandbox card, and the Owner read shows the brand, last four digits and expiry (US-1).
- [x] A second save replaces the card, and the status stays `active` during the change (US-2).
- [x] A new card becomes the default payment method of the Stripe customer (US-2).
- [x] A Staff member reads `card_status` and no card data (US-3).
- [x] A Staff member gets `403` with `code: "provider_owner_required"` when it starts the setup page (US-3).
- [x] A listing of a company with no `verified` Stripe account is not discoverable (US-4).
- [x] A listing of a company with no `active` card is not discoverable (US-4).
- [x] The listing returns when both are done (US-4).
- [x] A `return_url` on another origin gives `422` and no Stripe call (D15).
- [x] The adapter ignores a setup event on the Connect endpoint.
- [x] The adapter ignores a platform setup event with no `customer` or no company uuid.
- [x] The adapter ignores `checkout.session.expired` and `mode: "payment"` on the platform endpoint.
- [x] A failed Stripe read gives an answer other than `202`, and a retry stores the card.
- [x] Two starts at the same moment make one row and one Stripe customer.
- [x] A company uuid that differs from the row ends the event as `failed`.
- [x] The provider JSON never holds `provider_customer_ref` or `provider_payment_method_ref`.
- [x] The publish message names the Stripe account.
- [x] The handler ignores an event that is older than `last_provider_event_at`.
- [x] The team company read shows `billing_setup` (US-5).
- [x] No column holds a full card number.

## Verification

```bash
# API (from red-cab-api/)
PGGSSENCMODE=disable bin/rails test
bundle exec srb tc
bundle exec rubocop
bundle exec brakeman
```

- `srb tc` reports 18 errors on `main`, and the task above confirms it before coding.
  - The branch must not report more than that count.
- A migration test calls `connection.clear_cache!` in `after_teardown`.
- The test `TouristsCreateManagerConcurrencyTest` is flaky on `main`.
- A sandbox run uses `stripe listen` and the test card `4242 4242 4242 4242`.

## Open questions

These items are proposed, not agreed, and no page may treat them as rules.

| Question | Proposed default | Blocks |
| --- | --- | --- |
| What does a later charge do when it needs a bank confirmation? | It is a failed charge of the monthly bill. Issue #362 handles it. Nobody tested it in the sandbox. | Issue #362 |
| Which email does Stripe use for the invoice of the monthly bill? | Issue #362 decides. The Stripe setup page saves the email that the Owner types on the customer. | Issue #362 |
| Must the platform endpoint list `checkout.session.completed`? | Yes. Issue #369 registers it for each hosted environment. | Hosted use |
| Does a later issue remove the check of `verified` in the payment start validator, because `discoverable` covers it? | Yes, a later cleanup. | Nothing now |
| Does a card that a Stripe card updater changes need a handler? | Yes, in a later issue, for the event `payment_method.automatically_updated`. | Nothing now |
| Does the return address of the Stripe onboarding follow D15 too? | Yes, but a later issue checks it. | Nothing now |

## Review record

| Date | Reviewer | Outcome |
| --- | --- | --- |
| 2026-12-01 | Opus agent (senior payments review) | Ready with changes. We applied all 12 findings. |
| 2026-12-01 | Mark Henson Bautista | Approved |
| 2026-12-01 | Opus agent (code review of PR #372) | Approve with changes. We fixed all 10 findings. |
