---
title: Payments decisions
sidebar_label: Decisions
sidebar_position: 2
description: Current Payments rulings. Red Cab is a SaaS platform, the provider is the seller, and Red Cab bills a commission to the provider each month.
doc_type: domain-decisions
normative: true
status: current
context: payments
last_reviewed: 2026-11-28
---

## TL;DR \{#payments-decisions-tldr\}

- Red Cab is a SaaS platform, and the provider company is the seller.
- The tourist pays the provider through a Stripe direct charge, and Red Cab holds no tourist money.
- Red Cab bills the commission to the provider each month, outside the tourist payment.
- The provider sets the cancellation policy and runs the refunds.
- Each ruling has one section and one stable link.
- Open items are only in [Open questions](#open-forks).

## About this document

Rulings are recorded here once.

The principal developer approved D1 to D9 on 2026-11-28, and the owner and a lawyer still confirm them in writing.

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

### Options we did not choose \{#provider-is-seller-options\}

| Option | Why not chosen |
| --- | --- |
| Destination charge with `on_behalf_of` | Red Cab still holds the money for a short time. |
| Separate charges and transfers, the code today | Red Cab holds the money until the booking is complete, and Red Cab pays refunds and disputes. |

## D2 — Providers use Standard Stripe accounts (2026-11-28) \{#standard-connected-accounts\}

Each provider company connects a Standard Stripe account to Red Cab.

- A provider company that already uses Stripe connects the same account.
- The provider owns the Stripe contract and sees every payment and refund in the full Stripe dashboard.
- The value of `Payments::ProviderMerchantAccount.account_type` is `standard` for a provider company.

### Why \{#standard-connected-accounts-why\}

- The provider is the seller, so the provider must own the Stripe relationship.
- Stripe does not recommend direct charges with old Express and Custom accounts.
  - Source: [Stripe, charges](https://docs.stripe.com/connect/charges).
- The provider runs refunds in its own Stripe dashboard, and a Standard account has that dashboard.

### What changes with it \{#standard-connected-accounts-changes\}

- The enum `account_type` already has `express`, `standard` and `custom`.
  - Code uses only `standard`.
- The adapter method `initiate_merchant_onboarding` connects an existing Stripe account, and it does not create an Express account.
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
- The booking state `completed` that the provider sets decides if a booking counts.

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

## Open questions \{#open-forks\}

These items are proposed, not agreed, and no page may treat them as rules.

The first questions are on the [front door](./index.md#first-questions).

| Question | Proposed default | Blocks |
| --- | --- | --- |
| Does a lawyer confirm in writing that a separate monthly commission bill is allowed? | Yes. The owner reports spoken advice, and the lawyer must confirm it in writing. | Launch |
| May Red Cab take an application fee from the booking payment? | No. The lawyer has not confirmed it. | Nothing now |
| Does a lawyer confirm that this model needs no Travel Agency Act registration and no 資金移動業 registration? | Yes. This is the owner understanding, and a lawyer must confirm it. | Launch |
| Can a Japan platform use Standard accounts and direct charges for a Japan provider? | Yes. Ask Stripe. | D1 and D2 build |
| Who pays the Stripe card fee in a direct charge? | The provider. Stripe confirms. | Commission rate |
| Can Stripe bill a variable amount to a connected account, and take it from its balance? | Not at launch. Ask Stripe. | Bill paid from the balance |
| Which loss setting can a Japan platform use for a negative balance? | Stripe takes the loss. Ask Stripe. | D6 |
| What is the commission rate? | The owner sets it. | The monthly bill job |
| What happens when a provider does not pay the monthly bill? | The team contacts the provider, and then suspends the listings after a set number of days. The owner sets the days. | Launch |
| Does Red Cab have a registered number for qualified invoices? | Ask the owner. | The monthly invoice |
| Does passing messages between a tourist and a provider count as brokerage? | No. A lawyer must confirm it. | Support rule |
| Does the owner confirm D1 to D9? | Pending. | Launch |
