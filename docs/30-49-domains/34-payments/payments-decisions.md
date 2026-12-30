---
title: Payments decisions
sidebar_label: Decisions
sidebar_position: 2
description: Current Payments rulings. Red Cab is a SaaS platform, the provider is the seller, and Red Cab bills a commission to the provider each month.
doc_type: domain-decisions
normative: true
status: current
context: payments
last_reviewed: 2026-12-31
---

## TL;DR \{#payments-decisions-tldr\}

- Red Cab is a SaaS platform, and the provider company is the seller.
- The tourist pays the provider through a Stripe direct charge, and Red Cab holds no tourist money.
- Red Cab bills the commission to the provider each month, outside the tourist payment.
- The provider sets the cancellation policy and runs the refunds.
- A provider company needs Stripe and a card on file before its listings go live.
- A provider with a Stripe account connects it with Connect OAuth.
- Red Cab bills completed bookings each month, and an unpaid bill hides the listings after the grace days.
- Red Cab emails the tourist about money that goes back, and the Owners about the setup and the bill.
- The provider portal shows the Stripe state and the rate to Owner and Staff.
- Red Cab returns a payment at once when it cannot make a booking from it.
- A payment retry sends the same Stripe parameters, so Stripe returns the first payment page.
- A payment page ends with its hold, and a late or double payment goes back in full.
- The team gets an email when a refund of an ended booking fails.
- An email is sent again only when the mail service did not take it.
- Each ruling has one section and one stable link.
- Open items are only in [Open questions](#open-forks).

## About this document

Rulings are recorded here once.

The principal developer approved D1 to D13 on 2026-11-28, and the owner and a lawyer still confirm them in writing.

The principal developer approved D14 and D15 on 2026-11-30.

The principal developer approved D16 on 2026-12-05.

The principal developer approved D17 on 2026-12-05.

The principal developer approved D18 on 2026-12-06.

The principal developer approved D19 on 2026-12-08.

The principal developer approved D20 on 2026-12-11.

The principal developer approved D21 and D22 on 2026-12-18.

The principal developer changed D22 on 2026-12-19.

The principal developer approved D23 on 2026-12-25.

The principal developer approved D24 on 2026-12-27.

The principal developer approved D25 on 2026-12-27.

The principal developer approved D26 on 2026-12-30.

The principal developer approved D27 on 2026-12-31.

The change splits the work into three pull requests.

It removes the accept path and adds a proof of a Red Cab payment.

It also adds rules for a dashboard refund and a dispute.

Each entry is numbered `D1`, `D2` and so on, and carries the day when it was approved.

The heading shape is `## D1 — Title (YYYY-MM-DD)` followed by a stable anchor.

| Topic | Document |
| --- | --- |
| Front door | [Payments domain](./index.md) |
| Precedence of documents | [Documentation system](../../00-09-meta/conventions/documentation-system.md#precedence) |

---

## D1 — The provider is the seller (2026-11-28) \{#provider-is-seller\}

The tourist pays the provider company through Stripe, and Red Cab holds no tourist money.

- The provider company is the seller and makes the contract with the tourist.
- Stripe creates each tourist payment as a direct charge on the Stripe account of the provider company.
- Red Cab takes nothing from the tourist payment.
- Red Cab is not a party to the contract between the tourist and the provider company.

### Why \{#provider-is-seller-why\}

- The owner chose a SaaS platform only, with no Travel Agency Act registration.
- A platform that holds the tourist money and pays the provider later acts like a seller.
- In a direct charge, the provider is the merchant of record.
  - Refunds and disputes come out of the provider balance.
  - Source: [Stripe, charges](https://docs.stripe.com/connect/charges).

### What changes with it \{#provider-is-seller-changes\}

- The schema comment on `payments_charges` says that Red Cab collects the money under separate charges and transfers.
  - This changes.
- The adapter method `Payments::Adapters::Adapter#initiate_payment` creates a direct charge on the connected account, with no application fee.
- The adapter method `release_settlement` and the classes in `Payments::PayoutQueueEntries` lose their purpose.
- The adapter has only a fake provider today, so a Stripe adapter must be written.
- Stripe sends every event of a direct charge only to a Connect webhook endpoint, with the field `account`.
  - Red Cab registers that endpoint and keeps its own signing secret.
- The provider pays the Stripe card fee, and Stripe returns no card fee when the provider refunds.
- The receipt and the card statement show the provider, so each provider must set a clear Latin statement name.

### Options we did not choose \{#provider-is-seller-options\}

| Option | Why not chosen |
| --- | --- |
| Destination charge with `on_behalf_of` | Red Cab still holds the money for a short time. |
| Separate charges and transfers, the code today | Red Cab holds the money until the booking is complete, and Red Cab pays refunds and disputes. |

## D2 — Providers use Standard Stripe accounts (2026-11-28) \{#standard-connected-accounts\}

Each provider company connects a Standard Stripe account to Red Cab.

- A provider company that already uses Stripe connects the same account.
- The provider owns the Stripe contract and sees every payment and refund in the full Stripe dashboard.
- Red Cab stores no account type for a provider company.
  - The account has a full Stripe dashboard.
  - Stripe is the collector of fees, losses and requirements.

### Why \{#standard-connected-accounts-why\}

- The provider is the seller, so the provider must own the Stripe relationship.
- Stripe does not recommend direct charges with old Express and Custom accounts.
  - Source: [Stripe, charges](https://docs.stripe.com/connect/charges).
- The provider runs refunds in its own Stripe dashboard, and a Standard account has that dashboard.

### What changes with it \{#standard-connected-accounts-changes\}

- Stripe refuses a new Standard account with the old API.
  - So the adapter creates the account with Accounts v2.
  - The settings are `dashboard: full`, and Stripe is the collector of fees, losses and requirements.
- The enum `account_type` of `Payments::ProviderMerchantAccount` does not map to Accounts v2.
  - So the code does not use it for new accounts.
- The provider accepts the Stripe terms on a Stripe-hosted page, and the platform cannot do it for the provider.
- A Japan company needs the corporate number and a bank account for onboarding.
  - It also needs names and addresses in kana and in kanji.
- The team can see the Stripe state of each provider company before the provider takes payment.

### Options we did not choose \{#standard-connected-accounts-options\}

| Option | Why not chosen |
| --- | --- |
| Express account as a v2 account | Red Cab takes part in the onboarding and the identity check. Stripe has not confirmed Japan support. |
| Custom account | Red Cab builds every screen and runs the identity check, which is the highest legal risk. |

## D3 — Red Cab bills the commission to the provider each month (2026-11-28) \{#commission-monthly-bill\}

Red Cab earns a commission from the provider company, in a separate monthly bill that is outside the tourist payment.

- Red Cab charges no fee when a provider signs up.
- Red Cab charges no fixed subscription.
- Red Cab sends one Stripe invoice to each provider company each month, for the commission of that month.
- The provider company pays the invoice with a card on file, which it adds at onboarding.
- Red Cab takes no application fee from the tourist payment.
- A bill paid from the provider Stripe balance is the next step, after Stripe confirms the open questions.

### Why \{#commission-monthly-bill-why\}

- The owner wants a free sign-up, so a subscription is out.
- The owner reports that a lawyer allows a commission charged to the provider.
  - The lawyer does not allow it to come from the booking.
  - The advice is spoken, and [Open questions](#open-forks) lists the written confirmation.
- A commission that Stripe takes from the booking payment may break this advice.
- Stripe invoices support bank transfer in yen in Japan.
  - Source: [Stripe, invoice payment methods](https://docs.stripe.com/invoicing/payment-methods).
- The Stripe guide to bill a connected account from its balance uses Accounts v2 and preview versions.
  - It shows a fixed price and not a variable amount.
  - Source: [Stripe, charge SaaS fees to connected accounts](https://docs.stripe.com/connect/integrate-billing-connect).

### What changes with it \{#commission-monthly-bill-changes\}

- The adapter method `initiate_payment` no longer takes `commission_amount_jpy`.
- The model `Payments::CommissionRateSetting` stays, and it sets the rate of the bill.
- The commission columns on `Bookings::CheckoutSession` stay, and the bill reads them.
- A new record for each provider company and each month lists the bookings and the commission.
- A monthly job builds the bill, and Stripe collects it.

### Options we did not choose \{#commission-monthly-bill-options\}

| Option | Why not chosen |
| --- | --- |
| Application fee on the direct charge | The fee comes out of the booking payment, and the lawyer advice may not allow it. |
| Fixed monthly subscription | The owner wants a free sign-up. |
| Bill paid from the provider Stripe balance, at launch | It uses preview features, and Stripe has not confirmed Japan support or a variable amount. |
| Bill paid by bank transfer only | The collection risk is high, and the team does more work. |

## D4 — The commission base is the delivered booking minus refunds (2026-11-28) \{#commission-base\}

Red Cab bills a commission only on a booking that the provider marked as delivered, minus any refund.

- The base is the booking amount minus the refunds of that booking.
- The commission is the base times the commission rate that applied at checkout.
- A booking that is not delivered adds nothing to a bill.
- A refund after a bill is sent reduces the next bill.

### Why \{#commission-base-why\}

- Red Cab must not earn money from a cancellation.
- The provider sets the cancellation policy and runs the refunds.
  - So Red Cab earns only on money that the provider keeps.

### What changes with it \{#commission-base-changes\}

- Red Cab listens to the Stripe refund webhook, and `Payments::Refund` records each refund.
- A refund that the provider makes in the Stripe dashboard reaches Red Cab only by webhook.
- The monthly bill job reads the commission snapshot of each delivered booking and subtracts the refund.
- The booking state `completed` decides if a booking counts, as [D11](#monthly-bill-rules) says.

### Options we did not choose \{#commission-base-options\}

| Option | Why not chosen |
| --- | --- |
| Bill on the full amount, whatever the refund | Red Cab would earn money from a cancellation. |
| Bill on every paid booking, at booking time | A cancelled booking would still carry a commission. |

## D5 — The provider owns the cancellation policy (2026-11-28) \{#cancellation-policy-owner\}

The provider company sets the cancellation policy of each listing, and the provider company runs every refund.

- Red Cab shows the policy to the tourist before payment.
- Red Cab copies the policy to the booking, so the tourist can read it later.
- Red Cab does not calculate, enforce or pay a refund.
- [D23](#provider-cancellation) adds one refund action for the provider company, and it is not built yet.
- A Red Cab staff member never edits a refund for a provider.

### Why \{#cancellation-policy-owner-why\}

- The provider is the seller, so the provider owns the terms and the refund.
- A platform that sets and enforces the terms looks like a party to the contract.

### What changes with it \{#cancellation-policy-owner-changes\}

- The model `Catalog::CancellationPolicyTier` stays, and the provider company edits it.
- The cancellation columns on `Bookings::CheckoutSession` stay as a copy to read.
- No Red Cab code computes a refund amount.
- Red Cab code does not use the copied policy to move money.

### Options we did not choose \{#cancellation-policy-owner-options\}

| Option | Why not chosen |
| --- | --- |
| Red Cab calculates the refund amount | Red Cab starts to take part in the refund decision. |
| Red Cab enforces the policy, the code today | Red Cab sets and enforces the terms, which is the highest legal risk. |

## D6 — Stripe takes the loss of a negative balance, when Stripe allows it (2026-11-28) \{#negative-balance-loss\}

Red Cab asks Stripe to take the loss of a negative provider balance, if Stripe allows it for Japan.

- Stripe tries to collect from the bank account of the provider first.
- Red Cab does not pay a provider loss by choice.

### Why \{#negative-balance-loss-why\}

- The platform is always responsible for a negative balance, unless the account setup moves the loss to Stripe.
  - Source: [Stripe, risk management](https://docs.stripe.com/connect/risk-management).
- A loss that Red Cab pays is a money risk.
  - It makes Red Cab look more like a marketplace seller.

### What changes with it \{#negative-balance-loss-changes\}

- The Stripe account setup decides this, so the Red Cab code does not change.
- A webhook handler may be needed for a dispute and a negative balance.

### Options we did not choose \{#negative-balance-loss-options\}

| Option | Why not chosen |
| --- | --- |
| Red Cab takes the loss | Red Cab holds a money risk for provider disputes. |

## D7 — A tour listing is a vehicle tour only (2026-11-28) \{#vehicle-tour-scope\}

A listing sells a licensed vehicle service only, and a tour listing adds no guide, ticket, meal or hotel.

- The four service types stay: tour, airport transfer, private charter and port transfer.
- The provider company writes and posts each listing.
- Red Cab does not join transport with other services.

### Why \{#vehicle-tour-scope-why\}

- The provider sells its own licensed service, so Red Cab stays a software seller.
- A mix of services starts to look like a package, which is a strong trigger of the Travel Agency Act.
- The owner brief drops guide services for now.

### What changes with it \{#vehicle-tour-scope-changes\}

- A tour listing has a text or a rule that says that the tour contains no extra service.
- A guide service needs a new ruling before it enters scope.

### Options we did not choose \{#vehicle-tour-scope-options\}

| Option | Why not chosen |
| --- | --- |
| A tour may add a guide, tickets or meals | It starts to look like a package, and a lawyer has not confirmed where the line is. |

## D8 — The booking page shows that Red Cab is not a party (2026-11-28) \{#not-a-party-notice\}

The booking page shows four facts before the tourist pays.

- The legal name of the provider company.
- The line that Red Cab is not a party to the contract.
- The cancellation policy of the provider company.
- The price that the provider company sets.
- A lawyer writes the final text in Japanese and in English.

### Why \{#not-a-party-notice-why\}

- The guideline of June 2015 asks a site operator to show that it is not a party to the contract.
  - Source: [観光庁 guideline](https://www.mlit.go.jp/kankocho/content/810000472.pdf), page 4.
- The tourist must know who the seller is and who refunds.

### What changes with it \{#not-a-party-notice-changes\}

- The listing detail response carries the provider company name and the cancellation policy.
- The web app shows the new line, and this is a frontend task.

### Options we did not choose \{#not-a-party-notice-options\}

| Option | Why not chosen |
| --- | --- |
| Show the notice only in the terms page | A tourist may not read it before payment. |

## D9 — Red Cab support passes messages only (2026-11-28) \{#support-role\}

Red Cab staff help a tourist to talk with a Japanese provider, and they change no booking, price or refund.

- Staff help with language and pass messages.
- Staff never edit a booking, a price, a policy or a refund for a provider.

### Why \{#support-role-why\}

- The owner reports that Red Cab gives support only when a tourist needs to talk with a Japanese provider.
- A staff member who changes a booking acts as an agent of the provider.

### What changes with it \{#support-role-changes\}

- No money code changes.
- A support rule says that staff never edit a booking, a price or a refund.

### Options we did not choose \{#support-role-options\}

| Option | Why not chosen |
| --- | --- |
| Staff change or cancel a booking for the provider | Red Cab acts as an agent of the provider. |

## D10 — A provider company needs Stripe and a card before its listings go live (2026-11-28) \{#provider-setup-gate\}

A provider company shows no live listing until it has a connected Stripe account and a card on file.

- Setup starts after the team approves the company.
- Only an Owner connects the Stripe account or changes the card.
- Staff view the bills and the setup state, and they cannot see the card.
- Stripe stores the card, and Red Cab stores no card number.

### Why \{#provider-setup-gate-why\}

- The tourist cannot pay the provider without a Stripe account ([Payments D1](#provider-is-seller)).
- Red Cab cannot collect the monthly bill without a card ([Payments D3](#commission-monthly-bill)).
- Only an Owner changes the payout settings of a company, and Staff see the price and the payout amount.

### What changes with it \{#provider-setup-gate-changes\}

- The provider portal shows a checklist: Stripe, then a card, then listings go live.
- A listing needs a second reason to stay hidden, so Catalog reads the setup state.
- A new billing account record keeps the Stripe customer reference and the card state of one provider company.
- The team sees the setup state on the company page.

### Options we did not choose \{#provider-setup-gate-options\}

| Option | Why not chosen |
| --- | --- |
| Connect Stripe during sign-up | A company that the team rejects has done the work for nothing. |
| Connect only before the first booking | A tourist sees a listing that nobody can book. |
| Owner and Staff change the card | A card change is a payment setting, and only an Owner changes those. |

## D11 — The monthly bill counts completed bookings (2026-11-28) \{#monthly-bill-rules\}

Red Cab builds the bill on the 1st for the last month, and Stripe charges the card at once.

- A booking counts in a bill when its state is `completed`.
- The word "delivered" in [Payments D4](#commission-base) means the state `completed`.
- The system completes a confirmed booking 24 hours after `service_ends_at`.
- The provider may complete a booking earlier.
- A bill has one line for each booking, with the amount, the refund, the base and the commission.
- Each commission rounds down to a whole yen.
- A refund after a bill is paid reduces the next bill.
- A refund bigger than the next commission becomes a credit that carries to the following bill.
- Red Cab pays no cash back.

### Why \{#monthly-bill-rules-why\}

- The provider does not need to act, so a provider cannot avoid the commission by not marking a booking.
- The code already completes a confirmed booking 24 hours after `service_ends_at`.
- A credit keeps the bill from going below zero and keeps cancellation money away from Red Cab.

### What changes with it \{#monthly-bill-rules-changes\}

- A monthly job builds the bills, and the Sidekiq scheduler already runs jobs.
- A new record for each provider company and each month holds the bill.
- A new record for each booking holds one bill line.
- The bill reads the commission snapshot of each booking, and it never recomputes the rate.
- Stripe charges only ¥50 and more, so Red Cab carries a statement under ¥50 to the next statement.

### Options we did not choose \{#monthly-bill-rules-options\}

| Option | Why not chosen |
| --- | --- |
| Count only bookings that the provider marks as delivered | A provider could avoid the commission by never marking a booking. |
| Wait longer than 24 hours for a dispute | [Payments D12](#dispute-holds-commission) holds a disputed booking, so a longer wait is not needed. |
| Pay cash back for a credit | Red Cab would move money to a provider, and D3 says Red Cab only bills. |

## D12 — A bank dispute holds the commission of the booking (2026-11-28) \{#dispute-holds-commission\}

A bank dispute holds the commission of its booking out of the monthly bill until the dispute closes.

- The provider carries the loss of a dispute ([Payments D1](#provider-is-seller)).
- The team sees a list of open disputes.

### Why \{#dispute-holds-commission-why\}

- The provider may lose the money of a disputed booking.
- Red Cab must not bill a commission on money that the provider may lose ([Payments D4](#commission-base)).

### What changes with it \{#dispute-holds-commission-changes\}

- A handler for the Stripe dispute events is new.
- A booking carries a dispute flag while a dispute is open.
- The team portal gets a dispute list and an alert.

### Options we did not choose \{#dispute-holds-commission-options\}

| Option | Why not chosen |
| --- | --- |
| Bill the commission and return it if the provider loses | Red Cab would pay money back to a provider. |

## D13 — The unpaid bill settings and the team overrides (2026-11-28) \{#unpaid-bill-and-overrides\}

An unpaid monthly bill hides the listings of the company after the grace days.

- Confirmed bookings stay.
- When a charge fails, Stripe retries it and Red Cab warns the Owner by email.
- The warning days and the grace days are settings that the team changes in the team portal.
- The team may extend the grace, retry the charge and show the listings again.
- Each override records the admin, a reason and the time, and nobody can edit that record.
- The team cannot mark a bill paid outside Stripe.
- The team cannot change the amount of a bill or of a line.

### Why \{#unpaid-bill-and-overrides-why\}

- The owner has not decided the number of days, and a setting avoids a change of code later.
- The team already changes the commission rate in the team portal, so this setting follows the same pattern.
- A bill amount comes from the booking snapshots, so a person must not edit it.
- A record that nobody edits shows later what the team did and why.
- Stripe retries a failing charge for about 14 days and then stops, and it leaves the invoice open.
  - So the Red Cab setting decides when the listings hide.

### What changes with it \{#unpaid-bill-and-overrides-changes\}

- A new setting record keeps the days, like [`Payments::CommissionRateSetting`](#commission-monthly-bill) keeps the rate.
- The team portal gets a page for the setting.
- A new record keeps each override with the admin and the reason.
- Catalog gets a third reason to hide a listing, together with the setup gate of [Payments D10](#provider-setup-gate).
- The provider portal and the emails show the state of the bill.

### Options we did not choose \{#unpaid-bill-and-overrides-options\}

| Option | Why not chosen |
| --- | --- |
| Fixed days in the code | The owner has not decided, and each change needs a release. |
| The team marks a bill paid outside Stripe | Red Cab would hold a payment that Stripe does not know, and the audit shows less. |
| Suspend the whole company at the end of the grace | It also blocks the provider portal, and it is stronger than the owner asked. |

## D14 — The payment start answers carry their own codes (2026-11-30) \{#payment-error-codes\}

The payment start action gives one `code` for each of five failures.

- The web shows the right message for each code.
- The action is `POST /tourists/bookings/checkout_sessions/:checkout_session_id/payment_attempts`.
- The web reads the `code`, and never the `title`.
- Each code has one status and one action for the tourist, as the table shows.

| Code | Status | When it happens | What the tourist does |
| --- | --- | --- | --- |
| `payment_already_paid` | 409 | A `Payments::Charge` with `status: "succeeded"` exists for the checkout session. | Open the booking. Nothing is left to pay. |
| `payment_in_progress` | 409 | Stripe has the payment, and Red Cab waits for the Stripe event `checkout.session.completed`. | Wait, then check the booking. |
| `payment_preparing` | 409 | Another request with the same idempotency key still makes the payment page. Only a wait can help. | Wait a few seconds, then try again. |
| `payment_session_expired` | 422 | The Stripe payment page has ended. | Choose the tour time again. |
| `payment_refused` | 422 | Stripe refused the payment request. | Check the booking, then try again. |

### Why \{#payment-error-codes-why\}

- Three answers share the status 409, and two share the status 422.
- The status alone does not tell the web what to show.
- Each answer needs its own message and its own next step for the tourist.
- The web shows the message in English or in Japanese, and the `title` of the API is English only.

### What changes with it \{#payment-error-codes-changes\}

- The manager `Payments::Charges::TouristsCreateManager` passes the `code:` at each of the five raise sites.
- The test `test/shared/errors/error_code_contract_test.rb` pins the five codes.
- The web constants hold the five codes.
- Any other failure of this action keeps its default code.

### Options we did not choose \{#payment-error-codes-options\}

| Option | Why not chosen |
| --- | --- |
| The web reads the `title` text | A change of the English text would break the web, and the web cannot translate it. |
| Four codes, without `payment_preparing` | The answer `payment_preparing` shares the status 409 with two other answers, so the web could not tell it apart. |

## D15 — A return address must be on the Red Cab website (2026-11-30) \{#payment-return-url\}

The tourist payment accepts a `return_url` only when it is on the origin of the Red Cab website.

- The allowed origin is the scheme, the host and the port of `web_base_url` in `config/red_cab.yml`.
- The path and the query of the address can be anything.
- An address on another origin gives a validation error on `return_url`, and Red Cab makes no Stripe call.
- The address cannot hold userinfo, which is a name or a password before the host.
- A missing `web_base_url` allows nothing.
- Production has no default for `web_base_url`, so it never falls back to localhost.
- The payment start also accepts an optional `cancel_url`.
- The `cancel_url` follows every rule above, and a bad address gives a validation error on `cancel_url`.
- A payment start with no `cancel_url` uses the `return_url` in its place.

### Why \{#payment-return-url-why\}

- The `return_url` becomes the `success_url` of the Stripe Checkout Session.
- The `cancel_url` becomes the `cancel_url` of the session.
- Stripe sends a tourist to the `cancel_url` when the tourist leaves the payment page without paying.
- The tourist comes back to one of these addresses after the payment page.
- A foreign address would send a tourist from the Stripe page to another site.

### What changes with it \{#payment-return-url-changes\}

- The validator `Payments::Charges::TouristsCreateValidator` checks the origin of the `return_url` and the `cancel_url`.
- The tests of the payment start use `http://localhost:5173`, which is the `web_base_url` of the test environment.
- A second web host needs a new ruling and a new setting.

### Options we did not choose \{#payment-return-url-options\}

| Option | Why not chosen |
| --- | --- |
| A new list `payment_return_origins` in `config/red_cab.yml` | It is one more setting to keep in step with `web_base_url`, and one origin is enough now. |
| Any http or https host, the code before this ruling | A tourist could be sent to any site after the payment. |

## D16 — A provider connects an existing Stripe account with Connect OAuth (2026-12-05) \{#existing-account-oauth\}

A provider company that already has a Stripe account connects it to Red Cab with Connect OAuth.

- Connect OAuth is a Stripe sign-in flow.
  - The Owner signs in to Stripe and clicks Allow.
  - Stripe then gives Red Cab the account id, which starts with `acct_`.
- Only an Owner starts the connection ([Payments D10](#provider-setup-gate)).
- Red Cab connects the same account and creates no second account ([Payments D2](#standard-connected-accounts)).
- Red Cab stores the account id in `payments_provider_merchant_accounts.provider_ref`.
- Red Cab does not store the OAuth token.
  - The platform key and the header `Stripe-Account` give the same access.
- One `acct_` id belongs to one `Providers::Company`.
- A company that connected an account with OAuth cannot create a new account.
  - It fixes the account in its Stripe dashboard, or it connects again.
- A company with a `verified` account cannot replace it.
- A removed app turns the account to `disabled`.
  - Red Cab reads the Stripe event `account.application.deauthorized`.

### Why \{#existing-account-oauth-why\}

- The sandbox test of 2026-12-05 connected a separate account with Connect OAuth.
  - The account `acct_1Uj9A650HgjlaSDQ` has `type: standard` and takes card payments.
- The Stripe docs show no v2 flow that links an account that a business already owns.
- The existing account stays under the control of the Owner, as D2 asks.
- A direct charge worked on the connected account with no change to the charge call.
- The Red Cab adapter reads an account with `GET /v1/accounts/{id}`.
  - That call works on a connected account, so the status rule of the adapter still applies.
- The v2 call `/v2/core/accounts` fails for such an account with `v1_account_instead_of_v2_account`.

### What changes with it \{#existing-account-oauth-changes\}

- The Owner sees two choices in the onboarding: connect an existing account or create a new account.
- A first action returns the Stripe authorize address.
  - The address holds a random `state` that works once and ends after 30 minutes.
  - The return address is one fixed page of the Red Cab website, so it follows [Payments D15](#payment-return-url).
- A second action receives the `code` and the `state` from that page.
  - It exchanges the `code` with the platform key and reads the account state at once.
- Red Cab registers a Connect endpoint and a platform endpoint, and each one lists its events.
- The spec [api-369](/docs/60-69-initiatives/61-2026/implementation-specs/pay/api-369-existing-account-and-endpoints/) gives the routes and the files.
- Stripe refuses an account that another platform controls.
  - The Owner must then use a new account.

### Options we did not choose \{#existing-account-oauth-options\}

| Option | Why not chosen |
| --- | --- |
| The provider creates a new account for Red Cab | The provider must run two Stripe accounts, and this breaks D2. |
| A v2 link flow | The Stripe docs show none, and the sandbox found none. |
| The provider gives Red Cab an API key | Red Cab would hold a secret of the provider, and this is a high security risk. |
| A GET route on the API as the return address | A state change must not run on a GET, and the return address must be on the web origin. |

## D17 — The grace days start at the first failed charge, and the team overrides follow fixed rules (2026-12-05) \{#unpaid-bill-grace-rules\}

A statement that stays `failed` after its grace days hides the listings of its company.

- Only a `Payments::CommissionStatement` with `status: "failed"` counts.
  - A statement in `draft`, `open`, `paid` or `carried` never hides a listing.
- The grace starts at the first failed charge of the statement.
  - A later failed charge of the same statement does not move it.
- At its first failed charge, the statement copies the warning days and the grace days.
  - They come from the current unpaid bill setting.
- A change of the setting applies only to statements that fail after the change.
- The grace ends at the time of the first failed charge plus the grace days.
- An hourly job announces each warning once, and it never decides if a listing is visible.
- The listing test compares the grace end time with the time now, and no stored flag says "hidden".
- Confirmed bookings stay ([Payments D13](#unpaid-bill-and-overrides)).

The team has three overrides, and each one needs a reason.

- "Extend the grace" adds 1 to 30 days to the later of the grace end and now.
- "Retry the charge" asks Stripe to charge the card again.
  - Red Cab sets `paid` only when the Stripe event `invoice.paid` arrives.
- "Show listings again" shows the listings until the statement is `paid` or 7 days pass.
- An override on a statement that is not `failed` is refused.
- Each override adds a record with the admin, the reason and the time, and nobody edits it.
- Any active team admin can use an override, because there are no roles at launch.
- No action marks a statement paid or changes an amount ([Payments D13](#unpaid-bill-and-overrides)).

### Why \{#unpaid-bill-grace-rules-why\}

- Stripe retries a failed card for about 14 days and then stops, and it leaves the invoice open.
  - So Red Cab decides when the listings hide.
- The first failure is the start of the case, so a later retry must not give the provider more time.
- A copy of the days on the statement keeps a running case stable when the team changes the setting.
- A time compare in the query needs no job to hide a listing.
  - So a missed job cannot leave a listing visible.
- Only Stripe knows if a charge worked, so Red Cab waits for its event.
  - This keeps the rule that the team cannot mark a statement paid.

### What changes with it \{#unpaid-bill-grace-rules-changes\}

- A new setting record keeps the warning days and the grace days, as `Payments::CommissionRateSetting` keeps the rate.
  - With no record, the starting values apply: warnings on day 1, 7 and 12, and a hide on day 14.
- A statement gets new columns.
  - The first failure and the grace end.
  - The copied days and the last warning day.
  - The end of "show listings again".
- A new record keeps each override.
- `Catalog::Listing.discoverable` gets a test: the company has no failed statement past its grace end.
  - [Catalog D27](/docs/30-49-domains/catalog/catalog-decisions/#payments-discoverable-tests) gives the place of this test.
- The provider portal and the emails show the state of the bill, as D13 says.
  - The emails are a separate issue.

### Options we did not choose \{#unpaid-bill-grace-rules-options\}

| Option | Why not chosen |
| --- | --- |
| Start the grace at the invoice date | A statement can wait one hour for its first charge, and Stripe retries for 14 days after it. |
| Move the grace at each failed charge | A provider with a bad card would get more days for each retry. |
| A stored hide flag that a job sets | A missed job leaves a listing visible, and a second flag must be kept in step. |
| The retry sets `paid` at once | The team would mark a statement paid without Stripe, which D13 forbids. |
| Roles for overrides | Nobody asked for them at launch, and a role can be added later. |

## D18 — Red Cab sends emails about refunds, the provider setup and the bill (2026-12-06) \{#money-emails\}

Red Cab sends one email for each money fact that a tourist or an Owner must know.

| Email | Who receives it | When |
| --- | --- | --- |
| Refund made | Tourist | A refund of a booking succeeds. |
| Payment returned | Tourist | A returned payment succeeds, and no booking exists. |
| Setup finished | Owners | The Stripe account is verified and a card is on file, the first time. |
| Monthly bill paid | Owners | Stripe collects the invoice. |
| Card failed | Owners | The first warning day of the grace. |
| Bill reminder | Owners | A warning day between the first and the last. |
| Last warning | Owners | The last warning day. |
| Listings hidden | Owners | An unpaid bill hides the listings. |
| Listings back | Owners | The unpaid bill no longer hides the listings. |

- A statement with one warning day sends "Last warning" only.
- A lost bank dispute sends no email.
- A refund that fails after its email sends no second email.
- The two listing emails are about the unpaid bill only, and not about the setup gate of [D10](#provider-setup-gate).
- A job looks for a change of the unpaid bill hide every 15 minutes.
  - The listing test of [D17](#unpaid-bill-grace-rules) still decides what a tourist sees.
- A grace extension sends no new warning.
  - The email "Listings hidden" still goes out at the new end of the grace.
- A warning email shows the end of the grace in one time zone, and it names the zone.
  - The zone is a setting of Red Cab, because a provider company has no time zone.
- A bill email links to the Stripe invoice page.
  - The Owner can pay or confirm the card charge there.
- The team receives no email about a failed bill, and it reads the bill list.
- A member of the provider company with the role Staff receives none of these emails.
- Each email is sent at most once.
  - No timer tries again to queue a lost email.

### Why \{#money-emails-why\}

- A tourist who paid and got no booking must hear that the money goes back.
- The bank of the tourist already handles a dispute.
- No write happens when the grace time passes, so a job must look for the change.
- A team admin who extends a grace already talks to that provider company.
- An email that arrives twice is worse for trust than a rare lost email that the portal still shows.

### What changes with it \{#money-emails-changes\}

- Payments publishes new domain events for a refund, a paid bill, a finished setup and a changed hide.
- The billing account keeps the time of the setup email and of the hidden email.
- The warning job of [D17](#unpaid-bill-grace-rules) runs after the email code ships.
- The spec [api-365](/docs/60-69-initiatives/61-2026/implementation-specs/not/api-365-booking-and-bill-emails/) gives the texts and the files.

### Options we did not choose \{#money-emails-options\}

| Option | Why not chosen |
| --- | --- |
| Each write path publishes the hide change, and a job covers only the expiries | More places can miss the change. |
| A new "grace extended" email | The team already talks to the provider company. |
| The last warning goes out again before a new grace end | It changes the warning rule of D17. |
| The email shows the grace end in UTC | A provider cannot read it easily. |
| An email to the team for each failed bill | The team bill list shows it. |
| An email for a lost dispute | The tourist started the dispute with their bank. |

## D19 — What a provider company reads and does about money (2026-12-08) \{#provider-money-reads\}

The provider portal shows the money state to Owner and Staff, and only an Owner changes it ([D10](#provider-setup-gate)).

- Owner and Staff read the Stripe account state of their company.
- Owner and Staff read the current commission rate.
  - Each bill line still uses the rate copied at checkout ([D4](#commission-base)).
- Staff receive no address of the Stripe invoice page.
  - Staff read each bill and each bill line in the provider portal.
- An Owner pays a failed bill on the Stripe invoice page.
  - Red Cab gives the provider no action that charges the card again.
- The return addresses of the Stripe onboarding follow [D15](#payment-return-url).
- The Connect OAuth return page is `/providers/payments/stripe/connected`.

### Why \{#provider-money-reads-why\}

- The setup checklist of D10 needs the Stripe state.
- An Owner should know the rate before the Owner saves a card.
- The Stripe invoice page lets anyone with the address pay the bill.
  - A payment is a payment setting, and only an Owner handles those.
- A saved card does not charge a failed bill at once.
  - So the Owner needs a direct way to pay.
- A foreign return address would send an Owner from a Stripe page to another site.
- The provider portal of the website starts with `/providers`.

### What changes with it \{#provider-money-reads-changes\}

- A new route returns the Stripe account state.
- The billing account response holds the current rate.
- The statement responses hold `invoice_url: null` for Staff.
- The validator of the Stripe onboarding checks the origin of both addresses.
- Each Stripe environment lists the new return address in its Connect OAuth settings.
- The specs [api-382](/docs/60-69-initiatives/61-2026/implementation-specs/pay/api-382-provider-money-reads/) and [web-227](/docs/60-69-initiatives/61-2026/implementation-specs/pay/web-227-provider-money-pages/) give the files.

### Options we did not choose \{#provider-money-reads-options\}

| Option | Why not chosen |
| --- | --- |
| Staff get the Stripe invoice address | Staff could pay the bill, and the page may show payment details. |
| An Owner action that retries the charge | Stripe already gives a page to pay, and [D17](#unpaid-bill-grace-rules) gives the retry to the team. |
| The rate only on the bill lines | A new provider company sees no rate before its first bill. |

## D20 — Red Cab returns a payment that cannot become a booking (2026-12-11) \{#return-payment-without-booking\}

Red Cab returns the full payment at once when it cannot make a booking from it.

- One example is a payment that arrives after the held tour time ended.
- The money comes back from the Stripe account of the provider company.
- The tourist gets the email "Payment returned" ([D18](#money-emails)).
- This is the one exception to [D5 — The provider owns the cancellation policy](#cancellation-policy-owner).
- [D22](#late-and-double-payment) says when Red Cab ends the page and how it finds a payment with no charge.

### Why \{#return-payment-without-booking-why\}

- The tourist paid and has no tour, so no cancellation policy applies.
- A wait for the provider company would leave the tourist with no money and no booking.

### Options we did not choose \{#return-payment-without-booking-options\}

| Option | Why not chosen |
| --- | --- |
| The provider company decides the refund | No booking exists, so the provider company has nothing to decide. |

## D21 — A payment retry sends the same Stripe parameters (2026-12-18) \{#payment-retry-same-parameters\}

A repeated payment start for one checkout session sends Stripe the same parameters, so Stripe returns the first payment page.

- The idempotency key stays `payment:<checkout session uuid>` for the whole checkout session.
- The payment page ends at `Bookings::CheckoutSession.expires_at` plus 33 minutes.
  - The manager `Payments::Charges::TouristsCreateManager` works out this time and passes it to the adapter.
  - The adapter does not read the clock.
- After Stripe answers, the manager reads the payment page again.
  - A repeat returns the first answer, and that answer says the page is open.
  - A page that is paid or ended gives `payment_in_progress` or `payment_session_expired`, and nobody gets its address.
- Stripe refuses a key that comes back with other parameters.
  - The adapter gives the reason `parameters_changed`.
  - The answer is a 500 error, the system makes no second payment page, and Sentry gets the error.
- Stripe answers a key that another call still uses with the code `idempotency_key_in_use` and the status 409.
  - The Stripe library raises `Stripe::APIError` for this answer.
  - The adapter gives the reason `payment_preparing` ([D14](#payment-error-codes)).
- The Stripe client waits 3 seconds to connect and 10 seconds to read.
  - It tries a failed call 1 more time.
  - A payment start makes 2 Stripe calls, so the worst case is 53 seconds.
  - The gateway in front of the API waits 60 seconds.
- Replaces two rules of the spec `api-357-direct-charge` (decisions 10 and 15).
  - A repeated call reads the open page and never calls `initiate_payment` again.
  - A stable `expires_at` is not allowed.

### Why \{#payment-retry-same-parameters-why\}

- Stripe can make the payment page while Red Cab saves no charge.
  - This happens when the answer is lost or the server stops.
- The old retry sent a new `expires_at` with the same key, so Stripe refused it.
- The tourist then got `payment_preparing` on every retry until the hold ended, because nothing was working and nothing could finish.
- The sandbox showed three facts on 2026-12-18.
  - The same key with another `expires_at` gives the error type `idempotency_error`.
  - The same key with the same parameters gives the same session id, address and `expires_at`.
  - Two calls at the same moment give one `idempotency_key_in_use` error.

### What changes with it \{#payment-retry-same-parameters-changes\}

- The adapter contract `initiate_payment` takes `expires_at:`.
- `FakeProvider` refuses a repeated key with other parameters, as Stripe does.
- The payment page stays open until 33 minutes after the hold ends.
  - [D22](#late-and-double-payment) closes it at the hold end.
- If the address of the web changes during a deploy, `return_url` changes.
  - The retry then gives a 500 error until Stripe ends the key, after 24 hours.
- A payment page that Stripe made and Red Cab did not save is still possible.
  - A paid page with no charge needs the handler of [D22](#late-and-double-payment).

### Options we did not choose \{#payment-retry-same-parameters-options\}

| Option | Why not chosen |
| --- | --- |
| A new key when the key does not match | Each retry can leave a payment page that Red Cab does not track, and a payment on it has no charge. |
| Save the charge before the Stripe call | It needs a new charge state and a migration. It stays a possible follow-up. |
| Search Stripe for the old page | Stripe cannot filter Checkout Sessions by `client_reference_id`. |
| Tell the tourist to wait | Nothing is working, so a wait cannot help. |

## D22 — A payment page ends with its hold, and a late or double payment goes back (2026-12-18) \{#late-and-double-payment\}

Red Cab ends a payment page with its hold and returns each late, double or unmatched payment in full.

- Red Cab ends the Stripe payment page at the hold end with the Stripe call that expires a Checkout Session.
  - Stripe then sends the event `checkout.session.expired`, and Red Cab already handles it.
- A late payment cannot become a booking.
  - A payment is late when the tourist paid after the hold ended.
  - Red Cab uses the time that Stripe gives for the payment, not the time when Red Cab processes the event.
  - A tourist who paid while the hold was still held is not late.
  - This is true even when Red Cab processes the event after the hold ended.
  - Red Cab returns a late payment in full at once, as [D20](#return-payment-without-booking) says.
  - Red Cab does not accept a late payment, even when the slot is free.
- A second payment for one checkout session keeps the first payment.
  - Red Cab returns each extra payment in full at once.
- Red Cab returns every unmatched payment in full.
  - An unmatched payment is a Red Cab payment that has no `Payments::Charge`.
  - Red Cab never accepts an unmatched payment, even when the hold is still live.
- A payment is a Red Cab payment only with proof.
  - Red Cab writes the checkout session uuid into the metadata of each Checkout Session and PaymentIntent that it creates.
  - The signed Stripe event names the checkout session uuid, and that uuid picks the checkout session.
  - The PaymentIntent must come from the Red Cab platform application of Stripe.
  - The connected account must be the Stripe account of the provider company.
  - The amount must match the checkout session, and the currency must be yen.
  - A PaymentIntent that holds a checkout session uuid must hold the same uuid.
  - An event with no uuid ends as an unused event and saves no case.
  - An event of a payment that is not in yen also ends as an unused event.
  - A payment that names a known session but fails a check is not returned.
  - Red Cab saves such a payment as a case in the state "needs review".
  - Red Cab sends one error report to the developers for that case.
  - A refund of that case in Stripe marks it returned.
  - That case sends no email, because the payer of the session may not have paid.
- Red Cab never returns a payment that has a booking.
- The tourist gets the email "Payment returned" for each return ([D18](#money-emails)).
  - The email goes to the payer of a known checkout session that passed the proof.
  - A payment with an unknown checkout session has no payer, so it sends no email.
  - The team list shows no name and no email of the tourist.
  - A case that failed the proof sends no email.
- A provider company may refund a payment in its Stripe dashboard before Red Cab does.
  - Red Cab adds up all refunds of the payment.
  - Each refund counts once in the total.
  - When the total equals the payment, the case is returned.
  - When the total is less than the payment, the case stays on the list for the team.
  - Two refunds of 600 yen and 400 yen on a payment of 1,000 yen return the case.
- Production does not start without the setting `PAYMENT_SUCCEEDED_REPLAY_FROM`.
  - The setting is an ISO 8601 time.
  - The setting holds the deploy time of this rule.
  - Without it, a failed `payment_succeeded` event stays failed, and nobody sees it.
- A case has one of five states: returning, returned, return failed, disputed and needs review.
  - A case is returned only when Stripe says that the refund succeeded.
  - A refund that still waits for Stripe keeps the case in the state "returning".
- An open dispute stops the return.
  - The case shows the state "disputed" until the dispute closes.
  - A dispute that does not end in a loss sends the case back to "returning".
  - A dispute that ends in a loss puts the case in "needs review", because the bank took the money.
- A case in "returning" that Stripe does not confirm for 3 days becomes "return failed".
  - The 3 days start again when a dispute ends.
  - A case in "disputed" has no time limit, because a dispute can last for weeks.
  - A case in "disputed" stays there while Stripe refuses the return for a dispute.
  - The case also leaves "disputed" when Stripe accepts a new call.
  - The 3 days start again after that call.
  - Red Cab sends one error report to the developers when a case becomes "return failed".
  - Red Cab checks the refund at Stripe before it fails a case that has a refund id.
  - Red Cab marks the case returned when Stripe says that the refund succeeded.
- One job retries every return that has not ended.
  - The job runs every 10 minutes.
  - It takes a case that nothing changed for 5 minutes.
  - It never sends a return again when the case already has a refund id.
- A case with no known checkout session stays in "needs review".
  - Red Cab cannot know the tourist, so it sends no email.
  - The team refunds such a payment in Stripe.
  - A full refund event then marks the case as returned.
- Red Cab never ends the checkout session of an unmatched payment.
  - A payment of the same session can still arrive on time.
  - The hold ends by itself.
- A return goes to the Stripe account that took the payment.
  - Red Cab saves that account on the charge when the payment succeeds.
  - A later change of the merchant account of the provider company does not change it.
- The team portal lists every return with its state.
  - It lists late, double and unmatched payments.
  - It also lists the returns that [D20](#return-payment-without-booking) makes when the pickup place check fails.
- Red Cab returns the money by itself, and the team does not start the return.
- Red Cab builds `StripeProvider#refund` first, because each rule above needs it.

### Why \{#late-and-double-payment-why\}

- Stripe keeps a payment page open for at least 30 minutes, and the hold lasts 15 minutes.
  - A tourist can pay for a slot that went back on sale.
- Example: Aiko pays at 10:20 for a hold that ended at 10:15, and Ken booked the last seat at 10:16.
  - Aiko has paid and has no tour.
- A tourist can pay twice, for example from two browser tabs.
- Today a payment with no matching `Payments::Charge` makes the provider event fail.
  - The money stays on the account of the provider company, with no record and no return.
- The proof protects the platform from a return of a payment that Red Cab did not make.
  - The Stripe account of a provider company may take other payments.
- The time of the payment decides "late", because a replay of an event can run long after the payment.

### What changes with it \{#late-and-double-payment-changes\}

- The work comes in three pull requests.
  - Pull request 2a builds `StripeProvider#refund` and the return of a late payment that has a saved charge.
  - Pull request 2a needs no migration.
  - Pull request 2b adds the table for return cases, the unmatched payment and the team list.
  - Pull request 3 ends the page at the hold end.
- Every return of one payment uses one Stripe idempotency key: `return:<PaymentIntent id>`.
  - A payment event with no PaymentIntent id fails, and nobody returns that payment.
  - Every parameter of the call is stable, so a repeat gets the same refund.
  - Stripe ends a key after 24 hours.
  - So Red Cab looks for an existing refund of the PaymentIntent before it calls Stripe.
- A replay of `payment_succeeded` must run the return.
  - The replay sweep replays only events that Red Cab created after the deploy of pull request 2a.
  - Production has no older failed event, so the team list does not show failed events.
- The provider refund events and the dispute events of a payment with no booking must not fail.
- Stripe keeps its fee when Red Cab returns a payment.
  - A sandbox check in Japan on 2026-12-20 showed this.
  - The return gave back 1,000 yen with a fee of 0.
  - Stripe kept the fee of the first charge (40 yen).
  - The Stripe account of the provider company pays that fee.
  - Red Cab pays no part of it.

### Options we did not choose \{#late-and-double-payment-options\}

| Option | Why not chosen |
| --- | --- |
| Keep the page open and return the late payment | The tourist sees a charge and a return, and support has more work. |
| Hold the slot while a page is open | The slot stays blocked for up to 30 minutes, and the provider loses sales. |
| Accept a late payment when the slot is free | The rule for a free slot is not defined, and a provider may get a booking it did not expect. |
| Accept an unmatched payment when the hold is live | It needs a second way to make a booking, and the amount cannot be trusted without a charge. |
| The team reviews each double payment before the return | Most double payments need no decision, and a wait leaves the tourist with no money. |
| The time of processing decides "late" | A replay can run after the hold ended, and a tourist who paid on time would get a return. |

## D23 — A provider company cancels with a full refund (2026-12-25) \{#provider-cancellation\}

A provider company that cannot deliver a booking refunds it in full, with one action in the provider portal.

- An owner of the provider company starts the action, and Red Cab sends that instruction to Stripe.
- The provider terms make the full refund a duty of the provider company.
- Red Cab never refunds a confirmed booking by its own decision.
- The feature page [Cancellation by the provider company](../33-bookings/provider-cancellation.md) holds the rules.
- Changes: [D5](#cancellation-policy-owner), where the provider company runs every refund in its own Stripe dashboard.

### Why \{#provider-cancellation-why\}

- A tourist whose tour cannot happen must get the money back.
- The draft Terms of the owner promise a full refund in these cases.
- One action cancels and refunds, so the provider company forgets no step.

### What changes with it \{#provider-cancellation-changes\}

- The provider portal gets its first action that moves money.
- A lawyer must confirm that this action needs no travel agency registration.

### Options we did not choose \{#provider-cancellation-options\}

| Option | Why not chosen |
| --- | --- |
| Keep only the Stripe dashboard | The provider company gets no clear action, and the tourist gets no reason. |
| Red Cab refunds when the provider company does not | Red Cab would decide refunds. |

## D24 — Red Cab cancels the card hold of a payment that cannot become a request (2026-12-27) \{#cancel-hold-without-request\}

A held payment that cannot become a booking request has its card hold cancelled, so the tourist pays nothing.

- It covers four kinds of payment.
  - A late payment.
  - A second payment of one checkout session.
  - A payment with no `Payments::Charge`.
  - A payment of a tourist who is over the limit of open requests.
- Red Cab saves a return case for each one.
  - The case remembers that the money was only held.
  - The new kind `over_limit` names the fourth payment.
- Red Cab reads the payment at Stripe before it acts.
  - A held payment has its hold cancelled.
  - A payment that was taken in full since is refunded in full.
  - A payment that was only partly taken goes to the team.
- Red Cab tries to cancel a hold until the card hold ends.
  - A case that is still open then becomes "return failed", and the team checks it.
- A payment made on time, but processed after its vehicle was freed, also has its hold cancelled.
  - This differs from [D22](#late-and-double-payment), which does not call such a payment late.
  - No request can wait without its vehicle.
- A cancelled hold sends no email "Payment returned", because no money moved.
- A provider company cannot connect another Stripe account while money waits on the old one.
  - Money waits while a card hold has not ended.
  - Money also waits while a tourist can still pay on the payment page.
  - Money also waits while a return on that account has not ended.
  - The same account can always connect again.
  - Another account can connect when the company already removed the access of Red Cab.
  - A rejected Stripe account does not count as removed access.
- This changes [D20](#return-payment-without-booking) and [D22](#late-and-double-payment) for held money only.

### Why \{#cancel-hold-without-request-why\}

- A refund needs money that was taken, and a held payment has none.
- Without this rule the money stays held on the card for 7 days or more.
- Red Cab needs its access to an account to take or cancel the money held there.

### What changes with it \{#cancel-hold-without-request-changes\}

- The tourist gets an email about a payment that made no request ([Bookings D8](../33-bookings/bookings-decisions.md#booking-request-emails)).
- The table `payments_return_cases` gets the column `is_card_hold`.
- One job already retries every open return case, and it retries a failed cancellation too.
- A cancelled hold makes no `Payments::Refund` row.
- The team list shows the kind `over_limit`.

### Options we did not choose \{#cancel-hold-without-request-options\}

| Option | Why not chosen |
| --- | --- |
| Let the card hold end by itself | The tourist cannot use that money for 7 days or more. |
| Take the money and refund it | The provider company pays the Stripe fee, and the tourist sees a charge. |
| Allow the account change and lose the held money | A provider company could not accept the requests that wait. |

## D25 — Red Cab follows money that is taken or released in Stripe (2026-12-27) \{#follow-stripe-dashboard\}

Stripe tells Red Cab when held money is taken or released, and Red Cab updates the request.

| State when the money is taken | Result |
| --- | --- |
| A request waits, and every check passes | The request is accepted, and a booking is made. |
| A request waits, but a check fails | The money goes back in full. |
| A request waits, and the tour starts in less than 12 hours | The money goes back in full. |
| A request ended | The money goes back in full. |
| A request is being accepted | The acceptance that runs finishes it. |
| No request is made yet | The money goes back in full. |
| A return case waits to cancel the hold, or waits for the team | The money goes back in full. |
| Only a part of the money is taken | The team decides. |

| State when the hold is cancelled | Result |
| --- | --- |
| A request waits | The request is declined, or expired when the hold or the deadline ran out. |
| A request is being accepted | The acceptance that runs ends it. |
| A request ended | The release is recorded, and the vehicle is free. |
| No request is made yet | The payment is released, and the vehicle is free. |
| A return case is open | The case is closed with no email. |

A late event follows these two rules.

- Money taken before the deadline, but handled after the request expired, goes back.
  - The tourist was already told that the request ended.
- A hold cancelled before the deadline, but handled after it, gives an expired request and not a declined one.
  - The tourist pays nothing in both cases.

Red Cab does not depend on one event.

- A failed event of this kind is run again.
- A release that finds the money taken returns it, also when no event arrived.

### Why \{#follow-stripe-dashboard-why\}

- The provider company has the full Stripe dashboard, so it can act there.
- Without this rule, Red Cab shows a waiting request for money that already moved.
- A company that was not told about a request cannot accept it.

### What changes with it \{#follow-stripe-dashboard-changes\}

- The Stripe webhook for connected accounts must send two more events.
  - `payment_intent.succeeded`
  - `payment_intent.canceled`
- Red Cab also gets these events for its own captures and cancellations, and they change nothing.
- The account check of these events uses the account that holds the money.
- This changes [D22](#late-and-double-payment) for held money only.

### Options we did not choose \{#follow-stripe-dashboard-options\}

| Option | Why not chosen |
| --- | --- |
| Refund all money that is taken in the dashboard | The provider company showed that it accepts the request. |
| Make a booking from money taken before the request exists | The provider company never saw the request. |

## D26 — The team gets an email when a refund of an ended booking fails (2026-12-30) \{#failed-refund-alert\}

Red Cab emails its support address when a failed refund leaves an ended booking without its money back.

The system sends the email only when all of these are true.

- A refund of a booking fails.
- At that time the booking has `bookings_orders.status: "completed"`, `"cancelled"` or `"refunded"`.
- The other refunds of the charge do not return the full amount.

The email holds these facts.

| Fact | Note |
| --- | --- |
| Booking number | It names the booking. |
| Provider company | The team writes to it. |
| Failed amount | It is the amount of the one failed refund. |
| Link | It opens the support page of the booking in the team portal. |

A refund that waited in Stripe and then failed has no `payments_refunds` row.

- It gets the same email, with the amount from the Stripe event.

A success and a failure of one refund can have the same second.

- The failure wins, so the refund counts as failed.

The email follows these rules.

- It is in English.
- It holds no name and no contact of the tourist.
- One failed refund gives one email.
- The system sends no email about the failure to the tourist or to the provider company.

### Why \{#failed-refund-alert-why\}

- The booking has ended, so the tourist expects the money back.
- A failed refund returns no money, and nothing else tells the team.
- A person must agree with the provider company how the tourist gets the money.

### What changes with it \{#failed-refund-alert-changes\}

- The list of support emails gets one more email, `refund_failed_alert`.
- The team needs the setting `support_email` in each environment.

### Options we did not choose \{#failed-refund-alert-options\}

| Option | Why not chosen |
| --- | --- |
| A case list in the team portal | It is more work, and the number of failed refunds is not known. |
| An email to the tourist | The team does not yet know how the money goes back. |
| Alert for every failed refund | A booking that goes on still has its tour. |

### Known limits \{#failed-refund-alert-limits\}

- A part refund can fail while the booking goes on.
  - No email goes out, also when the tour is completed later.
- If the system cannot queue the email, it reports the error and does not try again.
- A failure can be handled while its success is still being saved.
  - That failure finds no refund row, and Red Cab keeps the refund as succeeded.

## D27 — An email is sent again only when the mail service did not take it (2026-12-31) \{#email-retry-rule\}

Red Cab tries an email again only when it is sure that the mail service did not take it.

| What happened | Result |
| --- | --- |
| No connection to the mail service | Red Cab tries again. |
| The mail service refuses for a short time | Red Cab tries again. |
| The answer of the mail service is lost or too slow | The email is `failed`, and the team gets a report. |
| The mail service refuses for good, or the email cannot be built | The email is `failed`, and the team gets a report. |

The retries follow these rules.

- A job runs at most 6 times, over about 20 minutes.
- After the last run, the email is `failed`, and the team gets a report.

This keeps the rule of [D18](#money-emails) that each email is sent at most once.

### Why \{#email-retry-rule-why\}

- One failed send lost the email before this rule.
- A second copy of an email is worse for trust than a rare lost email.
- A late email can be wrong, for example with an expired link or a request that ended.

### What changes with it \{#email-retry-rule-changes\}

- The rule covers every email, not only the emails about money.
- It answers the open retry rule of the authentication email spec.

### Options we did not choose \{#email-retry-rule-options\}

| Option | Why not chosen |
| --- | --- |
| Try again after every error | One accepted email can go out many times. |
| Try again for more than a day | A late email can be wrong, and the team hears of a fault too late. |
| A "send before" time for each kind of email | It is more rules to keep, and the short retry covers most cases. |

### Known limits \{#email-retry-rule-limits\}

- A daily send limit of the mail service can end emails as `failed`.
- A worker that stops during a send can send that email a second time.

## Open questions \{#open-forks\}

These items are proposed, not agreed, and no page may treat them as rules.

The first questions are on the [front door](./index.md#first-questions).

| Question | Proposed default | Blocks |
| --- | --- | --- |
| Does a lawyer confirm in writing that a separate monthly commission bill is allowed? | Yes. The owner reports spoken advice, and the lawyer must confirm it in writing. | Launch |
| May Red Cab take an application fee from the booking payment? | No. The lawyer has not confirmed it. | Nothing now |
| Does a lawyer confirm that this model needs no Travel Agency Act registration and no 資金移動業 registration? | Yes. This is the owner understanding, and a lawyer must confirm it. | Launch |
| Can Stripe take the monthly bill from the provider Stripe balance? | Not at launch. A normal invoice with a card on file works, and it is tested. | Bill paid from the balance |
| What is the commission rate? | The owner sets it. | The monthly bill job |
| What are the starting values of the unpaid bill settings? | Warn at day 1, 7 and 12, and hide the listings at day 14. Stripe retries for about 14 days, so this fits. The owner decides, and the team changes them in the team portal. | Launch |
| What must the team do when a bill is paid outside Stripe, or by a customer balance? | Nobody marks a Red Cab invoice paid in the Stripe dashboard. If it happens, the team uses "show listings again" every 7 days. | Launch |
| Does Red Cab have a registered number for qualified invoices? | Ask the owner. | The monthly invoice |
| Does passing messages between a tourist and a provider count as brokerage? | No. A lawyer must confirm it. | Support rule |
| Does the owner confirm D1 to D13? | Pending. | Launch |
| Does a lost dispute count like a refund of the lost amount in the commission base? | Yes. The code does this, up to the amount not yet refunded. | Build |
| Does the commission include consumption tax, and does the invoice carry the registered number for qualified invoices? | Ask the owner and a tax adviser. | Launch |
| Which month holds a booking that completes near midnight? | The month of its completion time in its own Service Timezone. | Build |
| Does Red Cab carry a bill under ¥50 to the next statement itself? | Yes. Stripe charges ¥50 and more, and it keeps a smaller amount as customer balance. | Build |
| Who holds the live Stripe account of Red Cab? | The owner decides. | Launch |
| What does a provider cancellation look like for the tourist? | Not designed. The provider refunds in Stripe and the booking shows cancelled. | Launch |
| Which Latin statement name does a provider use, and does onboarding ask for it? | Yes, ask at onboarding. The default is only the letter `M`. | Build |
| Does Stripe bill the Climate contribution that the hosted page shows, and can the platform turn it off for a provider? | Ask Stripe. | Launch |
| Who turns on the payouts of a provider? | The provider, in its Stripe dashboard. Payouts are manual and off at first, and funds arrive after about 4 days. | Launch |
| What does an Owner do when the Stripe invoice address has expired? | Ask Red Cab support, and the team uses "retry the charge". Stripe ends the address some days after the invoice. | Launch |
| Who takes the loss of a negative balance on an account that the provider connects with OAuth? | Ask Stripe. The sandbox account shows no `losses` setting. | Launch |
| Does the live Stripe platform need OAuth switched on in its dashboard? | Yes. The owner decides it, because the owner holds the live account. | Launch |
| Which time zone do the provider emails use? | `Asia/Tokyo`, as a setting. | Nothing now |
| Does a tourist need an email when a refund fails after the refund email? | No. It is a known limit. | Nothing now |
| Does the paid bill email need tax lines? | No. It shows the amount only, and it is not a tax invoice. Ask the owner and a tax adviser. | Launch |
| Must pull request 3, which ends the payment page at the hold end, come before launch? | No. One checkout session has one payment page ([D21](#payment-retry-same-parameters)). The page stays open 33 minutes after the hold ends. A payment in that time is late, and Red Cab returns it in full. | Nothing now |
| Does a person review a double payment above an amount before the return? | No. The return is automatic at every amount, and the owner may set a limit later. | Pull request 2a |
| Which channel alerts the team about an unmatched payment? | The team list. Sentry gets a report only for a failed proof, a failed return and a failed refund. The owner decides if a person also gets an email. | Pull request 2b |
| Does Stripe save a 5xx answer for an idempotency key and repeat it? | Unknown, and the sandbox cannot cause a 5xx. If it does, a retry after a Stripe fault gives the same error until the hold ends. | Nothing now |
