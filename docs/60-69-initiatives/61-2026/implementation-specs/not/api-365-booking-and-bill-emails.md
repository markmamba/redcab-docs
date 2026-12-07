---
title: "Send the booking, cancellation, refund, support and bill emails"
sidebar_label: "API · Booking and bill emails"
issue: "https://github.com/markmamba/red-cab-api/issues/365"
repos:
  - red-cab-api
status: implemented
phase: 2
context: NOT
related:
  - "docs/30-49-domains/33-bookings/bookings-decisions.md"
  - "docs/30-49-domains/34-payments/payments-decisions.md"
  - "docs/60-69-initiatives/61-2026/implementation-specs/bkg/api-361-support-thread.md"
  - "docs/60-69-initiatives/61-2026/implementation-specs/bkg/api-364-cancellation-request.md"
  - "docs/60-69-initiatives/61-2026/implementation-specs/pay/api-363-unpaid-bill.md"
---

## TL;DR

- Adds 16 emails in two pull requests.
- Pull request 1 adds 7 booking, cancellation and support emails, and every event that they need exists.
- Pull request 2 adds 9 refund and bill emails, with new events, two new columns and one new job.
- Pull request 2 turns on the warning job of [api-363](../pay/api-363-unpaid-bill.md).
- Does NOT ship the production mail settings, any web page or any retry table.
- Does NOT ship an email to Staff or an email about a lost dispute.
- Does NOT ship an email to the team about a failed bill.
- Breaking change: Yes, for production settings only.
  - `support_email` loses its production default.

## Problem

Red Cab sends no email about a booking, a refund, a support message or a bill.

- The domain `Notifications` sends account emails and provider approval emails only.
- The class `Shared::DomainEvents::Publisher` has no handler for these four published events.
  - `BookingConfirmed`
  - `CancellationRequested`
  - `SupportMessageCreated`
  - `UnpaidBillWarned`
- No event exists for a successful refund, a paid bill, a finished provider setup or a changed listing hide.
- No write happens when a grace time passes, so no code can publish the hide at that moment.
- The class `Shared::DomainEvents::Publisher` catches no error, so an error in a handler fails the action that published.
- The file `config/red_cab.yml` gives production the placeholder support address `help.support@redcab.app`.
- The scheduler entry `payments_unpaid_bill_send_warnings` has `enabled: false` until an email handler exists.

Evidence: `app/domains/shared/domain_events/publisher.rb`, `app/domains/notifications/`, `config/red_cab.yml`, `config/sidekiq_scheduler.yml`, issue #365 and its comment.

## User stories

- US-1: As a tourist, I want an email when my booking is confirmed, so I have proof and a link.
- US-2: As a provider owner, I want an email about a new booking, so I can prepare the service.
- US-3: As a tourist, I want an email when my cancellation request is saved, so I know it arrived.
- US-4: As a provider owner, I want an email about a cancellation request, so I can decide the refund.
- US-5: As a team admin, I want an alert at the support address, so no message waits unseen.
- US-6: As a tourist or provider owner, I want an email from support, so I read it.
- US-7: As a tourist, I want an email when money goes back to me, so I know to expect it.
- US-8: As a provider owner, I want an email after setup, so I know it worked.
- US-9: As a provider owner, I want bill emails, so I can act in time.
- US-10: As a provider owner, I want to hear when listings hide or return, so I can act.

## Words used in this spec

| Word | Meaning |
| --- | --- |
| mail key | A value of `notifications_dispatches.mail_key`. It names one kind of email. |
| dispatch | A record `Notifications::Dispatch`. It stores one email to one receiver. |
| enqueue manager | The class `Notifications::{MailKey}::EnqueueManager`. It creates the dispatches of one mail key. |
| idempotency suffix | The last part of `notifications_dispatches.idempotency_key`. Two sends with the same key make one dispatch. |
| job arguments | The plain strings that the job `Notifications::Dispatches::ProcessJob` receives. They are copied when the event happens. |
| Owner | A `Providers::Membership` with the owner role that is active. `Providers::Memberships::ActiveOwnersService` returns them. |
| reversal | A `Payments::Refund` with `bookings_order_id: null`. Red Cab returned a payment, and no booking exists. |
| announce column | A new column on `payments_provider_billing_accounts` that says an email event was published. |

## Governing docs

| Kind | Document | Why |
| --- | --- | --- |
| Decision | [Bookings D5 — A booking or support email carries no text of a person](/docs/30-49-domains/bookings/bookings-decisions/#booking-emails) | Receivers and content of the booking and support emails |
| Decision | [Payments D18 — Red Cab sends emails about refunds, the provider setup and the bill](/docs/30-49-domains/payments/payments-decisions/#money-emails) | Receivers and moments of the money emails |
| Decision | [Bookings D1](/docs/30-49-domains/bookings/bookings-decisions/#cancellation-request) and [D4](/docs/30-49-domains/bookings/bookings-decisions/#support-thread) | The request and the support thread |
| Decision | [Payments D8 — The booking page shows that Red Cab is not a party](/docs/30-49-domains/payments/payments-decisions/#not-a-party-notice) | The notice in the confirmation email |
| Decision | [Payments D17 — The grace days start at the first failed charge](/docs/30-49-domains/payments/payments-decisions/#unpaid-bill-grace-rules) | Warning days, grace end and hide rule |
| Schema | `red-cab-api/docs/db/notifications.dbml` and `payments.dbml` | Column truth |
| Convention | `red-cab-api/app/domains/AGENTS.md` and [Date and time](/docs/20-29-backend/conventions/datetime-and-timezones) | Events, managers and time display |

## Design decisions

### Delivery

| # | Decision | Alternatives considered | Rationale |
| --- | --- | --- | --- |
| 1 | Two pull requests: booking and support emails first, money emails second. | One pull request. Three pull requests. | The first needs handlers only. One pull request is too large to review. |
| 2 | Each mail key has its own folder with one enqueue manager. Each manager returns early when the event is not for its key. | One manager for several keys. | The pattern of the domain stays, and each file is predictable. |
| 3 | Each enqueue manager rescues its whole body and calls `Notifications::Shared::ReportEnqueueErrorService`. | Rescue in the publisher. | The publisher catches nothing, and a saved action must succeed. |
| 4 | The new service `Notifications::Shared::ProviderOwnersEnqueueService` makes one dispatch for each Owner. A missing Owner is reported. One bad Owner does not stop the others. `Notifications::Shared::OwnerDecisionEnqueueService` calls it. | A copy of the Owner loop in each manager. | The existing service already holds this behaviour. |
| 5 | The new service `Notifications::Shared::TouristEnqueueService` makes the dispatch of a tourist from a `Tourists::Profile`. | A copy in each manager. | Four mail keys need the same steps. |
| 6 | When `perform_later` raises, `Notifications::Dispatches::Shared::EnqueueManager` marks the new or retried dispatch `failed`, and then reports as today. | Leave the dispatch `pending`. | A `pending` row is never tried again, and a `failed` row is queued again by a repeated event. |
| 7 | Delivery is at most once. No retry table and no timer. | An outbox table. | [Payments D18](/docs/30-49-domains/payments/payments-decisions/#money-emails) accepts a rare lost email. |
| 8 | No job argument holds a message body, the cancellation request message, a phone number, an email address, a pickup address or a note. | Copy the texts of support. | [Bookings D5](/docs/30-49-domains/bookings/bookings-decisions/#booking-emails). |
| 9 | Job arguments hold raw values as strings: an ISO 8601 instant, a zone name, an integer amount and a `YYYY-MM-DD` month. The mailer formats them in the locale of the dispatch. | Format at enqueue time. | A Japanese email must not hold an English month name. |
| 10 | A booking time shows in `bookings_orders.service_timezone`, and the zone name follows it. | The zone of the receiver. | The date and time convention names the Service Timezone. |
| 11 | The production block of `config/red_cab.yml` gives `support_email` no default. Every mail key that needs it lists it in `required_settings`. | Keep the placeholder. | A guard must block. An alert must not go to an address that nobody reads. |
| 12 | Cursor drafts the Japanese text. The principal developer checks it before launch. | Wait for the checked text before the merge. A new issue for the check. | The locale test needs both languages. The principal developer reads and speaks Japanese. |
| 28 | `Notifications::Dispatches::ProcessManager` blocks a dispatch with a blank receiver address, with the reason `Missing recipient email`. | Let the mailer fail. | An alert can be saved while `support_email` is blank, and such a row must never reach the mailer. |

### Money events (pull request 2)

| # | Decision | Alternatives considered | Rationale |
| --- | --- | --- | --- |
| 13 | `Payments::ProviderEvents::Handlers::RefundSucceededManager` publishes `Payments::Events::RefundSucceeded` after the commit, only when this run creates a succeeded refund or moves one to `succeeded`. | Publish on every processed event. | The one-time import records old refunds. A later event for them must send nothing. |
| 14 | A refund with a booking sends `refund_made`. A reversal sends `payment_returned`. A lost dispute publishes nothing, because `DisputeClosedManager` does not change. | A separate event for a reversal. | One fact, a succeeded refund, with two readers. |
| 15 | `BillingInvoicePaidManager` publishes `Payments::Events::CommissionStatementPaid` after the commit, only when the status before the write was not `paid`. | Publish on each paid event. | One bill sends one email. |
| 16 | The new manager `Payments::ProviderBillingAccounts::AnnounceSetupFinishedManager` locks the billing account, checks the card and the verified account, writes `setup_finished_announced_at`, and publishes `Payments::Events::ProviderSetupFinished` after the commit. | Compare the state before and after in each handler. | Two events can finish at the same moment, and the lock and the column give one email. |
| 17 | Three paths call that manager after their commit: `BillingCardSavedManager`, `MerchantAccountUpdatedManager` and `ProvidersOauthConnectionCreateManager`. The first two call it only for the outcome `:processed`. | A job that looks for finished setups. | These are the paths that save a card or apply an account state. |
| 18 | The manager of decision 16 rescues its errors and sends them to Sentry. | Let the error rise. | The card or the account is saved already, and the request or the provider event must succeed. |
| 19 | The migration sets `setup_finished_announced_at` for every company that is already set up. | No backfill. | An old company must not get "setup finished" after a card change. |
| 20 | The new job `Payments::ProviderBillingAccounts::AnnounceUnpaidHideSweepJob` runs every 15 minutes. It compares `Payments::CommissionStatements::OverdueCompaniesQuery` with the column `unpaid_hide_announced_at`. | Publish from each write path. | One place covers the passed grace, a payment, an extension, "show listings again" and the end of that window. |
| 21 | The manager `Payments::ProviderBillingAccounts::AnnounceUnpaidHideManager` locks the billing account, checks again, writes or clears the column, and publishes after the commit. | Write with no lock. | Two runs must not send two emails. |
| 22 | An overdue company with no billing account is sent to Sentry, and nothing is written. | Skip it silently. | A sent statement needs a billing account, so this state is a data fault. |
| 23 | The listing query `Catalog::Listing.discoverable` does not read the new column. | Hide by the column. | [Payments D17](/docs/30-49-domains/payments/payments-decisions/#unpaid-bill-grace-rules) keeps the time compare. |
| 24 | The largest day of `grace_warning_days` sends `unpaid_bill_last_warning`. The smallest day sends `unpaid_bill_card_failed`. Any other day sends `unpaid_bill_reminder`. One single day sends the last warning only. | Count the warnings sent. | A missed run sends only the newest day, so the key must come from the day. Each text stands alone. |
| 25 | The grace end shows in the zone of the new setting `red_cab.provider_notice_time_zone`, default `Asia/Tokyo`, set in `config/red_cab.yml`. No domain code holds the zone. | UTC. Only "in N days". | A provider company has no time zone. |
| 26 | `Notifications::Dispatches::MailMapRow` gets `optional_job_arguments`, with an empty default. `ProcessManager` passes an optional argument when it is not blank. | Two mail keys for "listings back". | The next hide time exists only while a bill stays failed. |
| 27 | A bill email links to `provider_invoice_url`. When the column is blank, it links to the provider portal. | Block the email. | The money pages of `red-cab-web` issue #227 do not exist yet. |

## Mail keys

### Pull request 1

| Mail key | Event | Receiver | Idempotency suffix | Job arguments |
| --- | --- | --- | --- | --- |
| `booking_confirmed` | `BookingConfirmed` | Tourist | order `uuid` | `booking_uuid`, `booking_number`, `listing_title_en`, `listing_title_ja`, `company_name`, `service_starts_at`, `service_timezone`, `passenger_count`, `total_jpy` |
| `booking_new_for_provider` | `BookingConfirmed` | Owners | order `uuid` | the same without `company_name` |
| `cancellation_request_sent` | `CancellationRequested` | Tourist | order `uuid` | `booking_uuid`, `booking_number`, `listing_title_en`, `listing_title_ja`, `company_name`, `service_starts_at`, `service_timezone` |
| `cancellation_requested` | `CancellationRequested` | Owners | order `uuid` | the same without `company_name` |
| `support_message_alert` | `SupportMessageCreated` with `sender_kind` `tourist` or `provider` | `support_email` | message `uuid` | `booking_uuid`, `booking_number`, `company_name`, `sender_kind` |
| `support_reply_tourist` | `SupportMessageCreated` with `sender_kind: "team"` and `audience: "tourist"` | Tourist | message `uuid` | `booking_uuid`, `booking_number` |
| `support_reply_provider` | `SupportMessageCreated` with `sender_kind: "team"` and `audience: "provider"` | Owners | message `uuid` | `booking_uuid`, `booking_number` |

- `listing_title_ja` is `catalog_listings.title_ja`, or `title_en` when it is blank.
- A blank required argument blocks the dispatch, as today.
- The dispatch of `support_message_alert` has no account and the language `en`.
- `support_message_alert` lists `support_email` in `required_settings`.

### Pull request 2

| Mail key | Event | Receiver | Idempotency suffix | Job arguments |
| --- | --- | --- | --- | --- |
| `refund_made` | `RefundSucceeded`, refund with a booking | Tourist | refund `uuid` | `booking_uuid`, `booking_number`, `listing_title_en`, `listing_title_ja`, `company_name`, `refund_jpy`, `booking_status` |
| `payment_returned` | `RefundSucceeded`, reversal | Tourist of the checkout session | refund `uuid` | `listing_title_en`, `listing_title_ja`, `company_name`, `refund_jpy` |
| `provider_setup_finished` | `ProviderSetupFinished` | Owners | company `uuid` | `company_name` |
| `commission_bill_paid` | `CommissionStatementPaid` | Owners | statement `uuid` | `company_name`, `billing_month`, `amount_jpy`, `invoice_url` |
| `unpaid_bill_card_failed` | `UnpaidBillWarned` | Owners | statement `uuid` and warning day | `company_name`, `billing_month`, `amount_jpy`, `invoice_url`, `grace_ends_at` |
| `unpaid_bill_reminder` | `UnpaidBillWarned` | Owners | statement `uuid` and warning day | the same |
| `unpaid_bill_last_warning` | `UnpaidBillWarned` | Owners | statement `uuid` and warning day | the same |
| `unpaid_listings_hidden` | `ListingsHiddenForUnpaidBill` | Owners | company `uuid` and the announce time | `company_name`, `billing_month`, `amount_jpy`, `invoice_url` |
| `unpaid_listings_shown` | `ListingsShownAfterUnpaidBill` | Owners | company `uuid` and the announce time that was cleared | `company_name`, optional `next_hide_at` |

- The announce time in a suffix is the value of `unpaid_hide_announced_at` with microseconds.
- The three warning keys and `unpaid_listings_shown` list `provider_notice_time_zone` in `required_settings`.
- `unpaid_listings_hidden` uses the overdue statement with the oldest `grace_ends_at`.
- `next_hide_at` is blank when the company has no `failed` statement.
  - Otherwise it is the earliest value, over the failed statements, of the later of `grace_ends_at` and `listings_shown_until`.

## Email links

| Receiver | Link |
| --- | --- |
| Tourist, about a booking | `{web_base_url}/account/bookings/{booking_uuid}` |
| Tourist, `payment_returned` | `{web_base_url}/account` |
| Owner, about a booking | `{web_base_url}/providers/bookings/{booking_uuid}` |
| Owner, `provider_setup_finished` and `unpaid_listings_shown` | `{web_base_url}/providers` |
| Owner, about a bill | `invoice_url` |
| Support address | `{web_base_url}/team/support/{booking_uuid}` |

- The path `/team/support/{booking_uuid}` does not exist yet, and `red-cab-web` issue #229 must use it.
- The support forms of `red-cab-web` are not built yet, so a booking page may show no thread.
- Every email with a link also has the link fallback text.

## English text

Each email opens with `Hello,`.

A word in `%{}` is a value of the email.

Every plain text part and HTML part holds the same sentences.

### Booking and support emails

| Mail key | Subject | Body |
| --- | --- | --- |
| `booking_confirmed` | `Your booking %{booking_number} is confirmed` | `Your payment is complete, and your booking is confirmed.` Then the details. `%{company_name} sells this service, and your contract is with %{company_name}. Red Cab is not a party to this contract.` Button `Open your booking`. |
| `booking_new_for_provider` | `New booking %{booking_number}` | `A tourist booked your service, and the booking is confirmed.` Then the details. Button `Open the booking`. |
| `cancellation_request_sent` | `We sent your cancellation request for booking %{booking_number}` | `Your request went to %{company_name}.` `The request does not cancel your booking. %{company_name} decides the refund.` `If you get no answer after 3 days, send a message to Red Cab support from the booking.` Button `Open your booking`. |
| `cancellation_requested` | `A tourist asks to cancel booking %{booking_number}` | `A tourist asks to cancel this booking.` `Open the booking to read the request.` `You decide the refund, and you make it in your Stripe dashboard.` `To answer the tourist, send a message to Red Cab support from the booking.` Button `Open the booking`. |
| `support_message_alert` | `New support message for booking %{booking_number}` | `A %{sender} wrote to Red Cab support.` `Booking: %{booking_number}. Provider company: %{company_name}.` Button `Open the support thread`. The word `%{sender}` is `tourist` or `provider company`. |
| `support_reply_tourist` | `Red Cab support wrote to you about booking %{booking_number}` | `You have a new message from Red Cab support.` `Open your booking to read it.` Button `Open your booking`. |
| `support_reply_provider` | `Red Cab support wrote to you about booking %{booking_number}` | `You have a new message from Red Cab support.` `Open the booking to read it.` Button `Open the booking`. |

The details are the lines `Service`, `Date and time`, `Passengers` and `Total paid`.

The tourist details of a booking confirmed email also hold the line `Provider`.

The cancellation emails hold the lines `Service` and `Date and time`.

### Money emails

| Mail key | Subject | Body |
| --- | --- | --- |
| `refund_made` | `Refund of %{amount} for booking %{booking_number}` | `%{company_name} refunded %{amount} to your card.` `The money can take some days to arrive.` Only when `booking_status` is `cancelled`: `This booking is now cancelled.` Button `Open your booking`. |
| `payment_returned` | `We could not make your booking, and your payment goes back` | `You paid %{amount} for %{listing_title}, but we could not make the booking.` `The full amount goes back to your card, and it can take some days to arrive.` `Please search again and choose another time or pickup place.` Button `Open Red Cab`. |
| `provider_setup_finished` | `The payment setup of %{company_name} is finished` | `Your Stripe account is connected, and your card is saved.` `Your published listings can now show to tourists.` Button `Open the provider portal`. |
| `commission_bill_paid` | `Your Red Cab bill for %{month} is paid` | `We charged %{amount} to your card for the commission of %{month}.` Button `Open the bill`. |
| `unpaid_bill_card_failed` | `We could not charge your card for the bill of %{month}` | `The charge of %{amount} did not work.` `Open the bill to pay it, or to confirm the payment with your bank.` `If the bill stays unpaid, your listings are hidden on %{grace_ends_at}.` Button `Open the bill`. |
| `unpaid_bill_reminder` | `Reminder: your Red Cab bill for %{month} is not paid` | `The bill of %{amount} is still not paid.` Then the last two sentences and the button of `unpaid_bill_card_failed`. |
| `unpaid_bill_last_warning` | `Last warning: pay your Red Cab bill for %{month}` | `This is the last warning about the bill of %{amount}.` Then the last two sentences and the button of `unpaid_bill_card_failed`. |
| `unpaid_listings_hidden` | `The listings of %{company_name} are hidden` | `Your bill of %{amount} for %{month} is not paid, so tourists cannot see your listings.` `Your confirmed bookings stay.` `Pay the bill to show your listings again.` Button `Open the bill`. |
| `unpaid_listings_shown` | `The listings of %{company_name} are no longer hidden` | `Red Cab no longer hides your listings because of an unpaid bill.` Only with `next_hide_at`: `A bill is still not paid. If it stays unpaid, your listings are hidden again on %{next_hide_at}.` Button `Open the provider portal`. |

- An amount shows as `¥50,000`.
- A month shows as `December 2026` in English and `2026年12月` in Japanese.
- A time shows as `17 Dec 2026, 00:30 (Asia/Tokyo)` in English and `2026年12月17日 00:30 (Asia/Tokyo)` in Japanese.

## API contract

No route, request body or response changes.

### Files to create or modify, pull request 1

- `db/migrate/{timestamp}_add_booking_and_support_mail_keys_comment.rb`, a `change_column_comment` on `notifications_dispatches.mail_key`.
- `db/schema.rb`, `docs/db/notifications.dbml` and `docs/db/redcab.dbml`.
- `config/red_cab.yml` (no production default of `support_email`).
- `app/domains/notifications/dispatch.rb` (7 mail keys).
- `app/domains/notifications/dispatches/process_manager.rb` (7 rows and decision 28).
- `app/domains/notifications/dispatches/shared/enqueue_manager.rb` (decision 6).
- `app/domains/notifications/shared/provider_owners_enqueue_service.rb` and `tourist_enqueue_service.rb`.
- `app/domains/notifications/shared/booking_email_arguments_service.rb`, which builds the string values of one booking.
- `app/domains/notifications/shared/owner_decision_enqueue_service.rb` (calls the new Owner service).
- `app/domains/notifications/{mail_key}/enqueue_manager.rb` for the 7 keys.
- `app/domains/bookings/events/booking_confirmed.rb` (add `EVENT_NAME`) and `support_message_created.rb` (comment).
- `app/domains/shared/domain_events/publisher.rb` (3 handlers).
- `app/mailers/notifications/booking_mailer.rb` and `support_mailer.rb`.
- `app/mailers/notifications/email_formats.rb`, a concern for the shared formats.
- `app/views/notifications/booking_mailer/` and `support_mailer/`.
- `config/locales/notifications.en.yml` and `notifications.ja.yml`.
- `test/mailers/`, `test/mailers/previews/notifications/` and `test/domains/notifications/`.

### Files to create or modify, pull request 2

- `db/migrate/{timestamp}_add_email_announce_columns_to_payments_provider_billing_accounts.rb`.
- `db/migrate/{timestamp}_backfill_setup_finished_announced_at.rb`.
- `db/migrate/{timestamp}_add_money_mail_keys_comment.rb`.
- `db/schema.rb`, `docs/db/payments.dbml`, `docs/db/notifications.dbml` and the Sorbet DSL files.
- `config/red_cab.yml` (`provider_notice_time_zone`).
- `config/sidekiq_scheduler.yml`.
  - Add `payments_unpaid_hide_announce` with `cron: '*/15 * * * *'`, queue `payments` and `enabled: true`.
  - Set `payments_unpaid_bill_send_warnings` to `enabled: true`.
- `app/domains/payments/events/refund_succeeded.rb`, `commission_statement_paid.rb`, `provider_setup_finished.rb`, `listings_hidden_for_unpaid_bill.rb` and `listings_shown_after_unpaid_bill.rb`.
- `app/domains/payments/provider_billing_accounts/announce_setup_finished_manager.rb` and `announce_unpaid_hide_manager.rb`.
- `app/jobs/payments/provider_billing_accounts/announce_unpaid_hide_sweep_job.rb`.
- `app/domains/payments/provider_events/handlers/refund_succeeded_manager.rb`, `billing_invoice_paid_manager.rb`, `billing_card_saved_manager.rb` and `merchant_account_updated_manager.rb`.
- `app/domains/payments/provider_merchant_accounts/providers_oauth_connection_create_manager.rb`.
- `app/domains/notifications/` (9 keys, 9 enqueue managers, `mail_map_row.rb`, `process_manager.rb`).
- `app/domains/notifications/shared/unpaid_bill_warning_key_service.rb`, the rule of decision 24.
- `app/domains/notifications/shared/unpaid_bill_warning_enqueue_service.rb`, which the three warning managers call.
- `app/domains/notifications/shared/commission_statement_email_arguments_service.rb`, which builds the string values of one statement.
- `app/domains/payments/commission_statements/overdue_companies_query.rb`, the new method `statements_relation`.
- `app/domains/payments/events/unpaid_bill_warned.rb` (comment).
- `app/domains/shared/domain_events/publisher.rb` (6 handlers).
- `app/mailers/notifications/refund_mailer.rb` and `provider_billing_mailer.rb`, with views, locales, previews and tests.
- `app/mailers/application_mailer.rb`, where `mail_localized` also takes a block for the subject values.
- `app/mailers/notifications/email_formats.rb`, the format of a billing month.

### Migration, pull request 2

```ruby
add_column(:payments_provider_billing_accounts, :setup_finished_announced_at, :timestamptz)
add_column(:payments_provider_billing_accounts, :unpaid_hide_announced_at, :timestamptz)
```

- `setup_finished_announced_at` holds the instant when Red Cab published the finished setup.
- `unpaid_hide_announced_at` holds the instant when Red Cab published the hide, and it is `null` when no hide is announced.
- The backfill is a separate migration with throwaway classes, as `db/AGENTS.md` asks.
  - It fills `setup_finished_announced_at` where `card_status` is `active` and the merchant account of the same company and `payment_provider` is `verified`.

## Worked example

Hana books a charter of ¥50,000 from the company of Taro, who is the only Owner.

1. The Stripe event confirms the payment, and `Bookings::Events::BookingConfirmed` goes out after the commit.
2. Hana gets `booking_confirmed` in Japanese, because her account says `ja`.
3. Taro gets `booking_new_for_provider` in English.
4. Hana sends a cancellation request with the text "Call me on 090-1234-5678".
5. Taro gets `cancellation_requested`, and the email does not hold her text.
6. Taro refunds ¥8,000 in Stripe, and Hana gets `refund_made` with `¥8,000`.
7. Stripe sends the same refund event again, and no second dispatch is made.
8. The monthly charge of Taro fails on 2026-12-01 at 09:00 in `Asia/Tokyo`.
9. The warning days are 1, 7 and 12, so Taro gets card failed, reminder and last warning on those days.
10. The grace ends after 14 days, and the next 15 minute run sends `unpaid_listings_hidden`.
11. Taro pays, and Taro gets `commission_bill_paid` at once and `unpaid_listings_shown` within 15 minutes.

## Data / domain touchpoints

- Bounded contexts: `Notifications` reads, and `Payments` publishes.
- Transaction boundaries: every event goes out after the commit, and no email work runs inside a transaction.
- Snapshots: amounts come from `bookings_orders.gross_amount_jpy`, `payments_refunds.amount_jpy` and `payments_commission_statements.amount_due_jpy`.

## Rollout

1. Merge pull request 1.
2. Set `support_email` in production before the first production mail.
3. Before the merge of pull request 2, check for `Payments::ProviderEvent` rows with `status: "failed"` and `canonical_event_type: "billing_invoice_payment_failed"`.
   - Replay each row as [api-363](../pay/api-363-unpaid-bill.md) says.
4. Merge pull request 2, which turns on both scheduler entries.
5. The first run of the hide job sends `unpaid_listings_hidden` for each company that is already overdue.
6. When the refund replay sweep is turned on, an old failed refund event can send `refund_made` for an old refund.
   - The refund is real, so the email is correct.

## Known limits

- An email is lost when the process stops between the commit and the queue.
- A dispatch that fails for a missing setting is not sent later, because no event repeats.
- A refund that fails after `refund_made` sends no correction.
- A suspended provider company gets `support_reply_provider`, but it cannot open the thread.
- A company that the setup email already reached gets no second one after a new Stripe account.
- A new Owner gets no old email.
- A grace extension sends no email while the listings are not hidden yet.

## Out of scope

- The production mail account and the SMTP settings in `config/environments/production.rb`.
- The check of the Japanese text.
- An email for a provider cancellation, a completed booking, a lost dispute or a failed refund.
- An email to the team about a failed bill or an unanswered cancellation request.
- Any web page.
- Issue #366.

## Tasks

### API, pull request 1

- [x] Add the 7 mail keys, the map rows and the comment migration.
- [x] Add the shared services and the fix of decision 6.
- [x] Add the 7 enqueue managers and the 3 publisher handlers.
- [x] Add the 2 mailers, the views, the locales and the previews.
- [x] Remove the production default of `support_email`.
- [x] Add the tests.

### API, pull request 2

- [x] Add the two columns, the backfill and the comment migration.
- [x] Add the 5 events and publish them.
- [x] Add the two announce managers and the sweep job.
- [x] Add the 9 mail keys, managers, mailers, views, locales and previews.
- [x] Turn on the warning entry and add the hide entry.
- [x] Add the tests.

### Docs

- [ ] The principal developer checks the Japanese text before launch.
- [x] Set spec `status: implemented` after both merges.

## Acceptance criteria

- [x] Each row of the two mail key tables creates one dispatch for each receiver (US-1 to US-10).
- [x] The same event sent twice creates no second dispatch.
- [x] A dispatch uses the saved language of its receiver.
- [x] A member with the role Staff and a removed member get no dispatch.
- [x] A test puts a phone number in a support message, a cancellation message and a booking note.
- [x] No email of that test holds the phone number.
- [x] An error in an enqueue manager does not fail the request or the provider event, and it reaches Sentry.
- [x] A failure of `perform_later` leaves the dispatch `failed`, and a repeated event queues it again.
- [x] `support_message_alert` with a blank `support_email` ends `failed` and is reported.
- [x] A second `BillingInvoicePaidManager` run on a paid statement publishes nothing.
- [x] A refund event for a refund that is already `succeeded` publishes nothing.
- [x] A lost dispute sends no email.
- [x] A card save and an account verification in either order send one setup email to each Owner.
- [x] A company that was set up before the migration gets no setup email.
- [x] The hide job sends one "hidden" email for one hide, and one "shown" email when it ends.
- [x] A second hide of the same company sends a new "hidden" email.
- [x] A grace extension of a hidden company gives "shown" with the next hide time.
- [x] No client-side price computation.

## Verification

```bash
# API (from red-cab-api/)
PGGSSENCMODE=disable bin/rails test
bundle exec srb tc
bundle exec rubocop
bundle exec brakeman
```

- Open `/rails/mailers` in development and read each new preview in both languages.

## Open questions

| Question | Proposed default | Blocks |
| --- | --- | --- |
| What is the real support address, and who reads it? | The owner names them. | Launch |
| Who holds the production mail account, and is the free plan enough? | The owner decides. | Launch |
| Which Japanese text says that Red Cab is not a party? | The lawyer writes it. | Launch |
| Does `payment_returned` need other words after the owner rules on a payment that Red Cab cannot honor? | Keep the text. | Nothing now |

## Review record

| Date | Reviewer | Outcome |
| --- | --- | --- |
| 2026-12-06 | Principal developer | Approved the design plan with every recommendation. |
| 2026-12-06 | Principal developer | Set the spec to approved, and took the check of the Japanese text. |
