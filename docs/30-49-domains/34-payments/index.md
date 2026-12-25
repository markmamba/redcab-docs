---
title: Payments domain
sidebar_label: Payments domain
sidebar_position: 1
description: Start here. Red Cab is a SaaS platform. The provider is the seller, and Red Cab bills a commission to the provider each month.
doc_type: domain-overview
normative: true
status: current
context: payments
last_reviewed: 2026-12-06
---

## TL;DR \{#payments-overview\}

- Red Cab is a SaaS platform, and the provider company is the seller.
- The tourist pays the provider through a Stripe direct charge, and Red Cab holds no tourist money.
- The provider sets the cancellation policy and runs the refunds in its own Stripe dashboard.
- Red Cab bills the commission to the provider each month, outside the tourist payment.
- A provider company needs Stripe and a card on file before its listings go live.
- An unpaid bill hides the listings after the grace days, and the team can override it.
- Red Cab emails the tourist about money that goes back, and the Owners about the setup and the bill.
- Every ruling is on [Payments decisions](./payments-decisions.md#payments-decisions-tldr), once.

## About this document

This page is the front door of the Payments domain.

It lists the words, the rule index and the first questions with their answers.

| Topic | Document |
| --- | --- |
| Precedence of documents | [Documentation system](../../00-09-meta/conventions/documentation-system.md#precedence) |
| Rulings | [Payments decisions](./payments-decisions.md#payments-decisions-tldr) |
| Neighbor domains | [Catalog domain](../31-catalog/index.md), [Bookings domain](../33-bookings/index.md), [IAM domain](../32-iam/index.md) |
| Column truth | Not yet linked. The DBML file for this domain gets linked when its model pages exist. |

Status: current.

The principal developer approved D1 to D13 on 2026-11-28.

The principal developer approved D14 and D15 on 2026-11-30, D16 and D17 on 2026-12-05, and D18 on 2026-12-06.

The owner and a lawyer must still confirm them in writing, and [Open questions](./payments-decisions.md#open-forks) lists each item.

---

## First questions \{#first-questions\}

Each question has its answer in a ruling.

| Question | Answer |
| --- | --- |
| How does a tourist pay, and when is the money taken? | The tourist pays the provider through a Stripe direct charge. See [D1 — The provider is the seller](./payments-decisions.md#provider-is-seller). |
| How does a provider company get paid, and when? | The money goes to the Stripe account of the provider at the payment. See [D2 — Providers use Standard Stripe accounts](./payments-decisions.md#standard-connected-accounts). |
| What does Red Cab earn on a booking, and who sets it? | Red Cab bills a commission each month, and the owner sets the rate. See [D3 — Red Cab bills the commission to the provider each month](./payments-decisions.md#commission-monthly-bill) and [D4 — The commission base](./payments-decisions.md#commission-base). |
| What happens to the money when a booking is cancelled? | The provider runs the refund. See [D5 — The provider owns the cancellation policy](./payments-decisions.md#cancellation-policy-owner). |
| Which payment provider do we use at launch? | Stripe, with Standard accounts. See [D2 — Providers use Standard Stripe accounts](./payments-decisions.md#standard-connected-accounts). |

## Words used in this doc \{#words\}

| Word | Meaning |
| --- | --- |
| Provider company | A tour or vehicle company that sells on Red Cab. It is the model `Providers::Company`. |
| Seller | The party that makes the contract with the tourist and receives the money. |
| Merchant of record | The party that is named on the card statement and answers for refunds and disputes. |
| Direct charge | A card payment that Stripe creates on the Stripe account of the provider company. |
| Standard account | A Stripe account that the provider owns, with the full Stripe dashboard. |
| Monthly bill | The Stripe invoice that Red Cab sends to a provider company each month for the commission. |
| Grace days | The days between a failed charge of the monthly bill and the hide of the listings. |
| Commission base | The booking amount of a completed booking, minus its refunds. |

## Rule index \{#rule-index\}

Each rule has one section in [Payments decisions](./payments-decisions.md#payments-decisions-tldr).

| Rule | Link |
| --- | --- |
| The provider is the seller | [provider-is-seller](./payments-decisions.md#provider-is-seller) |
| Providers use Standard Stripe accounts | [standard-connected-accounts](./payments-decisions.md#standard-connected-accounts) |
| Red Cab bills the commission to the provider each month | [commission-monthly-bill](./payments-decisions.md#commission-monthly-bill) |
| The commission base is the delivered booking minus refunds | [commission-base](./payments-decisions.md#commission-base) |
| The provider owns the cancellation policy | [cancellation-policy-owner](./payments-decisions.md#cancellation-policy-owner) |
| Stripe takes the loss of a negative balance, when Stripe allows it | [negative-balance-loss](./payments-decisions.md#negative-balance-loss) |
| A tour listing is a vehicle tour only | [vehicle-tour-scope](./payments-decisions.md#vehicle-tour-scope) |
| The booking page shows that Red Cab is not a party | [not-a-party-notice](./payments-decisions.md#not-a-party-notice) |
| Red Cab support passes messages only | [support-role](./payments-decisions.md#support-role) |
| A provider company needs Stripe and a card before listings go live | [provider-setup-gate](./payments-decisions.md#provider-setup-gate) |
| The monthly bill counts completed bookings | [monthly-bill-rules](./payments-decisions.md#monthly-bill-rules) |
| A bank dispute holds the commission of the booking | [dispute-holds-commission](./payments-decisions.md#dispute-holds-commission) |
| The unpaid bill settings and the team overrides | [unpaid-bill-and-overrides](./payments-decisions.md#unpaid-bill-and-overrides) |
| The payment start answers carry their own codes | [payment-error-codes](./payments-decisions.md#payment-error-codes) |
| A return address must be on the Red Cab website | [payment-return-url](./payments-decisions.md#payment-return-url) |
| A provider connects an existing Stripe account with Connect OAuth | [existing-account-oauth](./payments-decisions.md#existing-account-oauth) |
| The grace days start at the first failed charge, and the team overrides follow fixed rules | [unpaid-bill-grace-rules](./payments-decisions.md#unpaid-bill-grace-rules) |
| Red Cab sends emails about refunds, the provider setup and the bill | [money-emails](./payments-decisions.md#money-emails) |
| A payment retry sends the same Stripe parameters | [payment-retry-same-parameters](./payments-decisions.md#payment-retry-same-parameters) |
| A payment page ends with its hold, and a late or double payment goes back | [late-and-double-payment](./payments-decisions.md#late-and-double-payment) |
| A provider company cancels with a full refund | [provider-cancellation](./payments-decisions.md#provider-cancellation) |
