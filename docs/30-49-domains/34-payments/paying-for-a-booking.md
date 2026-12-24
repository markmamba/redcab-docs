---
title: Paying for a booking
sidebar_label: Paying for a booking
sidebar_position: 3
description: A tourist sees who sells the tour, then pays that provider company on a Stripe page.
doc_type: feature-design
context: payments
last_reviewed: 2026-12-24
---

A tourist sees who sells the tour, then pays that provider company on a Stripe page.

**Status: Live, except the Terms of Use step.**

- Checkout cannot finish until the Terms of Use step is built.

- The Terms of Use step is planned in [red-cab-web #180](https://github.com/markmamba/red-cab-web/issues/180).

## Words used in this doc

| Word | Meaning |
| --- | --- |
| Tourist | A person who books a tour. |
| Provider company | The company that sells the tour and takes the money. |
| Stripe | The outside company that handles card payments. |
| Held time | The tour time that Red Cab keeps for one tourist while they pay. |

## Problem

A tourist pays without being told who sells the tour.

- The tourist may think that Red Cab is the seller and must refund the money.
- Japanese guidance asks a booking site to show that it is not a party to the contract.
- The goal is that every tourist knows the seller before paying.

### Worked example: Hana looks for the seller

1. Hana chooses a ¥20,000 tour from Taro Bus.
2. At checkout she reads the price and the cancellation policy.
3. No line says that Taro Bus sells the tour.
4. Later she asks Red Cab for her money back.

## Context

- The provider company is the seller and makes the contract with the tourist.
- The money goes straight to the provider company's Stripe account.
- Checkout has three steps: trip details, policy and payment.

## User stories

- US-1: As a tourist, I want to know who sells the tour, so I know who can refund me.
- US-2: As a tourist, I want a clear message when payment fails, so I know what to do.
- US-3: As a provider owner, I want the money in my own account, so I control refunds.

## Rules

| Rule | Applies to | Example |
| --- | --- | --- |
| Before paying, the tourist sees the legal name of the provider company. | US-1 | "Taro Bus sells this tour." |
| Before paying, the tourist reads that Red Cab is not a party to the contract. | US-1 | "Red Cab is not a party to this contract." |
| The tourist must accept the cancellation policy before paying. | US-1 | Hana ticks the box. |
| The tourist must accept the Terms of Use before paying. | US-1 | Hana ticks a second box. |
| The tourist can read the Terms of Use before accepting them. | US-1 | Hana opens the page `/terms` from the checkout step. |
| When the Terms of Use change before checkout starts, the tourist accepts the new text. | US-1 | Hana ticks the box again and keeps her trip details. |
| A checkout that already started keeps the terms that the tourist accepted. | US-1 | The text changes while Hana is paying, and she can still pay. |
| The tour time is held for 15 minutes. | US-2 | Hana starts at 09:00, so her time is held until 09:15. |
| A tourist never pays twice for one booking. | US-2 | Hana selects "Pay now" again and reads that she already paid. |
| A booking exists only after Stripe confirms the payment. | always | Hana closes the Stripe page without paying, so she has no booking. |

### Money

| Rule | Applies to | Example |
| --- | --- | --- |
| The tourist pays the price that the provider company sets, and Red Cab adds no fee. | US-1 | The tour costs ¥20,000, so Hana pays ¥20,000. |
| The money goes to the provider company, and Red Cab never holds it. | US-3 | ¥20,000 goes to Taro Bus. |
| Red Cab bills its commission to the provider company later, once a month. | US-3 | Hana sees no commission. |
| The tourist types the card on a Stripe page, and Red Cab never sees it. | always | Hana's card number stays with Stripe. |
| If a payment cannot become a booking, the money goes back at once. | US-2 | Hana pays after her held time ended, so she gets ¥20,000 back. |

## Direction

Checkout shows the seller before payment, and tells the tourist clearly how the payment ended.

- The policy step shows the provider company, the notice, the price and the policy.
- The policy step also asks the tourist to accept the Terms of Use.
- The page `/terms` shows the Terms of Use in English and Japanese, on one page.
  - The text is a marked draft until the final text exists.
- The tourist pays on the Stripe page and comes back to Red Cab.
- The page after payment says what happened and what to do next.

### Worked example: Hana, after the change

1. Hana reads that Taro Bus sells the tour, and that Red Cab is not a party.
2. She accepts the policy and pays ¥20,000 on the Stripe page.
3. She comes back to Red Cab and sees that her booking is confirmed.
4. She gets an email that names Taro Bus as the seller.

### What the tourist sees

| Situation | The page shows |
| --- | --- |
| Payment worked | The confirmed booking |
| The tourist left the Stripe page without paying | That no money was taken, and a button to try again while the time is held |
| The held time ended | That the time is no longer held, that Red Cab returns a payment if one was taken, and a button to choose again |
| The tourist already paid | "Do not pay again", and a link to the booking |
| The payment is still being checked, after 60 seconds or when the check fails | "Do not pay again", and a link to My bookings |
| The Stripe page has ended | A request to choose the tour time again |

## Rejected options

| Option | Why it lost |
| --- | --- |
| Red Cab takes the money and pays the provider company later | Red Cab would act like the seller. |
| Red Cab takes its commission out of the tourist's payment | A lawyer's spoken advice does not allow it. |
| Show the notice only on the terms page | A tourist may not read it before paying. |

## Out of scope

- Paying in parts.
- Payment without a card.

## Open questions

| Question | Who answers | Status |
| --- | --- | --- |
| What is the exact notice text in Japanese and English? | Lawyer | Open |
| Which name appears on the tourist's card statement? | Principal engineer | Open |
| What is the final text of the Terms of Use in Japanese and English? | Owner and lawyer | Open |

## Related decisions

- [Payments D1 — The provider company is the seller](./payments-decisions.md#provider-is-seller)
- [Payments D3 — Red Cab bills the commission each month](./payments-decisions.md#commission-monthly-bill)
- [Payments D8 — Red Cab is not a party to the contract](./payments-decisions.md#not-a-party-notice)
- [Payments D14 — Messages when payment cannot start](./payments-decisions.md#payment-error-codes)
- [Payments D20 — A payment without a booking goes back](./payments-decisions.md#return-payment-without-booking)
