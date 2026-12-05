---
title: "Add the cancellation request"
sidebar_label: "API · Cancellation request"
issue: "https://github.com/markmamba/red-cab-api/issues/364"
repos:
  - red-cab-api
status: implemented
phase: 2
context: BKG
related:
  - "docs/30-49-domains/33-bookings/bookings-decisions.md"
  - "docs/30-49-domains/34-payments/payments-decisions.md"
  - "docs/60-69-initiatives/61-2026/implementation-specs/pay/api-360-refunds-and-disputes.md"
---

## TL;DR

- Adds one tourist route that saves a cancellation request on a booking.
- Adds the columns `bookings_orders.cancellation_requested_at` and `bookings_orders.cancellation_request_message`.
- Shows both columns in the tourist and provider booking reads.
- Publishes the event `Bookings::Events::CancellationRequested` after the commit.
- Sets `bookings_orders.cancellation_initiator` to `tourist` when a refund that cancels the booking follows a request.
- Replaces the old fee text in the comments of the cancellation columns.
- Does NOT ship the refund, because the provider refunds in its own Stripe dashboard.
- Does NOT ship any email, any web page or any team route.
- Breaking change: No. The new columns are nullable, and the new route is new.

## Problem

A tourist has no way to ask for a cancellation in Red Cab.

- [Bookings D1 — A tourist asks to cancel with a cancellation request](/docs/30-49-domains/bookings/bookings-decisions/#cancellation-request) rules the request.
  - The tourist sends one request for each booking.
- The tourist routes in `config/routes/tourists_routes.rb` have a booking list and a booking show, and no route to cancel.
- The table `bookings_orders` has no column for a request.
- The comments on `bookings_orders.cancellation_initiator` and on the cancellation columns of the snapshot describe a fee that Red Cab enforces.
  - [Payments D5](/docs/30-49-domains/payments/payments-decisions/#cancellation-policy-owner) says the provider decides the refund, so the comments are wrong.
- The refund code of issue #360 writes `cancellation_initiator: "provider"` for every full refund.
  - It does not read a request, so a refund that follows a request shows the wrong initiator.

Evidence: `db/schema.rb` (table `bookings_orders`), `docs/db/bookings.dbml`, `config/routes/tourists_routes.rb`, `app/domains/bookings/orders/apply_refund_service.rb`, issue #364.

## User stories

- US-1: As a tourist, I want to send a cancellation request, so the provider company knows I want to cancel.
- US-2: As a tourist, I want a clear error when I cannot send a request, so I know the reason.
- US-3: As a provider owner, I want to read the request on the booking, so I can decide the refund.
- US-4: As a team admin, I want the initiator `tourist` after a request, so the refund record is right.

## Words used in this spec

| Word | Meaning |
| --- | --- |
| cancellation request | One message from the tourist to the provider company. It asks for a cancellation and a refund. |
| the model `Bookings::Order` | A booking. It lives in the table `bookings_orders`. |
| `cancellation_requested_at` | The column `bookings_orders.cancellation_requested_at`. It holds the instant when the tourist sent the request, or `null`. |
| `cancellation_request_message` | The column `bookings_orders.cancellation_request_message`. It holds the optional text of the request, or `null`. |
| open request | A request on a booking that has `status: "confirmed"`. |
| closed request | A request on a booking that has `status: "completed"`, `"cancelled"` or `"refunded"`. |
| service started | The instant `bookings_orders.service_starts_at` is now or in the past. |
| the event `Bookings::Events::CancellationRequested` | A past-tense fact that Red Cab publishes after the commit, with the event name `CancellationRequested`. Issue #365 reads it to send emails. |

## Governing docs

| Kind | Document | Why |
| --- | --- | --- |
| Decision | [Bookings D1 — A tourist asks to cancel with a cancellation request](/docs/30-49-domains/bookings/bookings-decisions/#cancellation-request) | The ruling that this spec implements |
| Decision | [Payments D5 — The provider owns the cancellation policy](/docs/30-49-domains/payments/payments-decisions/#cancellation-policy-owner) | The provider decides and refunds in Stripe |
| Decision | Bookings D3 — A request closes with the booking status (new, added with this spec) | Closing rule and initiator rule |
| Schema | `red-cab-api/docs/db/bookings.dbml`, table `bookings_orders` | Column truth |
| Convention | `red-cab-api/app/domains/AGENTS.md` | Nested resource, managers, validators and events |

## Design decisions

| # | Decision | Alternatives considered | Rationale |
| --- | --- | --- | --- |
| 1 | Store the request as two columns on `bookings_orders`. | A new table for requests. | D1 allows one request for each booking. Two columns are enough. |
| 2 | A request has no closed column. It counts as closed when `status` is `completed`, `cancelled` or `refunded`. | A column `cancellation_request_closed_at`. | The booking status already says the fact. A second column could disagree with it. |
| 3 | The route is `POST /tourists/bookings/orders/:booking_id/cancellation_request`. | A custom `cancel` action on the orders controller. | One request for each booking is a singular nested resource. The path follows the route `POST /tourists/bookings/orders/:booking_id/reviews`, which sits in the group `orders`. |
| 4 | The validator gives `validation_error` (422) for a long message, a booking that is not `confirmed`, and a started service. | A new `code:` for each rule. | The web needs no new code. A new code needs lines on the decision page, in the contract test and in the web. |
| 5 | A second request raises `Errors::ConflictError` (409). | A validator error. | A second request is a state conflict, and the rules in `AGENTS.md` name `ConflictError` for it. |
| 6 | A booking of another tourist raises `Errors::NotFoundError` (404). | `ForbiddenError`. | The route does not tell a stranger that the booking exists. |
| 7 | The manager locks the `Bookings::Order` row first. Then the validator and the "no request yet" check read the locked row. | Validate before the lock. One `UPDATE` with `WHERE cancellation_requested_at IS NULL`. | A refund can cancel the booking between a check and a lock. Reading the locked row closes that gap, and two taps at the same time stay safe. A test checks that the lock runs inside a transaction. The threaded test checks only the result, because test threads share one database connection. |
| 8 | The event carries the booking and the request time. It carries no message text. | The event carries the message. | The handler reads the message from the booking, so the event holds no text of the tourist. |
| 9 | The request strips the message, and a blank message becomes `nil`. | Keep the text as sent. | A blank message and no message mean the same, and the column has one empty value. |
| 10 | The serializers add only the two columns. The web reads `status` to know that a request is closed. | A derived word `cancellation_request_state`. | The API does not repeat a fact that `status` holds. |
| 11 | A full refund that cancels a `confirmed` booking sets `cancellation_initiator` to `tourist` when `cancellation_requested_at` is set and is not later than the time the provider made the refund. Otherwise it sets `provider`. A refund of a `completed` booking sets none. `Bookings::Orders::ApplyRefundService` holds the rule once. | Always `provider`. The rule in each Payments caller. Set `tourist` for any request. | Stripe can report a refund late, so a request can be newer than a refund that the provider made first. For the same reason, the rule reads the creation time of the refund, not the event time. One home stops two copies from drifting apart. |
| 12 | A booking with `service_starts_at: null` cannot take a request. | Allow the request. | A guard blocks when it cannot decide. The check constraint `bookings_orders_hold_columns_together` keeps the column filled, so this rule is a guard only. |
| 13 | The create action returns the booking through `Bookings::Orders::TouristsShowManager`. | Return the order with no review state. | The tourist booking detail serializer needs `review_eligibility`, and the show manager builds it. |
| 14 | The message is a one-way reason. The provider reads it on the booking, and no reply exists in Red Cab. The provider answers through support. | A reply thread on the request. Screening the message through support. | [Bookings D3 — A cancellation request closes with the booking status](/docs/30-49-domains/bookings/bookings-decisions/#cancellation-request-closing) states this exception to [Bookings D2 — Red Cab support is the only message channel](/docs/30-49-domains/bookings/bookings-decisions/#support-channel). |
| 15 | No team read changes. The only team booking serializer is `Bookings::TeamDisputedOrderBaseSerializer`, which lists disputes. | Add the columns to the dispute list. | The dispute list is not a booking read. The team pages of `red-cab-web` issue #229 and the support thread of issue #361 add the team view. |

## API contract

| Method | Path | Auth | Request body | Response | Notes |
| --- | --- | --- | --- | --- | --- |
| POST | `/tourists/bookings/orders/:booking_id/cancellation_request` | Tourist session | `{ "message": "text" }` (optional) | `201` and the tourist booking detail | `:booking_id` is the booking `uuid` |

The request carries no price and no refund amount.

### Errors

| Case | Error | Status |
| --- | --- | --- |
| The tourist has no profile, or the booking belongs to another tourist | `Errors::NotFoundError` | 404 |
| The booking has a status other than `confirmed` | `Errors::ValidationError` | 422 |
| `service_starts_at` is `null`, now or in the past | `Errors::ValidationError` | 422 |
| The message has more than 500 characters | `Errors::ValidationError` | 422 |
| The booking already has a request | `Errors::ConflictError` | 409 |

### Files to create or modify (API)

- `db/migrate/{timestamp}_add_cancellation_request_to_bookings_orders.rb`
- `db/schema.rb`
- `docs/db/bookings.dbml`
- `config/routes/tourists_routes.rb`
- `app/controllers/tourists/bookings/orders/cancellation_requests_controller.rb`
- `app/domains/bookings/orders/cancellation_requests/tourists_create_request.rb`
- `app/domains/bookings/orders/cancellation_requests/tourists_create_validator.rb`
- `app/domains/bookings/orders/cancellation_requests/tourists_create_manager.rb`
- `app/domains/bookings/events/cancellation_requested.rb`
- `app/domains/bookings/tourists_booking_list_serializer.rb`
- `app/domains/bookings/providers_booking_list_serializer.rb`
- `app/domains/bookings/orders/apply_refund_service.rb`
- `app/domains/payments/provider_events/handlers/refund_succeeded_manager.rb`
- `app/domains/payments/provider_events/handlers/dispute_closed_manager.rb`
- `app/domains/payments/refunds/import_manager.rb`
- `app/domains/payments/adapters/stripe_provider.rb`
- `app/domains/payments/adapters/fake_provider.rb`
- `test/domains/payments/adapters/stripe_provider_refund_test.rb`
- `test/domains/payments/refunds/import_manager_test.rb`
- `test/integration/shared/payments/stripe_refund_event_flow_test.rb`
- `test/domains/bookings/orders/cancellation_requests/`
- `test/domains/payments/provider_events/handlers/provider_refund_events_test.rb`
- `test/domains/bookings/orders/complete_manager_refund_race_test.rb`
- `sorbet/rbi/dsl/bookings/order.rbi` and the two path helper files in `sorbet/rbi/dsl/`
- `test/controllers/tourists/bookings/orders/cancellation_requests_controller_test.rb`
- `test/shared/errors/error_code_contract_test.rb` (no new code, so no change expected)

### Migration

The migration adds two columns and one check constraint.

```ruby
add_column(:bookings_orders, :cancellation_requested_at, :timestamptz)
add_column(:bookings_orders, :cancellation_request_message, :text)
add_check_constraint(
  :bookings_orders,
  'cancellation_request_message IS NULL OR cancellation_requested_at IS NOT NULL',
  name: 'bookings_orders_request_message_needs_date'
)
```

- The migration also changes the comments of four columns on `bookings_orders`.
  - The columns are `cancellation_initiator`, `cancellation_reason`, `cancellation_fee_percentage` and `cancellation_free_cutoff_hours`.
  - It also changes the last two comments on `bookings_checkout_sessions`, because they carry the same fee text.
  - The new comments say that the provider decides the refund and that Red Cab keeps no fee ([Payments D5](/docs/30-49-domains/payments/payments-decisions/#cancellation-policy-owner)).
- The migration of the comments uses `change_column_comment`, and it does not touch any value.

### Validator rules

`Bookings::Orders::CancellationRequests::TouristsCreateValidator` holds these four rules.

| Rule | Message |
| --- | --- |
| The message has at most 500 characters. | `Please write a message of 500 characters or less.` |
| `status` is `confirmed`. | `You can only ask to cancel a booking that is confirmed. This booking is not confirmed, so please contact support.` |
| `service_starts_at` is set. | `You cannot ask to cancel this booking here, because it has no service time. Please contact support.` |
| `service_starts_at` is in the future. | `The service has already started. Please contact support.` |

The manager raises `ConflictError` for a second request, and the validator reads the same locked row.

### Manager steps

1. Find the booking with `uuid` and `tourists_profile_id`, and raise `NotFoundError` when it is missing.
2. Start a transaction and lock the booking with `lock!`.
3. Raise `ConflictError` when `cancellation_requested_at` is already set on the locked row.
4. Run the validator on the locked row, and raise `ValidationError` when it fails.
5. Save `cancellation_requested_at: Time.current` and the message.
6. After the commit, publish `Bookings::Events::CancellationRequested`.
7. Return the booking from `Bookings::Orders::TouristsShowManager`.

Message of the conflict: `You already sent a cancellation request for this booking. Please wait for the provider to decide. If you need help, contact support.`

### Refund callers

`Bookings::Orders::ApplyRefundService` holds the initiator rule once.

- The keyword `cancellation_initiator` becomes `provider_refund_made_at`, the time when the provider made the refund in Stripe, or `nil`.
- When the refund cancels a `confirmed` booking, the service writes one of these values.
  - `tourist` when `cancellation_requested_at` is set and is not later than `provider_refund_made_at`.
  - `provider` when no earlier request exists.
  - `nil` when `provider_refund_made_at` is `nil`.
- A refund of a `completed` booking writes no initiator.
- The Stripe adapter puts the creation time of the refund into `event_data['refund_created_at']`.
- `Payments::ProviderEvents::Handlers::RefundSucceededManager` passes that time.
  - An event that was stored before this change has no such key, so the manager passes the event time.
- `Payments::Refunds::ImportManager` passes the creation time of the refund.
  - It imports the oldest refund first, so the refund that makes the total full gives `cancelled_at`.
- `Payments::ProviderEvents::Handlers::DisputeClosedManager` passes `nil`, because a lost dispute has no initiator.
- The caller has already locked the booking, so the service reads a stable row.

## Data / domain touchpoints

- Bounded context: Bookings, and the refund callers are in Payments.
- Transaction boundary: the manager owns one transaction with the row lock and the save.
- Snapshots: the request does not touch any snapshot column.
- Events: `Bookings::Events::CancellationRequested` goes out after the commit.
  - No handler is registered in `Shared::DomainEvents::Publisher::HANDLERS`, so publishing does nothing until issue #365 adds one.

## Out of scope

- The refund, because the provider refunds in its own Stripe dashboard.
- Any email, because issue #365 sends them.
- Any web screen, because `red-cab-web` issue #228 builds them.
- A decline or approve step for the provider.
- A provider cancellation.
- The support thread, because issue #361 adds it.
- A change that lets the tourist edit or withdraw a request.
- A change to the team booking reads.

## Tasks

### API

- [ ] Add the migration, the model change, `db/schema.rb` and `docs/db/bookings.dbml`.
- [ ] Add the route, the controller, the request, the validator and the manager.
- [ ] Add the event class.
- [ ] Add the two columns to the tourist and provider booking list serializers.
- [ ] Change `ApplyRefundService` and its three callers.
- [ ] Add tests for each validator rule, a second request, a started service, the row lock, the event and the serializers.
- [ ] Add tests that a refund after a request writes `tourist`, and a refund with no request writes `provider`.

### Docs

- [ ] Add Bookings D3 to `bookings-decisions.md`.
- [x] Set spec `status: implemented` after merge.

## Acceptance criteria

- [ ] A tourist sends one request for a `confirmed` booking before the service starts.
- [ ] A second request gets a `409` with a clear message.
- [ ] A request for a started, completed, cancelled or refunded booking gets a `422` with a clear message.
- [ ] A message of more than 500 characters gets a `422`.
- [ ] A booking of another tourist gets a `404`.
- [ ] The tourist and provider booking reads show the two columns.
- [ ] The event is published once, after the commit.
- [ ] A full refund after a request writes `cancellation_initiator: "tourist"`.
- [ ] A full refund that happened before the request writes `cancellation_initiator: "provider"`, also when its event comes late.
- [ ] A full refund of a `completed` booking writes no initiator.
- [ ] No price or refund amount comes from the client.

## Verification

```bash
# API (from red-cab-api/)
PGGSSENCMODE=disable bin/rails test
bundle exec srb tc
bundle exec rubocop
bundle exec brakeman
```

## Review record

| Date | Reviewer | Outcome |
| --- | --- | --- |
| | | |
