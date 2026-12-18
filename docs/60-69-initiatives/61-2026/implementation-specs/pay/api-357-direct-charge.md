---
title: "Take the tourist payment as a direct charge"
sidebar_label: "API · Direct charge"
issue: "https://github.com/markmamba/red-cab-api/issues/357"
repos:
  - red-cab-api
status: approved
phase: 2
context: PAY
related:
  - "docs/30-49-domains/34-payments/payments-decisions.md"
  - "docs/60-69-initiatives/61-2026/implementation-specs/pay/api-356-stripe-adapter.md"
---

## TL;DR

- Ships `StripeProvider#initiate_payment`, which creates a Stripe Checkout Session on the connected account of the provider company.
- Ships the mapping of two Stripe events to the canonical events `payment_succeeded` and `payment_failed`.
- Removes `commission_amount_jpy` from the adapter contract, `FakeProvider` and `TouristsCreateManager`.
- Adds the keyword `description` to `initiate_payment`.
- Removes the "instructed platform fee" rule of the reconciliation validator.
- Changes the comments of the table `payments_charges` to describe a direct charge.
- Does NOT ship a refund, a dispute, the removal of payouts or any web page.
- Breaking change: Yes for the adapter contract, and no provider company takes a real payment yet.

## Problem

The payment code still follows the old platform fee model.

- `Payments::Adapters::Adapter#initiate_payment` carries `commission_amount_jpy`, and `StripeProvider#initiate_payment` raises `Errors::UnimplementedError`.
- `Payments::ProviderEvents::Handlers::PaymentSucceededManager` reads `commission_amount_jpy` and `amount_jpy` from `raw_payload`, which is the shape of the fake provider.
- `Payments::Charges::SnapshotReconciliationValidator` needs an "instructed platform fee" that equals the commission of the checkout session.
- The comments of `payments_charges` say that the money lands on the platform account.

Under [Payments D1](/docs/30-49-domains/payments/payments-decisions/#provider-is-seller) the money lands on the Stripe account of the provider company.
Under [Payments D3](/docs/30-49-domains/payments/payments-decisions/#commission-monthly-bill) a payment carries no fee.

Evidence: `app/domains/payments/charges/tourists_create_manager.rb:248-256`, `app/domains/payments/provider_events/handlers/payment_succeeded_manager.rb:113-118`, `app/domains/payments/charges/snapshot_reconciliation_validator.rb:57-68`, issue #357.

## User stories

- US-1: As a tourist, I want to pay on a Stripe page, so my card number never reaches Red Cab.
- US-2: As a provider Owner, I want the payment on my Stripe account, so I am the seller.
- US-3: As a tourist, I want my tour name on the page, so I know what I pay for.
- US-4: As a team admin, I want an unpaid payment page to close the charge, so no charge stays pending.

## Words used in this spec

| Word | Meaning |
| --- | --- |
| direct charge | A card payment that Stripe creates on the connected account of the provider company. |
| Checkout Session | A Stripe object for one hosted payment page. Its id starts with `cs_`. |
| hosted payment page | The Stripe page where the tourist enters the card. Red Cab never sees the card number. |
| application fee | An amount that Stripe moves from a payment to the platform. Red Cab does not use it. |
| `Payments::Charge` | The row that records one payment attempt for one `Bookings::CheckoutSession`. |
| `Payments::Adapters::PaymentHandoff` | The adapter answer that holds the page address, the `provider_ref` and the end time. |
| connected account | The Stripe account of one provider company. The id starts with `acct_`. |

## Governing docs

Read these before design, and do not invent behavior that contradicts them.

| ID | Document | Why |
| --- | --- | --- |
| Payments D1 | [The provider is the seller](/docs/30-49-domains/payments/payments-decisions/#provider-is-seller) | The tourist pays the Stripe account of the provider company. |
| Payments D3 | [Red Cab bills the commission to the provider each month](/docs/30-49-domains/payments/payments-decisions/#commission-monthly-bill) | A payment carries no application fee. |
| Catalog D27 | [Payments setup and unpaid bills hide a listing](/docs/30-49-domains/catalog/catalog-decisions/#payments-discoverable-tests) | A company needs a `verified` Stripe account before a tourist can pay. |
| Spec api-356 | [Stripe adapter](./api-356-stripe-adapter.md) | The adapter, the two webhook secrets and the rule for the endpoint kind. |
| Issue | [red-cab-api#357](https://github.com/markmamba/red-cab-api/issues/357) | The tasks and acceptance criteria. |

## What the code and the gem show

| Finding | Result |
| --- | --- |
| Gem calls | The gem `stripe` 21.1.0 has `client.v1.checkout.sessions.create`, `retrieve` and `expire`. |
| Card only | The gem has `allowed_payment_method_types` and has no `payment_method_types`. The sandbox run confirms the name. |
| Fee field | The create params have `payment_intent_data.application_fee_amount`. This spec never sets it. |
| Session lifetime | Stripe sets a minimum of 30 minutes. `Bookings::CheckoutSession::HOLD_DURATION` is 15 minutes. |
| PaymentIntent | The sandbox spike showed that the PaymentIntent exists after the tourist pays. So the session id is the only id that is known at creation. |
| Retry | A repeat call with the same idempotency key needs the same parameters, and `expires_at` changes on each call. So the manager reads the open session with `lookup_payment_handoff` and does not call `initiate_payment` again. [Payments D21](/docs/30-49-domains/payments/payments-decisions/#payment-retry-same-parameters) replaced this rule: the manager now sends a fixed `expires_at`. |

## What the sandbox run showed

The principal developer ran the payment on 2026-11-29 in the sandbox "RedCab Marketplace sandbox".

- The connected account was `acct_1Ugxbc7iN0lN0SqU`.

| Finding | Result |
| --- | --- |
| Request | Stripe accepted every field, including `allowed_payment_method_types: ["card"]` and the 30-minute `expires_at`. |
| Direct charge | The PaymentIntent has `application_fee_amount` empty, and it has no `transfer_data` and no `on_behalf_of`. |
| Money | The connected account got 9,604 yen pending, which is 10,000 yen minus the card fee and its tax. The platform balance did not change. |
| Metadata | The session and the PaymentIntent carry `checkout_session_uuid`. |
| Paid event | `checkout.session.completed` reached the app, passed the signature check and gave `payment_succeeded` with the session id, the PaymentIntent id and 10,000 yen. |
| Expired event | `sessions.expire` made `checkout.session.expired`, which gave `payment_failed`. After that, the lookup returned `nil`. The code now raises `session_expired` for a closed session, and only unit tests cover it. |
| Repeat call | A second lookup of an open session returned the same page address. |

## Design decisions

| # | Decision | Alternatives considered | Rationale |
| --- | --- | --- | --- |
| 1 | `TouristsCreateManager` reads `payments_provider_merchant_accounts.provider_ref` of the company and passes it as `merchant_reference`. | The adapter reads the row. A new argument. | The adapter layer reads no database row, and `FakeProvider` keeps `merchant_reference` as an opaque text. |
| 2 | `initiate_payment` gets the keyword `description`. The manager passes `bookings_checkout_sessions.package_name_snapshot`. | A generic name from the reference. | The tourist and the receipt show the tour name. A meaningless code can cause a bank dispute. |
| 3 | The adapter maps `checkout.session.expired` to `payment_failed`. | Do nothing. | `PaymentFailedManager` closes the charge and releases the hold, so no charge stays pending. |
| 4 | `payments_charges.provider_ref` is the Checkout Session id. `capture_ref` is the PaymentIntent id. | The PaymentIntent id. | The session id is the only id that exists when the manager saves the charge. |
| 5 | The payment carries no fee. Remove `commission_amount_jpy` from the adapter, `FakeProvider` and the manager call. Keep the snapshot columns and `assert_snapshot_amounts!`. | Keep the argument and ignore it. | A dead argument misleads a reader, and the monthly bill reads the snapshot columns. |
| 6 | Card only: `allowed_payment_method_types: ["card"]`. | All methods that Stripe offers. | `StripeProvider#capabilities` declares the rail `card`. |
| 7 | The session lifetime is 30 minutes, the Stripe minimum. | Expire the session when the hold ends. | A session that ends with the hold needs a new adapter method and a new job. The Payments open question covers the gap. |
| 8 | The echo amount comes from `event_data['amount_jpy']`. | Keep `raw_payload`. | `raw_payload` is the shape of one provider. `event_data` is the canonical shape. |
| 9 | Remove the rule "instructed platform fee matches the commission" from `SnapshotReconciliationValidator`. | Check that the fee is zero. | The adapter never sets a fee, so Stripe has no fee to report on the session. |
| 10 | `lookup_payment_handoff` gets the keyword `merchant_reference`. `StripeProvider` reads the Checkout Session on the connected account and returns the page while the session is `open`. | Send a fixed `expires_at` so a repeat call has the same parameters. Send no `expires_at`. | A fixed expiry is a made-up sum, and no expiry keeps the page open for 24 hours. |
| 11 | A session that is not open raises a `ProviderRequestError` with the reason `session_expired` or `payment_in_progress`. The manager answers "This payment page has ended. Please choose your tour time again." or a conflict "We are confirming your payment." | Return `nil` and call `initiate_payment` again. | A second call with the same key fails with an idempotency error, and the tourist would read a wrong message. |
| 12 | `TouristsCreateManager` reads the payment page for a repeated request after its transaction ends. | Read it inside the transaction. | The transaction holds a lock on the checkout session, and a network call must not run under that lock. |
| 13 | The adapter puts `account_ref` in `event_data`. `PaymentSucceededManager` and `PaymentFailedManager` check it with `EventAccountValidator` against the merchant account of the company. | Trust the session id alone. | A payment event must come from the account that sells the checkout session. |
| 14 | The reconciliation validator rejects an event with no provider amount. | Accept a missing amount. | A guard blocks, and it never passes in silence. |
| 15 | A repeated idempotency key with other parameters gives the reason `payment_preparing`. The manager first reads the pending charge, and it returns the page of the request that won. If no charge exists, it answers a conflict "Your payment page is being prepared. Please wait a moment and try again." | A stable `expires_at`, the hold end plus 30 minutes. | A stable expiry makes a tourist able to pay 30 minutes after the seat hold ended. A short wait is the smaller cost. [Payments D21](/docs/30-49-domains/payments/payments-decisions/#payment-retry-same-parameters) replaced this decision. A stable expiry is now the rule, and [Payments D22](/docs/30-49-domains/payments/payments-decisions/#late-and-double-payment) ends the page at the hold end. |
| 16 | A Stripe event must name its account, and `EventAccountValidator` rejects a Stripe event with no `account_ref`. | Skip the check when the name is missing. | The check must not depend on the adapter. |
| 17 | `PaymentFailedManager` ignores an event for a page with no charge. | Raise an error. | A page can end with no charge row, no money moved, and a failed event only adds noise. |
| 18 | `StripeProvider#initiate_payment` refuses a currency that is not JPY, and an unknown session status in the lookup raises. | Trust the caller. | Stripe reads `unit_amount` in the smallest currency unit, and an unknown status must not start a second payment. |

## API contract

The existing routes stay as they are, and the second route receives the Stripe events.

| Method | Path | Auth | Request body | Response | Notes |
| --- | --- | --- | --- | --- | --- |
| POST | `/tourists/bookings/checkout_sessions/:checkout_session_id/payment_attempts` | Tourist session | `return_url` | The handoff | Unchanged. The request carries no amount. |
| POST | `/shared/payments/provider_events/stripe` | Stripe signature | The raw Stripe event | `202` with `{ "received": true }` | Two new event types on the Connect endpoint. |

### The payment request

`initiate_payment` makes one Stripe call with these options.

- The call is `POST /v1/checkout/sessions` through `client.v1.checkout.sessions.create`.
- The options are `stripe_account` (the id `acct_...` from `merchant_reference`) and `idempotency_key` (`payment:<checkout session uuid>`).

| Field | Value |
| --- | --- |
| `mode` | `payment` |
| `allowed_payment_method_types` | `["card"]` |
| `line_items[0].quantity` | `1` |
| `line_items[0].price_data.currency` | `jpy` |
| `line_items[0].price_data.unit_amount` | `amount_jpy`, whole yen |
| `line_items[0].price_data.product_data.name` | `description` |
| `client_reference_id` | `payment_reference`, the checkout session uuid |
| `metadata.checkout_session_uuid` | `payment_reference` |
| `payment_intent_data.metadata.checkout_session_uuid` | `payment_reference` |
| `success_url` and `cancel_url` | `return_url` |
| `expires_at` | The hold end plus 33 minutes, as a Unix time ([Payments D21](/docs/30-49-domains/payments/payments-decisions/#payment-retry-same-parameters)) |

- The request has no `application_fee_amount`.
- The answer becomes a `PaymentHandoff`.
  - `kind` is `redirect`, and `url` is the page address of the session.
  - `provider_ref` is the session id, and `expires_at` is the end time of the session.

### The webhook events

`verify_and_normalize_event` uses the steps of spec api-356.

- A Checkout event needs the Connect endpoint and the field `account`.

| Stripe event | Canonical event | Fields |
| --- | --- | --- |
| `checkout.session.completed` with `payment_status: paid` | `payment_succeeded` | `operation_ref` is the session id. `capture_ref` is the PaymentIntent id. `amount_jpy` is `amount_total`. `account_ref` is the connected account. |
| `checkout.session.completed` with another `payment_status` | Unused event | Cards pay at once, so this does not happen. |
| `checkout.session.expired` | `payment_failed` | `operation_ref` is the session id. `account_ref` is the connected account. |

- `event_ref` is the Stripe event id.
- `occurred_at` is the Stripe `created` time.
- A Checkout event needs no fresh read, because the event holds the full session.

### Files to create or modify (API)

- `app/domains/payments/adapters/adapter.rb`: remove `commission_amount_jpy`, add `description`, and add `merchant_reference` to `lookup_payment_handoff`.
- `app/domains/payments/adapters/fake_provider.rb`: the same change, and the new `lookup_payment_handoff` signature.
- `app/controllers/shared/payments/fake_provider/hosted_pages_controller.rb`: remove the commission line, show the description.
- `app/domains/payments/adapters/stripe_provider.rb`: `initiate_payment` and the two event mappings.
- `app/domains/payments/charges/snapshot_reconciliation_validator.rb`: remove the fee rule and its argument, and reject a missing amount.
- `app/domains/payments/charges/event_account_validator.rb`: new validator for the account of an event.
- `app/domains/payments/adapters/provider_request_error.rb`: the reasons `session_expired` and `payment_in_progress`.
- `app/domains/payments/provider_events/handlers/payment_failed_manager.rb`: check the account of the event.
- `app/domains/payments/provider_events/handlers/payment_succeeded_manager.rb`: read `event_data['amount_jpy']`, and check the account of the event.
- `app/domains/payments/charges/tourists_create_manager.rb`: pass `merchant_reference` and `description`, no commission, and `merchant_reference` to the lookup.
  - It also maps `ProviderRequestError` to `Errors::*`.
- `db/migrate/`: one migration that changes the comments of `payments_charges`.
- `db/schema.rb`, `docs/db/payments.dbml`, `docs/db/redcab.dbml`: match the migration.
- `test/`: the adapter tests, and the updates to the tests that name the commission.
- `test/fixtures/files/stripe/`: `checkout_session_completed.json` and `checkout_session_expired.json`, two real events from the sandbox.

## Data / domain touchpoints

- Bounded context: PAY, with one read of `Bookings::CheckoutSession`.
- Transaction boundaries: `TouristsCreateManager` calls Stripe before its transaction, and the transaction saves the `Payments::Charge`.
  - The adapter never opens a transaction.
- Snapshots: the manager reads `gross_amount_jpy` and checks the sum.
  - No code writes a snapshot.
- Order of events: a `checkout.session.completed` event cannot arrive before the charge row exists.
  - The page address reaches the tourist only after the transaction commits.

## Out of scope

- A refund, a dispute and the refund state of a booking.
- A payment that succeeds after the hold ended.
  - The Payments open questions list it.
- Removing `Payments::PayoutQueueEntries` and `release_settlement`.
- The Latin statement name of a provider.
- Any web change.

## Tasks

### API

- [ ] Change the adapter contract, `FakeProvider` and the hosted page.
- [ ] Add `StripeProvider#initiate_payment`.
- [ ] Map `checkout.session.completed` and `checkout.session.expired`.
- [ ] Change `SnapshotReconciliationValidator` and `PaymentSucceededManager`.
- [ ] Change `TouristsCreateManager`.
- [ ] Write the migration, and update `db/schema.rb` and both DBML files.
- [ ] Add the tests, and update the tests that name the commission.
- [ ] Run the sandbox payment and save real events as fixtures.

### Docs

- [ ] Set this spec to `status: implemented` after the merge.

## Acceptance criteria

- [ ] A tourist pays a sandbox booking on a hosted Stripe page, and the money lands on the connected account (US-1, US-2).
- [ ] Red Cab takes no application fee, and the request has no `application_fee_amount` (US-2).
- [ ] The page and the receipt show the package name (US-3).
- [ ] A pending `Payments::Charge` becomes `succeeded` after the webhook, and the checkout session becomes a booking.
- [ ] A repeated request for the same checkout session returns the same payment page.
- [ ] A session that nobody pays closes the charge as `failed` and releases the hold (US-4).
- [ ] The client sends no amount.
- [ ] `fake_provider` follows the new contract, and the existing flow tests pass.

## Verification

```bash
# API (from red-cab-api/)
PGGSSENCMODE=disable bin/rails test
bundle exec srb tc
bundle exec rubocop
bundle exec brakeman
```

- `srb tc` reports 22 errors on `main`.
  - The branch must report the same number.
- The test `TouristsCreateManagerConcurrencyTest` is flaky on `main`.

## Open questions

These items are proposed, not agreed, and no page may treat them as rules.

| Question | Proposed default | Blocks |
| --- | --- | --- |
| What happens to a payment that succeeds between minute 15 and minute 30, after the hold ended? | Red Cab refunds it at once. See the Payments open questions. | The edge case only |
| Which Latin statement name does a provider use? | Onboarding asks for it. | Launch |
| What does the page show for a payment under the Stripe minimum of 50 yen? | A tour costs far more, so the case does not occur. | None |

## Review record

| Date | Reviewer | Outcome |
| --- | --- | --- |
| 2026-11-29 | Mark Henson Bautista | Approved |
