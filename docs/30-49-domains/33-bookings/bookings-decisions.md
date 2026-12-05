---
title: Bookings decisions
sidebar_label: Decisions
sidebar_position: 2
description: Current Bookings rulings. A tourist asks to cancel with a request, and Red Cab support is the only message channel.
doc_type: domain-decisions
normative: true
status: current
context: bookings
last_reviewed: 2026-12-05
---

## TL;DR \{#bookings-decisions-tldr\}

- A tourist asks to cancel with one cancellation request, and the provider company decides the refund.
- Red Cab support is the only message channel between a tourist and a provider company.
- A cancellation request closes with the booking status, and a refund after a request names the tourist as initiator.
- This domain has only these three rulings so far, and the rest of the domain is still a draft.
- Each ruling has one section and one stable link.
- Open items are only in [Open questions](#open-forks).

## About this document

Rulings are recorded here once.

The principal developer approved D1 and D2 on 2026-11-28, and the owner and a lawyer still confirm them in writing.

Each entry is numbered `D1`, `D2` and so on, and carries the day when it was approved.

The heading shape is `## D1 — Title (YYYY-MM-DD)` followed by a stable anchor.

| Topic | Document |
| --- | --- |
| Front door | [Bookings domain](./index.md) |
| Precedence of documents | [Documentation system](../../00-09-meta/conventions/documentation-system.md#precedence) |

---

## D1 — A tourist asks to cancel with a cancellation request (2026-11-28) \{#cancellation-request\}

A tourist sends one cancellation request for each booking, and the provider company decides the refund.

- The tourist may send the request while the booking is confirmed and before the service starts.
- The request has an optional message of up to 500 characters.
- The page shows the cancellation policy of the provider company and no refund amount.
- The request carries no price or refund amount from the client.
- The provider company decides and refunds in its own Stripe dashboard ([Payments D5](../34-payments/payments-decisions.md#cancellation-policy-owner)).

### Why \{#cancellation-request-why\}

- The provider is the seller, and Red Cab cannot refund for the provider.
- The tourist needs one clear action and a status that Red Cab shows.
- The owner requires cancel and refund emails before launch.

### What changes with it \{#cancellation-request-changes\}

- The booking keeps the date and the message of the request.
- The provider company gets an email, and a banner on the booking.
- The tourist gets an email when the request is sent, and when a refund is made.
- The old cancel modal in the web app, which has no function, is replaced.

### Options we did not choose \{#cancellation-request-options\}

| Option | Why not chosen |
| --- | --- |
| No button, the tourist only contacts the provider | The tourist gets no record and no status. |
| A request with an approve or decline screen for the provider | It adds a decision flow in Red Cab, and D5 says the provider decides in Stripe. |

## D2 — Red Cab support is the only message channel (2026-11-28) \{#support-channel\}

The tourist and the provider company never message each other in Red Cab, and Red Cab support relays every message.

- A tourist writes to support, and support relays the message to the provider company.
- The provider company replies through Red Cab, and support relays the reply to the tourist.
- Support relays by hand, checks each message for contact details, and keeps the original.
- Each message is a record on the booking, and the team sees it in the team portal.
- After 3 days with no answer to a cancellation request, the tourist page offers support.
- Support never edits a booking, a price, a policy or a refund ([Payments D9](../34-payments/payments-decisions.md#support-role)).

### Why \{#support-channel-why\}

- A direct message lets a tourist and a provider agree on a trip outside Red Cab.
- A record on the booking shows later that support only relayed messages.
- The team needs to see a request that waits too long.

### What changes with it \{#support-channel-changes\}

- A new thread record and a new message record belong to the booking.
- The team portal gets a support inbox.
- The tourist booking page gets a support form and a message history.
- The provider booking page gets a reply form.
- The team gets an email alert at the support address.

### Options we did not choose \{#support-channel-options\}

| Option | Why not chosen |
| --- | --- |
| Direct messages between the tourist and the provider | They move bookings outside the platform. |
| A shared email box only | It leaves no history on the booking and no flag for a long wait. |
| An external help desk tool | It adds a vendor and moves booking data to a second place. |

## D3 — A cancellation request closes with the booking status (2026-12-05) \{#cancellation-request-closing\}

An open cancellation request closes when the booking leaves the status `confirmed`.

- A request is open while `bookings_orders.status` is `confirmed`.
- A request is closed when `bookings_orders.status` is `completed`, `cancelled` or `refunded`.
- No column holds the closed state, so the booking status is the only record.
- The following three rules apply to a full refund that cancels a `confirmed` booking.
  - A refund that the provider made after a request sets `bookings_orders.cancellation_initiator` to `tourist`.
  - A refund with no request sets `bookings_orders.cancellation_initiator` to `provider`.
  - A refund that the provider made before the request also sets `provider`, even when Stripe reports it late.
- The time of a refund is when the provider made it in Stripe, not when Stripe sent the event.
- A full refund of a `completed` booking sets no initiator, because a refund after the service is not a cancellation.
- A lost dispute sets no initiator.
- The request message is a one-way reason, and no reply exists in Red Cab.
- The provider company reads the message on the booking.
- This is the one exception to [Bookings D2 — Red Cab support is the only message channel](#support-channel).
- Red Cab does not check the message for contact details.

### Why \{#cancellation-request-closing-why\}

- The booking status already says whether the booking can still cancel, so a second column could disagree with it.
- The refund follows the request of the tourist, so the record names the tourist.
- A reply to the message would be a direct channel between the tourist and the provider company.
- The provider needs the reason of the tourist to decide the refund, and a relay would slow the answer.

### Options we did not choose \{#cancellation-request-closing-options\}

| Option | Why not chosen |
| --- | --- |
| A column for the closed date of the request | It repeats a fact that the booking status holds. |
| Always `provider` as the initiator | It hides that the tourist asked for the cancellation. |

## Open questions \{#open-forks\}

These items are proposed, not agreed, and no page may treat them as rules.

The first questions are on the [front door](./index.md#first-questions).

| Question | Proposed default | Blocks |
| --- | --- | --- |
| What are the use cases of a tourist and a provider for a booking? | Only the cancellation request and support are written. | Every other ruling |
| Does a full refund cancel the booking and release the seat? | Yes. A part refund only records the amount. The release goes through the guarded hold services only. | Build |
| Does the provider get a decline button for a request? | No. The provider replies through Red Cab support. | Build |
| Which domain owns the support thread and the support message records? | Bookings, because each thread belongs to a booking. | Build |
| How long does Red Cab keep support messages? | Not decided. Ask the lawyer. | Launch |
| Does a full relay of messages count as brokerage? | Unknown. A lawyer must confirm it in writing. | Launch |
| What does a provider cancellation look like for the tourist? | Not designed. See the Payments open questions. | Launch |
| Does the owner confirm D1 and D2? | Pending. | Launch |
