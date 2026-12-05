---
title: "Build the monthly commission bill"
sidebar_label: "API · Monthly bill"
issue: "https://github.com/markmamba/red-cab-api/issues/362"
repos:
  - red-cab-api
status: approved
phase: 2
context: PAY
related:
  - "docs/30-49-domains/34-payments/payments-decisions.md"
  - "docs/60-69-initiatives/61-2026/implementation-specs/pay/api-359-billing-account.md"
---

## TL;DR

- Adds the tables `payments_commission_statements` and `payments_commission_statement_lines`.
- Adds a monthly job that builds one statement for each provider company, from completed bookings.
- Adds a second job that sends each statement to Stripe as one invoice.
  - Stripe charges the card on file.
- Adds two Stripe events, `invoice.paid` and `invoice.payment_failed`, and the handlers that set the statement state.
- Adds team read routes (list, detail, totals by month) and provider read routes (list, detail).
- Does NOT ship the grace days, the hide rule or the team overrides.
- Does NOT ship any email, any tax rule or any web page.
- Does NOT ship the Stripe refund events.
  - Issue #360 ships them.
- Ships the scheduler entry with `enabled: false`.
  - The team turns it on after issue #360 is live.
- Breaking change: No. No existing route changes.
  - One migration changes the comment of one existing column.
- Deploy order: issue #369 registers the two invoice events on the platform endpoint first.
  - The rollout section gives the steps.

## Problem

Red Cab earns nothing, because no code bills the commission.

- [Payments D3](/docs/30-49-domains/payments/payments-decisions/#commission-monthly-bill) says Red Cab bills the commission each month with a Stripe invoice.
- [Payments D4](/docs/30-49-domains/payments/payments-decisions/#commission-base) and [Payments D11](/docs/30-49-domains/payments/payments-decisions/#monthly-bill-rules) set the base, the timing, the lines and the credit.
- No table keeps a bill or a bill line.
- No job builds a bill, and the adapter cannot create an invoice.
- The inputs exist: `bookings_orders.commission_rate_snapshot`, `bookings_orders.status`, `bookings_orders.completed_at` and `payments_refunds`.

Evidence: `app/domains/payments/adapters/adapter.rb`, `config/sidekiq_scheduler.yml`, issue #362.

## User stories

- US-1: As a team admin, I want a monthly bill from completed bookings, so Red Cab earns its commission.
- US-2: As a provider Owner, I want the bill charged to my card, so I do not pay by hand.
- US-3: As a provider Owner, I want to read each bill line by booking, so I can check the amount.
- US-4: As a provider Staff member, I want to read the bills, so I know what the company pays.
- US-5: As a team admin, I want to read all bills and totals, so I can follow the income.
- US-6: As a provider Owner, I want refunds to lower my commission, so I pay only on money I keep.

## Words used in this spec

| Word | Meaning |
| --- | --- |
| commission statement | A row of `payments_commission_statements`. It is the bill of one `Providers::Company` for one billing month. |
| statement line | A row of `payments_commission_statement_lines`. It is the commission of one `Bookings::Order` inside one statement. |
| billing month | The calendar month that a statement covers. The column `payments_commission_statements.billing_month` holds the first day of that month. |
| booking line | A statement line with `kind: "booking"`. It bills a completed booking for the first time. |
| adjustment line | A statement line with `kind: "adjustment"`. It changes the commission of a booking that an earlier statement already billed. |
| commission base | The booking amount minus the refunds that the line counts. |
| carry | The signed amount that a statement passes to the next statement. A credit is a negative carry. |
| Stripe invoice | A bill document that Stripe makes. Its id starts with `in_`. Stripe charges the saved card for it. |
| invoice item | One priced line on a Stripe invoice. This spec uses one invoice item for each statement. |
| hosted invoice page | A Stripe web page that shows one invoice. The column `provider_invoice_url` holds its address. |
| idempotency key | A text that makes Stripe return the same result for a repeated call. Stripe can forget a key after 24 hours. |
| canonical event | A row of `payments_provider_events`. The adapter makes it from one Stripe event, in one shape for every provider. |
| `OrderingGuard` | The class `Payments::ProviderEvents::OrderingGuard`. It ignores an event that is older than the newest event that the row applied. |
| platform endpoint | The Stripe webhook endpoint for events of the Red Cab platform account. Its events have no `account` field. |

## Governing docs

Read these before design.

| Kind | Document | Why |
| --- | --- | --- |
| Decision | [Payments D3 — Red Cab bills the commission to the provider each month](/docs/30-49-domains/payments/payments-decisions/#commission-monthly-bill) | The bill is a separate Stripe invoice that charges a card on file. |
| Decision | [Payments D4 — The commission base is the delivered booking minus refunds](/docs/30-49-domains/payments/payments-decisions/#commission-base) | The base and the refund rule. |
| Decision | [Payments D11 — The monthly bill counts completed bookings](/docs/30-49-domains/payments/payments-decisions/#monthly-bill-rules) | The timing, the lines, the rounding, the credit and the ¥50 minimum. |
| Decision | [Payments D12 — A bank dispute holds the commission of the booking](/docs/30-49-domains/payments/payments-decisions/#dispute-holds-commission) | Why the bill must wait for issue #360. |
| Decision | [Payments D10 — A provider company needs Stripe and a card before its listings go live](/docs/30-49-domains/payments/payments-decisions/#provider-setup-gate) | Staff can read the bills. Only an Owner changes the card. |
| Spec | [api-359 — Billing account](./api-359-billing-account.md) | The Stripe customer and the default payment method that the invoice uses. |
| Convention | [Date, time and time zones](/docs/20-29-backend/21-conventions/datetime-and-timezones.md) | The month of a booking is its completion time in its own Service Timezone. |
| Schema | `red-cab-api/docs/db/payments.dbml` | Column truth. |
| Convention | `red-cab-api/db/AGENTS.md` | Migration rules. |

## Design decisions

| # | Decision | Alternatives considered | Rationale |
| --- | --- | --- | --- |
| 1 | The Stripe invoice has one invoice item for the whole statement. The booking detail stays in Red Cab. | One invoice item for each booking line. | The sandbox spike tested one item. A busy company cannot reach the Stripe line limit. The principal developer chose this on 2026-12-03. |
| 2 | A refund after a booking was billed makes an adjustment line. Its commission is the new commission minus the commission that earlier lines billed. | A line with the refund amount times the rate. | The sum of the lines of one booking always equals `FLOOR(base × rate)`, so rounding cannot drift. The principal developer chose this on 2026-12-03. |
| 3 | A statement carries a signed amount. `carried_in_jpy` comes from the previous statement. `carried_out_jpy` is the total when it is under ¥50, also when it is negative. | A separate credit table. | One rule covers a credit and a small amount, and the chain of statements shows the history. The principal developer chose this on 2026-12-03. |
| 4 | Two steps. The monthly job builds draft statements. After the commit, one job for each statement sends it to Stripe. | One job builds and sends. | A Stripe error retries one statement and never loses or doubles it. Issue #359 uses the same pattern. The principal developer chose this on 2026-12-03. |
| 5 | The refund rule of D4 stays. A refund lowers the commission. | Keep the commission on the full amount. | Red Cab must not earn money from a cancellation, and a provider failure ends in a full refund. The commission then falls to 0. The principal developer confirmed D4 on 2026-12-03. |
| 6 | A booking line is made for a booking when `bookings_orders.status` is `completed` and no booking line of any statement holds it. | Count a booking when it completes in the month. | A booking that no statement holds is billed at the next run, so a late booking is never lost. |
| 7 | The month of a booking is `completed_at` in `bookings_orders.service_timezone`. The builder takes every unbilled booking whose local month is the billing month or earlier. The filter is one SQL string inside `where`: `date_trunc('month', bookings_orders.completed_at AT TIME ZONE bookings_orders.service_timezone) <= ?`. | The month of `completed_at` in UTC. | [Payments D11](/docs/30-49-domains/payments/payments-decisions/#monthly-bill-rules) and the convention page say the Service Timezone decides. The string stays inside an ActiveRecord query, so it needs no explain plan. |
| 8 | The job runs at 00:30 UTC on the 1st. The scheduler line is `cron: '30 0 1 * * UTC'`. The job computes the billing month as the month before `Time.current`. It passes `billing_month:` and `reference_time:` to the build manager. | A month that the caller passes to the job. | The job needs no input. `reference_time` is the instant that the manager stores in `built_at`. A test and a manual run pass their own values. The code reads the app clock and never writes a zone name. |
| 9 | `billing_month` is a `date` column that holds the first day of the month. | A string such as `2026-11`. | The value is a calendar label, not an instant, and no time zone changes it. This is a written exception to the `date` rule of `db/AGENTS.md`. |
| 10 | A statement exists only when the company has at least one new line. | A statement for every approved company. | The issue says that a company with no completed booking gets no bill. A company with only a carry waits for new lines. |
| 11 | A line copies `commission_rate_snapshot` from the booking. The line never reads `Payments::CommissionRateSetting`. | Read the live rate. | AGENTS.md says Payments reads snapshots only. It never recomputes commission from live settings. |
| 12 | The commission of a booking line is `FLOOR(base_jpy × commission_rate_snapshot)`, in `BigDecimal` and never in `Float`. The expression is the same as in `Catalog::Pricing::CalculateQuoteService`. A line with no refund must equal `bookings_orders.commission_amount_jpy`. The build manager raises `Errors::InternalServerError` when they differ. The service only returns the numbers. | Trust the line. | One derived fact needs one check that the parts add up. A Service never raises `Errors::*`. A database check on a booking line backs the formula. |
| 13 | The refund total of a booking is the sum of `payments_refunds.amount_jpy` with `status: "succeeded"` and the `bookings_order_id` of the booking. | Count pending refunds too. | A pending refund can still fail. The provider keeps that money until Stripe confirms. |
| 14 | A line stores `refunded_jpy` as the refund total that it counts. The adjustment query selects every booking that has a booking line, whatever the current `status` of the booking. It makes an adjustment when the refund total is bigger than `refunded_jpy` of the newest line of that booking. | Mark each refund row as billed. | A booking can move from `completed` to `refunded`, and a full refund after billing must still make an adjustment. A refund row needs no new column. |
| 15 | The statement total is the sum of its line commissions plus `carried_in_jpy`. The builder checks `lines_total_jpy + carried_in_jpy = amount_due_jpy + carried_out_jpy`. | Compute each number in a different place. | One builder, many readers. |
| 16 | `amount_due_jpy` is the total when the total is ¥50 or more. Otherwise it is 0. A statement with `amount_due_jpy: 0` has `status: "carried"` and makes no invoice. | Send an invoice under ¥50 and let Stripe keep a customer balance. | The sandbox spike showed Stripe closes it as paid with ¥0 due. That does not match the statement total. |
| 17 | The statement states are `draft`, `open`, `paid`, `failed` and `carried`. A new statement with `amount_due_jpy > 0` is `draft`. | A state `void`. | No override exists yet. Issue #363 adds overrides and may add a state. |
| 18 | The builder inserts the statement header first, inside one transaction for the company. A second run that hits the unique index on (`providers_company_id`, `billing_month`) skips that company. The skip is a rescue of `ActiveRecord::RecordNotUnique` outside the transaction block. | Lock the billing account row. | The unique index is the last guard. After a unique error, PostgreSQL ends the transaction, so the rescue must be outside it. |
| 19 | A company with no billing account, or no active card, still gets a statement. The send manager does nothing for it, and the statement stays `draft`. | Skip the company. | A skipped company would never be billed. The team sees the `draft` statement. |
| 20 | When a card becomes the default payment method, `SetDefaultPaymentMethodJob` enqueues the send job for each `draft` statement of the company. The monthly run also enqueues the send job for every `draft` statement. | Wait for the next monthly run. | A company that saves its card waits no longer than a few minutes. The send manager sends only when `payments_provider_billing_accounts.default_payment_method_ref` equals `provider_payment_method_ref`. The job writes that column after Stripe accepts the call, so Stripe never charges a customer that has no default card. |
| 21 | The send manager has three steps. Step 1: if the statement has no `provider_invoice_ref`, the adapter makes a draft invoice, and the manager saves the ref at once in its own transaction. Step 2: the adapter reads the invoice by the ref, adds the invoice item when the invoice has none, and finalizes it when it is a draft. Step 3: the manager saves the invoice page address, and sets `open` when the state is still `draft`. | One adapter call that does all three Stripe calls. | An idempotency key can expire before a late retry. The stored ref lets a retry continue from the real state of the invoice, so it never makes a second invoice. |
| 22 | The adapter makes the draft invoice with `collection_method: "charge_automatically"`, `auto_advance: false`, `pending_invoice_items_behavior: "exclude"` and the metadata `statement_reference` (the `uuid` of the statement). The finalize call sets `auto_advance: true`. | Let a new invoice take pending items and finalize by itself. | With `auto_advance: false`, Stripe never finalizes a stray draft by itself. With `auto_advance: true` at finalize, Stripe charges the card and retries a failed charge for about 14 days. |
| 23 | The adapter does not call the Stripe pay action. If the sandbox shows that Stripe waits too long to charge, the adapter calls pay after finalize. It then treats a card decline and "already paid" as normal results, and not as errors. | Always call pay. | A decline that the adapter maps to a connection error would make the job retry and charge the card many times. The event `invoice.payment_failed` drives the state. |
| 24 | The handler finds the statement by the metadata `statement_reference`, not by `provider_invoice_ref`. | Find it by the invoice id. | Stripe can pay the invoice before the send manager stores the invoice id. |
| 25 | Both invoice handlers write `provider_invoice_ref` and `provider_invoice_url` from the event when the row has none. `invoice.paid` accepts a statement in `draft`, `open` or `failed`. `invoice.payment_failed` accepts `draft`, `open` or `failed`, and ignores `paid`. The send manager sets `open` only when the state is still `draft`. Step 3 of decision 21 still writes the ref and the address when the state is `paid` or `failed`. | A strict order `draft`, `open`, `paid`. | The event and the send manager can finish in any order. The state must not go back, and a `failed` or `paid` row must always hold its ref. |
| 26 | A later `invoice.paid` after `invoice.payment_failed` sets `paid`. | Treat `failed` as final. | Stripe retries a failed charge for about 14 days. The card can succeed on a retry. |
| 27 | The adapter turns `invoice.paid` and `invoice.payment_failed` into canonical events only on the platform endpoint, and only when the invoice has the metadata `statement_reference`. It ignores every other invoice event. The `operation_ref` is the `in_` id. | Accept all invoice events. | An invoice that Red Cab did not make is not a statement. |
| 28 | The handler checks four facts. The event `customer` equals `provider_customer_ref` of the billing account of the company. The currency is `jpy`. For `invoice.paid`, `amount_paid` equals `amount_due_jpy` of the statement. For `invoice.payment_failed`, the invoice `amount_due` equals it. A difference ends the event as `failed`. | Trust the event. | A wrong amount or customer must stop and show in `payments_provider_events`. A validator class does the check, as `CardEventValidator` does for a card. |
| 29 | A statement stores `previous_statement_id`, a link to the statement that it takes its carry from. A unique partial index holds it. The manager refuses to build a month when the company already has a statement for a later month. | Read "the newest earlier statement" with no link. | A re-run of an old month, or two runs at the same time, could use one carry twice. The unique link makes the second use fail at the database. |
| 30 | A zero change makes no adjustment line. A refund total that is smaller than `refunded_jpy` of the newest line raises `Errors::InternalServerError` in the build manager. | Insert a zero line, or ignore a smaller total. | The line check refuses a zero line, and it would fail the company every run. A smaller total means a refund moved from `succeeded` to `failed`. A guard must block and not warn. |
| 31 | The monthly job builds each company in its own call. It rescues an error for one company outside the transaction, reports it to Sentry and continues with the next company. | One failure stops the run. | A data error of one company must not stop the bill of every other company. |
| 32 | The statement list orders by `billing_month` descending, then `id` descending. The provider reads keep the suspended-company gate of `Providers::BaseController`. The approval gate does not apply, because a read changes nothing. | No default order. | A page needs a stable order. A suspended company reads nothing, as for every other provider route. |
| 33 | The team and provider reads use serializers for their actor. The provider serializer never holds `provider_invoice_ref` or `payment_provider`. | One shared serializer. | AGENTS.md says each actor has its own serializer. |
| 34 | The routes for the totals use their own resource: `GET /team/payments/commission_statement_monthly_totals`. The manager counts the distinct months in a separate query. | A custom action on the statements controller. | A controller has CRUD actions only. The manager returns a grouped relation of billing months. Pagy 43 turns the grouped count into the number of groups, and a test checks the page count. |
| 35 | The Stripe customer email is not set by the API. The Stripe setup page asks for an email. A sandbox step checks if it lands on the customer. | Send the Owner email. | [Payments D3](/docs/30-49-domains/payments/payments-decisions/#commission-monthly-bill) needs no email in code. For automatic collection, Stripe sends a receipt or a failure notice only when the account settings allow it. |
| 36 | Both tables carry a `currency` column with default `'JPY'`. The lines table carries `updated_at`, and the model makes every column `attr_readonly`. | No currency, and no `updated_at` on lines. | `db/AGENTS.md` requires both on money tables. |
| 37 | `SendManager` raises `Errors::InternalServerError` when the invoice status that the adapter returns is not `open` or `paid`. | Set `open` for any status. | A person can void the draft in the Stripe dashboard. A void invoice has no event that moves the statement, so the guard must stop. |
| 38 | `SendJob` stops and reports to Sentry on a `ProviderRequestError` with the reason `invalid_request` or `authentication`. It retries every other reason. | Retry every error. | Stripe saves an error answer for 24 hours for one idempotency key. A retry within that time gets the same error, and the statement stays `draft` until the next monthly run. |
| 39 | `CommissionStatement#lines` is ordered by `id`. | No order. | The detail JSON must give the lines in the same order for each request. |
| 40 | The adapter never calls the Stripe pay action. A test checks it. | Call pay after finalize. | A card decline is an event, and a retry of pay would charge the card many times. |

## API contract

| Method | Path | Auth | Request | Response | Notes |
| --- | --- | --- | --- | --- | --- |
| GET | `/team/payments/commission_statements` | Team session | Query: `page`, `page_size`, `status`, `billing_month`, `providers_company_id` | `200` with `commission_statements` and `meta` | The list holds no lines. `providers_company_id` holds the company `uuid`. |
| GET | `/team/payments/commission_statements/:statement_id` | Team session | None | `200` with `commission_statement` and its `lines` | The id is the statement `uuid`. A missing id gives `404`. |
| GET | `/team/payments/commission_statement_monthly_totals` | Team session | Query: `page`, `page_size` | `200` with `commission_statement_monthly_totals` and `meta` | One row for each billing month, newest first. |
| GET | `/providers/payments/commission_statements` | Provider session, Owner or Staff | Query: `page`, `page_size`, `status` | `200` with `commission_statements` and `meta` | Only the statements of the company of the caller. |
| GET | `/providers/payments/commission_statements/:statement_id` | Provider session, Owner or Staff | None | `200` with `commission_statement` and its `lines` | A statement of another company gives `404`. |

The `commission_statement` object:

```json
{
  "uuid": "…",
  "billing_month": "2026-11-01",
  "status": "open",
  "lines_total_jpy": 8400,
  "carried_in_jpy": 0,
  "carried_out_jpy": 0,
  "amount_due_jpy": 8400,
  "invoice_url": "https://invoice.stripe.com/…",
  "built_at": "2026-12-01T00:30:12Z",
  "paid_at": null,
  "last_payment_failed_at": null
}
```

The `lines` list holds one object for each line:

```json
{
  "kind": "booking",
  "booking_number": "RC-2026-0004821",
  "completed_at": "2026-11-12T08:00:00Z",
  "amount_jpy": 42000,
  "refunded_jpy": 8000,
  "base_jpy": 34000,
  "commission_rate": "0.1000",
  "commission_jpy": 3400
}
```

- The team object also holds the company `uuid`, `provider_invoice_ref` and `payment_provider`.
- The provider object holds none of those three.
- The totals object holds these keys:
  - `billing_month`, `statement_count` and `lines_total_jpy`.
  - `amount_due_jpy` and `paid_jpy`.
  - `draft_count`, `open_count`, `failed_count` and `carried_count`.

### Files to create or modify (API)

Create these files:

- `app/domains/payments/commission_statement.rb` and `app/domains/payments/commission_statement_line.rb` (models, with enums and associations, no validation).
- `app/domains/payments/commission_statements/build_monthly_manager.rb`.
  - It takes `billing_month:` and `reference_time:`.
  - It builds the statements of one company, and it returns the statement or `nil`.
- `app/domains/payments/commission_statements/unbilled_orders_query.rb`.
  - It returns an `ActiveRecord::Relation`.
- `app/domains/payments/commission_statements/billed_orders_fetch_service.rb`, `company_ids_to_bill_service.rb` and `refund_totals_fetch_service.rb`.
  - They read the refunds and the lines with grouped queries.
- `app/domains/payments/commission_statements/billed_order.rb` (a plain data object).
- `app/domains/payments/commission_statements/line_amounts.rb` (a plain data object) and `compute_line_amounts_service.rb`.
- `app/domains/payments/commission_statements/send_manager.rb`.
  - It owns the three steps of decision 21.
- `app/domains/payments/commission_statements/team_index_*`, `team_show_*`, `providers_index_*` and `providers_show_*` (Request, Validator, Manager).
- `app/domains/payments/commission_statement_monthly_totals/team_index_*` and a plain data object `monthly_total.rb`.
- `app/domains/payments/provider_events/handlers/billing_invoice_paid_manager.rb` and `billing_invoice_payment_failed_manager.rb`.
- `app/domains/payments/commission_statements/invoice_event_validator.rb`.
- `app/domains/payments/provider_events/handlers/invoice_event_support.rb`.
  - The two invoice handlers share its three steps.
- `app/domains/payments/adapters/invoice_handoff.rb` (a plain data object).
- `app/domains/payments/serializers/team_commission_statement_*_serializer.rb`, `providers_commission_statement_*_serializer.rb`, `*_commission_statement_line_embedded_serializer.rb` and `team_commission_statement_monthly_total_serializer.rb`.
- `app/jobs/payments/commission_statements/build_monthly_job.rb` and `send_job.rb`.
- `app/controllers/team/payments/commission_statements_controller.rb` and `commission_statement_monthly_totals_controller.rb`.
- `app/controllers/providers/payments/commission_statements_controller.rb`.
- Four migrations: the two new tables, `change_column_comment` for `payments_provider_events.canonical_event_type`, and the new column `payments_provider_billing_accounts.default_payment_method_ref`.
- Tests for each class above, and a migration test that checks each constraint.

Change these files:

- `config/routes/team_routes.rb` and `config/routes/providers_routes.rb`: add the five routes.
- `config/sidekiq_scheduler.yml`: add the entry `payments_commission_statements_build_monthly` with `enabled: false`.
- `app/domains/payments/adapters/adapter.rb`, `stripe_provider.rb`, `fake_provider.rb` and `fake_providers/store.rb`: add `create_draft_invoice` and `complete_invoice`, and the two invoice events.
- `app/domains/payments/adapters/capability_values.rb`: add `billing_invoice_paid` and `billing_invoice_payment_failed`.
- `app/domains/payments/provider_events/handler_registry.rb`: add the two entries.
- `app/jobs/payments/provider_billing_accounts/set_default_payment_method_job.rb`: save `default_payment_method_ref` after the call succeeds, then enqueue the send job for each `draft` statement.
- `app/domains/payments/adapters/provider_request_error.rb`: add `retryable?`.
- `docs/db/payments.dbml`, `docs/db/redcab.dbml` and `db/schema.rb`: match the migrations.
  - The comment of `payments_provider_events.canonical_event_type` lists the two new values.
- `sorbet/rbi/dsl/…`: run `bin/tapioca dsl` for the two models and the two jobs.

## Data / domain touchpoints

- Bounded contexts: PAY, with reads of `bookings_orders` and `payments_refunds`.
- `Payments` reads `Bookings::Order` through a query object.
  - `Bookings` does not change.
- Transaction boundaries:
  - The builder opens one transaction for each company.
  - It writes the header, the lines and the totals.
  - The send manager makes no Stripe call inside a transaction.
  - The handlers update one row in one transaction.
  - No Service opens a transaction.
- Snapshots: no snapshot changes.
  - A line copies the rate and the amount, and the line cannot change after create.
- Events: no domain event is published, because no consumer exists yet.

### The adapter calls

```ruby
# app/domains/payments/adapters/adapter.rb (shape)
create_draft_invoice(
  customer_ref:        String,
  statement_reference: String,
  idempotency_key:     String
)  # returns String, the in_ id

complete_invoice(
  invoice_ref:     String,
  amount_jpy:      Integer,
  description:     String,
  idempotency_key: String
)  # returns InvoiceHandoff: provider_ref, hosted_url, status
```

- `description` is plain English, for example "Red Cab commission for November 2026".
- The adapter sets `currency: "jpy"`.
- `InvoiceHandoff` holds `provider_ref`, `hosted_url` and `status`.
- A card decline is a normal result and never an exception.
- A sandbox step checks when Stripe charges after the finalize call.
  - Decision 23 says what the adapter does if Stripe waits too long.

### The tables

```ruby
# db/migrate/…_create_payments_commission_statements.rb (shape)
create_table(:payments_commission_statements) do |t|
  t.string      :uuid, null: false
  t.references  :providers_company, null: false, foreign_key: { to_table: :providers_companies }
  t.references  :previous_statement, foreign_key: { to_table: :payments_commission_statements }
  t.string      :payment_provider, null: false
  t.date        :billing_month, null: false
  t.bigint      :lines_total_jpy, null: false
  t.bigint      :carried_in_jpy, null: false, default: 0
  t.bigint      :carried_out_jpy, null: false, default: 0
  t.bigint      :amount_due_jpy, null: false
  t.string      :currency, null: false, default: 'JPY'
  t.string      :provider_invoice_ref
  t.string      :provider_invoice_url
  t.string      :status, null: false, default: 'draft'
  # then the timestamptz columns
end
```

| Column | Type | Rule |
| --- | --- | --- |
| `providers_company_id` | bigint | Foreign key to `providers_companies.id`. |
| `previous_statement_id` | bigint, null | Foreign key to `payments_commission_statements.id`. It is null for the first statement of a company. Unique when present. |
| `payment_provider` | string | `rails_enum(:stripe, :fake_provider)`. It is the configured provider when the builder runs. |
| `billing_month` | date | The first day of the month. A check says the day is 1. Unique with `providers_company_id`. |
| `lines_total_jpy` | bigint | The sum of `payments_commission_statement_lines.commission_jpy`. It can be negative. |
| `carried_in_jpy` | bigint | The `carried_out_jpy` of the statement that `previous_statement_id` names. It can be negative. |
| `carried_out_jpy` | bigint | The total when the total is under 50. Otherwise 0. |
| `amount_due_jpy` | bigint | The total when the total is 50 or more. Otherwise 0. |
| `currency` | string | Default `'JPY'`. |
| `provider_invoice_ref` | string, null | The `in_` id. Unique when present. |
| `provider_invoice_url` | string, null | The hosted invoice page. |
| `status` | string | `rails_enum(:draft, :open, :paid, :failed, :carried)`. |
| `built_at` | timestamptz | Set by the builder. |
| `invoiced_at`, `paid_at`, `last_payment_failed_at` | timestamptz, null | Set by the send manager and the handlers. |
| `last_provider_event_at` | timestamptz, null | The `OrderingGuard` reads it. |

Check constraints on the statements table:

- `lines_total_jpy + carried_in_jpy = amount_due_jpy + carried_out_jpy`.
- `amount_due_jpy = 0` or `amount_due_jpy >= 50`.
- `amount_due_jpy = 0` or `carried_out_jpy = 0`.
- `status = 'carried'` exactly when `amount_due_jpy = 0`.
- `provider_invoice_ref` is present when `status` is `open`, `paid` or `failed`.
- The first day of the month: `EXTRACT(day FROM billing_month) = 1`.

Every table also gets a unique index on `uuid`, and every column gets a comment.

```ruby
# db/migrate/…_create_payments_commission_statement_lines.rb (shape)
create_table(:payments_commission_statement_lines) do |t|
  t.string      :uuid, null: false
  t.references  :payments_commission_statement, null: false, foreign_key: { to_table: :payments_commission_statements }
  t.references  :bookings_order, null: false, foreign_key: { to_table: :bookings_orders }
  t.bigint      :amount_jpy, null: false
  t.bigint      :refunded_jpy, null: false, default: 0
  t.bigint      :base_jpy, null: false
  t.decimal     :commission_rate_snapshot, precision: 5, scale: 4, null: false
  t.bigint      :commission_jpy, null: false
  t.string      :currency, null: false, default: 'JPY'
  t.string      :kind, null: false
  # then created_at and updated_at
end
```

| Column | Type | Rule |
| --- | --- | --- |
| `kind` | string | `rails_enum(:booking, :adjustment)`. |
| `amount_jpy` | bigint | Copied from `bookings_orders.gross_amount_jpy`. |
| `refunded_jpy` | bigint | The refund total that the line counts. |
| `base_jpy` | bigint | `amount_jpy - refunded_jpy`. A check says it is not below 0. |
| `commission_rate_snapshot` | decimal(5,4) | Copied from `bookings_orders.commission_rate_snapshot`. |
| `commission_jpy` | bigint | For a booking line, `FLOOR(base_jpy × rate)`. For an adjustment line, it is below 0. |
| `currency` | string | Default `'JPY'`. |

Indexes and checks on the lines table:

- A unique index on `bookings_order_id` where `kind = 'booking'`.
  - This gives one booking line for each booking.
- A unique index on (`payments_commission_statement_id`, `bookings_order_id`).
  - This gives one line for each booking in one statement.
- A check: a booking line has `commission_jpy >= 0`, and an adjustment line has `commission_jpy < 0`.
- A check: a booking line has `commission_jpy = floor(base_jpy::numeric * commission_rate_snapshot)`.
- The models make every column `attr_readonly`, and no code path updates a line or the amount columns of a statement.

Both models write `class_name:` and `foreign_key:` on each association.

## Worked example

Taro runs a bus company, and the example rate in the snapshots is `0.1000`.

- No row of `payments_commission_rate_settings` exists yet, so this rate is an example only.

1. In November, Hana's booking of ¥42,000 completes.
   - Taro refunded ¥8,000 on 2026-11-20, so the base is ¥34,000.
   - The commission is ¥3,400.
2. In November, Ken's booking of ¥50,000 completes, with no refund.
   - The commission is ¥5,000.
3. A third booking of ¥300 completes at 00:10 on 2026-12-01 in Japan.
   - That is 15:10 UTC on 2026-11-30.
   - The booking zone is `Asia/Tokyo`, so the month is December and not November.
4. On 2026-12-01 at 00:30 UTC, `BuildMonthlyJob` builds the statement for `billing_month: 2026-11-01`.
   - It holds two booking lines.
   - `lines_total_jpy` is 8,400 and `carried_in_jpy` is 0.
   - The total is at least ¥50, so `amount_due_jpy` is 8,400 and `status` is `draft`.
5. After the commit, `SendJob` creates a draft Stripe invoice and saves its `in_` id.
   - It adds one invoice item of ¥8,400 and finalizes the invoice.
   - The statement becomes `open`, and Stripe charges the card on file.
6. Stripe sends `invoice.paid`.
   - The handler sets `status: "paid"` and `paid_at`.
7. On 2026-12-10, Taro refunds ¥10,000 more on Ken's booking.
   - Issue #360 stores that refund.
8. On 2027-01-01, the build for December runs.
   - Ken's booking gets an adjustment line.
   - The new base is ¥40,000, so the new commission is ¥4,000.
   - The adjustment line is ¥4,000 minus ¥5,000, which is −¥1,000.
   - The booking of step 3 is a booking line of ¥30.
   - `lines_total_jpy` is −970, which is below ¥50.
   - So `carried_out_jpy` is −970 and `status` is `carried`.
   - Red Cab makes no invoice.
9. On 2027-02-01, a ¥20,000 booking from January makes a ¥2,000 line.
   - `previous_statement_id` names the December statement, so `carried_in_jpy` is −970.
   - The total is 1,030, and the invoice is ¥1,030.

## Rollout

The scheduler entry stays off until issue #360 is live.

- Before #360, the refund total is always 0 in real runs.
  - The build would bill every refunded booking in full.
  - It would also bill every booking that a bank dispute holds.
- That would break [Payments D4](/docs/30-49-domains/payments/payments-decisions/#commission-base) and [Payments D12](/docs/30-49-domains/payments/payments-decisions/#dispute-holds-commission).
- Issue #360 does not record refunds from before its release.

Steps:

1. Issue #369 registers `invoice.paid` and `invoice.payment_failed` on the platform endpoint of each hosted environment.
2. The code deploys with the scheduler entry `enabled: false`.
3. In each Stripe environment, open Billing settings and find "Manage failed payments".
   - Set the action after all retries fail to leave the invoice past due.
   - Check the settings for invoice and receipt emails.
4. Issue #360 deploys.
5. The team sets the scheduler entry to `enabled: true` in a small change.
   - The job then runs on the next 1st.

- In development no Sidekiq worker runs, so a person calls the build manager and the send manager by hand.
- The command `stripe listen` adds the events `invoice.paid` and `invoice.payment_failed`.
- The job needs no commission rate setting, because each booking holds the rate of its checkout.

## Out of scope

- The unpaid bill settings, the grace days, the hide rule and the team overrides (issue #363).
- The Stripe refund events and the refund rows of a refund made in the Stripe dashboard (issue #360).
- A booking that a bank dispute holds (issue #360 adds the dispute flag).
- Every email, including the bill email and the failed charge email (issue #365).
- Tax, the registered number for qualified invoices and the consumption tax rule.
  - The Red Cab owner decides.
- A bill paid from the balance of the Stripe account of the provider.
- A cancellation by the provider and the booking state that follows.
  - [Payments open questions](/docs/30-49-domains/payments/payments-decisions/#open-forks) lists it.
- A card that a bank asks to confirm for a later charge.
  - It counts as a failed charge.
- Any web page.

## Tasks

### API

- [ ] Run `bundle exec srb tc` on `main` and confirm the count of 18 before coding.
- [ ] Write the DBML, the three migrations and the migration test.
- [ ] Add the models and run `bin/tapioca dsl`.
- [ ] Add `create_draft_invoice` and `complete_invoice` to the interface, `StripeProvider` and `FakeProvider`.
- [ ] Map the two invoice events in `StripeProvider` and `FakeProvider`.
- [ ] Add the two event types, the two handlers, the validator and the registry entries.
- [ ] Add the line amounts service, the two query objects and the build manager.
- [ ] Add the send manager, the two jobs and the scheduler entry with `enabled: false`.
- [ ] Change `SetDefaultPaymentMethodJob` to enqueue the send jobs.
- [ ] Add the five routes, the controllers, the Requests, the Validators, the Managers and the serializers.
- [ ] Run a sandbox bill for company 5, a failing card, and a check of the Stripe charge timing.

### Docs

- [ ] Set this spec to `status: implemented` after the merge.
- [ ] Add the model page entries for the two new models, if the Payments model page exists.

## Acceptance criteria

- [ ] A run for one month builds one statement for each company with new lines (US-1).
- [ ] A second run for the same month builds nothing new (US-1).
- [ ] Two runs at the same time build one statement.
- [ ] A run for an older month is refused when a later statement exists.
- [ ] `lines_total_jpy` equals the sum of the line commissions, and the total equals `amount_due_jpy + carried_out_jpy`.
- [ ] A line never reads the live commission rate.
  - It holds the snapshot.
- [ ] A booking line of a booking with no refund equals `commission_amount_jpy` of the booking.
- [ ] A refund before the build lowers the base of the line (US-6).
- [ ] A refund after the build makes one adjustment line in the next statement (US-6).
  - The same refund never makes a second one.
- [ ] A full refund after billing makes an adjustment, also when the booking is `refunded`.
- [ ] A refund that leaves the commission unchanged makes no line.
- [ ] A refund total that falls below the counted total raises a guard, and the company is not billed.
- [ ] One company with a guard failure does not block the other companies.
- [ ] A total under ¥50 makes no invoice and carries to the next statement.
  - A negative total carries as a credit.
- [ ] A `carried` statement passes its carry into the next statement, and `previous_statement_id` names it.
- [ ] A booking that completes near midnight counts in the month of its own Service Timezone.
- [ ] A company with no completed booking and no refund gets no statement.
- [ ] A sandbox card is charged for `amount_due_jpy`, and the statement becomes `paid` (US-2).
- [ ] A failing sandbox card makes the statement `failed`, and a later successful retry makes it `paid`.
- [ ] A declined card never makes the send job retry in a loop.
- [ ] A send retry 24 hours after a failed first try makes one invoice.
  - It also makes one invoice item.
- [ ] An `invoice.paid` event that arrives before the send manager saves the ref sets `paid` and the ref.
  - The send manager does not set `open` after it.
- [ ] An `invoice.payment_failed` event that arrives first sets `failed` and the ref.
- [ ] An event with a different amount, customer or currency ends as `failed`.
- [ ] An invoice event with no `statement_reference`, or on the Connect endpoint, is ignored.
- [ ] A statement of a company with no active card stays `draft`.
  - It is sent after the card becomes the default payment method.
- [ ] The Owner and the Staff of a company read its statements and its lines (US-3, US-4).
- [ ] A provider never reads a statement of another company, and gets `404`.
- [ ] The provider JSON never holds `provider_invoice_ref`.
- [ ] The team reads every statement, the detail and the totals by month, and the page count is right (US-5).
- [ ] A migration test shows that each check constraint refuses a wrong row.
- [ ] No route accepts an amount, a rate or a state from the client.

## Verification

```bash
# API (from red-cab-api/)
PGGSSENCMODE=disable bin/rails test
bundle exec srb tc
bundle exec rubocop
bundle exec brakeman
```

- `srb tc` reports 18 errors on `main`.
  - The branch must not report more.
- A migration test calls `connection.clear_cache!` in `after_teardown`.
- The test `TouristsCreateManagerConcurrencyTest` is flaky on `main`.
- A sandbox run uses `stripe listen` with the two invoice events, the test card `4242 4242 4242 4242` and the failing card `4000 0000 0000 0341`.

## Open questions

These items are proposed, not agreed, and no page may treat them as rules.

| Question | Proposed default | Blocks |
| --- | --- | --- |
| When does Stripe charge after the finalize call? | A sandbox step checks it. If Stripe waits too long, the adapter calls pay (decision 23). | Build |
| Does the Stripe setup page save the email on the customer, and does Stripe send the invoice or a receipt to it? | A sandbox step checks it. The Stripe account settings decide the emails. | Launch |
| What does Stripe do after the last retry? | Leave the invoice past due. The rollout sets it. | Launch |
| Does the commission include consumption tax, and does the invoice carry the registered number? | Ask the Red Cab owner and a tax adviser. | Launch |
| What does a provider cancellation do to the booking state? | Not designed. See the [Payments open questions](/docs/30-49-domains/payments/payments-decisions/#open-forks). | Launch |
| Does a statement that stays `draft` because of a missing card need an alert for the team? | A later issue adds it. The team sees the state now. | Nothing now |
| What happens when the Stripe customer has a balance, or an invoice is marked paid outside Stripe? | The event `invoice.paid` ends as `failed`, because `amount_paid` is not `amount_due_jpy`. No override of [api-363](./api-363-unpaid-bill.md) sets `paid`, so the statement stays `failed`. The team can only show the listings again for 7 days each time. This is a known limit. | Launch |
| Which bookings does the first enabled run bill? | Every unbilled completed booking since launch. A refund that the provider made in the Stripe dashboard before issue #360 has no row, so that booking is billed in full. Issue #360 must record the old refunds, or the team sets a first billable month. | Turning on the scheduler entry |
| Does a booking that moves to `refunded` before its first build get a booking line? | No. Only `completed` bookings get a first booking line. Issue #360 must confirm that `refunded` means a full refund only. | Issue #360 |
| Do the refund queries stay fast as the history grows? | Not yet. The build loads the ids of all billed bookings of a company. A later issue moves this into grouped SQL, with an explain plan. | Nothing now |

## Review record

| Date | Reviewer | Outcome |
| --- | --- | --- |
| 2026-12-03 | Opus agent (senior payments review) | Not ready. The principal developer approved all 18 findings, and we applied them. |
| 2026-12-03 | Mark Henson Bautista | Approved |
| 2026-12-03 | Opus agent (code review of the branch) | Ready with changes. We fixed the findings that the principal developer approved, and this page lists the others as known limits. |\n