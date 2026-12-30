---
title: Cancellation by the provider company
sidebar_label: Provider cancellation
sidebar_position: 7
description: A provider company cancels a booking it cannot deliver, and the tourist gets all the money back.
doc_type: feature-design
context: bookings
last_reviewed: 2026-12-30
---

A provider company cancels a booking it cannot deliver, and the tourist gets all the money back.

**Status: Live.**

- The booking page of the provider portal has the action.
- The team gets an email when a confirmed refund later fails ([Payments D26](../34-payments/payments-decisions.md#failed-refund-alert)).
- Nobody has tried the action on the Stripe sandbox yet (markmamba/red-cab-api#409).

## Words used in this doc

| Word | Meaning |
| --- | --- |
| Tourist | A person who books a tour. |
| Provider company | The company that sells the tour and takes the money. |
| Booking | A tour that the provider company accepted and the tourist paid for. |
| Full refund | All the money of a booking goes back to the tourist. |
| Provider terms | The agreement that a provider company accepts to sell on Red Cab. |

## Problem

Before this feature, a tourist whose tour could not happen had no sure way to get the money back.

- The provider company had no button to cancel a booking.
- No rule said that the provider company must refund.
- The goal is that every tour that cannot happen ends with a full refund.

### Worked example: Hana and a broken bus

1. Hana paid ¥20,000 for a tour with Taro Bus.
2. The bus broke on the day before the tour.
3. Taro Bus had no button to cancel.
4. Hana waited until somebody refunded her in the Stripe dashboard.

## Context

- The provider company is the seller, and the money is on its Stripe account.
- Red Cab holds no tourist money.
- The draft Terms of the owner promise a full refund in these cases.
- A full refund already cancels the booking and frees the tour time.

## User stories

- US-1: As a tourist, I want all my money back when the tour cannot happen, so I lose nothing.
- US-2: As a provider owner, I want one action that cancels and refunds, so I forget no step.
- US-3: As a team admin, I want to know about a missing refund, so I can act on it.

## Rules

| Rule | Applies to | Example |
| --- | --- | --- |
| A provider company that cancels for any reason refunds in full. | US-1 | Taro Bus has no driver, so Hana gets ¥20,000. |
| A disaster or a road closure that stops the service gives a full refund. | US-1 | A typhoon closes the road, so Hana gets ¥20,000. |
| A driver who never arrives gives a full refund. | US-1 | Nobody comes to the pickup place, so Hana gets ¥20,000. |
| The provider terms make each full refund a duty of the provider company. | US-1 | Taro Bus accepted this duty before its first sale. |
| Only an owner of the provider company can cancel and refund. | US-2 | A staff member sees no button. |
| The owner can use the action on a confirmed booking and on a completed booking. | US-2 | The driver never arrived, and Taro Bus refunds two days later. |
| The provider company decides when a disaster stops the service. | US-2 | Red Cab declares no disaster. |
| The provider company picks a reason from a fixed list, and types no text. | US-2 | Taro Bus picks "Weather or disaster". |
| Red Cab support follows up a missing refund, and the team can suspend the company. | US-3 | Hana writes to support, and support writes to Taro Bus. |
| Red Cab never starts the refund of a confirmed booking by its own decision. | always | A team admin cannot refund for Taro Bus. |

### Money

| Rule | Applies to | Example |
| --- | --- | --- |
| The refund comes from the Stripe account of the provider company. | US-1 | ¥20,000 leaves the account of Taro Bus. |
| After an earlier part refund, the action refunds the rest. | US-2 | Taro Bus refunded ¥5,000, so the action refunds ¥15,000. |
| The booking changes only after Stripe confirms the refund. | US-1 | Stripe refuses, so the booking stays confirmed. |
| A confirmed booking then shows as cancelled, and a completed booking as refunded. | US-1 | Hana reads "Refunded" on a tour whose driver never came. |
| A refund after a sent bill reduces the next bill. | US-2 | Taro Bus paid commission on the tour, so the next bill is lower. |
| The provider company pays the card fee that Stripe keeps. | US-2 | Taro Bus pays the fee of the ¥20,000 charge. |
| Red Cab counts no commission for a fully refunded booking. | US-2 | The booking is not on the monthly bill. |

## Direction

The provider company cancels and refunds with one action, and it stays the one who decides.

- The booking page of the provider portal shows "Cancel and refund in full" to owners.
- The owner picks a reason and confirms, because the action cannot be undone.
- The reasons are "Vehicle or driver not available", "Weather or disaster" and "Other".
- The tourist gets an email with the refund amount and the reason.

### Worked example: Hana, after the change

1. The bus of Taro Bus breaks on the day before the tour.
2. The owner selects "Cancel and refund in full" and picks "Vehicle or driver not available".
3. Stripe confirms the refund of ¥20,000.
4. The booking shows as cancelled, and another tourist can book the time.
5. Hana gets an email with the amount and the reason.

### What the provider owner sees

| Situation | The page shows |
| --- | --- |
| The refund worked | The cancelled booking and the reason |
| The refund still waits for Stripe | That the refund is in progress |
| Stripe refused the refund | That no money moved, and what to do next |
| The bank of the tourist opened a dispute | That the dispute must close first |

## Rejected options

| Option | Why it lost |
| --- | --- |
| Keep only the Stripe dashboard | The provider company gets no clear action, and the tourist gets no reason. |
| Red Cab refunds when the provider company does not | Red Cab would decide refunds, which a platform that only sells software does not do. |
| A typed reason | Booking emails carry no typed text. |

## Out of scope

- A part refund from the Red Cab portal.
- A replacement service from another provider company.
- A change of the date or the time.
- A cancellation by the tourist.

## Open questions

| Question | Who answers | Status |
| --- | --- | --- |
| Is this action allowed for a platform that needs no travel agency registration? | Lawyer | Open |
| Who writes the provider terms? | Owner and lawyer | Open |

## Related decisions

- [Payments D23 — A provider company cancels with a full refund](../34-payments/payments-decisions.md#provider-cancellation)
- [Payments D5 — The provider owns the cancellation policy](../34-payments/payments-decisions.md#cancellation-policy-owner)
- [Bookings D6 — A full refund cancels the booking](./bookings-decisions.md#full-refund-cancels)
