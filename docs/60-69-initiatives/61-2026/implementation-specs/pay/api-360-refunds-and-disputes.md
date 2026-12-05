---
title: "Record refunds and disputes from Stripe events"
sidebar_label: "API · Refunds and disputes"
issue: "https://github.com/markmamba/red-cab-api/issues/360"
repos:
  - red-cab-api
status: draft
phase: 2
context: PAY
related:
  - "docs/30-49-domains/34-payments/payments-decisions.md"
  - "docs/60-69-initiatives/61-2026/implementation-specs/pay/api-362-monthly-commission-bill.md"
---

## TL;DR

- Reads five Stripe events: `refund.created`, `refund.updated`, `refund.failed`, `charge.dispute.created` and `charge.dispute.closed`.
- Creates a `Payments::Refund` row from a refund event, when no row exists.
- Moves the booking after a full refund.
  - A `confirmed` booking becomes `cancelled`, and the seat comes free.
  - A `completed` booking becomes `refunded`.
  - A part refund changes nothing on the booking.
- Adds the column `bookings_orders.is_disputed`.
  - An open dispute sets it, and the monthly bill skips that booking.
- Counts a lost dispute like a refund of the lost amount.
- Replays a failed refund or dispute event with a new sweep, because Stripe does not send it again.
- Adds a one-time task that imports the refunds that the provider made before this release.
- Adds two team read routes: the refund log and the open disputes.
- Does NOT ship a refund that Red Cab starts.
- Does NOT ship any email, any web page or any alert.
- Breaking change: No. No existing route changes.
- Deploy order: issue #369 registers the five events on the Connect endpoint first.
  - The rollout section gives the steps.

## Problem

Red Cab does not learn about a refund that the provider makes in Stripe.

- [Payments D5](/docs/30-49-domains/payments/payments-decisions/#cancellation-policy-owner) says the provider runs every refund in its own Stripe dashboard.
- [Payments D4](/docs/30-49-domains/payments/payments-decisions/#commission-base) says a refund lowers the commission.
- [Payments D12](/docs/30-49-domains/payments/payments-decisions/#dispute-holds-commission) says an open bank dispute holds the commission of its booking.
- The handler `Payments::ProviderEvents::Handlers::RefundSucceededManager` only finishes a refund row that already exists.
  - A provider refund has no row, so the event ends `failed`.
- `Payments::Adapters::StripeProvider` maps no refund event and no dispute event.
  - It raises `UnusedEventError` for each of them.
- The monthly bill reads only `payments_refunds` rows with `status: "succeeded"` and a `bookings_order_id`.
  - So the bill charges a full commission on a booking that the provider refunded.
- `Bookings::Orders::TransitionMap` keeps `confirmed` to `cancelled` and `completed` to `refunded` switched off.
  - So no booking ends after a refund, and the seat stays held.
- `Payments::ProviderEvents::ProcessManager` runs only an event with `status: "pending"`.
  - Stripe does not send an event again after a `2xx` answer.
  - So an event that ends `failed` is lost today, unless a person replays it.

Evidence: `app/domains/payments/provider_events/handlers/refund_succeeded_manager.rb`, `app/domains/payments/provider_events/process_manager.rb`, `app/domains/payments/provider_events/handler_registry.rb`, `app/domains/bookings/orders/transition_map.rb`, issue #360.

## User stories

- US-1: As a provider Owner, I want refunds to lower my commission, so I pay on money I keep.
- US-2: As a tourist, I want a fully refunded booking to show as cancelled, so I know it is over.
- US-3: As a provider Owner, I want a refunded seat to come free, so another tourist can book it.
- US-4: As a provider Owner, I want disputed bookings held back, so I do not pay on lost money.
- US-5: As a team admin, I want to read refunds and open disputes, so I can follow the money.
- US-6: As a team admin, I want the refunds from before this release recorded, so the first bill is right.

## Words used in this spec

| Word | Meaning |
| --- | --- |
| refund event | A Stripe event about one refund. This spec reads `refund.created`, `refund.updated` and `refund.failed`. |
| dispute | A request from the bank of the tourist to take back a card payment. It is also called a chargeback. |
| dispute event | A Stripe event about one dispute. This spec reads `charge.dispute.created` and `charge.dispute.closed`. |
| Connect endpoint | The Stripe webhook endpoint for events of connected accounts. Each event has the field `account`. |
| connected account | The Stripe account of one `Providers::Company`. Its id starts with `acct_`. |
| `capture_ref` | The id of the Stripe PaymentIntent (`pi_...`). `payments_charges.provider_payload` holds it under the key `capture_ref`. |
| `checkout_session_ref` | The `uuid` of a `Bookings::CheckoutSession`. Red Cab writes it into the metadata of each PaymentIntent that it creates. |
| `Payments::Refund` | The model of one refund row in `payments_refunds`. |
| full refund | The succeeded refunds of one `Bookings::Order` add up to `bookings_orders.gross_amount_jpy`. |
| part refund | The succeeded refunds add up to less than `bookings_orders.gross_amount_jpy`. |
| `OrderingGuard` | The class `Payments::ProviderEvents::OrderingGuard`. It ignores an event older than the newest event that a row applied. |
| canonical event | A row of `payments_provider_events`. The adapter makes it from one Stripe event, in one shape for every provider. |
| lost dispute | A dispute that the bank decides for the tourist. The provider loses the money. |
| replay | The class `Payments::ProviderEvents::ReplayFailedManager` sets a `failed` event back to `pending` and queues it again. |

## Governing docs

| Kind | Document | Why |
| --- | --- | --- |
| Decision | [Payments D4 — The commission base is the delivered booking minus refunds](/docs/30-49-domains/payments/payments-decisions/#commission-base) | A refund lowers the commission. |
| Decision | [Payments D5 — The provider owns the cancellation policy](/docs/30-49-domains/payments/payments-decisions/#cancellation-policy-owner) | The provider makes every refund, and Red Cab only records it. |
| Decision | [Payments D12 — A bank dispute holds the commission of the booking](/docs/30-49-domains/payments/payments-decisions/#dispute-holds-commission) | An open dispute keeps a booking out of the bill. |
| Open question | [Payments open questions](/docs/30-49-domains/payments/payments-decisions/#open-forks) | A lost dispute counts like a full refund. The default is yes. |
| Decision | [Bookings decisions](/docs/30-49-domains/bookings/bookings-decisions/) | The booking states and the open question about a full refund. |
| Spec | [api-362 — Build the monthly commission bill](/docs/60-69-initiatives/61-2026/implementation-specs/pay/api-362-monthly-commission-bill/) | The bill reads the refund rows that this spec writes. |
| Schema | `red-cab-api/docs/db/payments.dbml` and `red-cab-api/docs/db/bookings.dbml` | Column truth. |
| Convention | `red-cab-api/app/domains/AGENTS.md` | Class patterns, and the rule for a service that crosses a domain. |

## Design decisions

### Events and adapter

| # | Decision | Alternatives considered | Rationale |
| --- | --- | --- | --- |
| 1 | The adapter reads `refund.created`, `refund.updated`, `refund.failed`, `charge.dispute.created` and `charge.dispute.closed`. | Read the charge events `charge.refunded` and `charge.refund.updated`. Read all seven events. | The refund event carries one refund with its own id. The charge event carries only a total. The other events repeat the same facts. The principal developer chose refund and dispute events on 2026-12-05. The review added `refund.failed`. |
| 2 | A refund event with the Stripe `status` `succeeded` gives the canonical event `refund_succeeded`. The status `failed` or `canceled`, and the event `refund.failed`, give `refund_failed`. Any other status raises `UnusedEventError`. | Create a `pending` row and wait. | A card refund in yen is final when Stripe says `succeeded`. A refund can also move from `succeeded` to `failed`, so Red Cab must read that change. |
| 3 | `operation_ref` is the Stripe refund id `re_...` or the dispute id `dp_...`. The event data holds `account_ref`, `capture_ref`, `checkout_session_ref`, `amount_jpy` and `currency`. | Use the charge id as the reference. | The refund id is unique, and the table has a unique index on `(payment_provider, provider_ref)`. A repeated event then finds the same row. |
| 4 | For each refund and dispute event, the adapter reads the PaymentIntent with the `Stripe-Account` header. It copies `metadata.checkout_session_uuid` into `checkout_session_ref`. A failed Stripe call raises, so Stripe sends the event again. | Read nothing, and fail on every unknown payment. | A Standard account can hold payments that did not come from Red Cab. The metadata tells a payment of Red Cab from any other payment. |
| 5 | A refund or dispute with a currency other than yen, or with no PaymentIntent, raises `UnusedEventError`. A used event with an empty `account`, no amount or no id raises `InvalidEventPayloadError`. | Raise an error for a currency other than yen. | Red Cab sells in yen with a PaymentIntent only, so such a payment is not a payment of Red Cab. A Standard account can hold it. An error would make Stripe send the event again for days, and Stripe can disable the endpoint. |
| 6 | The canonical types `dispute_opened` and `dispute_closed` join `CapabilityValues::CANONICAL_EVENT_TYPES`. `FakeProvider` maps the same events and carries the same event data. | Add the types in the adapters only. | `FakeProvider` rejects a type that is not in the list. |

### The handler path

| # | Decision | Alternatives considered | Rationale |
| --- | --- | --- | --- |
| 7 | `RefundSucceededManager` takes four steps in this order. | Create the row first. | Each step names one fact, so a reader can follow the rule. |
| 7a | Step 1: it looks for a refund row with the same `provider_ref`. A row exists for a reversal that Red Cab started, and the existing finish path handles it. | | The reversal flow of `Payments::Charges::ReverseService` stays as it is. |
| 7b | Step 2: it finds the `Payments::Charge` by `capture_ref`. With no charge and a blank `checkout_session_ref`, the payment is not from Red Cab, and the handler returns `:ignored`. | Raise for every unknown payment. | A raise would retry five times and send a false alarm to Sentry. |
| 7c | With no charge and a `checkout_session_ref`, the event `payment_succeeded` is not processed yet, so the handler raises. The replay sweep tries again. | Write the row without a charge. | A refund row needs a charge. |
| 7d | Step 3: it checks the account with `Payments::Charges::EventAccountValidator`. | Skip the check. | The check blocks an event from another account. |
| 7e | Step 4: with a charge that has no `bookings_order_id`, the handler raises, because the booking is not created yet. It writes no row with an empty `bookings_order_id`. | Write a row with no booking. | `MaterializeOrderManager` reads such a row as a reversal. It would then never create the booking, and a second refund would break the unique index on reversals. |
| 8 | A failed handler leaves the event `failed`. A new sweep replays it. | Wait for Stripe to send the event again. | `ProcessManager` runs only a `pending` event, and Stripe does not send again after `2xx`. |
| 9 | The sweep is `Payments::ProviderEvents::ReplayFailedSweepManager`, with a job `ReplayFailedSweepJob`. It replays a `failed` event of the types `refund_succeeded`, `refund_failed`, `dispute_opened` and `dispute_closed`, with fewer than 20 `processing_attempts`. It calls `ReplayFailedManager`. | A rake task that a person runs. | The early event of decision 7c needs a retry a few seconds later. A person cannot do that. |
| 10 | The scheduler entry `payments_provider_events_replay_failed` runs every 10 minutes. It ships with `enabled: false`. The rollout turns it on. | Ship it on. | The Connect endpoint must register the events first, as the build entry does. |

### Refund rows

| # | Decision | Alternatives considered | Rationale |
| --- | --- | --- | --- |
| 11 | A new service `Payments::Refunds::CreateFromEventService` creates the row. It returns the row, or `nil` when the refunds would pass `bookings_orders.gross_amount_jpy`. The handler raises on `nil`. | Raise inside the service. | A service never raises `Errors::*`. The one-time import calls the same service. |
| 12 | The new row has `status: "succeeded"`, `provider_ref` set to the Stripe id, `last_provider_event_at` set to the event time, and `bookings_order_id` copied from the charge. | Leave `bookings_order_id` empty. | The bill reads only a row with `bookings_order_id`. |
| 13 | The `reason` values are constants on `Payments::Refund`: `REASON_PROVIDER_REFUND` (`"provider_refund"`) and `REASON_DISPUTE_LOST` (`"dispute_lost"`). | Write the strings in each caller. | Constants live on the model class, and AGENTS bans a hardcoded value. |
| 14 | The guard blocks. A refund that would pass the gross amount writes no row, and the event ends `failed`. | Write the row and log a warning. | A guard must block, not warn. The bill returns nothing for a base below zero. |
| 15 | `RefundFailedManager` sets a row to `failed` when the row exists, the row has a booking, and the event is newer than the row cursor. With no row, or a reversal row with no booking, it returns `:ignored`. The booking state does not go back. | Ignore a failed refund. | Spec api-362 expects a drop of a refund total to raise an error in the bill. That error shows a data bug, which is the wanted result. |
| 16 | `advance_cursor!` in `RefundSucceededManager` moves `last_provider_event_at` forward only, with `OrderingGuard`. Before it creates a row, the handler looks in the ledger for a `refund_failed` event of the same refund with a later `occurred_at`. It then returns `:ignored`. | Always write the event time. Raise when the row is missing in `RefundFailedManager`. | An old event must not move the cursor back. Stripe can send the failed event first, or the replay can run the success event after it. The ledger gives the order of the events. |

### The booking

| # | Decision | Alternatives considered | Rationale |
| --- | --- | --- | --- |
| 17 | A new service `Bookings::Orders::ApplyRefundService` takes `order:`, `refunded_total_jpy:`, `occurred_at:` and `cancellation_initiator:`. Payments passes the total from `Payments::CommissionStatements::RefundTotalsFetchService`. | Let Bookings read `payments_refunds`. | Payments owns that table. |
| 18 | A full refund of a `confirmed` booking sets `status: "cancelled"` and `cancelled_at`. A refund event passes `cancellation_initiator: "provider"`. A lost dispute passes `nil`. | Always set `cancelled`, also for a `completed` booking. Never change the booking. | The provider made the refund, so the initiator is `provider`. A lost dispute has no initiator, and Red Cab computes no refund from this column. The principal developer chose the state rule on 2026-12-05. |
| 19 | A full refund of a `completed` booking sets `status: "refunded"` and `refunded_at`. A part refund, and a booking in `pending`, `cancelled` or `refunded`, change nothing. | Move a part refund to a new state. | A completed tour was delivered. A part refund keeps the booking alive. A terminal booking has no exit. |
| 20 | `Bookings::Orders::TransitionMap` moves `confirmed` to `cancelled` and `completed` to `refunded` into the active map. The two `pending` transitions stay deferred. The test `test/domains/bookings/orders/transition_map_test.rb` changes with it. | Write the status without the map. | One map keeps one place for the allowed moves. |
| 21 | `ApplyRefundService` frees the seat with `Catalog::Availability::ReleaseHoldService`, reason `booking_cancelled`. It writes no `catalog_asset_holds` row itself. | Update the hold row in Bookings. | AGENTS rule 4 says only the three hold services write that table. |
| 22 | `CompleteManager` takes its lock inside its transaction, and it reads the status again there. | Leave it. | Today the lock ends at once, because the lock call sits outside the transaction. The auto-complete sweep could then overwrite `cancelled` with `completed`. |
| 23 | The new service `Payments::Charges::SyncRefundedStatusService` sets a `succeeded` charge to `refunded` when the provider refunds of its booking add up to `payments_charges.amount_jpy`. A refund that fails sets a `refunded` charge back to `succeeded` when the rest does not add up. A refund row with `reason: "dispute_lost"` never counts. `PaymentFailedManager` treats a `refunded` charge like a `succeeded` one. | Set it for a lost dispute too. Leave the charge `refunded` after a failed refund. | The column comment says `refunded` means fully returned by the refund flow. A lost dispute is not a refund that the provider made. A later payment failure must not change a charge that was paid. |
| 24 | `PaymentSucceededManager` treats a charge with `status: "refunded"` as already processed. | Leave it. | A repeated `payment_succeeded` event would turn `refunded` back to `succeeded`. |
| 25 | Every path locks in the same order: the charge, the refund row, the booking, the seat hold. | Lock where needed. | One order prevents a deadlock between two handlers. |

### Disputes

| # | Decision | Alternatives considered | Rationale |
| --- | --- | --- | --- |
| 26 | The column `bookings_orders.is_disputed` is a `boolean`, `null: false`, `default: false`. | A new table `payments_disputes`. | The principal developer chose the flag on 2026-12-05. Red Cab needs only the open state. The lost money becomes a refund row. |
| 27 | A new service `Bookings::Orders::SetDisputeFlagService` writes the flag. `dispute_opened` sets it to `true`. `dispute_closed` sets it to `false`. | Keep the flag until the team clears it. | Stripe closes the dispute, so the flag follows Stripe. |
| 28 | An inquiry (`warning_needs_response`) also sends `charge.dispute.created`, so it sets the flag. A sandbox step checks that an inquiry keeps its `dp_` id when it becomes a dispute. | Ignore an inquiry. | An inquiry can become a dispute. One flag works only if the id stays the same. |
| 29 | Both dispute handlers lock the booking row before they read the ledger and before they write. `dispute_opened` returns `:ignored` when the ledger holds a `dispute_closed` event of the same dispute in any status. | Add a cursor column on `bookings_orders`. Check only for a `processed` closed event. | Sidekiq runs jobs at the same time, and Stripe can send events out of order. `ProcessManager` writes `processed` after the handler commits, so a closed event can be `pending` while it has already cleared the flag. The lock and the ledger make the result the same in any order. |
| 30 | A known charge with no booking raises, as decision 7e says. | Skip the flag. | The sweep tries again after the booking exists. |
| 31 | A `dispute_closed` event with the outcome `lost` creates a refund row. `provider_ref` is the dispute id, `reason` is `REASON_DISPUTE_LOST`, and `amount_jpy` is the smaller of the dispute amount and the amount not yet refunded. | Create the full dispute amount. Create a new model. | A larger row breaks decision 14. The row feeds the bill and the booking rule with no new code. The principal developer chose this on 2026-12-05. |
| 32 | When the amount not yet refunded is 0, the handler writes no row, and it still clears the flag. | Fail the event. | The table allows only an amount above 0. A failed event would leave the flag set forever. |
| 33 | An outcome other than `lost` (`won`, `warning_closed` or `prevented`) only clears the flag. | Treat `warning_closed` as a loss. | These outcomes moved no money. |
| 34 | `Bookings::Orders::UndisputedQuery` returns the bookings with `is_disputed: false`. `Payments::CommissionStatements::UnbilledOrdersQuery` merges it. | Add the column to the Payments query. | The owner of the table writes the query, as `app/domains/AGENTS.md` says. A later run bills the booking when the flag clears. |
| 35 | A booking that an earlier statement billed keeps its line. A later lost dispute makes an adjustment line through the refund row. | Remove the line. | A sent statement cannot change. The adjustment line already does this for a refund. |

### The import and the team routes

| # | Decision | Alternatives considered | Rationale |
| --- | --- | --- | --- |
| 36 | The adapter gets one new method, `list_refunds(account_ref:)`. `StripeProvider` pages through the Stripe refund list with `limit: 100` and the `Stripe-Account` header. `FakeProvider` returns a list that a test sets. | Call the Stripe client in the rake task. | AGENTS says provider code stays behind the adapter. A Connect call counts against the platform rate limit. The Stripe client already tries a `429` answer again 2 times, and it has no option for it on one request. |
| 37 | `Payments::Refunds::ImportManager` imports only a refund with the status `succeeded` and a `payment_intent`. It skips a refund of an unknown charge and counts it. | Import every refund. | A failed refund moved no money. A connected account can hold payments that did not come from Red Cab. |
| 38 | For each refund, the import locks the charge, looks for the row by `provider_ref`, and then calls `CreateFromEventService` and `ApplyRefundService`. Each refund has its own transaction. It uses the Stripe field `created` as the event time and as `last_provider_event_at`. A dry run asks `CreateFromEventService.fits_order?` for the amount guard, so a dry run counts like a real run. | One transaction for all. Use `Time.current`. | A live event at the same moment must not raise `RecordNotUnique`. One bad refund must not block the rest. The ordering guard needs the true time. The one-time import is safe to repeat only if the dry run gives the same counts. |
| 39 | The rake task `payments:refunds:import` runs the manager for every `Payments::ProviderMerchantAccount` of the configured payment provider. `DRY_RUN=1` counts and writes nothing, and any other value is a real run. An account that fails prints its error, the task goes on with the next account, and the task ends with an error at the end. | Run it as a scheduled job. Stop at the first failed account. | The import runs once, and a person watches it. One revoked account must not stop the other accounts. The principal developer chose the import on 2026-12-05. |
| 40 | The team refund log is `GET /team/payments/refunds`. It lists `payments_refunds` with the filters `status` and `provider_company_id`. An unknown `provider_company_id` answers `404`. | A filter for each column. An empty list for an unknown company. | One list with a page and two filters is enough now. An empty list would hide a wrong id. |
| 41 | The open dispute list is `GET /team/bookings/disputed_orders`. A Bookings query lists `bookings_orders` with `is_disputed: true`. | A Payments query on `bookings_orders`. | The table owner writes the query. |
| 42 | The first migration adds `bookings_orders.is_disputed` and a check that a `refunded` booking has `refunded_at`. A second migration changes the comment of `payments_provider_events.canonical_event_type`. | Skip the check. | `cancelled` already has a matching check. The comment documents the allowed values. |
| 43 | No new `code:` string is added. | Add a code for a refund failure. | An event failure never reaches the client. The ledger keeps `failure_reason`. |

## API contract

| Method | Path | Auth | Request body | Response | Notes |
| --- | --- | --- | --- | --- | --- |
| GET | `/team/payments/refunds` | Team session | Query: `page`, `page_size`, `order_by`, `order_dir`, `status`, `provider_company_id` | `refunds` list and `meta` | Read only. `provider_company_id` is the company `uuid`. |
| GET | `/team/bookings/disputed_orders` | Team session | Query: `page`, `page_size`, `order_by`, `order_dir` | `orders` list and `meta` | Read only. Lists the bookings with `is_disputed: true`. |

The Stripe webhook route does not change.
- `POST /shared/payments/provider_events/stripe` already accepts Connect events.

A refund item holds these fields.
- `uuid`, `status`, `reason`, `amount_jpy`, `created_at`.
- `booking_number` and `booking_id` (the booking `uuid`).
- `provider_company_id` (the company `uuid`) and `provider_company_name`.
- No raw `id`, no `provider_ref` and no `provider_payload`.

A disputed booking item holds these fields.
- `uuid`, `booking_number`, `status`, `gross_amount_jpy`, `service_starts_at`.
- `provider_company_id` (the company `uuid`) and `provider_company_name`.

### Files to create or modify (API)

Payments, change:
- `app/domains/payments/adapters/adapter.rb` (interface: `list_refunds`).
- `app/domains/payments/adapters/capability_values.rb` (two canonical types).
- `app/domains/payments/adapters/stripe_provider.rb` (map the five events, read the PaymentIntent, add `list_refunds`).
- `app/domains/payments/adapters/fake_provider.rb` (map the events, carry the event data, add `list_refunds`).
- `app/domains/payments/provider_events/handler_registry.rb` (new types).
- `app/domains/payments/provider_events/handlers/refund_succeeded_manager.rb` (create the row, guard the cursor, set the charge).
- `app/domains/payments/provider_events/handlers/payment_succeeded_manager.rb` (a `refunded` charge counts as processed).
- `app/domains/payments/refund.rb` (the two reason constants).
- `app/domains/payments/charge.rb` (the scope `with_capture_ref`).
- `app/domains/payments/commission_statements/unbilled_orders_query.rb` (merge the Bookings query).
- `docs/db/payments.dbml` (comment change).
- `config/routes/team_routes.rb` (two routes).
- `config/sidekiq_scheduler.yml` (the sweep entry, `enabled: false`).

Payments, new:
- `app/domains/payments/refunds/create_from_event_service.rb`.
- `app/domains/payments/refunds/import_manager.rb` and `lib/tasks/payments_refunds_import.rake`.
- A plain object for one provider refund of the import, in `app/domains/payments/refunds/`.
- `app/domains/payments/provider_events/handlers/refund_failed_manager.rb`.
- `app/domains/payments/provider_events/handlers/dispute_opened_manager.rb`.
- `app/domains/payments/provider_events/handlers/dispute_closed_manager.rb`.
- `app/domains/payments/provider_events/replay_failed_sweep_manager.rb` and `app/jobs/payments/provider_events/replay_failed_sweep_job.rb`.
- `app/domains/payments/refunds/team_index_request.rb`, `team_index_validator.rb` and `team_index_manager.rb`.
- `app/domains/payments/serializers/team_refund_base_serializer.rb`.
- `app/controllers/team/payments/refunds_controller.rb`.
- `app/domains/payments/charges/sync_refunded_status_service.rb`, which the refund handlers and the import call.
- `app/domains/payments/refunds/import_summary.rb`, the counts of one import run.
- `app/domains/payments/provider_events/handlers/refund_event_support.rb`, the steps that the refund and dispute handlers share.

Bookings, change:
- `app/domains/bookings/orders/transition_map.rb`.
- `app/domains/bookings/orders/complete_manager.rb` (the lock moves inside the transaction).
- `docs/db/bookings.dbml`, including the comment "A completed booking stays completed".
- A migration that adds `bookings_orders.is_disputed` and the check for `refunded_at`.

Bookings, new:
- `app/domains/bookings/orders/apply_refund_service.rb`.
- `app/domains/bookings/orders/set_dispute_flag_service.rb`.
- `app/domains/bookings/orders/undisputed_query.rb`.
- `app/domains/bookings/orders/team_disputed_index_request.rb`, `team_disputed_index_validator.rb` and `team_disputed_index_manager.rb`.
- `app/domains/bookings/team_disputed_order_base_serializer.rb`, at the domain root, where the Bookings serializers already sit.
- `app/controllers/team/bookings/disputed_orders_controller.rb`.

Catalog: no file changes.
- `Catalog::Availability::ReleaseHoldService` is called with the reason `booking_cancelled`.

Added after the review of this spec, and outside the first approved list:
- `app/domains/payments/adapters/capability_values.rb`, `refund.rb`, `charge.rb`, `handlers/payment_succeeded_manager.rb`, `replay_failed_sweep_*`, `refund_failed_manager.rb`, `sync_refunded_status_service.rb`, `payment_failed_manager.rb`, `provider_event.rb`, `import_summary.rb`, `refund_event_support.rb` and the scheduler entry, all in Payments.
- `app/domains/bookings/orders/complete_manager.rb` and `undisputed_query.rb`, in Bookings.

Tests and types:
- Tests under `test/domains/payments/`, `test/domains/bookings/`, `test/controllers/team/` and `test/shared/` for the migration.
- The RBI file for `Bookings::Order` after `bin/tapioca dsl Bookings::Order`.
- `db/schema.rb` changes through the migrations.

## Data / domain touchpoints

- Bounded context: PAY, with BKG for the booking state and the dispute flag.
- Transaction boundaries:
  - Each handler owns one transaction.
  - Inside it, the handler locks the charge, the refund row, the booking and the seat hold, in this order.
  - The services open no transaction.
- Snapshots: no snapshot changes.
  - The bill still reads `commission_rate_snapshot`.
  - A refund row never edits a price, a commission or a cancellation snapshot.

### The Stripe events

- A refund event carries a refund object.
  - The adapter reads `id`, `status`, `amount`, `currency` and `payment_intent`.
- A dispute event carries a dispute object.
  - The adapter reads `id`, `status`, `amount`, `currency` and `payment_intent`.
  - On `charge.dispute.closed`, the `status` is the outcome: `won`, `lost`, `warning_closed` or `prevented`.
- Each event has the field `account`, because it comes from the Connect endpoint.
- The Connect endpoint uses the API version of `StripeProvider::API_VERSION`.
  - So the payload fields are the ones that the adapter reads.
- The exact payload fields are checked in the sandbox, as the Tasks section says.

### The new columns

The first migration adds one column and one check.

```ruby
# db/migrate/{timestamp}_add_is_disputed_to_bookings_orders.rb
add_column(
  :bookings_orders,
  :is_disputed,
  :boolean,
  null:    false,
  default: false
)
```

- The check is `status <> 'refunded' OR refunded_at IS NOT NULL`.
- A partial index on `bookings_orders (id)` where `is_disputed` is true serves the team list.
- No other table changes.
- The second migration changes only the comment of `payments_provider_events.canonical_event_type`.

## Worked example

Hana pays ¥50,000 for a private charter of Taro, and the booking is `completed`.

1. Taro refunds ¥8,000 in his Stripe dashboard.
2. Stripe sends `refund.created` with the status `succeeded` to the Connect endpoint.
3. The adapter reads the PaymentIntent and finds the `checkout_session_ref` of Hana's session.
4. The adapter makes the canonical event `refund_succeeded`, with `operation_ref` `re_1` and `amount_jpy` 8000.
5. `RefundSucceededManager` finds the charge by `capture_ref`, and finds no refund row.
6. `CreateFromEventService` creates a `Payments::Refund` with `amount_jpy: 8000` and `bookings_order_id` set.
7. The succeeded refunds add up to ¥8,000, which is less than ¥50,000, so the booking stays `completed`.
8. Hana's bank opens a dispute of ¥50,000 before the monthly job runs.
9. `dispute_opened` sets `bookings_orders.is_disputed` to `true`.
10. The monthly job runs, and `UnbilledOrdersQuery` skips the booking.
11. The bank decides for Hana, and Stripe sends `charge.dispute.closed` with the outcome `lost`.
12. The handler creates a refund row with `provider_ref` `dp_1`, `reason: "dispute_lost"` and `amount_jpy: 42000`.
13. The amount is the smaller of ¥50,000 and the ¥42,000 not yet refunded.
14. The refunds now add up to ¥50,000, which is the full amount.
15. `ApplyRefundService` sets the booking to `refunded` and sets `refunded_at`.
16. The handler sets `is_disputed` to `false`.
17. The next monthly job gives this booking no line, because only a `completed` booking gets a first line.

## Rollout

1. Merge this change with the scheduler entries `payments_commission_statements_build_monthly` and `payments_provider_events_replay_failed` still `enabled: false`.
2. Issue #369 registers five events on the Connect endpoint: `refund.created`, `refund.updated`, `refund.failed`, `charge.dispute.created` and `charge.dispute.closed`.
   - Local development adds the same five to the `--events` list of `stripe listen`.
3. Turn on the entry `payments_provider_events_replay_failed`.
4. Check that no `refund_succeeded`, `refund_failed`, `dispute_opened` or `dispute_closed` event is `failed`.
5. Run `DRY_RUN=1 bin/rails payments:refunds:import`, and read the counts.
6. Run `bin/rails payments:refunds:import`.
7. Run the same task a second time and check that it creates nothing.
8. Only then turn on the entry `payments_commission_statements_build_monthly`.

## Out of scope

- A refund that Red Cab starts for a payment that it cannot honor.
  - This is an open question in Payments.
- A provider cancellation flow.
- The unpaid bill rules, which issue #363 ships.
- A team alert for a new dispute.
  - [Payments D12](/docs/30-49-domains/payments/payments-decisions/#dispute-holds-commission) promises an alert.
  - A later issue ships it, so this spec changes that line of D12.
- The events `charge.refunded`, `charge.refund.updated` and `charge.dispute.funds_withdrawn`, which repeat the refund and the dispute.
- A booking that goes back to its old state after a failed refund.
- Any email and any web page.

## Tasks

### API

- [ ] Run `bundle exec srb tc` on `main` and confirm the count of 18 before coding.
- [ ] Check the real refund and dispute payloads in the sandbox.
- [ ] Fix this spec if a field differs from the Stripe payload.
- [ ] Check in the sandbox that an inquiry keeps its `dp_` id when it becomes a dispute.
- [ ] Write the DBML, the two migrations and the migration test.
- [ ] Add `list_refunds` to the interface, `StripeProvider` and `FakeProvider`.
- [ ] Map the five Stripe events and read the PaymentIntent in `StripeProvider`.
- [ ] Map the same events in `FakeProvider`, with the event data.
- [ ] Add the canonical types and the registry entries.
- [ ] Add `CreateFromEventService` and change `RefundSucceededManager` and `PaymentSucceededManager`.
- [ ] Add `RefundFailedManager`.
- [ ] Move the two transitions in `TransitionMap`, and update its test.
- [ ] Move the lock inside the transaction of `CompleteManager`, and add a race test.
- [ ] Add `ApplyRefundService`.
- [ ] Add `SetDisputeFlagService`, `UndisputedQuery` and the two dispute handlers.
- [ ] Merge `UndisputedQuery` into `UnbilledOrdersQuery`.
- [ ] Add the replay sweep, its job and its scheduler entry with `enabled: false`.
- [ ] Add `ImportManager` and the rake task.
- [ ] Add the two team routes with their requests, validators, managers, serializers and controllers.
- [ ] Run `bin/tapioca dsl Bookings::Order`.
- [ ] Run a sandbox full refund, part refund and dispute for company 5.
  - Ask the principal developer before each Stripe call.

### Docs

- [ ] Set this spec to `status: implemented` after the merge.
- [ ] Update the Payments model page entries for `Payments::Refund`, if the page exists.
- [ ] Ask the principal developer to change the Payments open question about a lost dispute.
  - The new text says that a lost dispute counts like a refund of the lost amount.

## Acceptance criteria

- [ ] A refund that the provider makes in Stripe creates one `Payments::Refund` with `status: "succeeded"` (US-1).
- [ ] The same event sent twice creates one row.
- [ ] An older event for a refund that a newer event already applied changes nothing.
- [ ] A refund event for a payment that is not from Red Cab ends `ignored`, and writes no row.
- [ ] A refund event that arrives before `payment_succeeded` ends `failed`.
  - The sweep processes it after the charge exists.
- [ ] A refund event for a charge with no booking yet writes no row.
  - The sweep processes it after the booking exists.
- [ ] A refund that would pass `gross_amount_jpy` makes no row, and the event ends `failed`.
- [ ] A refund event that moves from `succeeded` to `failed` sets the row to `failed`, and the booking state stays.
- [ ] A full refund of a `confirmed` booking sets `cancelled`, `cancelled_at` and `cancellation_initiator: "provider"` (US-2).
- [ ] The same full refund frees the seat through `ReleaseHoldService` with the reason `booking_cancelled` (US-3).
- [ ] A full refund of a `completed` booking sets `refunded` and `refunded_at`.
- [ ] A part refund keeps the booking state.
- [ ] A refund of a booking in a terminal state changes the state of nothing.
- [ ] A repeated `payment_succeeded` event does not turn a `refunded` charge back to `succeeded`.
- [ ] The auto-complete job and a refund at the same moment never overwrite `cancelled` with `completed`.
- [ ] An event from another connected account changes nothing.
- [ ] `dispute_opened` sets `is_disputed`, and an unbilled booking is not in the next bill (US-4).
- [ ] `dispute_closed` clears `is_disputed`, and the next run bills the booking.
- [ ] `dispute_opened` after a processed `dispute_closed` of the same dispute changes nothing.
- [ ] `dispute_opened` after a `dispute_closed` event that is still `pending` or `failed` changes nothing.
- [ ] A lost dispute creates a refund row, and the amount never passes the amount not yet refunded.
- [ ] A lost dispute with nothing left to refund writes no row, and it clears the flag.
- [ ] A lost dispute sets `cancellation_initiator` to `nil` and never sets the charge to `refunded`.
- [ ] A dispute that ends with the outcome `won`, `warning_closed` or `prevented` makes no refund row.
- [ ] A booking that an earlier statement billed gets an adjustment line after a lost dispute.
- [ ] `payments:refunds:import` creates the missing rows and applies the booking rule (US-6).
- [ ] The import skips a refund that is not `succeeded` and a refund with no `payment_intent`.
- [ ] A second run of the import creates nothing.
- [ ] The import counts a refund that a live event recorded as existing.
  - It creates no second row.
- [ ] `DRY_RUN=1` writes nothing, and its counts equal the counts of the real run.
- [ ] One refused account does not stop the import of the other accounts, and the task ends with an error.
- [ ] The import counts a refund of an unknown charge and skips it.
- [ ] A refund or dispute with no PaymentIntent, or not in yen, ends as an unused event.
  - Stripe gets `202`.
- [ ] A refund event that is older than a failed event of the same refund creates no row.
- [ ] A failed refund sets a `refunded` charge back to `succeeded` when the other refunds do not add up.
- [ ] A later `payment_failed` event does not change a `refunded` charge.
- [ ] A failed refund event or a repeated event from another connected account is refused.
- [ ] `GET /team/payments/refunds` and `GET /team/bookings/disputed_orders` answer for a team session and `401` without one (US-5).
- [ ] No response holds a raw `id`, `provider_ref` or `provider_payload`.
- [ ] No code changes a price, a commission or a cancellation snapshot.
- [ ] No code writes `catalog_asset_holds` outside the three hold services.
- [ ] Integration test: a signed `refund.created` event on the Connect endpoint ends with a refund row and a changed booking.

## Verification

```bash
# API (from red-cab-api/)
PGGSSENCMODE=disable bin/rails test
bundle exec srb tc
bundle exec rubocop
bundle exec brakeman
```

- The count of `srb tc` errors must not pass 18.
- The sandbox steps need the approval of the principal developer before each Stripe call.

## Open questions

These items are proposed, not agreed, and no page may treat them as rules.

| Question | Proposed default | Blocks |
| --- | --- | --- |
| What are the exact payload fields of the refund and dispute events? | A sandbox step checks them before the code is written. | Build |
| Does a lost dispute move a future `confirmed` booking to `cancelled`? | Yes, with the same rule as a full refund. The seat comes free. | Build |
| What happens to a refund on a charge whose booking never gets created and has no reversal row? | The event stays `failed` and the team sees it. Not designed. | Nothing now |
| Does the Payments open question say "like a full refund" or "like a refund of the lost amount"? | The lost amount, capped at the amount not yet refunded. The principal developer changes the text. | Build |
| What does the provider cancellation look like for the tourist? | Not designed. See the [Payments open questions](/docs/30-49-domains/payments/payments-decisions/#open-forks). | Launch |
| Does the team need an alert for a new dispute? | A later issue adds it. The team sees the list now. | Nothing now |
| What happens to a dispute that opened or was lost before this release? | The code does not import disputes. Before the scheduler entry is turned on, the team lists the disputes in Stripe and fixes each booking by hand. | Turning on the scheduler entry |
| Does the adapter test prove that `stripe_account` is sent on every page of the refund list? | No. The test uses a fake client that joins the pages. The Stripe client sends the same options on each page. A sandbox account with 2 refunds and `limit: 1` can check it. | Nothing now |

## Review record

| Date | Reviewer | Outcome |
| --- | --- | --- |
| 2026-12-05 | Opus agent (senior payments review of the draft) | 16 findings. The principal developer approved all 16, and we applied them. |
| 2026-12-05 | Opus agent (code review of the branch) | 1 blocker, 5 important and 10 minor findings. The principal developer approved all except the disputes from before the release. This page lists that one as an open question. |
