---
title: "Connect an existing Stripe account and register the webhook endpoints"
sidebar_label: "API · Existing account"
issue: "https://github.com/markmamba/red-cab-api/issues/369"
repos:
  - red-cab-api
status: implemented
phase: 2
context: PAY
related:
  - "docs/30-49-domains/34-payments/payments-decisions.md"
  - "docs/60-69-initiatives/61-2026/implementation-specs/pay/api-356-stripe-adapter.md"
  - "docs/60-69-initiatives/61-2026/implementation-specs/pay/api-357-direct-charge.md"
  - "docs/60-69-initiatives/61-2026/implementation-specs/pay/api-360-refunds-and-disputes.md"
---

## TL;DR

- Ships two provider Owner routes that connect a Stripe account that the provider already has, with Connect OAuth.
- Ships three adapter methods in `StripeProvider` and `FakeProvider`.
  - `build_oauth_authorize_url`, `connect_existing_account` and `deauthorize_existing_account`.
- Ships the service `Payments::ProviderMerchantAccounts::ApplyAccountStateService`.
  - The event handler and the new connect manager both call it.
- Reads a tenth Stripe event, `account.application.deauthorized`, and sets the account to `disabled`.
- Makes an account event for an account with no row end `ignored`, and not `failed`.
- Makes "create a new account" refuse a row that holds an OAuth account.
- Ships the list of events for each webhook endpoint, and the steps to register them.
- Does NOT ship a web page, because the web issue builds the page that Stripe returns to.
- Does NOT register an endpoint on a hosted environment, because no hosted environment has a public HTTPS address yet.
- Breaking change: No. No existing route and no table change.

## Problem

A provider company that already has a Stripe account cannot connect it to Red Cab.

- `Payments::ProviderMerchantAccounts::ProvidersCreateManager` always creates a new Accounts v2 account.
  - The provider must then run two Stripe accounts.
  - [Payments D2 — Providers use Standard Stripe accounts](/docs/30-49-domains/payments/payments-decisions/#standard-connected-accounts) says the provider connects the same account.
- The Stripe docs show no v2 flow that links an account that a business already owns.
  - The sandbox test of 2026-12-05 found that Connect OAuth works.
  - The Accounts v2 read `/v2/core/accounts` fails for such an account with `v1_account_instead_of_v2_account`.
- No webhook endpoint is registered in Stripe.
  - Stripe sends events only to a registered endpoint with a public HTTPS address.
  - A hosted Red Cab never learns that a payment succeeded or that an account became `verified`.
- A removed app is invisible to Red Cab.
  - When a provider removes the Red Cab app in Stripe, the company still shows `verified`.
  - A tourist then pays through a page that Stripe refuses.
- An account event for an account with no row ends `failed` and Stripe sends it again.
  - `MerchantAccountUpdatedManager` raises `ArgumentError` when no row matches.

Evidence: `app/domains/payments/provider_merchant_accounts/providers_create_manager.rb:89-99`, `app/domains/payments/adapters/stripe_provider.rb:117-147`, `app/domains/payments/adapters/stripe_provider.rb:16-19`, `app/domains/payments/provider_events/handlers/merchant_account_updated_manager.rb:96-105`, issue #369, [the sandbox result](#what-the-sandbox-run-showed).

## User stories

- US-1: As a provider Owner with a Stripe account, I want to connect it, so I run one Stripe account.
- US-2: As a provider Owner, I want my company to show its Stripe state, so my listings go live.
- US-3: As a provider Owner, I want to connect again after I removed the app, so I can sell again.
- US-4: As a team admin, I want a removed app to show `disabled`, so no tourist pays a closed account.
- US-5: As a team admin, I want each endpoint to hold its event list, so Red Cab gets each event.

## Words used in this spec

| Word | Meaning |
| --- | --- |
| existing account | A Stripe account that a business made on its own. Red Cab did not create it. |
| Connect OAuth | A Stripe sign-in flow. The Owner signs in to Stripe and clicks Allow. Stripe then gives Red Cab the account id. |
| authorize page | The Stripe page where the Owner clicks Allow. Its address is `https://connect.stripe.com/oauth/authorize`. |
| `code` | A one-time key that Stripe adds to the return address. It works once and ends after a few minutes. |
| `state` | A random text that Red Cab adds to the authorize address. Stripe sends it back unchanged. It proves that Red Cab started the flow. |
| return address | The page of the Red Cab website where Stripe sends the Owner after Allow. The Connect OAuth settings of the platform list it. |
| connected account | The Stripe account of one `Providers::Company`. Its id starts with `acct_`. |
| v1 account | A connected account that the v2 account API does not manage. An existing account is a v1 account. |
| Connect endpoint | A Stripe webhook endpoint for events about connected accounts. Each event has the field `account`. |
| platform endpoint | A Stripe webhook endpoint for events about the Red Cab platform account. |
| `Payments::ProviderMerchantAccount` | The row that links one `Providers::Company` to its connected account. |
| `Payments::Adapters::AccountState` | A plain object that holds the Stripe state of one account. A `nil` value means "keep the stored value". |

## Governing docs

| Kind | Document | Why |
| --- | --- | --- |
| Decision | [Payments D2 — Providers use Standard Stripe accounts](/docs/30-49-domains/payments/payments-decisions/#standard-connected-accounts) | A provider with Stripe connects the same account. |
| Decision | [Payments D10 — A provider company needs Stripe and a card before its listings go live](/docs/30-49-domains/payments/payments-decisions/#provider-setup-gate) | Only an Owner connects the account. |
| Decision | [Payments D15 — A return address must be on the Red Cab website](/docs/30-49-domains/payments/payments-decisions/#payment-return-url) | The return address is on the web origin. |
| Decision | [Payments D16 — A provider connects an existing Stripe account with Connect OAuth](/docs/30-49-domains/payments/payments-decisions/#existing-account-oauth) | The ruling that this spec implements. |
| Decision | [Catalog D27 — Payments setup and unpaid bills hide a listing](/docs/30-49-domains/catalog/catalog-decisions/#payments-discoverable-tests) | A `disabled` account hides the listings. |
| Spec | [api-356 — Stripe adapter](./api-356-stripe-adapter.md) | The adapter, the two secrets and the account event. |
| Spec | [api-360 — Refunds and disputes](./api-360-refunds-and-disputes.md) | Five of the nine Connect events. |
| Schema | `red-cab-api/docs/db/payments.dbml` | Column truth. |
| Convention | `red-cab-api/app/domains/AGENTS.md` | Class patterns, and the rule of one derived fact with one builder. |

## What the sandbox run showed

The principal developer ran the test on 2026-12-05 in the sandbox "RedCab Marketplace sandbox" (`acct_1UgHYn7iN0oi2LEt`).
A second sandbox, "Taro Bus Test" (`acct_1Uj9A650HgjlaSDQ`), played the existing account.

| Finding | Result |
| --- | --- |
| Token exchange | `POST /oauth/token` answered `200` with `stripe_user_id: acct_1Uj9A650HgjlaSDQ`, `scope: read_write` and `livemode: false`. |
| v1 read | `GET /v1/accounts` with the header `Stripe-Account` works. `type` is `standard`, `charges_enabled` is `true` and `card_payments` is `active`. |
| v2 read | `/v2/core/accounts` fails with `v1_account_instead_of_v2_account`. |
| Direct charge | A Checkout Session with `Stripe-Account`, 100 yen and no application fee works. |
| Account settings | `controller` has only `type: account`. No `losses` and no `requirement_collection`. |
| Events | A Stripe CLI listener caught no event when the account connected. |
| Removed app | After `oauth.deauthorize`, `GET /v1/accounts/{id}` raises `Stripe::PermissionError`, HTTP 403, code `account_invalid`. |
| Deauthorized event | The listener caught `account.application.deauthorized`. `account` and `context` hold the account id, and `api_version` is `2026-11-18.endive`. `data.object` is only the application `ca_...`. |
| Account link | A v1 account link works for the OAuth account. The v2 account link is not tested. |

- The platform key and the header `Stripe-Account` give full access.
  - So Red Cab does not need the OAuth token.
- The gem `stripe` 21.1.0 has the calls `client.v1.oauth.authorize_url`, `client.v1.oauth.token` and `client.v1.oauth.deauthorize`.
  - The client id goes in each call, or in `StripeClient.new(client_id:)`.
- The OAuth errors `Stripe::OAuth::InvalidGrantError` and `Stripe::OAuth::InvalidClientError` do not inherit `InvalidRequestError`.
  - The mapping `with_provider_errors` gives `connection` and then `500` for them.

## Design decisions

### The flow

| # | Decision | Alternatives considered | Rationale |
| --- | --- | --- | --- |
| 1 | The flow has two POST routes. The first returns the authorize address. The second receives `code` and `state` from a web page. | A GET route on the API that Stripe calls, then a redirect. | A state change must not run on a GET. The return address is on the web origin. The principal developer chose this on 2026-12-05. |
| 2 | The server builds the return address. It is `red_cab.web_base_url` plus the constant `Payments::ProviderMerchantAccount::OAUTH_RETURN_PATH`. The authorize request has no `redirect_url`. The authorization manager builds the address and checks its origin with `OriginCheckService`. | The web sends `redirect_url`, and the API checks the origin. | Stripe refuses a return address that the Connect OAuth settings do not list. A fixed address is the only one that works. The principal developer chose this on 2026-12-05. |
| 3 | The `state` is a random value. `Payments::ProviderMerchantAccounts::OauthStateStore` keeps it in Redis for 30 minutes, with the company `uuid` and the account `uuid` of the Owner. A read deletes it. | A signed text with no storage. | It follows `Identities::Oauth::StateStore`. A state works once, and no `uuid` is in a URL. The life is 30 minutes, because an Owner can sign up for Stripe inside the flow. The principal developer chose this on 2026-12-05. |
| 4 | `OauthStateStore` reuses the Redis database key `identities_db`, with the key prefix `payments:merchant_oauth:state:`. | A new key `payments_db` in `config/redis.yml`. | A new key needs a fourth file outside Payments. The principal developer merged the reuse in PR #375. |
| 5 | The validator runs before any Stripe call. It checks the `state`, the Owner, the company status and the `verified` row. | Check after the exchange. | A refusal before the exchange leaves no access in Stripe. |
| 6 | The manager takes `identities_account:` and `provider_company:`. The `state` must name both. | Trust the session alone. | Another person must not finish a flow that an Owner started. |
| 7 | Red Cab stores the account id in `payments_provider_merchant_accounts.provider_ref`, and it does not store the OAuth token. | Store the token. | The platform key with `Stripe-Account` gives the same access. Red Cab holds no extra secret. |
| 8 | `connect_existing_account(code:)` exchanges the code, then reads the account with `GET /v1/accounts/{id}`. It returns `Payments::Adapters::ExistingAccountConnection` with `provider_ref` and an `AccountState`. | Exchange only, and wait for `account.updated`. | An account that is already verified sends no event when it connects. The company would stay `onboarding`. |
| 9 | The adapter refuses a token with a `livemode` that differs from the mode of the platform key. It calls `deauthorize_existing_account` first. | Accept it. | A test account must not link to a live platform, and the reverse. |
| 10 | The adapter maps `Stripe::OAuth::InvalidGrantError` to the reason `invalid`, and `Stripe::OAuth::InvalidClientError` to the reason `authentication`. Both rescues come before `Stripe::StripeError`. | The reason `connection`, which gives `500`. | A used or ended `code` is a user problem. The Owner starts again. A `500` sends a false alarm to Sentry. |
| 11 | The `422` message for a used or ended `code` says "Please start the connection again." | A general message. | The Owner needs the next step. |
| 12 | The routes add no new `code:` string. The web restarts the flow on any `422`. | One code for each failure. | Every failure needs the same action. |

### The connect manager

| # | Decision | Alternatives considered | Rationale |
| --- | --- | --- | --- |
| 13 | The transaction locks the `Providers::Company` row, then reads the merchant row again. Under the lock it checks again that the row is not `verified` and that no other company holds the account id. | Lock the merchant row. | A first connection has no merchant row to lock. Two requests would both insert. |
| 14 | `ActiveRecord::RecordNotUnique` becomes `Errors::ConflictError`. | Let it give `500`. | The index `index_payments_merchant_accts_on_providers_company_id` is the safety net. |
| 15 | A row with `status: "verified"` gives `Errors::ConflictError`, as `ProvidersCreateManager` does. | Replace a working account. | A replace of a working account stops tourist payments, and it needs a separate ruling. |
| 16 | An account id that another company holds gives `Errors::ConflictError`. Red Cab does not deauthorize it. | Deauthorize it. | The grant belongs to the other company too. A deauthorize would break that company. |
| 17 | After the exchange, a refusal calls `deauthorize_existing_account` only when no `Payments::ProviderMerchantAccount` row holds the account id. | Never undo. Always undo. | Red Cab must not keep access to an account with no row. It must not remove a grant that a row uses. |
| 18 | A row in `onboarding`, `restricted` or `disabled` takes the new account id. The manager writes the columns in the next table. | Keep the old values. | A reconnect after a removed app must work. The manager always clears `disabled_at` and `restricted_at`, because the new connection ends the old removal or restriction. |
| 19 | The manager sets `provider_payload` to `{ "connection": "oauth" }`. | A new column. | No migration is needed. Nothing else tells an OAuth account from a v2 account. |
| 20 | `ProvidersCreateManager` raises `Errors::ConflictError` for a row with `provider_payload.connection` equal to `oauth`. The title says "This Stripe account is yours. Fix it in your Stripe dashboard, or connect it again." | Create a fresh v2 account. Let the v2 account link fail. | A fresh account gives the provider two Stripe accounts, which D2 avoids. The v2 account link refuses a v1 account with a false message. |
| 21 | An old v2 account of a company that connects an existing account stays in Stripe, unused. Its events end `ignored` (decision 24). | Delete it. | Red Cab has no call to delete it, and the account holds nothing. |

The connect manager writes these columns.

| Column | Value |
| --- | --- |
| `uuid` | A new value, for a new row only. |
| `payment_provider` | `Resolver.configured_key`. |
| `provider_ref` | The account id. |
| `provider_payload` | `{ "connection": "oauth" }`. |
| `onboarding_started_at` | `Time.current` for a new row. An old row keeps its value. |
| `status`, `details_submitted`, `charges_enabled`, `payouts_enabled`, `transfers_capability`, `requirements_*` | From `ApplyAccountStateService`. |
| `disabled_at`, `restricted_at` | Set to `nil` on every connection. The service then sets the one that applies. |
| `verified_at`, `details_submitted_at` | Set to `nil` when `provider_ref` changes. The service then sets the one that applies. |
| `last_provider_event_at` | `Time.current`. |
| `last_synced_at` | The time of the account read. |

### The account state and the events

| # | Decision | Alternatives considered | Rationale |
| --- | --- | --- | --- |
| 22 | `Payments::Adapters::AccountState` is a plain object. It has the flag `is_removed`. A removal writes only its own columns. For any other state, a `nil` flag keeps the stored flag, and a `nil` requirement value clears the stored value, as the old handler did. Its fields are `details_submitted`, `charges_enabled`, `payouts_enabled`, `transfers_capability`, `requirements_disabled_reason`, `requirements_currently_due`, `requirements_past_due` and `status`. | A hash in the `event_data` shape. | `app/domains/AGENTS.md` says a derived fact travels as a plain object. A removal needs to keep most columns, and a normal event must keep its old rules. |
| 23 | `ApplyAccountStateService.execute(merchant_account:, account_state:, occurred_at:)` assigns the columns and derives the status. It takes a locked row, opens no transaction and raises no `Errors::*`. `OrderingGuard` stays in the manager. | Copy `derive_status` into the new manager. | One derived fact has one builder. The handler keeps its behavior, and its tests prove it. |
| 24 | When no row matches the account id, `MerchantAccountUpdatedManager` returns `:ignored` and writes one log line. | Raise. | A raise makes Stripe send the event again for days. The old v2 account of decision 21 and an early event cause this. The next event or the fresh read fixes an early event, as api-356 says. |
| 25 | On `account.application.deauthorized`, the adapter tries `GET /v1/accounts/{id}`. When Stripe answers `account_invalid`, the adapter makes a `merchant_account_updated` event with `status: "disabled"` and `occurred_at: Time.current`. When the read works, the app is connected again, and the adapter makes a normal account event. | Use the Stripe `created` time. Never read. | `account.updated` events use the time of the read. One clock keeps `OrderingGuard` right, and a reconnect wins over an old removal. |
| 26 | `account.updated` and `capability.updated` use the same rule. A read that fails with `account_invalid` gives the `disabled` event. Any other failure raises. | Raise on every failure. Disable on every authentication error. | A removed app fails every later read. A wrong platform key must not disable a company. |
| 27 | The `disabled` event writes these columns: `status` to `disabled`, `disabled_at`, `charges_enabled` to `false`, `payouts_enabled` to `false` and `requirements_disabled_reason` to `application.deauthorized`. Every other column stays. | Clear the requirement columns. | The team keeps the history, and the flags tell the truth. |
| 28 | `build_account_event_data` and the handler build an `AccountState`. The `event_data` of the canonical event keeps its keys. | A new canonical event type. | One event type, one handler. |

## API contract

| Method | Path | Auth | Request body | Response | Notes |
| --- | --- | --- | --- | --- | --- |
| POST | `/providers/payments/merchant_accounts/oauth_authorizations` | Provider Owner session | None | `201` with `oauth_authorization`: `kind`, `url`, `expires_at` | The company must be approved. The `url` is the Stripe authorize page. |
| POST | `/providers/payments/merchant_accounts/oauth_connections` | Provider Owner session | `code`, `state` | `201` with `merchant_account`: `uuid`, `status`, `charges_enabled`, `details_submitted`, `payouts_enabled` | Refuses a `verified` row and an account of another company. |
| POST | `/shared/payments/provider_events/stripe` | Stripe signature | The raw Stripe event | `202` with `{ "received": true }` | One new event type on the Connect endpoint. |

- Both controllers inherit `Providers::BaseController`.
  - They call `before_action :require_company_owner!`, then `before_action :require_approved_provider_company!`.
  - They read `current_provider_company`, as `CardSetupsController` does.
- A staff member gets `403 provider_owner_required`.
- A pending company gets `403 provider_approval_pending`.

### The authorize address

`build_oauth_authorize_url` makes no Stripe call.

- It uses `client.v1.oauth.authorize_url` of the gem `stripe` 21.1.0.
- The parameters are `client_id`, `response_type: code`, `scope: read_write`, `redirect_uri` and `state`.
- The answer is a plain object `Payments::Adapters::OauthAuthorizationHandoff`, next to `CardSetupHandoff`.
  - It holds `kind`, the address and the end time of the `state`.
- `FakeProvider` returns the return address with a fake `code` and the `state`.
  - A developer finishes the flow with no Stripe page.
  - A code that starts with `fake_existing_` gives the account `acct_` plus the code.

### The connection

`connect_existing_account` makes two Stripe calls.

- `POST /oauth/token` with `grant_type: authorization_code` and the `code`, through `client.v1.oauth.token`.
- `GET /v1/accounts/{id}` with the `stripe_user_id` that the first call returned.

`deauthorize_existing_account` makes one call.

- `POST /oauth/deauthorize` with `client_id` and `stripe_user_id`, through `client.v1.oauth.deauthorize`.

### The webhook events

The adapter reads these events on each endpoint.

| Endpoint | Stripe event | Where it comes from |
| --- | --- | --- |
| Connect | `checkout.session.completed` | api-357 |
| Connect | `checkout.session.expired` | api-357 |
| Connect | `payment_intent.succeeded` | api-399 |
| Connect | `payment_intent.canceled` | api-399 |
| Connect | `account.updated` | api-356 |
| Connect | `capability.updated` | api-356 |
| Connect | `refund.created` | api-360 |
| Connect | `refund.updated` | api-360 |
| Connect | `refund.failed` | api-360 |
| Connect | `charge.dispute.created` | api-360 |
| Connect | `charge.dispute.closed` | api-360 |
| Connect | `account.application.deauthorized` | this spec |
| platform | `checkout.session.completed` (setup mode) | api-359 |
| platform | `invoice.paid` | api-362 |
| platform | `invoice.payment_failed` | api-362 |

- Each endpoint uses the API version `2026-11-18.endive`, which is `StripeProvider::API_VERSION`.
- Each endpoint has its own signing secret in the credentials of its environment.

### Files to create or modify (API)

Payments, change:
- `app/domains/payments/adapters/adapter.rb` (three new methods).
- `app/domains/payments/adapters/stripe_provider.rb` (three methods, the tenth event, the read rule, the OAuth error mapping, the client id).
- `app/domains/payments/adapters/fake_provider.rb` (the same three methods).
- `app/domains/payments/provider_events/handlers/merchant_account_updated_manager.rb` (call `ApplyAccountStateService`, return `:ignored` for no row).
- `app/domains/payments/provider_merchant_account.rb` (the constant `OAUTH_RETURN_PATH`).
- `app/domains/payments/provider_merchant_accounts/providers_create_manager.rb` (refuse an OAuth row).

Payments, new:
- `app/domains/payments/provider_merchant_accounts/apply_account_state_service.rb`.
- `app/domains/payments/provider_merchant_accounts/oauth_state_store.rb` and `oauth_state.rb`, a plain object for what the state names.
- `app/domains/payments/provider_merchant_accounts/providers_oauth_authorization_create_{request,validator,manager}.rb`.
- `app/domains/payments/provider_merchant_accounts/providers_oauth_connection_create_{request,validator,manager}.rb`.
- `app/domains/payments/adapters/oauth_authorization_handoff.rb`, `existing_account_connection.rb` and `account_state.rb`, three plain objects.
- `app/domains/payments/serializers/providers_oauth_authorization_handoff_serializer.rb`.
- `app/domains/payments/serializers/providers_merchant_account_base_serializer.rb`.
- `app/controllers/providers/payments/merchant_accounts/oauth_authorizations_controller.rb`.
- `app/controllers/providers/payments/merchant_accounts/oauth_connections_controller.rb`.

Outside Payments, approved on 2026-12-05:
- `config/routes/providers_routes.rb` (two routes).
- `config/credentials.example.yml` (the name `stripe.connect_client_id`).
- `config/initializers/filter_parameter_logging.rb` (the exact matches `/\Acode\z/` and `/\Astate\z/`).

Tests and types:
- Tests under `test/domains/payments/` and `test/controllers/providers/payments/`.
- The fixture `test/fixtures/files/stripe/account_deauthorized.json`, a real event from the sandbox.
  - The tests build the token with a Struct, so there is no `oauth_token.json`.
- `test/support/payments_oauth_test_helper.rb`, loaded by one line in `test/test_helper.rb`.
- `test/shared/oauth_parameter_filter_test.rb`.
- The two RBI path-helper files that the new routes change.
- The test secrets hold `connect_client_id`, and the tests stub `client.v1.oauth`.
- The RBI files that `bin/tapioca dsl` writes for any new constant.

## Data / domain touchpoints

- Bounded context: PAY.
  - The routes sit in the provider actor space.
- Transaction boundaries: the connect manager calls Stripe before its transaction.
  - The transaction locks the `Providers::Company` row and then saves the `Payments::ProviderMerchantAccount` row.
  - The adapter and the services open no transaction.
- Snapshots: none.
  - This issue reads no booking snapshot.
- Order of events: all account events use the time of the fresh read.
  - A removal that happens before a reconnect gives a fresh read that works, so the company stays `verified`.
- No table, column or migration changes.

## Worked example

Taro owns a bus company with the Stripe account `acct_old`, and the team approved his company on Red Cab.

1. Taro chooses "connect my Stripe account" in the provider portal.
2. The web calls `POST /providers/payments/merchant_accounts/oauth_authorizations` with no body.
3. Red Cab stores a random `state` in Redis with Taro's company and account.
4. Red Cab answers with the Stripe authorize address, which holds the `state` and the fixed return address.
5. Taro signs in to Stripe and clicks Allow.
6. Stripe sends Taro to the web page with a `code` and the same `state`.
7. The web calls `POST /providers/payments/merchant_accounts/oauth_connections` with both values.
8. The validator reads and deletes the `state`, and it finds Taro's company and Taro.
9. The adapter exchanges the `code` and gets `acct_old`, then reads `acct_old` and finds `charges_enabled: true`.
10. The manager locks Taro's company, finds no other company with `acct_old`, and saves the row.
11. The row has `provider_ref: "acct_old"`, `provider_payload: { "connection": "oauth" }` and `status: "verified"`.
12. Later Taro removes the Red Cab app in Stripe, and Stripe sends `account.application.deauthorized`.
13. The adapter reads `acct_old` and Stripe answers `account_invalid`, so it makes a `disabled` event with `occurred_at: Time.current`.
14. The row becomes `disabled`, and Catalog hides the listings of Taro's company.

## Rollout

The first sandbox registration needs a public HTTPS address, so the steps below start when that address exists.

1. Register the return address in the Connect OAuth settings of the environment.
2. Register the platform endpoint with its three events and the API version `2026-11-18.endive`.
3. Register the Connect endpoint with its ten events and the same API version.
4. Put the two signing secrets and the client id in the credentials of the environment.
5. Send a real `checkout.session.completed` event and check that the `Payments::Charge` becomes `succeeded`.
6. Send a wrong signature and check the answer `401`.
7. Deauthorize "Taro Bus Test" in the sandbox and check that its company becomes `disabled`.
8. Turn on the scheduler entries `payments_provider_events_replay_failed` and `payments_commission_statements_build_monthly` only after the import of api-360 ran.

## Out of scope

- The web page that Stripe returns to, and the "connect my Stripe account" button.
- A call from Red Cab to deauthorize an account, except to undo a refused connection.
- A switch of a working account to another account.
  - A `verified` row refuses the connection.
- Moving an existing account to Accounts v2, which Stripe does not offer.
- The registration on a live Stripe account, because the owner decides it.
- The card on file and the monthly bill.

## Tasks

### API

- [ ] Run `bundle exec srb tc` on `main` and confirm the count of 18 before coding.
- [ ] Run the sandbox checks of the open questions that block the build.
  - Ask the principal developer before each Stripe call.
- [ ] Add `AccountState` and `ApplyAccountStateService`, and call the service from `MerchantAccountUpdatedManager`.
- [ ] Return `:ignored` for an account with no row.
- [ ] Add `OauthStateStore`.
- [ ] Add the three adapter methods to `Adapter`, `StripeProvider` and `FakeProvider`.
- [ ] Map `account.application.deauthorized` and add the `account_invalid` read rule.
- [ ] Map the two OAuth errors.
- [ ] Add the two request, validator, manager and serializer sets, the two controllers and the two routes.
- [ ] Refuse an OAuth row in `ProvidersCreateManager`.
- [ ] Add `stripe.connect_client_id` to `config/credentials.example.yml`.
- [ ] Add the log filter for `code` and `state`.
- [ ] Run `bin/tapioca dsl` for each new constant.
- [ ] Add the tests and the fixtures.
- [ ] Run the real flow in the sandbox with "Taro Bus Test" and a local company.

### Ops

- [ ] Register the return address and the two endpoints in the sandbox when a public HTTPS address exists.
- [ ] Put the signing secrets and the client id in the credentials of that environment.

### Docs

- [ ] Add Payments D16 to the Payments decisions page, and update the open questions.
- [ ] Set this spec to `status: implemented` after the merge.

## Acceptance criteria

- [ ] An Owner of an approved company gets an authorize address on the Stripe domain (US-1).
  - The address holds `state` and the fixed `redirect_uri`.
- [ ] A staff member gets `403 provider_owner_required`, and a pending company gets `403 provider_approval_pending`, on both routes.
- [ ] A `code` and a `state` from the same Owner connect the account (US-1, US-2).
  - The row has `provider_ref`, `provider_payload` and the real Stripe state.
- [ ] An account that is already `verified` in Stripe makes a `verified` row at once (US-2).
- [ ] A `state` of another company, another Owner, an unknown value or an ended time gives `422` and changes no row.
- [ ] A `state` works once.
- [ ] A used `code` gives `422` with the text "Please start the connection again.", and Sentry gets nothing.
- [ ] The validator makes no Stripe call for a bad `state` or a `verified` row.
- [ ] An account id that another company holds gives `409`, and Red Cab makes no deauthorize call.
- [ ] A refusal when no row holds the account id calls `deauthorize_existing_account`.
- [ ] A row with `status: "verified"` gives `409`.
- [ ] Two requests for one company at the same time make one row and one `409`, and no `500`.
- [ ] A `disabled` row takes a new account and becomes `verified` or `onboarding` (US-3).
  - The old `verified_at`, `details_submitted_at`, `disabled_at` and `restricted_at` are `nil` first.
- [ ] "Create a new account" for a row with `connection` equal to `oauth` gives `409` with a plain message.
- [ ] `account.application.deauthorized` sets the row to `disabled` when Stripe answers `account_invalid` (US-4).
  - The requirement columns stay, and `charges_enabled` and `payouts_enabled` are `false`.
- [ ] `account.application.deauthorized` for an account that works again gives a normal account event, and the row stays `verified`.
- [ ] A removed app and an `account.updated` event give `disabled` with no `500`.
- [ ] A wrong platform key gives an error and never `disabled`.
- [ ] An account event for an account with no row ends `ignored`.
- [ ] `MerchantAccountUpdatedManager` gives the same results as before the change for a known row.
- [ ] A token with a wrong `livemode` is refused, and the adapter deauthorizes it.
- [ ] A logged request with `code` and `state` shows `[FILTERED]`, and `postal_code` stays visible.
- [ ] No token and no signing secret is in the repository, in a log or in a fixture.
- [ ] The doc lists the events for each endpoint (US-5).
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
| Does the v2 account link work for an OAuth account? | No. The v1 account link works. Decision 20 does not depend on it. A sandbox step checks the v2 call. | Nothing now |
| Does `account.updated` reach the Connect endpoint for an OAuth account? | Yes. A sandbox step checks it after the endpoint exists. | The rollout |
| Which path does the web page use for the return address? | `/provider/payments/stripe/connected`. The web issue confirms it. | The constant `OAUTH_RETURN_PATH` |
| Which hosted environment comes first, and what is its public HTTPS address? | The first staging environment, when it exists. | The registration |
| Who takes the loss of a negative balance on an account that the provider connects with OAuth? | Ask Stripe. | Launch |
| Does the live Stripe platform need OAuth switched on in its dashboard? | Yes. The owner decides it, because the owner holds the live account. | Launch |
| Does Stripe keep the OAuth grant when the provider closes the account? | Not tested. | Nothing now |

## Review record

| Date | Reviewer | Outcome |
| --- | --- | --- |
| 2026-12-05 | Opus agent (senior payments review of the draft) | 18 findings. The principal developer approved all 18, and we applied them. |
| 2026-12-05 | Mark Henson Bautista | Approved |
| 2026-12-05 | Opus agent (code review of the branch) | 14 findings. The principal developer approved all 14, and the code applies them. This page records the differences. |
