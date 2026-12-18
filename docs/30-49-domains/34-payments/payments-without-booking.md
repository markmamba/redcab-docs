---
title: Payments that cannot become a booking
sidebar_label: Payments without a booking
sidebar_position: 5
description: Red Cab returns each late, double or unmatched payment in full, and a team admin sees every one of them.
doc_type: feature-design
context: payments
last_reviewed: 2026-12-19
---

Red Cab returns each payment that cannot become a booking, and a team admin sees every case.

**Status: Planned.**

## Words used in this doc

| Word | Meaning |
| --- | --- |
| Hold | The 15 minutes in which a tour slot waits for the tourist to pay. |
| Payment page | The Stripe page where the tourist pays. |
| Late payment | A payment that arrives after the hold ended. |
| Double payment | A second payment for the same tour choice. |
| Unmatched payment | A payment on a payment page that Red Cab has no saved payment for. |
| Return | Red Cab gives the full amount back to the tourist from the Stripe account of the provider company. |
| Team admin | A Red Cab staff member who signs in to the team portal. |

## Problem

A tourist can pay and get no booking, and nobody returns the money.

- The money stays on the Stripe account of the provider company.
- Red Cab has no record of it, and the tourist gets no email.
- The team learns about it only when the tourist writes to support.
- The goal is a full return at once, and a list that shows every case to the team.

### Worked example: Aiko

1. Aiko opens a payment page for a tour of 12,000 yen at 10:00.
2. The hold ends at 10:15.
3. At 10:16 Ken books the last seat of the tour.
4. At 10:20 Aiko pays on her open page.
5. Stripe takes 12,000 yen.
6. Red Cab cannot make a booking, because Ken has the seat.
7. Red Cab returns nothing, and Aiko gets no email.
8. Aiko writes to support two days later.

## Context

- Red Cab returns a payment today only when the pickup place check fails after payment ([Payments D20](./payments-decisions.md#return-payment-without-booking)).
- Red Cab cannot yet send a return to Stripe.
  - This part is not built.
- A payment that Red Cab does not know makes an internal error, and nobody sees it.
- A second payment for the same tour choice cannot be saved.
- The payment page stays open 33 minutes after the hold ends ([Payments D21](./payments-decisions.md#payment-retry-same-parameters)).
- A later change ends the payment page at the hold end ([Payments D22](./payments-decisions.md#late-and-double-payment)).

## User stories

- US-1: As a tourist, I want a full return if I get no booking, so I need no support.
- US-2: As a tourist, I want an email that says my payment is returned, so I know what happened.
- US-3: As a team admin, I want a list of every such payment, so I can answer a tourist.
- US-4: As a provider company owner, I want no surprise booking, so a late payment does not change my schedule.

## Rules

| Rule | Applies to | Example |
| --- | --- | --- |
| A late payment is returned in full at once. | US-1, US-4 | Aiko pays 12,000 yen at 10:20 for a hold that ended at 10:15. Red Cab returns 12,000 yen. |
| Red Cab does not accept a late payment, even when the slot is free. | US-4 | Ken did not book. The slot is free at 10:20, and Red Cab still returns Aiko's payment. |
| A double payment keeps the first payment and returns each extra payment in full. | US-1 | Aiko pays in two browser tabs. Red Cab keeps one payment of 12,000 yen and returns the other. |
| An unmatched payment with a live hold and no other payment becomes a booking (proposed, not agreed). | US-1 | The payment page exists, Red Cab lost its saved payment, and Aiko pays at 10:10. Red Cab makes her booking. |
| An unmatched payment in every other case is returned in full. | US-1 | An unmatched payment arrives at 10:20. Red Cab returns it. |
| The return starts by itself at every amount, and no person approves it (proposed, not agreed). | always | A return of 250,000 yen starts at once, as a return of 12,000 yen does. |
| The tourist gets the email "Payment returned" for each return. | US-2 | Aiko gets the email when her 12,000 yen return succeeds. |
| The team list shows every late, double and unmatched payment with its return state. | US-3 | A team admin opens the list and sees Aiko's payment as "Returned". |
| A return that fails stays on the list as "Return failed". | US-3 | Stripe refuses a return. The row stays, and a team admin sees it. |

### Money

- A return is the full amount in whole yen.
- The money comes back from the Stripe account of the provider company.
- A returned payment has no booking, so the monthly bill counts nothing for it.
- Stripe may keep its processing fee on a return.
  - The provider company account pays that fee until Stripe confirms the rule for Japan (proposed, not agreed).

## Direction

Red Cab sends the return to Stripe, finds unknown payments, and lists each case.

- Red Cab can send a return to Stripe.
  - Each return carries a fixed reference, so Stripe never returns the same payment twice.
- Red Cab finds an unmatched payment with the tour choice id that Red Cab copied onto the payment page.
- Red Cab keeps a record of every late, double and unmatched payment, and of its return.
- The team portal has a read-only list "Payments to check", with the columns in the table below.
- Red Cab sends an error report to the developers for each return that fails.

| Column | What it shows |
| --- | --- |
| Time | When the payment arrived. |
| Tourist and provider company | Who paid, and who owns the tour. |
| Amount | The payment in yen. |
| Kind | Late, double or unmatched. |
| Return state | Returning, Returned or Return failed. |

### Worked example: Aiko, after the change

1. Aiko pays 12,000 yen at 10:20 on her open page.
2. The hold ended at 10:15.
3. Red Cab sees that no booking is possible, and starts a return of 12,000 yen.
4. The list "Payments to check" shows a row: Aiko, 12,000 yen, late, Returning.
5. Stripe confirms the return.
6. The row says Returned.
7. Aiko gets the email "Payment returned".

## Rejected options

| Option | Why it lost |
| --- | --- |
| Accept a late payment when the slot is free | The rule for a free slot is not defined, and a provider may get a booking it did not expect. |
| A person reviews each double payment before the return | Most double payments need no decision, and a wait leaves the tourist with no money. |
| Keep the payment page open and return the late payment | The tourist sees a charge and a return, and support has more work. |
| Do nothing and let support answer each tourist | The tourist waits with no money and no booking. |

## Out of scope

- The change that ends the payment page at the hold end.
- Disputes of a bank, and the lost dispute rule.
- A partial return.
- A change to the tourist payment page of the web.

## Open questions

| Question | Who answers | Status |
| --- | --- | --- |
| Who pays the Stripe fee on a returned payment? | Owner, after Stripe confirms | Proposed, not agreed: the provider company account pays it. |
| Does a person review a double payment above an amount? | Owner | Proposed, not agreed: no, the return is automatic. |
| Does an unmatched payment with a live hold become a booking? | Owner | Proposed, not agreed: yes, when no other payment exists for the tour choice. |
| Which channel alerts the team about each case? | Owner | Proposed, not agreed: the list and the error report. An email may follow later. |

## Related decisions

- [Payments D18 — Red Cab sends emails about refunds, the provider setup and the bill](./payments-decisions.md#money-emails)
- [Payments D20 — Red Cab returns a payment that cannot become a booking](./payments-decisions.md#return-payment-without-booking)
- [Payments D21 — A payment retry sends the same Stripe parameters](./payments-decisions.md#payment-retry-same-parameters)
- [Payments D22 — A payment page ends with its hold, and a late or double payment goes back](./payments-decisions.md#late-and-double-payment)
