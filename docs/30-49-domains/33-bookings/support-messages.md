---
title: Support messages
sidebar_label: Support messages
sidebar_position: 4
description: A tourist and a provider company talk through Red Cab support, and never directly.
doc_type: feature-design
context: bookings
last_reviewed: 2026-12-12
---

A tourist and a provider company talk about a booking through Red Cab support, and never directly.

**Status: Live for the tourist.** The pages of the provider company are planned.

## Words used in this doc

| Word | Meaning |
| --- | --- |
| Tourist | A person who books a tour. |
| Provider company | The company that sells the tour and takes the money. |
| Booking | A tour that the tourist has paid for. |
| Red Cab support | The Red Cab team that passes messages between the two sides. |

## Problem

A tourist with a question about a booking has no way to ask it.

- Many tourists do not speak Japanese, and many provider companies do not speak English.
- The goal is that each side gets its answer, with a record on the booking.

### Worked example: Hana's suitcases

1. Hana books a tour and then learns that she has three large suitcases.
2. She wants to know if they fit in the car.
3. Her booking page has no way to ask.

## Context

- A direct message would let the two sides agree on a trip outside Red Cab.
- Red Cab is not a party to the contract, so support only passes messages.

## User stories

- US-1: As a tourist, I want to ask a question about my booking, so I get an answer I understand.
- US-2: As a provider owner, I want to answer through Red Cab, so I do not need the tourist's language.
- US-3: As Red Cab support, I want every message on the booking, so I can show what each side wrote.

## Rules

| Rule | Applies to | Example |
| --- | --- | --- |
| A tourist can write about any booking, also a cancelled or completed one. | US-1 | Hana asks about a lost bag after her tour. |
| A message is text only, with up to 2,000 characters and no files. | US-1 | Hana cannot attach a photo. |
| The tourist and the provider company never see each other's messages directly. | always | The provider company reads the copy that support sends. |
| Support passes each message on by hand and removes contact details first. | US-3 | Support removes Hana's phone number from the copy. |
| A saved message never changes. | US-3 | Hana sends a second message to correct the first. |
| Support can also write its own words to either side. | US-3 | Support asks Hana how large the suitcases are. |
| The receiver gets an email that says to open Red Cab. | US-1, US-2 | The email does not include the message. |
| Owners and staff of the provider company can read and write, unless the company is suspended. | US-2 | A staff member answers about the suitcases. |
| Support never changes a booking, a price, a policy or a refund. | always | Support cannot move Hana's tour to another day. |

## Direction

The booking page gets a form to write to support, and a history of the talk.

- The tourist writes and reads on the booking.
- Support reads every message in the team pages and passes it on.
- The provider company reads and answers on its own booking page.

### Worked example: Hana, after the change

1. Hana opens her booking and writes "Do three large suitcases fit?"
2. Support reads it and sends it to the provider company in Japanese.
3. The provider company answers that they fit.
4. Support sends the answer to Hana in English.
5. Hana gets an email, opens her booking and reads the answer.

### What the tourist sees

| Situation | The booking shows |
| --- | --- |
| No messages yet | The form, and a note that support passes messages to the provider company |
| Messages exist | Her messages and the messages from support, with their dates |
| A cancellation request has no answer after 3 days | An offer to write to support |

## Rejected options

| Option | Why it lost |
| --- | --- |
| The tourist and the provider company message each other | They could move the booking outside Red Cab. |
| One shared email box | The booking would have no history. |
| An outside help desk tool | Booking data would live in a second place. |

## Out of scope

- Photos and files.
- Messages before a booking exists.
- Live chat.

## Open questions

| Question | Who answers | Status |
| --- | --- | --- |
| Who answers support, in which hours and in which languages? | Business owner | Open |
| Which email address does support read each day? | Business owner | Open |
| Is passing messages allowed without a travel agency registration? | Lawyer | Open |
| How long does Red Cab keep messages? | Lawyer | Open |

## Related decisions

- [Bookings D2 — Red Cab support is the only message channel](./bookings-decisions.md#support-channel)
- [Bookings D4 — One support thread for each booking](./bookings-decisions.md#support-thread)
- [Bookings D5 — Emails carry no text that a person wrote](./bookings-decisions.md#booking-emails)
- [Payments D9 — Red Cab support passes messages only](../34-payments/payments-decisions.md#support-role)
