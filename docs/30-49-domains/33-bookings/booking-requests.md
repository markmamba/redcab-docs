---
title: Booking requests
sidebar_label: Booking requests
sidebar_position: 6
description: A tourist requests a tour, and the money is taken only when the provider company accepts.
doc_type: feature-design
context: bookings
last_reviewed: 2026-12-25
---

A tourist requests a tour, and the money is taken only when the provider company accepts.

**Status: Planned.**

- Today a payment confirms a booking at once.

## TL;DR

- The tourist pays on the Stripe page, and the money is only held on the card.
- The provider company accepts or declines the request.
- The money is taken only when the provider company accepts.
- A decline, a withdrawal or a missed deadline releases the money.
- The vehicle stays reserved while the request waits.

## Words used in this doc

| Word | Meaning |
| --- | --- |
| Tourist | A person who books a tour. |
| Provider company | The company that sells the tour and takes the money. |
| Request | A tour choice that waits for the answer of the provider company. |
| Held money | Money that is reserved on the card of the tourist and not yet taken. |
| Booking | A request that the provider company accepted and that is paid. |
| Minimum notice | The shortest time between a request and the start of the service. |

## Problem

A provider company gets a confirmed booking that it never agreed to.

- The provider company may have no driver for that time.
- The tourist has already paid, so a refusal needs a refund.
- The two sides then disagree, and nobody has a clear next step.
- The goal is that no tourist pays before the provider company agrees.

### Worked example: Hana and a busy day

1. Hana books a ¥20,000 tour from Taro Bus for Saturday.
2. Stripe takes ¥20,000, and the booking is confirmed.
3. Taro Bus has no driver for Saturday.
4. Hana must now ask for her money back.

## Context

- The provider company is the seller and makes the contract with the tourist.
- Red Cab holds no tourist money.
- Stripe holds money on a card for 7 days or more, which is longer than the answer deadline.
- The draft Terms of the owner also say that the provider company accepts each request.

## User stories

- US-1: As a tourist, I want to pay only when the tour is accepted, so I need no refund.
- US-2: As a tourist, I want to withdraw a waiting request, so I can change my plan.
- US-3: As a provider owner, I want to accept each request, so I only promise what I can do.
- US-4: As a provider staff member, I want to answer a request, so it does not wait for the owner.

## Rules

| Rule | Applies to | Example |
| --- | --- | --- |
| A booking exists only after the provider company accepts and the money is taken. | US-1, US-3 | Hana has no booking while her request waits. |
| An owner or a staff member of the provider company can answer a request. | US-4 | The owner is on holiday, so a staff member accepts. |
| The provider company sets the minimum notice of each listing. | US-3 | Taro Bus asks for 72 hours on a tour. |
| The minimum notice is never less than 24 hours. | US-3 | Taro Bus cannot set 6 hours. |
| The minimum notice is never more than 90 days. | US-3 | Taro Bus cannot set 120 days. |
| A new listing starts with 24 hours for a transfer, and 72 hours for a charter or a tour. | US-3 | A new airport transfer asks for 24 hours. |
| The notice is checked one time, when the tourist starts the checkout. | US-3 | Taro Bus raises the notice while Hana pays, and Hana can still send her request. |
| The provider company answers within 48 hours, or 12 hours before the service, whichever comes first. | US-3 | Hana asks 30 hours ahead, so Taro Bus has 18 hours. |
| The deadline also comes before the next refund step of the cancellation policy. | US-1 | A full refund ends 72 hours before the tour, so a request made 100 hours ahead ends after 28 hours. |
| When that step leaves less than 12 hours to answer, the deadline ignores it, and the tourist reads the refund rule before sending. | US-1 | Hana asks 73 hours ahead and reads that the full refund ends in 1 hour. |
| A payment made after the 15 minutes of the payment page makes no request, and the held money is released. | US-1 | Hana pays after 20 minutes, so Taro Bus gets no request and Hana pays nothing. |
| A request with no answer at the deadline ends, and the held money is released. | US-1 | Taro Bus does not answer, so Hana pays nothing. |
| The tourist can withdraw free while the request waits. | US-2 | Hana changes her plan before Taro Bus answers. |
| The vehicle is reserved while the request waits. | US-3 | Ken cannot request the same bus for the same hours. |
| A tourist has at most 3 waiting requests, and their times do not overlap. | US-3 | Hana cannot hold two buses for one morning. |
| A payment over that limit makes no request, and the held money is released. | US-3 | Hana pays for a fourth request in a second tab, and pays nothing. |
| A second payment of one tour choice makes no second request, and its held money is released. | US-1 | Hana pays in two tabs, and Taro Bus gets one request. |
| An ended request also counts toward the 3 while its money is still held. | US-3 | A release fails, so Hana can send only 2 more requests. |
| Before acceptance, the provider company sees the addresses and notes, but no name or phone number. | US-3 | Taro Bus reads that Hana needs a child seat. |
| After a request ends with no booking, the provider company no longer sees addresses, the flight number or notes. | US-3 | Taro Bus declines, and Hana's hotel address is hidden. |
| Every check of the tour must pass before the money is taken. | always | A pickup place outside the coverage stops the acceptance. |
| A change of price or listing does not stop the acceptance of a waiting request. | US-1 | Taro Bus raises the price, and Hana still pays ¥20,000. |
| With no clear answer from Stripe, the request stays in acceptance and the system finishes it. | US-3 | The network fails, so Hana gets the booking some minutes later. |
| When Stripe refuses and the money is still held, the request waits again. | US-3 | Taro Bus reads the refusal and can try again. |
| The system never takes the money after the deadline. | always | A request stuck in acceptance ends, and Hana pays nothing. |
| The system never takes the money for a company that is suspended or has no valid permit. | always | Taro Bus is suspended during an acceptance, so Hana pays nothing. |
| When Stripe refuses access to the account, the provider company is told and the request waits again. | US-3 | Taro Bus reads that it must connect Stripe again. |
| When only a part of the money is taken, there is no booking and the team decides. | always | Taro Bus takes ¥100 of ¥20,000, and the team checks it. |
| Money found as taken less than 12 hours before the tour gives no booking, and all of it goes back. | always | The answer of Stripe was lost, and Hana gets ¥20,000 back. |
| The provider company cannot connect another Stripe account while money is held, can be paid or is being returned. | always | Taro Bus has a waiting request, so it cannot change its account. |
| Money that was refunded already gives no booking. | always | Taro Bus refunds it in Stripe, so Hana gets no booking. |
| An unknown result goes to the team at the start of the tour or at the end of the card hold. | always | Red Cab cannot reach Stripe, so the bus is free and the team checks. |
| When the money is taken but no booking can be made, all of it goes back. | always | Hana gets ¥20,000 back. |
| A company with an expired permit cannot accept. | always | Taro Bus lets its permit expire, so it cannot accept. |
| A suspension ends the waiting requests of the company at once, and the money is released. | always | The team suspends Taro Bus, and Hana pays nothing. |
| A provider company gives no reason when it declines. | US-3 | Hana reads that Taro Bus declined. |
| All owners and staff members get the email about a new request. | US-4 | The owner and two staff members get it. |
| All owners and staff members get the email about a withdrawn or ended request. | US-4 | Hana withdraws, and the staff member of Taro Bus reads it. |
| A payment that makes no request sends the tourist an email with the reason. | US-1 | Hana pays too late and reads that no money was taken. |
| An email says that no money was taken only after Stripe confirms it. | always | Stripe does not answer, so Hana gets that email later. |
| A second payment gets an email that says the first payment did not change. | US-1 | Hana pays in two tabs, and her first request still waits. |
| A provider company cannot answer with another time or price. | always | Taro Bus declines, and Hana sends a new request. |

### Money

| Rule | Applies to | Example |
| --- | --- | --- |
| The money is held at the request and taken at the acceptance. | US-1 | ¥20,000 is held on Monday and taken on Tuesday. |
| A declined, withdrawn or ended request costs the tourist nothing. | US-1, US-2 | Taro Bus declines, and ¥20,000 is released. |
| Money that the provider company takes in its Stripe dashboard counts as acceptance. | US-3 | Taro Bus takes ¥20,000 there, and Hana gets her booking. |
| A hold that the provider company cancels in Stripe counts as a decline. | US-3 | Taro Bus cancels the hold there, and Hana reads that it declined. |
| Money taken before the request exists goes back. | always | Taro Bus takes the money seconds after Hana pays, and Hana gets it back. |
| If that request is closed or a check fails, Red Cab returns the money. | always | Hana withdrew first, so ¥20,000 goes back. |
| Red Cab counts no commission for a request that is not accepted. | US-3 | A declined request is not on the monthly bill. |
| The vehicle of an ended request is free only after Stripe confirms the release. | US-3 | The release fails, so Ken cannot request the bus yet. |
| With no confirmed release at the end of the card hold, the vehicle is free and the team checks the money. | always | Taro Bus disconnects Stripe, and the bus is free after 7 days or more. |

## Direction

The tourist sends a request, and the provider company decides before any money moves.

- The checkout says that the provider company must accept.
- The page after payment shows the request, the deadline and a button to withdraw.
- The provider portal shows waiting requests with the buttons "Accept" and "Decline".
- Both sides get an email about a new request and about its result.

### Worked example: Hana, after the change

1. Hana asks for the ¥20,000 tour 80 hours ahead.
2. ¥20,000 is held on her card, and Taro Bus gets an email.
3. A staff member of Taro Bus sees that no driver is free, and declines.
4. The held ¥20,000 is released, and Hana gets an email.
5. Hana has paid nothing and can choose another tour.

### What the tourist sees

| Situation | The page shows |
| --- | --- |
| The request waits | The deadline, the held amount and a button to withdraw |
| The provider company accepted | The confirmed booking |
| The request ended, and Stripe has not confirmed the release | That Red Cab is releasing the money |
| The system is taking the money, or does not know the result | That Red Cab is checking the payment |
| Money was taken and there is no booking | That the money is going back, or that Red Cab is checking the payment |
| The provider company declined or did not answer | That no money was taken, and a button to choose another tour |
| The tourist withdrew | That no money was taken |
| Taking the money failed | That there is no booking, and what to do next |

## Rejected options

| Option | Why it lost |
| --- | --- |
| Take the money at once and confirm | The provider company never agrees to the booking. |
| Take the money at once and refund a decline | The provider company pays the Stripe fee of each decline. |
| Ask first and send a payment link later | The tourist may never pay, after the provider company said yes. |

## Out of scope

- A switch for a listing that accepts every request at once.
- An answer with another time or price.
- Red Cab finding another provider company after a decline.
- A full refund when the provider company cancels a confirmed booking.

## Open questions

| Question | Who answers | Status |
| --- | --- | --- |
| Do the automatic acts need a travel agency registration? | Lawyer | Open |

## Related decisions

- [Bookings D7 — The provider company accepts each booking](./bookings-decisions.md#provider-accepts)
- [Catalog D14 — Booking confirmation](../31-catalog/catalog-decisions.md#booking-confirmation), which Bookings D7 replaces
- [Catalog D25 — Cancellation policy](../31-catalog/catalog-decisions.md#cancellation-policy)
- [Payments D1 — The provider company is the seller](../34-payments/payments-decisions.md#provider-is-seller)
- [Payments D5 — The provider owns the cancellation policy](../34-payments/payments-decisions.md#cancellation-policy-owner)
- [Payments D24 — Cancel the card hold of a payment with no request](../34-payments/payments-decisions.md#cancel-hold-without-request)
- [Bookings D8 — A booking request has its own emails](./bookings-decisions.md#booking-request-emails)
- [Payments D25 — Follow money that is taken or released in Stripe](../34-payments/payments-decisions.md#follow-stripe-dashboard)
- [Bookings D1 — A tourist asks to cancel](./bookings-decisions.md#cancellation-request)
