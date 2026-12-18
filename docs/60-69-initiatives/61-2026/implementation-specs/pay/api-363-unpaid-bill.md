---
title: "Hide the listings of an unpaid bill, and give the team three overrides"
sidebar_label: "API · Unpaid bill"
issue: "https://github.com/markmamba/red-cab-api/issues/363"
repos:
  - red-cab-api
status: implemented
phase: 2
context: PAY
related:
  - "docs/30-49-domains/34-payments/payments-decisions.md"
  - "docs/60-69-initiatives/61-2026/implementation-specs/pay/api-362-monthly-commission-bill.md"
  - "docs/60-69-initiatives/61-2026/implementation-specs/pay/api-369-existing-account-and-endpoints.md"
---

## TL;DR

- Ships the table `payments_unpaid_bill_settings` and two team routes that read and create a setting.
- Ships six new columns on `payments_commission_statements`.
  - The first failed charge and the grace end.
  - The copied days and the last warning day.
  - The end of "show listings again".
- Ships the table `payments_commission_statement_events` that records each team override, and nobody edits it.
- Ships three team override routes: extend the grace, retry the charge and show listings again.
- Ships an hourly job that announces each warning once with the domain event `UnpaidBillWarned`.
- Ships a new test in `Catalog::Listing.discoverable`: the company has no failed statement past its grace end.
- Ships the grace end and the end of "show listings again" in the provider bill answers.
- Ships the adapter method `retry_invoice_payment` in `StripeProvider` and `FakeProvider`.
- Does NOT ship any email, because issue #365 handles the emails.
- Does NOT ship a team web page or a provider web page.
- Breaking change: No. The new columns are nullable and no route changes.

## Problem

A failed charge of the monthly bill has no effect today.

- `Payments::ProviderEvents::Handlers::BillingInvoicePaymentFailedManager` only sets `status: "failed"` and `last_payment_failed_at`.
  - It overwrites `last_payment_failed_at` at each failed charge, so no column keeps the first failure.
- Nothing hides the listings of a company that does not pay.
  - [Payments D13](/docs/30-49-domains/payments/payments-decisions/#unpaid-bill-and-overrides) says an unpaid bill hides them after the grace days.
- The owner has not decided the days, and a fixed number in code needs a release for each change.
- The team cannot help a provider who fixed its card.
  - It cannot give more time, retry the charge or show the listings again.

Stripe retries a failed card about 9 times over 14 days.
After the last attempt Stripe stops, and the invoice stays open.
So the Red Cab setting decides when the listings hide.

Evidence: `app/domains/payments/provider_events/handlers/billing_invoice_payment_failed_manager.rb:36-46`, `app/domains/catalog/listing.rb:100-110`, `app/domains/payments/commission_statement.rb:1-60`, issue #363.

## User stories

- US-1: As a team admin, I want to set the days, so no release is needed.
- US-2: As a provider Owner, I want warnings before my listings hide, so I can fix my card in time.
- US-3: As a tourist, I want to see only listings of companies that pay, so I book a safe company.
- US-4: As a team admin, I want to extend the grace, so a provider gets more time.
- US-5: As a team admin, I want to retry the charge, so a provider pays at once.
- US-6: As a team admin, I want to show the listings again, so a provider can sell while it pays.
- US-7: As a team admin, I want each override recorded with its admin and reason, so the audit is clear.
- US-8: As provider Owner or Staff, I want to see the grace end, so I know the hide time.

## Words used in this spec

| Word | Meaning |
| --- | --- |
| failed statement | A `Payments::CommissionStatement` with `status: "failed"`. Stripe declined the card of the monthly bill. |
| grace days | The days between the first failed charge of a statement and the hide of the listings. |
| grace end | The time `payments_commission_statements.grace_ends_at`. A listing of a company with a failed statement hides after it. |
| warning day | A day after the first failed charge when Red Cab announces a warning. The starting values are 1, 7 and 12. |
| `Payments::UnpaidBillSetting` | A row that holds the warning days and the grace days. A new row replaces the old one for later failures. |
| override | An action of a team admin on a failed statement. There are three kinds. |
| `Payments::CommissionStatementEvent` | The row that records one override with the admin, the reason and the time. |
| domain event | A past-tense message that Red Cab publishes after a database commit. |
| `Payments::UnpaidBillSettings::GraceDays` | A plain object with the warning days and the grace days that apply at one time. |
| `OverdueCompaniesQuery` | The query that gives the companies with a failed statement past its grace end. |

## Governing docs

| Kind | Document | Why |
| --- | --- | --- |
| Decision | [Payments D13 — The unpaid bill settings and the team overrides](/docs/30-49-domains/payments/payments-decisions/#unpaid-bill-and-overrides) | The listings hide after the grace days, and the team has three overrides. |
| Decision | [Payments D17 — The grace days start at the first failed charge, and the team overrides follow fixed rules](/docs/30-49-domains/payments/payments-decisions/#unpaid-bill-grace-rules) | The ruling that this spec implements. |
| Decision | [Payments D4 — The commission base is the delivered booking minus refunds](/docs/30-49-domains/payments/payments-decisions/#commission-base) | Why a refund after a bill lowers the next bill. |
| Decision | [Catalog D27 — Payments setup and unpaid bills hide a listing](/docs/30-49-domains/catalog/catalog-decisions/#payments-discoverable-tests) | The place of the new test in `discoverable`. |
| Spec | [api-362 — Build the monthly commission bill](./api-362-monthly-commission-bill.md) | The statement states and the two invoice handlers. |
| Spec | [api-369 — Connect an existing Stripe account](./api-369-existing-account-and-endpoints.md) | The platform endpoint that receives `invoice.paid` and `invoice.payment_failed`. |
| Schema | `red-cab-api/docs/db/payments.dbml` | Column truth. |
| Convention | `red-cab-api/app/domains/AGENTS.md` | Class patterns, and the rule of one derived fact with one builder. |

## What the sandbox showed

The issue records the sandbox steps S9 and S10 as done.

| Finding | Result |
| --- | --- |
| Retry days | A failing card gets about 9 attempts at about day 0, 1.9, 3.75, 5.5, 7.3, 9, 10.8, 12.5 and 14. |
| End of the retries | After the last attempt Stripe stops, and the invoice stays `open`. Stripe never closes it. |

The pay call `POST /v1/invoices/{id}/pay` was checked on 2026-12-05 with the API version `2026-11-18.endive`.

| # | Question | Result |
| --- | --- | --- |
| S1 | A decline on an `open` invoice | `Stripe::CardError`, status 402, code `card_declined`. The invoice stays `open`. |
| S2 | A pay call after Stripe stopped its retries | It works. The old card is declined, and after a card change the invoice becomes `paid`. |
| S3 | A pay call during the retries | A declined call changes neither the attempt count nor the next retry time. |
| S4 | The bank asks the Owner to confirm | `Stripe::CardError`, status 402, code `invoice_payment_intent_requires_action`. The invoice stays `open`. |
| S5 | Events of a failed pay call | Stripe sends `invoice.payment_failed`. In the S4 case it also sends `invoice.payment_action_required`. |
| S6 | A pay call on a paid invoice | `Stripe::InvalidRequestError`, status 400, no code, message "Invoice is already paid". |
| S7 | Two pay calls at the same moment | One call succeeds, and the other gets the error of S6. The invoice has one payment. |

Two parts of the retry have no sandbox proof.
- The adapter method `retry_invoice_payment` ran only against a fake Stripe client in the tests.
- The case "the idempotency key is still in use" of decision 35 was not reproduced for a pay call.
- The sandbox showed the code `idempotency_key_in_use` for a Checkout Session create call on 2026-12-18.
  - See [Payments D21](/docs/30-49-domains/payments/payments-decisions/#payment-retry-same-parameters).

## Design decisions

### The statement and the setting

| # | Decision | Alternatives considered | Rationale |
| --- | --- | --- | --- |
| 1 | `payments_unpaid_bill_settings` is an append-only history, like `payments_commission_rate_settings`. A row holds `warning_days` (an integer array), `hide_after_days`, `effective_from` and the creator `identities_admin_id`. | One row that the team edits. | The history shows what applied at each time. The pattern exists. |
| 2 | With no row, the model constants apply: warnings on day 1, 7 and 12, and a hide on day 14. | A seed row. | A row needs an admin, and no admin exists at migration time. The constants live on the model, as AGENTS asks. |
| 3 | `Payments::UnpaidBillSettings::FetchService.execute(at:)` returns `Payments::UnpaidBillSettings::GraceDays`. It holds `warning_days`, `hide_after_days` and `setting`. `setting` is the newest row with `effective_from <= at`, with its admin loaded, or nil. With nil, the days are the constants. | Read the row in each caller. A folder `unpaid_bill_reads/`. | One derived fact has one builder. A plain object lives in the folder of its model. |
| 4 | The validator of a new setting needs `hide_after_days` from 2 to 60. It needs 1 to 10 warning days, each an integer from 1 up to `hide_after_days - 1`, with no duplicate. It needs an active admin. It refuses an `effective_from` that is more than 5 minutes in the past, with the constant `Payments::UnpaidBillSetting::EFFECTIVE_FROM_PAST_ALLOWANCE`. A late failure event reads the setting of the time of the charge, so an old start would change days after the fact. | A free list. An empty list. | A warning after the hide has no use. [Payments D13](/docs/30-49-domains/payments/payments-decisions/#unpaid-bill-and-overrides) says Red Cab warns the Owner, so one warning day is the least. |
| 5 | At its first failed charge, a statement copies the days into `grace_warning_days` and `grace_hide_after_days`. It sets `first_payment_failed_at` and `grace_ends_at`. | Read the live setting each time. | A change of the setting must not move a running case ([Payments D17](/docs/30-49-domains/payments/payments-decisions/#unpaid-bill-grace-rules)). |
| 6 | `StartGraceService.execute(commission_statement:, failed_at:)` reads the days with `FetchService.execute(at: failed_at)` and assigns those four columns. It assigns nothing when `first_payment_failed_at` is set. It opens no transaction and does not save. The failed handler calls it under its row lock and saves. | Put the code in the handler. | A later failed charge of the same statement does not move the grace. One builder has one test. |
| 7 | `failed_at` is `provider_event.occurred_at`. `BillingInvoicePaymentFailedManager` is the only writer of `status: "failed"`, and a `paid` statement ignores a later failure. | `Time.current`. | The grace starts at the charge and not at the time Red Cab reads the event. |
| 8 | An event that arrives late can set a grace end in the past, so the listings hide at once with no warning. An older failure that arrives after a newer one is ignored, so the grace starts at the newer one. | Start the grace at the read time. | [Payments D17](/docs/30-49-domains/payments/payments-decisions/#unpaid-bill-grace-rules) fixes the grace end at the first failed charge plus the grace days. The order guard of api-362 stays. |
| 9 | `grace_ends_at` is `first_payment_failed_at` plus `grace_hide_after_days` times 24 hours. | Calendar days in the Service Timezone. | A grace is a span of time and not a calendar rule, so it needs no zone. |
| 10 | A migration backfills each failed statement with no `first_payment_failed_at`. It uses `last_payment_failed_at` and the literal values 1, 7, 12 and 14, in a throwaway model. | Leave it null. Read the model constants. | A throwaway model cannot read the real constants. `last_payment_failed_at` is the newest failure, so the provider gets extra days. |
| 11 | Two CHECKs guard the grace. `first_payment_failed_at` needs `grace_ends_at`, `grace_warning_days` and `grace_hide_after_days`. A statement with `status: "failed"` needs all four. The second CHECK has its own migration after the backfill. | One CHECK in one direction. | A failed statement with a null grace never hides. The database is the last guard. |

### The hide rule

| # | Decision | Alternatives considered | Rationale |
| --- | --- | --- | --- |
| 12 | `Payments::CommissionStatements::OverdueCompaniesQuery.relation(at:)` gives the `providers_company_id` of each failed statement with `grace_ends_at <= at` and (`listings_shown_until IS NULL` or `listings_shown_until <= at`). | A stored hide flag. | The query compares times, so a missed job cannot leave a listing visible. |
| 13 | `Catalog::Listing.without_overdue_bill(at: Time.current)` uses the query with `where.not(providers_company_id:)`. `discoverable_apart_from_packages(at: Time.current)` adds it, and `discoverable(at:)` passes its `at` through. | Check in each reader. Always use `Time.current`. | `discoverable` is the one home of the visibility rule. The `NOT IN` is safe, because `payments_commission_statements.providers_company_id` is NOT NULL. |
| 14 | `Catalog::Listings::HiddenReasonsService` gets the code `unpaid_bill_overdue`. Its comment then counts 9 queries. | The code `bill_past_grace`. | The provider must see why a listing is hidden, in words that it knows. |
| 15 | The test works at the level of the company and does not touch a booking. | Cancel the bookings. | Confirmed bookings stay ([Payments D13](/docs/30-49-domains/payments/payments-decisions/#unpaid-bill-and-overrides)). |
| 16 | A paid statement never hides a listing, because the query reads `status: "failed"` only. | A flag on the company. | The state of the statement is the one source. |
| 17 | The partial index `index_payments_commission_statements_on_failed_grace_end` on `grace_ends_at` where `status = 'failed'` serves the query. | An index on the company and the grace end. No index. | The query filters a range on `grace_ends_at`. `discoverable` runs on each marketplace read. |
| 18 | The provider bill answers add `grace_ends_at` and `listings_shown_until`, in the list and in the detail. They hold no admin, reason or override record. | A later issue. | The provider portal shows the state of the bill ([Payments D13](/docs/30-49-domains/payments/payments-decisions/#unpaid-bill-and-overrides)). |
| 19 | No new path exists for an invoice that is paid outside Stripe, or in part by a customer balance. The event `invoice.paid` fails its amount check, and the statement stays `failed`. The team can only use "show listings again", for 7 days each time. | The handler sets `paid` for such an event. | The team cannot mark a statement paid ([Payments D13](/docs/30-49-domains/payments/payments-decisions/#unpaid-bill-and-overrides)). |

### The warnings

| # | Decision | Alternatives considered | Rationale |
| --- | --- | --- | --- |
| 20 | The hourly job `SendUnpaidWarningsJob` loops over failed statements with a `grace_ends_at` after now, and calls `WarnUnpaidManager` for each. A failure of one statement goes to Sentry and does not stop the loop. | One query that warns all. | It follows `BuildMonthlyJob`. |
| 21 | The elapsed days are the whole 24-hour periods since `first_payment_failed_at`. The due day is the largest copied warning day that is not above the elapsed days and is above `last_warning_day`. A missed run sends only the newest warning. | Send each missed warning. | A provider needs the newest state, and not three emails at once. |
| 22 | The manager sends no warning after the grace end. | Warn at any time. | The listings are hidden already. |
| 23 | The manager locks the statement, sets `last_warning_day`, and publishes `Payments::Events::UnpaidBillWarned` after the commit. The payload holds the statement, the warning day and the grace end. | Publish inside the transaction. | A domain event follows the commit ([AGENTS, domain events](https://github.com/markmamba/red-cab-api/blob/main/app/domains/AGENTS.md)). The principal developer chose a domain event on 2026-12-05. |
| 24 | The publisher has no handler for the event until issue #365 adds one, and it ignores an event with no handler. The warning is at most once. | A retry table. | Issue #365 owns the email and may add a retry. |
| 25 | The scheduler entry `payments_unpaid_bill_send_warnings` has the cron `'15 * * * * UTC'` and ships `enabled: false`. | A daily run at 01:00 UTC. | A daily run can send a warning almost 24 hours late, and one failed run can lose the last warning. |

### The overrides

| # | Decision | Alternatives considered | Rationale |
| --- | --- | --- | --- |
| 26 | Three routes under a statement: `grace_extensions`, `charge_retries` and `visibility_windows`. Each is a `POST` with `create`. | One route with a `kind`. Custom actions. | AGENTS forbids custom actions and verb paths. One route for each override keeps one request, one validator and one manager each. |
| 27 | Each override needs a `reason` of 1 to 500 characters, and an active admin. | Optional reason. | Each override records the admin, a reason and the time ([Payments D13](/docs/30-49-domains/payments/payments-decisions/#unpaid-bill-and-overrides)). |
| 28 | Each override needs `status: "failed"` in its validator. A paid, draft, open or carried statement gives a validation error. A retry also needs a statement of the configured payment provider, because only the provider that made the invoice can charge it. | Allow any state. | An override on a paid statement has no meaning. |
| 29 | "Extend the grace" takes `extra_days` from 1 to 30. The new `grace_ends_at` is the later of the old value and `Time.current`, plus `extra_days` times 24 hours. The event keeps the old and the new value. | A fixed number. A date from the admin. | An expired grace gets whole days from now, and a running grace gets days on top. The audit shows the change. |
| 30 | "Show listings again" sets `listings_shown_until` to `Time.current` plus 7 days. The constant is `Payments::CommissionStatementEvent::SHOW_LISTINGS_AGAIN_DAYS`. It ends when the statement is paid, because the query reads `failed` only. | A team setting. | The principal developer approved D17 with a fixed window on 2026-12-05. |
| 31 | The extension and "show listings again" managers lock the statement row, check `status: "failed"` again and then write. | No lock. | A paid event can arrive at the same moment. |
| 32 | "Retry the charge" calls the adapter method `retry_invoice_payment`. It never sets `paid`. The Stripe event `invoice.paid` sets `paid` through the handler of api-362. | Set `paid` when Stripe answers `paid`. | The team cannot mark a statement paid ([Payments D13](/docs/30-49-domains/payments/payments-decisions/#unpaid-bill-and-overrides)). |
| 33 | `retry_invoice_payment` first reads the invoice. A `paid` invoice gives `already_paid` with no pay call. Otherwise it calls `client.v1.invoices.pay`. | Call pay at once. | The read avoids an error that is not a failure. |
| 34 | The method returns `Payments::Adapters::InvoicePayAttempt` with `result` in `charged`, `declined`, `needs_confirmation`, `already_paid` or `unknown`. It rescues `Stripe::CardError` of the pay call itself. The code `invoice_payment_intent_requires_action` gives `needs_confirmation`, and every other code gives `declined`. | Let `with_provider_errors` map the error. Raise on a decline. One value for both. | The wrapper maps a card error to the reason `connection`. After `needs_confirmation` a new retry does not help, because the Owner must confirm on the Stripe invoice page. |
| 35 | A pay call with the reason `connection` or `payment_preparing` gives `unknown`, and the retry records it. The reason `payment_preparing` means that the idempotency key is still in use, because the Stripe library repeats a slow call with the same key. After a `Stripe::InvalidRequestError` of the pay call, the method reads the invoice again, and a `paid` invoice gives `already_paid`. The reason `parameters_changed` also gives `unknown`, because the first call may have charged the card. Every other error raises, and so does a failed first read. The manager then raises `Errors::UnprocessableContentError` and writes no event. A refused Stripe key also goes to Sentry, because it is a fault of Red Cab. | An error with no record for a timeout. A match on the error message. | After a timeout the card may be charged, so the record must exist. The sandbox error for a paid invoice has no code. |
| 36 | The retry manager runs its validator before the Stripe call. Under the lock it always inserts the event, whatever the status is then. | Check `failed` again under the lock. | `invoice.paid` can arrive between the call and the lock. A call that charged a card must keep its record. |
| 37 | The retry manager makes the event `uuid` before the call. The idempotency key is `commission_statement:{statement_uuid}:retry:{event_uuid}`. | No key. One key for each statement. | A fixed key would replay a cached decline for 24 hours after the provider changes its card. |
| 38 | The retry manager calls Stripe before its transaction. The transaction locks the statement and inserts the event. | Call Stripe inside the lock. | A network call must not run under a lock. |
| 39 | A second override of the same kind is allowed. Each one adds a row. | One row for each kind. | The record is a history. |
| 40 | `Payments::CommissionStatementEvent` has `attr_readonly` on every column, and `readonly?` is true for a saved record. So no code can save it again or destroy it. | A database trigger. | The pattern of the project is `attr_readonly` and no update path. |
| 41 | No roles for overrides. Any active team admin can use one. | A role column. | [Payments D17](/docs/30-49-domains/payments/payments-decisions/#unpaid-bill-grace-rules). |
| 42 | The routes add no new `code:` string. | One code for each failure. | A failure of an override never needs its own action in the client. |
| 43 | `Payments::Serializers::TeamCommissionStatementDetailSerializer` adds `first_payment_failed_at`, `grace_ends_at`, `last_warning_day`, `listings_shown_until` and `events`. `events` uses `TeamCommissionStatementEventEmbeddedSerializer`, which holds the same fields as the answer of an override. `TeamShowManager` loads `events: :created_by_admin`. | No read of the events. | The team must see the audit that it makes. A serializer never queries. |
| 44 | Each override manager returns the event with its admin and its statement loaded. | Load in the serializer. | The answer holds the statement `uuid` and the admin, and a serializer never queries. |
| 45 | `GET .../unpaid_bill_settings/current` always gives `200`. The field `source` is `default` or `setting`. | `404` with no row, like the rate setting. | The team must see the days that apply. |

## API contract

| Method | Path | Auth | Request body | Response | Notes |
| --- | --- | --- | --- | --- | --- |
| GET | `/team/payments/unpaid_bill_settings/current` | Team session | None | `200` with an unpaid bill setting | Gives the values that apply now. |
| POST | `/team/payments/unpaid_bill_settings` | Team session | `warning_days`, `hide_after_days`, `effective_from` | `201` with an unpaid bill setting | A new row. It applies to statements that fail after `effective_from`. |
| POST | `/team/payments/commission_statements/:statement_id/grace_extensions` | Team session | `extra_days`, `reason` | `201` with a statement event | `statement_id` is the statement `uuid`. |
| POST | `/team/payments/commission_statements/:statement_id/charge_retries` | Team session | `reason` | `201` with a statement event | The event holds `charge_result`. |
| POST | `/team/payments/commission_statements/:statement_id/visibility_windows` | Team session | `reason` | `201` with a statement event | The event holds `listings_shown_until`. |

- An unknown statement `uuid` gives `404`.
- A statement that is not `failed` gives `422`.
- A retry on a statement of a payment provider that is not the configured one gives `422`.
- A new setting that starts more than 5 minutes in the past gives `422`.
- A retry that Stripe refuses, for an invoice that is not paid, gives `422` and writes no event.
- A request with no team session gives `401`.
- The request of a new setting permits the array `warning_days: []`.

A setting answer holds these fields.
- `warning_days`, `hide_after_days` and `source`.
- `uuid`, `effective_from`, `created_at` and `created_by_admin`.
  - All four are null when `source` is `default`.
- `created_by_admin` has the fields of `Identities::TeamAdminBaseSerializer`.

This is the answer of the current route with no row.

```json
{
  "warning_days": [1, 7, 12],
  "hide_after_days": 14,
  "source": "default",
  "uuid": null,
  "effective_from": null,
  "created_at": null,
  "created_by_admin": null
}
```

An event holds these fields.
- `uuid`, `kind`, `reason`, `extra_days`, `grace_ends_at_before`, `grace_ends_at_after`.
- `listings_shown_until`, `charge_result` and `created_at`.
- `commission_statement_id` (the statement `uuid`) and `created_by_admin`.
- No raw `id`.

The provider bill answers get two new fields.
- `grace_ends_at` and `listings_shown_until`.
- Both are null for a statement that never failed or never had the window.

### The new tables and columns

```ruby
# db/migrate/{timestamp}_create_payments_unpaid_bill_settings.rb
create_table(:payments_unpaid_bill_settings) do |t|
  t.string      :uuid, null: false
  t.references  :identities_admin, null: false, foreign_key: { to_table: :identities_admins }
  t.integer     :warning_days, array: true, null: false
  t.integer     :hide_after_days, null: false
  t.timestamptz :effective_from, null: false
  t.timestamptz :created_at, null: false
  t.timestamptz :updated_at, null: false
end
```

- A CHECK says `hide_after_days BETWEEN 2 AND 60`.
- A CHECK says `cardinality(warning_days) BETWEEN 1 AND 10`.
- The index on `effective_from` and the unique index on `uuid` follow the rate setting table.
- `warning_days` is the first array column of the schema, and the DBML type is `integer[]`.

The migration for `payments_commission_statement_events` adds these columns.

| Column | Type | Meaning |
| --- | --- | --- |
| `uuid` | string | External reference. |
| `payments_commission_statement_id` | bigint | FK to `payments_commission_statements.id`. |
| `identities_admin_id` | bigint | FK to `identities_admins.id`, the admin who made the override. |
| `kind` | string | `rails_enum(:grace_extended, :charge_retried, :listings_shown_again)`. |
| `reason` | text | The reason of the admin. |
| `extra_days` | integer, null | Only for `grace_extended`. |
| `grace_ends_at_before` | timestamptz, null | Only for `grace_extended`. The old grace end. |
| `grace_ends_at_after` | timestamptz, null | Only for `grace_extended`. The new grace end. |
| `listings_shown_until` | timestamptz, null | Only for `listings_shown_again`. |
| `charge_result` | string, null | Only for `charge_retried`. `rails_enum(:charged, :declined, :needs_confirmation, :already_paid, :unknown)`. |
| `created_at`, `updated_at` | timestamptz | The time of the override. |

The CHECKs of the events table are these.
- `char_length(reason) BETWEEN 1 AND 500`.
- `grace_extended` needs `extra_days` from 1 to 30, `grace_ends_at_before` and `grace_ends_at_after`.
- `listings_shown_again` needs `listings_shown_until`.
- `charge_retried` needs `charge_result`, with one of the five values.
- Each kind keeps the columns of the other kinds null.

The migration for the statement adds these columns, all null.

| Column | Type | Meaning |
| --- | --- | --- |
| `first_payment_failed_at` | timestamptz | The first failed charge. |
| `grace_ends_at` | timestamptz | The end of the grace. |
| `grace_warning_days` | integer array | The warning days that the statement copied. |
| `grace_hide_after_days` | integer | The grace days that the statement copied. |
| `last_warning_day` | integer | The highest warning day that Red Cab announced. |
| `listings_shown_until` | timestamptz | The end of "show listings again". |

The migrations run in this order.
1. Create the settings table.
2. Create the events table.
3. Add the six statement columns, the first CHECK of decision 11 and the index of decision 17.
4. Backfill the failed statements (decision 10).
5. Add the CHECK that a failed statement has its grace.

### Files to create or modify (API)

Payments, change:
- `app/domains/payments/provider_events/handlers/billing_invoice_payment_failed_manager.rb` (call `StartGraceService`).
- `app/domains/payments/adapters/adapter.rb`, `stripe_provider.rb` and `fake_provider.rb` (the method `retry_invoice_payment`).
- `app/domains/payments/serializers/team_commission_statement_detail_serializer.rb` (new fields and events).
- `app/domains/payments/serializers/providers_commission_statement_base_serializer.rb` (two new fields).
- `app/domains/payments/commission_statements/team_show_manager.rb` (load the events).
- `app/domains/payments/commission_statement.rb` (the association `events`).
- `docs/db/payments.dbml` and `docs/db/redcab.dbml`.
- `db/schema.rb`.

Payments, new:
- `app/domains/payments/unpaid_bill_setting.rb` and `commission_statement_event.rb`.
- `app/domains/payments/unpaid_bill_settings/team_create_{request,validator,manager}.rb` and `team_show_manager.rb`.
- `app/domains/payments/unpaid_bill_settings/fetch_service.rb` and `grace_days.rb`.
- `app/domains/payments/commission_statements/start_grace_service.rb`.
- `app/domains/payments/commission_statements/overdue_companies_query.rb`.
- `app/domains/payments/commission_statements/warn_unpaid_manager.rb`.
- `app/domains/payments/commission_statements/team_{grace_extension,charge_retry,visibility_window}_create_{request,validator,manager}.rb`.
- `app/domains/payments/events/unpaid_bill_warned.rb`.
- `app/domains/payments/adapters/invoice_pay_attempt.rb`, a plain object.
- `app/domains/payments/serializers/team_unpaid_bill_setting_detail_serializer.rb`.
- `app/domains/payments/serializers/team_commission_statement_event_base_serializer.rb` and `team_commission_statement_event_embedded_serializer.rb`.
- `app/jobs/payments/commission_statements/send_unpaid_warnings_job.rb`.
- `app/controllers/team/payments/unpaid_bill_settings_controller.rb`.
- `app/controllers/team/payments/commission_statements/grace_extensions_controller.rb`, `charge_retries_controller.rb` and `visibility_windows_controller.rb`.
- `db/migrate/`: the five migrations.

Outside Payments (needs the approval of the principal developer):
- `config/routes/team_routes.rb` (five routes).
- `config/sidekiq_scheduler.yml` (the entry with `enabled: false`).
- `app/domains/catalog/listing.rb` (the scope `without_overdue_bill`, and the `at:` of `discoverable_apart_from_packages`).
- `app/domains/catalog/listings/hidden_reasons_service.rb` (the code `unpaid_bill_overdue`).
- Tests under `test/domains/catalog/` for the new test.

Tests and types:
- Tests under `test/domains/payments/`, `test/controllers/team/payments/` and `test/jobs/`.
- `test/shared/unpaid_bill_migration_test.rb`, for the CHECKs and the backfill.
- `test/shared/create_payments_commission_statements_migration_test.rb` and `test/jobs/payments/commission_statements/build_monthly_job_test.rb` write a `failed` row with no grace.
  - They must set the grace columns.
- `test/support/payments_commission_statement_test_helper.rb` gets the method `create_failed_statement!`.
- The RBI files that `bin/tapioca dsl` writes for each new model and job.
- The RBI path helper files that the new routes change.

## Data / domain touchpoints

- Bounded context: PAY, with one read in CAT (the new test in `discoverable`).
- Transaction boundaries: each override manager locks the statement row and writes.
  - The retry manager calls Stripe before its transaction.
  - The services open no transaction.
- Snapshots: no snapshot changes.
  - The amount columns of a statement stay read-only, and an override never touches them.
- Order of events: `invoice.paid` can arrive during a retry, after an extension or after the grace end.
  - The handler of api-362 sets `paid`, and the query then stops hiding the listings.
  - A retry still records its event.
- A failed pay call sends `invoice.payment_failed`.
  - The handler updates `last_payment_failed_at` and does not move the grace.
- The adapter does not read `invoice.payment_action_required`.

## Worked example

Taro owns a bus company, and the statement of November is ¥15,000.
The starting values apply.

1. Stripe declines Taro's card on 2026-12-03 at 15:30 UTC.
2. `BillingInvoicePaymentFailedManager` sets `status: "failed"`, and `StartGraceService` copies warning days 1, 7 and 12 and a hide after 14 days.
3. `first_payment_failed_at` is 2026-12-03 15:30 UTC, and `grace_ends_at` is 2026-12-17 15:30 UTC.
   - Taro's company reads `grace_ends_at` in its bill answer.
4. Stripe declines the card again on day 1.9.
   - The handler changes nothing in the grace.
5. On 2026-12-04 at 15:15 UTC the hourly job finds 0 whole days, so it sends no warning.
6. On 2026-12-04 at 16:15 UTC the job finds 1 whole day, sets `last_warning_day` to 1 and publishes `UnpaidBillWarned`.
7. On 2026-12-17 at 16:00 UTC Taro still has not paid, so `discoverable` hides all listings of his company.
   - The hidden reasons hold `unpaid_bill_overdue`.
8. Taro calls the team at 16:30 UTC.
   - A team admin extends the grace by 3 days with the reason "The provider changes its card today."
9. The new `grace_ends_at` is 2026-12-20 16:30 UTC, and the listings show again at once.
   - The event keeps the old value 2026-12-17 15:30 UTC.
10. Taro changes his card, and a team admin retries the charge.
   - Stripe answers `charged`.
11. Stripe sends `invoice.paid`.
   - The handler sets `paid`, and the listings stay visible.

## Rollout

The hide rule is live as soon as the migrations and the code run, with the job off.

1. Check that each failed statement has a `last_payment_failed_at`, because the backfill reads it.
2. Merge this change with the entry `payments_unpaid_bill_send_warnings` `enabled: false`.
3. Run the migrations.
   - The backfill gives each failed statement a grace end.
   - A statement with a grace end in the past hides its listings at once.
4. Check for `Payments::ProviderEvent` rows with `status: "failed"` and `canonical_event_type: "billing_invoice_payment_failed"`.
   - The old code writes no grace, so the database refuses its `failed` statement during the deploy.
   - Stripe does not send the event again, and no sweep replays this type.
   - Replay each row in a Rails console with `Payments::ProviderEvents::ReplayFailedManager.execute(provider_event:)`.
5. Ask the owner for the starting values, and create the first setting in the team portal if they differ.
6. Turn on the entry only after issue #365 adds the email handler.
   - A warning that runs before it is lost.

## Out of scope

- Every email, including the warning emails and the bill state email (issue #365).
- A team web page and a provider web page.
  - A web issue adds the message for the hidden reason `unpaid_bill_overdue`.
- A change to the owner decision on the starting values.
- A refund that makes a failed statement smaller.
  - The statement amounts stay read-only.
- A way to set `paid` for an invoice that is paid outside Stripe (decision 19).

## Tasks

### API

- [x] Run `bundle exec srb tc` on `main` and confirm the count of 18 before coding.
- [x] Answer the sandbox questions S1 to S7.
- [x] Write the DBML, the five migrations and the migration tests.
- [x] Add `Payments::UnpaidBillSetting`, `FetchService`, `GraceDays` and the two team routes.
- [x] Add `StartGraceService`, and call it from the failed handler.
- [x] Add the six columns to the statement model and the `events` association.
- [x] Add `Payments::CommissionStatementEvent` with `attr_readonly`.
- [x] Add `OverdueCompaniesQuery`, `Catalog::Listing.without_overdue_bill` and the hidden reason code.
- [x] Add the two fields to the provider bill answers.
- [x] Add `WarnUnpaidManager`, the job, the event class and the scheduler entry with `enabled: false`.
- [x] Add `retry_invoice_payment` to `Adapter`, `StripeProvider` and `FakeProvider`.
- [x] Add the three override routes with their requests, validators, managers, serializers and controllers.
- [x] Add the new fields and events to the team statement detail.
- [x] Fix the two existing tests that write a `failed` row with no grace.
- [x] Run `bin/tapioca dsl` for each new model and job.
- [x] Add the tests.
  - Include a setting change in the middle of a case.
  - Include a second override and an override on a paid statement.
  - Include a failure event that arrives after its grace end.

### Docs

- [x] Add Payments D17 to the Payments decisions page, and update its open questions.
- [x] Update the Catalog decisions page.
  - Remove the open question on the length of "show listings again".
  - Remove the open question on the hidden reason codes, and name the three codes in Catalog D27.
- [x] Change the api-362 open question on an invoice paid outside Stripe.
  - No override sets `paid` (decision 19).
- [x] Set this spec to `status: implemented` after the merge.

## Acceptance criteria

- [ ] A statement that fails gets its own copy of the days (US-1).
  - A later change of the setting does not change it.
- [ ] A second failed charge of the same statement does not move the grace end.
- [ ] The grace starts at the time of the Stripe event, and not at the time Red Cab reads it.
- [ ] A failure event that arrives after its grace end hides the listings at once.
- [ ] The database refuses a `failed` statement with no grace.
- [ ] The backfill gives each old failed statement a grace end.
- [ ] After the grace end, no listing of that company is discoverable, and its confirmed bookings stay (US-3).
- [ ] `discoverable(at:)` uses the same `at` for the bill test.
- [ ] A paid, draft, open or carried statement never hides a listing.
- [ ] A statement that becomes `paid` shows the listings again at once.
- [ ] A company with two failed statements stays hidden until both are paid or extended.
- [ ] The hidden reasons of a listing hold `unpaid_bill_overdue` after the grace end.
- [ ] The provider bill list and detail hold `grace_ends_at` and `listings_shown_until` (US-8).
  - They hold no admin, reason or event.
- [ ] An extension moves the grace end by `extra_days` from the later of the old end and now (US-4).
  - The event holds the admin, the reason, the old end and the new end (US-7).
- [ ] An extension of 0 days, 31 days or no reason gives `422`.
- [ ] "Show listings again" shows the listings for 7 days and records the reason (US-6, US-7).
- [ ] "Retry the charge" never sets `paid`, and the event `invoice.paid` sets it (US-5).
- [ ] A declined card gives `declined`, and never a `connection` error.
- [ ] A charge that the bank asks to confirm gives `needs_confirmation`.
- [ ] A paid invoice gives `already_paid` with no pay call.
- [ ] An invoice that becomes paid between the read and the pay call gives `already_paid` with an event.
- [ ] A timeout of the pay call gives `201` and an event with `charge_result: "unknown"`.
- [ ] A refused request on an unpaid invoice, or a failed first read, gives `422` and writes no event.
- [ ] A retry keeps its event when `invoice.paid` arrives before the lock.
- [ ] Two quick retries make two events and two different idempotency keys, and never two charges.
- [ ] An override on a statement that is not `failed` at the start gives `422` and writes no event.
- [ ] An extension or "show listings again" on a statement that becomes `paid` before the lock writes no event.
- [ ] A second override of the same kind adds a second event.
- [ ] No route changes an amount or marks a statement paid.
- [ ] The job announces each warning once, and a missed run sends only the newest warning (US-2).
- [ ] The job sends no warning after the grace end.
- [ ] A failed statement of one company does not stop the warning of another statement.
- [ ] No update path exists for an event row.
- [ ] A request with no team session gives `401`.
- [ ] The current setting route gives `200` with `source: "default"` when no row exists.
- [ ] A new setting with no warning day gives `422`.
- [ ] A new setting with a warning day at or after `hide_after_days` gives `422`.
- [ ] A new setting that starts more than 5 minutes in the past gives `422`.
- [ ] A retry on a statement of another payment provider gives `422` and writes no event.
- [ ] The query count of `discoverable` does not grow with the number of listings.
- [ ] Tests make no network call.

## Verification

```bash
# API (from red-cab-api/)
PGGSSENCMODE=disable bin/rails test
bundle exec srb tc
bundle exec rubocop
bundle exec brakeman
```

- The count of `srb tc` errors must not pass 18.
- The test `FakeProviderTest` "concurrent duplicate initiate_payment calls reuse the same operation" is flaky on `main`.

## Open questions

These items are proposed, not agreed, and no page may treat them as rules.

| Question | Proposed default | Blocks |
| --- | --- | --- |
| What are the starting values of the unpaid bill settings? | Warnings on day 1, 7 and 12, and a hide on day 14. The owner decides. | Launch |
| How does the Owner learn that the bank asks for a confirmation? | The emails of issue #365 link to the Stripe invoice page. | Launch |
| What must the team do when a bill is paid outside Stripe, or by a customer balance? | Nobody marks a Red Cab invoice paid in the Stripe dashboard. If it happens, the team uses "show listings again" every 7 days. | Launch |
| Does the web show a message for the hidden reason `unpaid_bill_overdue`? | Yes. A web issue adds it. | Nothing now |
| Does a warning that the job loses after its commit need a retry? | No. Issue #365 may add one. | Nothing now |
| Does a provider get a new warning after a long grace extension? | No. The job sends only a warning day above the last one that it announced. Issue #365 may change this. | Nothing now |
| Does a statement in `open` that Stripe never charges hide a listing? | No. Api-362 lists this as a known limit. | Nothing now |

## Review record

| Date | Reviewer | Outcome |
| --- | --- | --- |
| 2026-12-05 | Opus agent (spec review) | Not ready. The principal developer approved all 18 findings, and we applied them. |
| 2026-12-05 | Mark Henson Bautista | Approved |
| 2026-12-05 | Opus agent (code review of the branch) | 12 findings. The principal developer approved fixes in the code for 9, and 2 notes for this page. One was not applied. This page records the differences. |
