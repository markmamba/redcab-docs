---
title: Team support inbox
sidebar_label: Team support inbox
sidebar_position: 5
description: A team admin reads the support messages of every booking, passes them on, and sees the cancellation requests that nobody answered.
doc_type: feature-design
context: bookings
last_reviewed: 2026-12-12
---

A team admin reads and passes on support messages, and sees the cancellation requests that nobody answered.

**Status: Planned.**

## Words used in this doc

| Word | Meaning |
| --- | --- |
| Team admin | A Red Cab staff member who signs in to the team portal. |
| Red Cab support | The team admins who pass messages between a tourist and a provider company. |
| Support thread | All the messages about one booking. |
| Relay | A team admin copies a message from one side to the other side. |
| Unanswered cancellation request | A request that the provider company has not answered for 3 days. |

## Problem

Tourists and provider companies write to Red Cab support, but the team has no page to read or answer them.

- The tourist and provider pages for messages are live.
- A message that nobody reads is the same as no message.
- The goal is that a team admin reads, relays, answers and closes every talk from one place.

### Worked example: Hana's suitcases

1. Hana writes on her booking about her three suitcases.
2. She adds her phone number, 090-1234-5678.
3. Red Cab saves the message.
4. The team has no page that lists it.
5. Hana waits, and the provider company never hears about the suitcases.

## Context

- Red Cab already saves each message, and the tourist and the provider company already write on their booking pages.
- The tourist and the provider company never talk directly ([Bookings D2](./bookings-decisions.md#support-channel)).
- Red Cab runs no automatic scan for contact details, so a team admin removes them by hand ([Bookings D4](./bookings-decisions.md#support-thread)).
- The team portal has no search for a booking, so a team admin reaches a booking from a list.
- The booking pages of the tourist are in [Support messages](./support-messages.md).

## User stories

- US-1: As a team admin, I want to see every talk that waits, so no tourist waits without an answer.
- US-2: As a team admin, I want to see unanswered cancellation requests, so I can ask the provider company.
- US-3: As a team admin, I want to read the talk and the booking facts, so I answer with context.
- US-4: As a team admin, I want to pass a message on without contact details, so they never talk directly.
- US-5: As a team admin, I want to write to either side, so I can ask a question.
- US-6: As a team admin, I want to close a talk, so the inbox shows only the work that waits.

## Rules

| Rule | Applies to | Example |
| --- | --- | --- |
| The inbox lists the talks, with the oldest last message first. | US-1 | A talk from 2 days ago shows above a talk from today. |
| The inbox filters by state: open, waiting for the provider company, or closed. | US-1 | Ken picks "waiting for the provider company" to chase Taro. |
| A second list shows the unanswered cancellation requests, with the oldest request first. | US-2 | Hana's request from 4 days ago is at the top. |
| A request is unanswered when the booking is confirmed, the request is 3 days old, no refund followed, and the provider company wrote nothing after it. | US-2 | Taro wrote nothing for 4 days, so the request shows. |
| A row of the second list opens the talk, also when the booking has no message yet. | US-2 | Ken writes the first message to Taro. |
| The talk page shows the booking number, the tour, the package, the start time, the amount, the tourist name, the provider company name, and the cancellation request with its message. | US-3 | Ken sees that the tour starts in 3 days. |
| The talk page shows each message with its sender, its receiver and its time, and it marks a relayed copy. | US-3 | Ken sees that a message is a copy of Hana's message. |
| A relay form starts with the text of the source message, and the admin edits the text before sending. | US-4 | Ken removes Hana's phone number from the copy. |
| The relay form reminds the admin to remove contact details. | US-4 | The reminder shows above the text box. |
| A relay goes to the other side only. | US-4 | A message from Hana goes to Taro, and never back to Hana. |
| A source message has one relayed copy at most, and the page shows "Already relayed" after it. | US-4 | Ken writes a new message to correct a relay. |
| A team admin can write a message of up to 2,000 characters to the tourist or to the provider company. | US-5 | Ken asks Hana how large the suitcases are. |
| A new message changes the state of the talk as in [Bookings D4](./bookings-decisions.md#support-thread). | US-5 | A message to Taro sets "waiting for the provider company". |
| A team admin can close a talk, and a new message opens it again. | US-6 | Taro answers after Ken closed the talk, so it is open again. |
| A team admin closes a talk only after reading its newest message. | US-6 | A new message from Taro arrives while Ken reads, so the page asks Ken to read it first. |
| A saved message never changes. | always | Ken sends a second message to correct the first. |
| Support never changes a booking, a price, a policy or a refund. | always | Ken cannot move Hana's tour to another day. |
| Every active team admin can do all of this, because team admins have no roles. | always | Aiko and Ken have the same pages. |

## Direction

The team portal gets a support group with two lists and one talk page.

- The inbox lists the talks.
  - Each row shows the booking number, the tourist name and the company name.
  - It also shows the tour start, the state and the last message time.
- The unanswered requests list shows the same booking facts.
  - It shows the time of the request in place of the state.
- The talk page shows the booking facts, the messages and the relay form.
  - It also has a form for a new message and a button to close.

### Worked example: Hana, after the change

1. Hana writes about her three suitcases, and she adds her phone number.
2. Ken, a team admin, opens the inbox.
3. He sees Hana's talk with the state "open".
4. Ken reads the booking facts and the message.
5. Ken opens the relay form, and the box holds Hana's text.
6. Ken removes the phone number, writes the text in Japanese, and sends it to the provider company.
   - The state is now "waiting for the provider company".
7. Taro answers on his booking page, and the state is "open".
8. Ken relays Taro's answer to Hana in English, and he closes the talk.

### What the team admin sees

| Situation | The page shows |
| --- | --- |
| No talk matches the filter | An empty list and a note |
| The booking has no message yet | The facts of the booking, an empty history and the form for a new message |
| A message has a relayed copy | "Already relayed" in place of the relay button |
| The talk is closed | The mark "Closed" and the form for a new message |

## Rejected options

| Option | Why it lost |
| --- | --- |
| One list for the talks and the unanswered requests | A request can have no talk, and the two lists sort in different ways. |
| An automatic scan for contact details | It blocks good text and misses numbers that a person writes in words. |
| A team admin edits a saved message | The record no longer shows what the person wrote. |

## Out of scope

- A search for a booking by number or by name.
  - The team reaches a booking from the two lists here, the refund log and the dispute list.
- Photos and files in messages.
- Giving a talk to one team admin.
- Roles for team admins.

## Open questions

| Question | Who answers | Status |
| --- | --- | --- |
| Who watches the support address, and in which hours? | Business owner | Open |

## Related decisions

- [Bookings D2 — Red Cab support is the only message channel](./bookings-decisions.md#support-channel)
- [Bookings D4 — Bookings keeps one support thread for each booking](./bookings-decisions.md#support-thread)
- [Payments D9 — Red Cab support passes messages only](../34-payments/payments-decisions.md#support-role)
