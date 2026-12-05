---
title: "Add the support thread and the support messages"
sidebar_label: "API · Support thread"
issue: "https://github.com/markmamba/red-cab-api/issues/361"
repos:
  - red-cab-api
status: implemented
phase: 2
context: BKG
related:
  - "docs/30-49-domains/33-bookings/bookings-decisions.md"
  - "docs/30-49-domains/34-payments/payments-decisions.md"
  - "docs/60-69-initiatives/61-2026/implementation-specs/bkg/api-364-cancellation-request.md"
---

## TL;DR

- Adds the tables `bookings_support_threads` and `bookings_support_messages`.
- Adds routes that let a tourist and a provider company write to Red Cab support about a booking.
- Adds team routes that list, read, relay, answer and close.
- Adds a team list of cancellation requests with no answer after 3 days.
- Publishes the event `Bookings::Events::SupportMessageCreated` after the commit.
- Changes four error texts of the cancellation request.
- Does NOT ship any email, any web page or any delete of messages.
- Breaking change: No. The tables and the routes are new.

## Problem

A tourist and a provider company have no way to talk through Red Cab.

- [Bookings D2 — Red Cab support is the only message channel](/docs/30-49-domains/bookings/bookings-decisions/#support-channel) rules the channel.
- `docs/db/bookings.dbml` has no table for a message.
- `config/routes/team_routes.rb` has one booking route, for the disputed bookings.
- Four errors of the cancellation request say "contact support", and no support channel exists.
  - One is in `app/domains/bookings/orders/cancellation_requests/tourists_create_manager.rb`.
  - Three are in `app/domains/bookings/orders/cancellation_requests/tourists_create_validator.rb`.
- A cancellation request with no answer stays unseen by the team.

## User stories

- US-1: As a tourist, I want to write to support about a booking, so I get help.
- US-2: As a provider owner or staff member, I want to reply, so support passes my answer.
- US-3: As a team admin, I want to relay without contact details, so both parties stay in Red Cab.
- US-4: As a team admin, I want to see unanswered requests, so I can ask the provider company.
- US-5: As a team admin, I want every text on record, so Red Cab can show what support did.

## Words used in this spec

| Word | Meaning |
| --- | --- |
| party | The tourist or the provider company of one booking. |
| support | The Red Cab team. A support person is the model `Identities::Admin`. |
| support thread | The model `Bookings::SupportThread`. It holds the state of the support talk about one booking. |
| support message | The model `Bookings::SupportMessage`. It holds one text with its sender and its audience. |
| sender | The column `bookings_support_messages.sender_kind`. It says who wrote the message. |
| audience | The column `bookings_support_messages.audience`. It says whom the message is for. |
| relayed copy | A support message that support creates from the message of one party, for the other party. |
| source message | The support message of a party that a relayed copy points to. |
| unanswered request | A cancellation request that meets the four facts of [Bookings D4 — Bookings keeps one support thread for each booking](/docs/30-49-domains/bookings/bookings-decisions/#support-thread). |

## Governing docs

| Kind | Document | Why |
| --- | --- | --- |
| Decision | [Bookings D4 — Bookings keeps one support thread for each booking](/docs/30-49-domains/bookings/bookings-decisions/#support-thread) | The ruling that this spec implements |
| Decision | [Bookings D2 — Red Cab support is the only message channel](/docs/30-49-domains/bookings/bookings-decisions/#support-channel) | The channel rules |
| Decision | [Bookings D3 — A cancellation request closes with the booking status](/docs/30-49-domains/bookings/bookings-decisions/#cancellation-request-closing) | The request message stays outside the thread |
| Decision | [Payments D9 — Red Cab support passes messages only](/docs/30-49-domains/payments/payments-decisions/#support-role) | Support edits no booking, price, policy or refund |
| Schema | `red-cab-api/docs/db/bookings.dbml` | Column truth |
| Convention | `red-cab-api/app/domains/AGENTS.md` and `red-cab-api/db/AGENTS.md` | Class patterns and column rules |

## Rules and worked example

Each rule names the stories that it serves.

| Rule | Applies to | Example |
| --- | --- | --- |
| A party reads the messages with its own kind in `sender_kind` or in `audience`. | US-1, US-2 | A tourist never reads a row with `sender_kind: "provider"`. |
| A party writes only with `audience: "team"`. | US-1, US-2 | The tourist request has no audience field. |
| A saved message never changes. | US-5 | A relay creates a second row. |
| Only a support message with a source message is a relayed copy. | US-3 | The own words of support have no source message. |
| A relayed copy goes to the other party. | US-3 | A tourist source message takes `audience: "provider"` only. |
| A source message has one relayed copy at most. | US-3 | A second tap gets a `409`. |
| A booking in every status takes a message. | US-1 | A `cancelled` booking takes a question about a refund. |
| Support writes only to the two support tables. | US-3, US-5 | No team support route changes `bookings_orders`. |
| A request is unanswered after 3 days with no refund and no provider message. | US-4 | A part refund after the request takes the booking off the list. |

Hana is a tourist, Taro owns the provider company, and Mika is a team admin.

1. Hana sends a message on booking `RC-2026-0000481`.
   - The API creates a `Bookings::SupportThread` with `status: "open"`.
   - The message has `sender_kind: "tourist"` and `audience: "team"`.
   - Taro reads the booking messages and does not get this one.
2. Mika relays it to the provider company with the phone number removed.
   - The new message has `sender_kind: "team"`, `audience: "provider"` and the id of the source message.
   - The thread moves to `status: "waiting_provider"`.
3. Taro replies.
   - The thread moves to `status: "open"`.
4. Mika relays the reply to Hana.
   - The thread stays `open`.
5. Mika closes the thread and sends the uuid of the newest message that Mika read.
   - The thread moves to `status: "closed"`.
6. Hana writes again.
   - The thread moves to `status: "open"`.

## Design decisions

| # | Decision | Alternatives considered | Rationale |
| --- | --- | --- | --- |
| 1 | Bookings owns both tables. | A `Support` domain. Notifications. | Bookings D4. |
| 2 | A relayed copy points to its source message. It stores no original body and no relay time. | The columns `original_body` and `relayed_at` of issue #361. | The source message holds the original body. `created_at` of the copy is the relay time. |
| 3 | The self link column is `bookings_support_message_id`, and the association is `source_message`. | `source_message_id`. | `db/AGENTS.md` uses the full table name for the only link to a target. |
| 4 | The party routes hang under the booking, and a party never sees a thread id or a thread state. | A thread resource for parties. | One booking has one thread, and the state is a tool of the team. |
| 5 | One service, `Bookings::SupportMessages::Shared::CreateService`, creates the thread, saves the message and sets the state. | The same steps in three managers. | One home for the state table of Bookings D4. |
| 6 | Each write locks the `Bookings::Order` row first, then reads the thread. | A lock on the thread row. A unique index and a retry. | The thread may not exist yet, and the cancellation request takes the same lock. |
| 7 | The close request carries `latest_message_id`. A different newest message raises `Errors::ConflictError`. | Close with no check. | A party can write while the team admin reads, and a closed thread would hide that message. |
| 8 | A second relayed copy raises `Errors::ConflictError`. A unique index backs the rule. | A validator error. | It is a state conflict, as a second cancellation request is. |
| 9 | The team reads the unanswered requests from a separate route. | A fourth filter on the thread list. | A request can have no thread. |
| 10 | A refund answers a request when `payments_refunds.status` is `succeeded` and `payments_refunds.created_at` is not before the request. | The time when the provider made the refund in Stripe. | No column holds that time. See the limit below. |
| 11 | Payments owns the refund query, `Payments::Refunds::AfterCancellationRequestQuery`. | Bookings reads `payments_refunds`. | The owner of a table writes the query that another domain embeds. |
| 12 | One event for every new message. It carries the message. | One event for each sender. | A handler of issue #365 filters on `sender_kind` and `audience`. |
| 13 | No new error `code:`. | A code for each conflict. | The web shows the title, and it needs no branch. |
| 14 | A reopened thread clears `closed_at` and `identities_admin_id`. | A history table of closes. | The messages are the record of what support did. |
| 15 | A close with no `latest_message_id` gets a `422`. A value that is not a text counts as missing. | A `409`, as for an old id. | A `409` says that a new message arrived, and the team admin would reload with no end. |
| 16 | A `source_message_id` or a `status` filter that is not a text gets a `422`. | Drop the value. | A dropped `source_message_id` saves a relay as the own words of support. A dropped `status` lists every thread. |

Decision 10 has one limit.

- Stripe can report a refund late.
- A part refund made before the request can still count as an answer.
- This happens when Red Cab records that refund after the request.
- The booking then leaves the unanswered list, and the thread list does not change.

## API contract

| Method | Path | Auth | Request body | Response | Notes |
| --- | --- | --- | --- | --- | --- |
| GET | `/tourists/bookings/orders/:booking_id/support_messages` | Tourist session | none | `200`, `support_messages` and `meta` | Oldest first |
| POST | `/tourists/bookings/orders/:booking_id/support_messages` | Tourist session | `{ "body": "text" }` | `201`, the tourist message | |
| GET | `/providers/bookings/orders/:booking_id/support_messages` | Provider session, not suspended | none | `200`, `support_messages` and `meta` | Owners and Staff |
| POST | `/providers/bookings/orders/:booking_id/support_messages` | Provider session, not suspended | `{ "body": "text" }` | `201`, the provider message | Owners and Staff |
| GET | `/team/bookings/support_threads` | Team session | none, optional `status` | `200`, `support_threads` and `meta` | |
| GET | `/team/bookings/unanswered_cancellation_requests` | Team session | none | `200`, `orders` and `meta` | |
| GET | `/team/bookings/orders/:booking_id/support_thread` | Team session | none | `200`, the conversation | Works with no thread |
| POST | `/team/bookings/orders/:booking_id/support_messages` | Team session | `{ "body", "audience", "source_message_id" }` | `201`, the team message | `source_message_id` is optional |
| POST | `/team/bookings/orders/:booking_id/support_thread/closure` | Team session | `{ "latest_message_id": "uuid" }` | `201`, the thread | |

- `:booking_id` is the booking `uuid`.
- `source_message_id` and `latest_message_id` are message `uuid` values.

### List parameters

All lists take `page`, `page_size`, `order_by` and `order_dir`.

| List | `order_by` values | Default | Other rules |
| --- | --- | --- | --- |
| Party messages | `created_at` | `created_at asc`, page size 50 | A booking with no thread gives an empty list. |
| Team threads | `last_message_at` | `last_message_at asc` | `status` is `open`, `waiting_provider` or `closed`. No `status` lists all. |
| Unanswered requests | `cancellation_requested_at`, `service_starts_at` | `cancellation_requested_at asc` | None |

Every list adds `id` in the same direction as a second order.

### Response fields

No response holds a raw id.

| Serializer | Fields |
| --- | --- |
| `Bookings::TouristsSupportMessageBaseSerializer` | `uuid`, `body`, `sender_kind`, `is_relayed`, `created_at` |
| `Bookings::ProvidersSupportMessageBaseSerializer` | The tourist fields, and `sent_by` for an Owner only |
| `Bookings::TeamSupportMessageBaseSerializer` | `uuid`, `body`, `sender_kind`, `audience`, `source_message_id`, `is_relayed`, `admin_name`, `sent_by`, `created_at` |
| `Bookings::TeamSupportThreadBaseSerializer` | `uuid`, `status`, `last_message_at`, `closed_at` |
| `Bookings::TeamSupportThreadListSerializer` | The thread base fields, `booking_id`, `booking_number`, `booking_status`, `service_starts_at`, `service_timezone`, `tourist_name`, `provider_company_name`, `cancellation_requested_at` |
| `Bookings::TeamUnansweredRequestBaseSerializer` | `booking_id`, `booking_number`, `service_starts_at`, `service_timezone`, `tourist_name`, `provider_company_name`, `cancellation_requested_at`, `support_thread_status` |
| `Bookings::TeamBookingConversationDetailSerializer` | `booking`, `support_thread` (or `null`), `support_messages` |

- `is_relayed` is true when the message has a source message.
- `sent_by` holds `first_name` and `last_name` of the provider member who wrote, and it is `null` on other messages.
  - The provider serializer hides the key with the `member_read_context` pattern of `Providers::BaseController`.
- `admin_name` is `identities_admins.name`, and it is `null` on a party message.
- The `booking` node of the conversation holds these fields.
  - `uuid`, `booking_number`, `status`
  - `listing_title_en`, `listing_title_ja`, `package_name`
  - `service_starts_at`, `service_timezone`
  - `gross_amount_jpy`, `currency`
  - `tourist_name`, `provider_company_id`, `provider_company_name`
  - `cancellation_requested_at`, `cancellation_request_message`
- The conversation returns every message of the thread, oldest first, with no pages.

### Errors

| Case | Error | Status |
| --- | --- | --- |
| The tourist has no profile, or the booking is not of this tourist or provider company | `Errors::NotFoundError` | 404 |
| The team booking `uuid` does not exist | `Errors::NotFoundError` | 404 |
| A closure for a booking with no thread | `Errors::NotFoundError` | 404 |
| The body is blank or longer than 2000 characters | `Errors::ValidationError` | 422 |
| The team `audience` is not `tourist` or `provider` | `Errors::ValidationError` | 422 |
| The source message is unknown, on another booking or not a text | `Errors::ValidationError` | 422 |
| The source message is a support message | `Errors::ValidationError` | 422 |
| The audience is the sender of the source message | `Errors::ValidationError` | 422 |
| The source message already has a relayed copy | `Errors::ConflictError` | 409 |
| The thread is already closed | `Errors::ConflictError` | 409 |
| A closure with no `latest_message_id`, or with one that is not a text | `Errors::ValidationError` | 422 |
| `latest_message_id` is not the newest message of the thread | `Errors::ConflictError` | 409 |
| The thread list `status` is unknown or not a text | `Errors::ValidationError` | 422 |
| A provider session with no membership or a suspended company | `Errors::ForbiddenError`, the existing codes | 403 |

### Validator and manager messages

The API returns these texts.

| Case | Message |
| --- | --- |
| Blank body | `Please write a message.` |
| Long body | `Please write a message of 2000 characters or less.` |
| Wrong audience | `Please choose who reads the message: the tourist or the provider company.` |
| Unknown source message | `We could not find the message that you want to relay. Please reload the page and try again.` |
| Source message from support | `You can only relay a message from the tourist or the provider company.` |
| Audience is the writer | `You can only relay a message to the other party.` |
| Already relayed | `You already relayed this message. To send a correction, write a new message.` |
| Already closed | `This conversation is already closed. Please reload the page.` |
| No message id on a close | `We could not tell which message you read last. Please reload the page and try again.` |
| Newer message | `A new message arrived. Please read it before you close the conversation.` |
| Wrong `status` filter | `Please choose a status: open, waiting_provider or closed.` |
| No booking | `We could not find that booking.` |
| No thread to close | `This booking has no conversation to close.` |

### Changed texts of the cancellation request

The four errors say where to find support.

| Case | New text |
| --- | --- |
| Second request | `You already sent a cancellation request for this booking. Please wait for the provider to decide. If you need help, send a message to Red Cab support from this booking.` |
| Not `confirmed` | `You can only ask to cancel a confirmed booking. This booking is not confirmed. Please send a message to Red Cab support from this booking.` |
| No service time | `You cannot ask to cancel this booking here, because it has no service time. Please send a message to Red Cab support from this booking.` |
| Service started | `The service has already started. Please send a message to Red Cab support from this booking.` |

### Files to create or modify (API)

- `db/migrate/{timestamp}_create_bookings_support_threads_and_messages.rb`
- `db/schema.rb` and `docs/db/bookings.dbml`
- `config/routes/tourists_routes.rb`, `config/routes/providers_routes.rb`, `config/routes/team_routes.rb`
- `app/controllers/tourists/bookings/orders/support_messages_controller.rb`
- `app/controllers/providers/bookings/orders/support_messages_controller.rb`
- `app/controllers/team/bookings/support_threads_controller.rb`
- `app/controllers/team/bookings/unanswered_cancellation_requests_controller.rb`
- `app/controllers/team/bookings/orders/support_threads_controller.rb`
- `app/controllers/team/bookings/orders/support_messages_controller.rb`
- `app/controllers/team/bookings/orders/support_threads/closures_controller.rb`
- `app/domains/bookings/support_thread.rb` and `app/domains/bookings/support_message.rb`
- `app/domains/bookings/order.rb`, the association `support_thread`, the constant `UNANSWERED_REQUEST_AGE` and the method `tourist_name`
- `app/domains/bookings/support_messages/orders/`, the requests, validators and managers of the party and team message routes
- `app/domains/bookings/support_messages/shared/create_service.rb`
- `app/domains/bookings/support_threads/`, the team thread list
- `app/domains/bookings/support_threads/orders/`, the team conversation read and its plain object
- `app/domains/bookings/support_threads/orders/closures/`, the close with its request, validator and manager
- `app/domains/bookings/orders/team_unanswered_index_request.rb`, with its validator and manager
- `app/domains/bookings/events/support_message_created.rb`
- The seven serializers of the table above, in `app/domains/bookings/`
- `app/domains/payments/refunds/after_cancellation_request_query.rb`
- The two files of the cancellation request that hold the four texts
- `test/controllers/`, `test/domains/bookings/` and `test/domains/payments/refunds/`
- `test/support/bookings_support_test_helper.rb` and `test/test_helper.rb`
- The RBI files that `bundle exec tapioca` changes

### Migration

One migration creates both tables, and `db/AGENTS.md` holds the column rules.

```
Table bookings_support_threads {
  uuid                 string      [not null, unique]
  bookings_order_id    bigint      [not null, unique, ref: - bookings_orders.id]
  identities_admin_id  bigint      [null, ref: > identities_admins.id, note: 'The admin who closed the thread']
  status               string      [not null, default: 'open', note: 'rails_enum(:open, :waiting_provider, :closed)']
  last_message_at      timestamptz [not null]
  closed_at            timestamptz [null]
  created_at           timestamptz [not null]
  updated_at           timestamptz [not null]

  Indexes {
    (status, last_message_at) [name: 'index_bookings_support_threads_on_status_and_last_message']
  }
}

Table bookings_support_messages {
  uuid                         string      [not null, unique]
  bookings_support_thread_id   bigint      [not null, ref: > bookings_support_threads.id]
  bookings_support_message_id  bigint      [null, unique, ref: - bookings_support_messages.id, note: 'The source message of a relayed copy']
  providers_membership_id      bigint      [null, ref: > providers_memberships.id, note: 'The member who wrote a provider message']
  identities_admin_id          bigint      [null, ref: > identities_admins.id, note: 'The admin who wrote a team message']
  sender_kind                  string      [not null, note: 'rails_enum(:tourist, :provider, :team)']
  audience                     string      [not null, note: 'rails_enum(:tourist, :provider, :team)']
  body                         text        [not null]
  created_at                   timestamptz [not null]
  updated_at                   timestamptz [not null]

  Indexes {
    (bookings_support_thread_id, created_at) [name: 'index_bookings_support_messages_on_thread_and_created_at']
  }
}
```

The migration adds these check constraints.

| Table | Rule |
| --- | --- |
| `bookings_support_threads` | `(status = 'closed') = (closed_at IS NOT NULL)` |
| `bookings_support_threads` | `(status = 'closed') = (identities_admin_id IS NOT NULL)` |
| `bookings_support_messages` | `(sender_kind = 'team') <> (audience = 'team')` |
| `bookings_support_messages` | `(sender_kind = 'team') = (identities_admin_id IS NOT NULL)` |
| `bookings_support_messages` | `(sender_kind = 'provider') = (providers_membership_id IS NOT NULL)` |
| `bookings_support_messages` | `bookings_support_message_id IS NULL OR sender_kind = 'team'` |
| `bookings_support_messages` | `char_length(body) BETWEEN 1 AND 2000` |

### Models

- `Bookings::SupportThread` belongs to the booking and, optionally, to the admin who closed it.
- `Bookings::SupportMessage` makes every column that the writer sets `attr_readonly`.
- `Bookings::SupportMessage.visible_to(party_kind:)` is the one home of the read rule.
- `Bookings::SupportMessage::BODY_MAX_LENGTH` is `2000`.

### Create service

`Bookings::SupportMessages::Shared::CreateService` takes a locked booking and an unsaved message.

1. Find the thread of the booking, or build a new one.
2. Work out the new state from the table of Bookings D4.
3. Save the thread with the state and `last_message_at`.
   - A state other than `closed` clears `closed_at` and `identities_admin_id`.
4. Save the message on the thread, with `created_at` equal to `last_message_at`.

The time is taken after the lock.

### Manager steps for a message

1. Find the booking in the scope of the actor, and raise `NotFoundError` when it is missing.
2. Start a transaction and lock the booking with `lock!`.
3. In the team manager, find the source message on the thread of this booking.
4. Raise `ConflictError` when the source message already has a relayed copy.
5. Run the validator, and raise `ValidationError` when it fails.
6. Call the create service.
7. After the commit, publish `Bookings::Events::SupportMessageCreated` with `support_message:`.

Step 4 runs only for a source message that was found.

### Manager steps for a close

1. Find the booking, and raise `NotFoundError` when it is missing.
2. Run the close validator, and raise `ValidationError` when `latest_message_id` is missing.
3. Start a transaction and lock the booking.
4. Raise `NotFoundError` when the booking has no thread.
5. Raise `ConflictError` when the thread is `closed`.
6. Raise `ConflictError` when `latest_message_id` is not the `uuid` of the newest message.
7. Set `status`, `closed_at` and `identities_admin_id`.

A close publishes no event.

### Unanswered request list

The list starts from `bookings_orders` and applies four filters.

| Filter | Source |
| --- | --- |
| `status` is `confirmed` | `Bookings::Order` |
| `cancellation_requested_at` is at least `UNANSWERED_REQUEST_AGE` (3 days) before `Time.current` | `Bookings::Order` |
| No succeeded refund recorded after the request | `Payments::Refunds::AfterCancellationRequestQuery` |
| No support message with `sender_kind: "provider"` created after the request | `Bookings::SupportMessage` |

Both exclusion queries are ActiveRecord relations that select the booking id, and each goes into a named local.

## Data / domain touchpoints

- Bounded context: Bookings, with one query in Payments.
- Transaction boundary: each manager owns one transaction with the booking row lock.
- Snapshots: no route writes a snapshot column, or any column of `bookings_orders`.
- Events: no handler is registered, so publishing does nothing until issue #365 adds one.
  - `Shared::DomainEvents::Publisher` catches no error, so each handler of issue #365 must catch its own.

## Open lawyer questions

These questions do not block the build, and they block the launch.

| Question | Blocks |
| --- | --- |
| How long does Red Cab keep support messages? | The launch, the privacy notice text and any delete job |
| Does a relay of every message count as brokerage? | The launch of the channel, and the written confirmation of Bookings D2 |
| Which rules of personal data law apply to a relayed message? | The launch |

## Out of scope

- Every email, because issue #365 sends them.
- The web pages, because `red-cab-web` issues #228 and #229 build them.
- A delete or a cleanup of messages.
- Files in a message.
- An automatic scan for contact details.
- A read mark or an unread count.
- A limit on the number of messages of one person.
- A change to a booking, a price, a policy or a refund.

## Tasks

### API

- [x] Add the migration, the two models, `db/schema.rb` and `docs/db/bookings.dbml`.
- [x] Add the create service and the event.
- [x] Add the tourist routes and the provider routes with their classes.
- [x] Add the team routes with their classes.
- [x] Add the refund query and the unanswered list.
- [x] Change the four texts of the cancellation request.
- [x] Add the tests of the acceptance criteria.

### Docs

- [x] Set spec `status: implemented` after merge.

## Acceptance criteria

- [x] A tourist message shows in the team thread list, and not in the provider messages.
- [x] A relayed copy shows for the provider company, and the source message does not change.
- [x] A provider reply shows for the team, and not for the tourist until a team admin relays it.
- [x] No party route returns a message that the other party wrote.
- [x] A tourist or a provider company gets a `404` for a booking of another one.
- [x] A Staff member reads and writes the provider messages, and only an Owner gets `sent_by`.
- [x] A booking in each status takes a message.
- [x] Each row of the state table of Bookings D4 has a test.
- [x] A second relay of one source message gets a `409`.
- [x] A close with an old `latest_message_id` gets a `409`.
- [x] The unanswered list holds a request of 3 days with no answer.
- [x] The unanswered list does not hold these requests.
  - A request newer than 3 days.
  - A request with a later refund or a later provider message.
  - A request on a booking that is not `confirmed`.
- [x] A failed refund and a refund before the request do not count as an answer.
- [x] No team support route changes a row of `bookings_orders`, `payments_refunds` or `payments_charges`.
- [x] A party session gets a `401` on each team route.
- [x] The event is published once for each new message, after the commit.
- [x] The lists add no query for each row.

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
| 2026-12-05 | Principal developer | Approved |
| 2026-12-05 | Opus code review | No high finding. The fixes are in API pull request #378. |
