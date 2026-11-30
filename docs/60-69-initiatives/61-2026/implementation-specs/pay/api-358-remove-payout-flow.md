---
title: "Remove the payout and settlement flow"
sidebar_label: "API · Remove payouts"
issue: "https://github.com/markmamba/red-cab-api/issues/358"
repos:
  - red-cab-api
status: approved
phase: 2
context: PAY
related:
  - "docs/30-49-domains/34-payments/payments-decisions.md"
  - "docs/60-69-initiatives/61-2026/implementation-specs/pay/api-357-direct-charge.md"
---

## TL;DR

- Removes the payout queue, the settlement call and the two jobs that run them.
- Removes the booking state `payout_queued`, so a completed booking stays `completed`.
- Renames the provider readiness check, so its name no longer says "payout".
- Drops the table `payments_payout_queue_entries` and the column `bookings_orders.payout_queued_at`.
- Does NOT ship the monthly bill, a refund, a dispute or any web change.
- Breaking change: Yes for the provider JSON, which loses the field `payout_queued_at`.
- No production database exists, so no data moves.

## Problem

The code still moves money that Red Cab does not hold.

- Under [Payments D1](/docs/30-49-domains/payments/payments-decisions/#provider-is-seller), the tourist pays the provider account directly.
- After a booking completes, the handler of `BookingCompleted` calls `Bookings::Orders::QueuePayoutManager`.
- A scheduled job then sends the net amount with the adapter call `release_settlement`.
- A booking moves from `completed` to `payout_queued`, and no ruling gives that state a meaning.

Evidence: `app/domains/shared/domain_events/publisher.rb:69-74`, `app/domains/bookings/order.rb:90-92`, `config/sidekiq_scheduler.yml:18-24`, issue #358.

## User stories

- US-1: As a provider Owner, I want a completed booking to stay `completed`, so the bill reads one state.
- US-2: As a team admin, I want no job that sends money, so Red Cab holds no tourist money.
- US-3: As an engineer, I want no dead payout code, so I read no flow that never runs.

## Words used in this spec

| Word | Meaning |
| --- | --- |
| payout queue | The table `payments_payout_queue_entries` and the model `Payments::PayoutQueueEntry`. |
| settlement | The adapter call `release_settlement`, which sends the net amount to a provider from the Red Cab account. |
| `payout_queued` | A value of `bookings_orders.status`, set after a payout entry exists. |
| `BookingCompleted` | The domain event that `Bookings::Orders::CompleteManager` publishes when a booking completes. |
| provider readiness check | The classes `Payments::PayoutCapabilityRead` and `Payments::PayoutCapabilityReads::FetchService`. They tell if a company has a `verified` Stripe account. |
| `net_payout_amount_jpy` | A snapshot column of `bookings_checkout_sessions` and `bookings_orders`. It stays, because a snapshot cannot change. |

## Governing docs

Read these before design.

| Kind | Document | Why |
| --- | --- | --- |
| Decision | [Payments D1 — The provider is the seller](/docs/30-49-domains/payments/payments-decisions/#provider-is-seller) | Red Cab holds no tourist money, so a payout has no purpose. |
| Decision | [Payments D11 — The monthly bill counts completed bookings](/docs/30-49-domains/payments/payments-decisions/#monthly-bill-rules) | `completed` is the last booking state that the bill reads. |
| Decision | [Payments D4 — The commission base](/docs/30-49-domains/payments/payments-decisions/#commission-base) | A refund can follow a completed booking, so `completed` is not a final state. |
| Decision | [Catalog D27 — Payments setup and unpaid bills hide a listing](/docs/30-49-domains/catalog/catalog-decisions/#payments-discoverable-tests) | The `verified` Stripe account stays a test, so the readiness check stays. |
| Spec | [api-357 — Direct charge](./api-357-direct-charge.md) | The direct charge works, so the old flow can go. |
| Schema | `red-cab-api/docs/db/payments.dbml` and `red-cab-api/docs/db/bookings.dbml` | Column truth. |
| Convention | `red-cab-api/db/AGENTS.md` | Migration rules. |

## Design decisions

| # | Decision | Alternatives considered | Rationale |
| --- | --- | --- | --- |
| 1 | One pull request removes the whole flow. | A Payments pull request, then a Bookings pull request. | A half-removed flow leaves a Manager that calls a deleted class. One pull request leaves `main` runnable. |
| 2 | Remove the canonical events `settlement_disbursed` and `settlement_failed`, with their handlers, their registry entries, their entries in `CapabilityValues` and the fake provider simulation. | Keep the events for later. | Red Cab sends no settlement, so no such event can come. Event types are plain strings, so no enum changes. |
| 3 | Keep the event `BookingCompleted` and publish it once, at completion. Remove its handler from `Shared::DomainEvents::Publisher`. | Delete the event. | The handler is the only consumer today. The monthly bill and the emails of the epic #355 may need the event. |
| 4 | Remove the repeat publish of `BookingCompleted` for a booking that is already `completed`. | Keep it. | The repeat gave the only handler, the payout enqueue, another try. Nothing needs it now. |
| 5 | Remove `completed → payout_queued` from `PHASE_1_TRANSITIONS`. Remove `payout_queued` from `TERMINAL_STATUSES`. Do not add `completed` to it. | Make `completed` terminal. | A refund can follow a completed booking, as [Payments D4](/docs/30-49-domains/payments/payments-decisions/#commission-base) says. |
| 6 | Rename the readiness check in place. Keep its fields, including `payouts_enabled`. | Replace it with a Query. | The principal developer chose this on 2026-11-30. It changes no caller behavior. The new names are in the file list. |
| 7 | One migration drops the table and the column. It raises an error when `payments_payout_queue_entries` has a row. It sets any order with `status: "payout_queued"` to `completed`. | Two releases, as `db/AGENTS.md` asks for a column that code still reads. | No production database exists, as the issue says. A guard blocks and never loses a money record in silence. |
| 8 | The migration cannot reverse. | Recreate the table in `down`. | The flow has no purpose, and a recreated table would hold no data. |
| 9 | Remove `payout_queued_at` from `Bookings::ProvidersOrderBaseSerializer` and `Bookings::ProvidersBookingListSerializer`. | Send `null`. | The principal developer chose this on 2026-11-30. The web issue removes its use later. |
| 10 | `net_payout_amount_jpy` stays on both tables. Only its column comment changes. | Rename it. | A snapshot cannot change. The bill reads the commission snapshot, and a rename gives no value now. |
| 11 | Remove both scheduler entries and both job classes. | Keep the jobs with no work. | A scheduled job that does nothing misleads a reader. |
| 12 | The capability field `settlement_model` and `Payments::Adapters::ComplianceAssertion` stay. | Remove them now. | The issue does not name them. The Open questions list them. |

## API contract

No route changes, and one response loses a field.

| Method | Path | Auth | Request body | Response | Notes |
| --- | --- | --- | --- | --- | --- |
| GET | `/providers/bookings/orders` | Provider session | None | The list loses `payout_queued_at`. | Breaking for the web, which reads the field. |
| GET | `/providers/bookings/orders/:booking_id` | Provider session | None | The order loses `payout_queued_at`. | The same. |
| POST | `/providers/bookings/orders/:booking_id/mark_delivered` | Provider session | None | The order loses `payout_queued_at`. | The same. |

### Files to create or modify (API)

Delete these files:

- `app/domains/payments/payout_queue_entry.rb`
- `app/domains/payments/payout_clearing_policy.rb`
- `app/domains/payments/payout_queue_entries/` (all four service, manager and validator files)
- `app/domains/payments/provider_events/handlers/settlement_disbursed_manager.rb`
- `app/domains/payments/provider_events/handlers/settlement_failed_manager.rb`
- `app/domains/bookings/orders/queue_payout_manager.rb`
- `app/domains/bookings/orders/queue_payout_validator.rb`
- `app/domains/bookings/orders/reconcile_payout_enqueue_sweep_manager.rb`
- `app/domains/bookings/events/booking_payout_queued.rb`
- `app/jobs/payments/payout_queue_entries/dispatch_sweep_job.rb`
- `app/jobs/bookings/orders/reconcile_payout_enqueue_sweep_job.rb`

Rename these files and their classes:

- `app/domains/payments/payout_capability_read.rb` becomes `app/domains/payments/merchant_readiness_read.rb`, with the class `Payments::MerchantReadinessRead`.
- `app/domains/payments/payout_capability_reads/fetch_service.rb` becomes `app/domains/payments/merchant_readiness_reads/fetch_service.rb`.
- `app/domains/catalog/payout_capability_reads/fetch_service.rb` becomes `app/domains/catalog/merchant_readiness_reads/fetch_service.rb`.

Change these files:

- `app/domains/payments/adapters/adapter.rb`: remove `release_settlement`.
- `app/domains/payments/adapters/fake_provider.rb`: remove `release_settlement`, the settlement simulation and the settlement events.
- `app/domains/payments/adapters/fake_providers/store.rb`: remove the settlement operations.
- `app/domains/payments/adapters/stripe_provider.rb`: remove `release_settlement`.
- `app/domains/payments/adapters/capability_values.rb`: remove the two settlement event names.
- `app/domains/payments/provider_events/handler_registry.rb`: remove the two settlement entries.
- `app/domains/payments/charges/tourists_create_manager.rb` and `tourists_create_validator.rb`: use the new readiness names.
- `app/domains/catalog/listings/providers_publish_validator.rb`: use the new readiness names.
- `app/domains/bookings/order.rb` and `completion_determination.rb`: remove the value `payout_queued` and the association `payout_queue_entry`.
- `app/domains/bookings/orders/transition_map.rb`, `complete_manager.rb` and `listing_booking_counts_manager.rb`: remove `payout_queued`.
- `app/domains/bookings/providers_order_base_serializer.rb` and `providers_booking_list_serializer.rb`: remove `payout_queued_at`.
- `app/domains/reviews/submit_eligibility.rb`: remove `payout_queued` from the eligible states.
- `app/domains/shared/domain_events/publisher.rb`: remove the `BookingCompleted` handler.
- `config/sidekiq_scheduler.yml`: remove the two entries.
- `lib/dev/team_reviews_moderation_seeder.rb`: remove the line that clears payout entries.
- `db/migrate/`: one new migration, as decision 7 says.
- `db/schema.rb`, `docs/db/payments.dbml`, `docs/db/bookings.dbml`, `docs/db/catalog.dbml`, `docs/db/redcab.dbml`, `docs/db/payments.dbdiagram`, `docs/db/redcab.dbdiagram`: match the migration.
- `test/`: delete the tests of deleted classes, and update the others, including `test/support/payments_provider_events_test_helper.rb`.

## Data / domain touchpoints

- Bounded contexts: PAY, with changes in BKG, CAT, REV and the shared event publisher.
- Transaction boundaries: no Manager changes its transaction.
- Snapshots: no snapshot value changes.
  - The migration changes the comments of two snapshot columns and no value.
- Events: `BookingCompleted` stays and publishes after the transaction commits.

## Out of scope

- The web change that stops reading `payout_queued_at`.
- The monthly bill, refunds and disputes.
- The rename of `net_payout_amount_jpy`.
- The capability `settlement_model`.
- Text changes to the messages that say "payout".
- Any production data, because no production exists.

## Tasks

### API

- [ ] Attach the `grep` list of every reference, from the files in this spec.
- [ ] Delete the classes, the jobs and the scheduler entries.
- [ ] Remove `release_settlement` and the settlement events.
- [ ] Rename the readiness check and update its callers.
- [ ] Remove `payout_queued` from Bookings and Reviews.
- [ ] Write the migration, and update `db/schema.rb` and the DBML files.
- [ ] Delete and update the tests.
- [ ] Run a sandbox payment and check that the booking stays `confirmed`, then `completed`.

### Docs

- [ ] Set this spec to `status: implemented` after the merge.

## Acceptance criteria

- [ ] No reference to `PayoutQueueEntry`, `release_settlement` or `payout_queued` remains in `app/`, `config/` and `test/` (US-2, US-3).
  - One file is the exception: `test/shared/remove_payout_and_settlement_flow_migration_test.rb`.
  - It must name the old state and column to test the migration.
- [ ] A booking that completes stays `completed` (US-1).
- [ ] `config/sidekiq_scheduler.yml` lists no payout job (US-2).
- [ ] A tourist payment and a booking still work in the sandbox.
- [ ] The migration raises an error when a payout row exists.
- [ ] The migration sets an order with `payout_queued` to `completed`.
- [ ] The provider JSON has no `payout_queued_at`.

## Verification

```bash
# API (from red-cab-api/)
PGGSSENCMODE=disable bin/rails test
bundle exec srb tc
bundle exec rubocop
bundle exec brakeman
grep -rnE "PayoutQueueEntry|release_settlement|payout_queued" app config test
```

- The `grep` finds lines only in the migration test file.
- `srb tc` reports 21 errors on `main`.
  - The branch must not report more than 21.
- The test `TouristsCreateManagerConcurrencyTest` is flaky on `main`.

## Open questions

These items are proposed, not agreed, and no page may treat them as rules.

| Question | Proposed default | Blocks |
| --- | --- | --- |
| Does a later issue remove `settlement_model` and `ComplianceAssertion`? | Yes, with issue #366. The value `deferred_platform_release` names the old model. | Nothing now |
| Do the messages with the word "payout" change, for example "Set up payouts before publishing."? | No. Issue #359 adds the setup checklist and rewrites them. | Nothing now |
| Does the web break when `payout_queued_at` disappears? | Yes, until the web issue ships. No production web exists. | The web issue |

## Review record

| Date | Reviewer | Outcome |
| --- | --- | --- |
| 2026-11-30 | Mark Henson Bautista | Approved |
