---
title: Cancellation requests
sidebar_label: Cancellation requests
sidebar_position: 3
description: A tourist asks the provider company to cancel a booking, and the provider company decides the refund.
doc_type: feature-design
context: bookings
last_reviewed: 2026-12-12
---

A tourist asks the provider company to cancel a booking, and the provider company decides the refund.

**Status: Live for the tourist.** The pages of the provider company are planned.

## Words used in this doc

| Word | Meaning |
| --- | --- |
| Tourist | A person who books a tour. |
| Provider company | The company that sells the tour and takes the money. |
| Booking | A tour that the tourist has paid for. |
| Cancellation request | A message from the tourist that asks to cancel and get money back. |
| Red Cab support | The Red Cab team that passes messages between the two sides. |

## Problem

A tourist whose plans change has no way to ask for a cancellation.

- The cancel button is turned off today.
- The goal is one clear action for the tourist, with a record that both sides can see.

### Worked example: Hana's flight changes

1. Hana pays ¥20,000 for a tour on 20 December.
2. On 12 December her flight changes, so she cannot join.
3. She opens her booking and finds the cancel button.
4. The button is turned off and says "Coming soon".

## Context

- The provider company is the seller, so only it can refund the money.
- Each provider company sets its own cancellation policy.
- Red Cab shows that policy to the tourist before payment.

## User stories

- US-1: As a tourist, I want to ask for a cancellation, so the provider company knows I cannot come.
- US-2: As a tourist, I want to see the result of my request, so I know about my money.
- US-3: As a provider owner, I want to read the reason, so I can decide the refund.

## Rules

| Rule | Applies to | Example |
| --- | --- | --- |
| A tourist can ask only for a confirmed booking, before the tour starts. | US-1 | Hana cannot ask on the day after her tour. |
| A tourist can ask one time for each booking. | US-1 | Hana cannot send a second request. |
| A tourist cannot change or take back a request. | US-1 | Hana's plans change again, so she writes to Red Cab support. |
| A message is optional, with up to 500 characters. | US-3 | "My flight changed" |
| The provider company cannot reply to the message. | US-3 | A reply goes through Red Cab support. |
| The tourist and the provider owner each get an email about the request. | always | The email does not include Hana's message. |

### Money

| Rule | Applies to | Example |
| --- | --- | --- |
| The provider company decides the refund and sends it from its own Stripe account. | always | It returns ¥20,000, ¥10,000 or nothing. |
| Red Cab never calculates, holds or sends a refund. | always | Red Cab support cannot refund Hana. |
| The tourist sees the cancellation policy and no refund amount before sending. | US-1 | Red Cab does not promise Hana ¥20,000. |
| A full refund before the tour cancels the booking and frees the time. | US-2 | Another tourist can book Hana's time. |
| A part refund keeps the booking. | US-2 | After ¥10,000 comes back, Hana's booking stays confirmed. |
| The tourist gets an email for each refund. | US-2 | Hana gets an email about the ¥10,000. |

## Direction

The tourist sends a request from the booking, and the provider company answers with a refund.

- The tourist sees a button "Request cancellation" on a confirmed booking.
- The tourist reads the policy, adds a message and sends it.
- The provider company sees the request on the booking.
- The booking shows the tourist what happened.

### Worked example: Hana, after the change

1. On 12 December Hana opens her booking and selects "Request cancellation".
2. She reads the policy, writes "My flight changed" and sends it.
3. Her booking shows "Sent to the provider" and the date.
4. The provider company reads the request and returns ¥20,000.
5. Her booking shows as cancelled, and she gets an email about the refund.

### What the tourist sees

| Situation | The booking shows |
| --- | --- |
| The request is sent | "Sent to the provider" and the date |
| All the money came back | A cancelled booking and the refund |
| Part of the money came back | A confirmed booking and the refund amount |
| No answer after 3 days | An offer to write to Red Cab support |

## Rejected options

| Option | Why it lost |
| --- | --- |
| No button, so the tourist only contacts support | The tourist gets no record and no status. |
| The provider company approves or declines in Red Cab | The provider company already decides when it refunds in Stripe. |
| Red Cab calculates the refund | Red Cab would look like a party to the contract. |

## Out of scope

- A cancellation that the provider company starts.
- An automatic refund.

## Open questions

| Question | Who answers | Status |
| --- | --- | --- |
| Does the business owner confirm the request flow? | Business owner | Open |

## Related decisions

- [Bookings D1 — A tourist asks to cancel with a request](./bookings-decisions.md#cancellation-request)
- [Bookings D3 — A request closes with the booking status](./bookings-decisions.md#cancellation-request-closing)
- [Bookings D6 — A full refund cancels the booking](./bookings-decisions.md#full-refund-cancels)
- [Payments D5 — The provider company owns the cancellation policy](../34-payments/payments-decisions.md#cancellation-policy-owner)
