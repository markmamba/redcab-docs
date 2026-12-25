---
title: Bookings domain
sidebar_label: Bookings domain
sidebar_position: 1
description: Start here. Bookings has rulings for the cancellation request and for Red Cab support. The rest of the domain is still a draft.
doc_type: domain-overview
normative: true
status: current
context: bookings
last_reviewed: 2026-12-25
---

## TL;DR \{#bookings-overview\}

- A tourist asks to cancel with one cancellation request, and the provider company decides the refund.
- Red Cab support is the only message channel between a tourist and a provider company.
- Bookings keeps one support thread for each booking.
- A booking or support email carries no text that a person wrote.
- The provider company will accept each booking, and this is not built yet.
- The rest of this domain is still a draft, and the first questions below list what is open.
- No old requirement, invariant, ADR or spec is a source for this domain.
- Every ruling goes on [Bookings decisions](./bookings-decisions.md#bookings-decisions-tldr), once.

## About this document

This page is the front door of the Bookings domain.

It lists the words, the rule index and the first questions with their answers.

| Topic | Document |
| --- | --- |
| Precedence of documents | [Documentation system](../../00-09-meta/conventions/documentation-system.md#precedence) |
| Rulings | [Bookings decisions](./bookings-decisions.md#bookings-decisions-tldr) |
| Neighbor domains | [Catalog domain](../31-catalog/index.md), [IAM domain](../32-iam/index.md), [Payments domain](../34-payments/index.md) |
| Column truth | Not yet linked. The DBML file for this domain gets linked when its model pages exist. |

Status: current for D1 to D7 only.

The principal developer approved D1 and D2 on 2026-11-28, D3 and D4 on 2026-12-05, and D5 on 2026-12-06.

The principal developer approved D6 on 2026-12-11, and D7 on 2026-12-25.

The owner and a lawyer must still confirm them in writing, and [Open questions](./bookings-decisions.md#open-forks) lists each item.

---

## First questions \{#first-questions\}

Each question has its answer in a ruling, or it is still open.

| Question | Answer |
| --- | --- |
| What does a tourist do from "I chose a package" to "my booking is confirmed"? | Not yet decided. |
| What does the provider do with a confirmed booking? | Not yet decided. The provider can complete a booking, and the system completes it 24 hours after the service ends ([Payments D11](../34-payments/payments-decisions.md#monthly-bill-rules)). |
| What does a booking keep as its own copy, and what does it read live? | Not yet decided. |
| Which domain owns the hold on an asset, and when does the hold end? | Not yet decided. |
| What happens when a tourist or a provider cancels? | A tourist sends a cancellation request. See [D1 — A tourist asks to cancel with a cancellation request](./bookings-decisions.md#cancellation-request). A provider company cancels with a full refund, and this is not built yet. See [Payments D23](../34-payments/payments-decisions.md#provider-cancellation). |

## Words used in this doc \{#words\}

| Word | Meaning |
| --- | --- |
| Booking | A paid reservation. It is the model `Bookings::Order`. |
| Cancellation request | A message from the tourist to the provider company. It asks for a cancellation and a refund. |
| Support | The Red Cab team that relays messages between a tourist and a provider company. |
| Support thread | The record that holds the state of the support talk about one booking. |
| Support message | One text with its writer and its reader, on a support thread. |
| Relay | Support copies a message from one side to the other. |

## Rule index \{#rule-index\}

Each rule has one section in [Bookings decisions](./bookings-decisions.md#bookings-decisions-tldr).

| Rule | Link |
| --- | --- |
| A tourist asks to cancel with a cancellation request | [cancellation-request](./bookings-decisions.md#cancellation-request) |
| Red Cab support is the only message channel | [support-channel](./bookings-decisions.md#support-channel) |
| A cancellation request closes with the booking status | [cancellation-request-closing](./bookings-decisions.md#cancellation-request-closing) |
| Bookings keeps one support thread for each booking | [support-thread](./bookings-decisions.md#support-thread) |
| A booking or support email carries no text of a person | [booking-emails](./bookings-decisions.md#booking-emails) |
| A full refund cancels the booking | [full-refund-cancels](./bookings-decisions.md#full-refund-cancels) |
| The provider company accepts each booking | [provider-accepts](./bookings-decisions.md#provider-accepts) |
