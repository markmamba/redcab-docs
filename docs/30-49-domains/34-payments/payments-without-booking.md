---
title: Payments that cannot become a booking
sidebar_label: Payments without a booking
sidebar_position: 5
description: Red Cab returns each late, double or unmatched payment in full, and a team admin sees every one of them.
doc_type: feature-design
context: payments
last_reviewed: 2026-12-25
---

Red Cab returns each payment that cannot become a booking, and a team admin sees every case.

**Status: Live, except pull request 3.**

- Pull request 3 ends the payment page at the hold end, and it is not built.

## Words used in this doc

| Word | Meaning |
| --- | --- |
| Hold | The 15 minutes in which a tour slot waits for the tourist to pay. |
| Payment page | The Stripe page where the tourist pays. |
| Late payment | A payment that the tourist made after the hold ended. Red Cab uses the time that Stripe gives for the payment, not the time when Red Cab processes it. |
| Double payment | A second payment for the same tour choice. |
| Unmatched payment | A Red Cab payment that has no saved payment in Red Cab. |
| Proof of a Red Cab payment | The checkout session uuid in the signed event. The PaymentIntent must come from the Red Cab platform. The account, the amount and the yen currency must match the checkout session. |
| Return case | One saved record of a payment that Red Cab returns, with the state of its return. |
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

- Before this change, Red Cab returned a payment only when the pickup place check failed after payment ([Payments D20](./payments-decisions.md#return-payment-without-booking)).
- Before this change, Red Cab could not send a return to Stripe.
- A late payment with a saved payment made the provider event fail, and nobody returned the money.
- A payment that Red Cab did not know made an internal error, and nobody saw it.
- A second payment for the same tour choice could not be saved.
- The payment page stays open 33 minutes after the hold ends ([Payments D21](./payments-decisions.md#payment-retry-same-parameters)).
- A later change ends the payment page at the hold end ([Payments D22](./payments-decisions.md#late-and-double-payment)).
- The work comes in three pull requests: 2a, 2b and 3.
  - The section [Delivery](#delivery) lists them.

## User stories

- US-1: As a tourist, I want a full return if I get no booking, so I need no support.
- US-2: As a tourist, I want an email that says my payment is returned, so I know what happened.
- US-3: As a team admin, I want a list of every such payment, so I can answer a tourist.
- US-4: As a provider company owner, I want no surprise booking, so a late payment does not change my schedule.

## Rules

| Rule | Applies to | Example |
| --- | --- | --- |
| A late payment is returned in full at once. | US-1, US-4 | Aiko pays 12,000 yen at 10:20 for a hold that ended at 10:15. Red Cab returns 12,000 yen. |
| The time of the payment decides "late", not the time of processing. | US-1, US-4 | Aiko pays at 10:10. Red Cab processes the event at 10:20 after a fault. The payment is on time, so Aiko gets her booking. |
| Red Cab does not accept a late payment, even when the slot is free. | US-4 | Ken did not book. The slot is free at 10:20, and Red Cab still returns Aiko's payment. |
| A double payment keeps the first payment and returns each extra payment in full. | US-1 | Aiko pays in two browser tabs. Red Cab keeps one payment of 12,000 yen and returns the other. |
| An unmatched payment is returned in full, even when the hold is live. | US-1 | Red Cab lost its saved payment, and Aiko pays at 10:10. Red Cab returns the payment. |
| A payment with no checkout session uuid is not returned and not listed. | US-4 | A provider company takes a payment for its own shop. Red Cab does nothing with it. |
| A payment that names a known session but fails a proof check is listed as "Needs review" and not returned. | US-3 | The amount of a payment is not the amount of the session. A team admin checks it, and no email goes out. |
| Red Cab does not end the checkout session of an unmatched payment. | US-4 | A payment without a charge arrives while the hold is live. The hold ends by itself, and a payment of the same session can still arrive on time. |
| Red Cab never returns a payment that has a booking. | US-4 | A confirmed booking keeps its payment, and a replayed event cannot change that. |
| The return starts by itself at every amount, and no person approves it (proposed, not agreed). | always | A return of 250,000 yen starts at once, as a return of 12,000 yen does. |
| The tourist gets the email "Payment returned" for each return of a known checkout session. | US-2 | Aiko gets the email when her 12,000 yen return succeeds. |
| A full refund in the Stripe dashboard of the provider company marks the case as returned. | US-3 | The provider company returns the 12,000 yen first. Red Cab sends no second return. |
| A partial refund in the dashboard stays on the list for the team. | US-3 | The provider company refunds 5,000 yen. A team admin decides what happens next. |
| An open dispute stops the return, and the list shows "Disputed". | US-3 | The bank of Aiko starts a dispute. Red Cab does not return the payment until the dispute closes. |
| The team list shows every return with its state, also a return after a failed pickup place check. | US-3 | A team admin opens the list and sees Aiko's payment as "Returned". |
| A return that fails stays on the list as "Return failed". | US-3 | Stripe refuses a return. The row stays, and a team admin sees it. |

### Held money

These rules are for a payment that only holds money on the card ([Payments D24](./payments-decisions.md#cancel-hold-without-request)).

| Rule | Applies to | Example |
| --- | --- | --- |
| Red Cab cancels the card hold and takes no money. | US-1 | Aiko pays late, and her 12,000 yen is free again. |
| A cancelled hold sends no email "Payment returned". | US-2 | Aiko gets no email, because she paid nothing. |
| A payment that was taken before the cancellation is refunded in full. | US-1 | The provider company takes 12,000 yen in Stripe first, and Aiko gets 12,000 yen back. |
| A payment that was only partly taken goes to the team. | US-3 | The company takes 100 yen of 12,000 yen, and a team admin checks it. |
| Red Cab tries to cancel a hold until the card hold ends. | US-1 | Stripe does not answer for two days, and Red Cab tries again. |

### Money

- A return is the full amount in whole yen.
- The amount comes from the payment that Stripe reports, never from the client.
- The sum of the returns of one payment never passes the amount that was paid.
- The money comes back from the Stripe account of the provider company.
- A returned payment has no booking, so the monthly bill counts nothing for it.
- Stripe keeps its processing fee on a return.
  - A sandbox check in Japan on 2026-12-20 showed this.
  - The return gave back 1,000 yen with a fee of 0.
  - Stripe kept the fee of the first charge (40 yen).
  - The provider company account pays that fee.
  - Red Cab pays no part of it.

## Direction

Red Cab sends the return to Stripe, finds unknown payments, and lists each case.

- Red Cab can send a return to Stripe.
  - Each return of one payment uses the same key: `return:<PaymentIntent id>`.
  - Every parameter is stable, so Stripe never returns the same payment twice.
  - Red Cab looks for an existing refund of the PaymentIntent before it calls Stripe.
- Red Cab finds an unmatched payment with the checkout session uuid in the signed Stripe event.
  - An event with no uuid ends as an unused event.
  - A payment that fails a proof check becomes a case in "needs review", and the developers get an error report.
- Red Cab keeps a record of every return case.
  - The state of a case changes only under a lock on its row, so two jobs never write at once.
  - A case with an unknown checkout session stays in "needs review" for the team.
- The team portal has a read-only list "Payments to check", with the columns in the table below.
- Red Cab sends an error report to the developers in three cases.
  - A return fails.
  - A Stripe refund fails.
  - A proof check fails.
  - A partial refund and a lost dispute only put the case in "needs review", and they send no report.
- The replay of failed events replays only events that Red Cab created after the deploy.
  - Production has no older failed event, so the team list does not show failed events.

| Column | What it shows |
| --- | --- |
| Time | When the payment arrived. |
| Provider company | The company that owns the tour. An unknown checkout session shows no company. The list shows no name and no email of the tourist. |
| Amount | The payment in yen. |
| Kind | Late, double, unmatched, check failed, acceptance failed or over the request limit. |
| Return state | Returning, Returned, Return failed, Disputed or Needs review. |
| Reason | Why the return failed or needs a check, in the saved field `failure_reason`. A case with no reason shows a dash. |
| Stripe | The ids of the payment (`pi_...`), the refund (`re_...`) and the Stripe account (`acct_...`). The refund id shows only when Red Cab saved it. |

### Worked example: Aiko, after the change

1. Aiko pays 12,000 yen at 10:20 on her open page.
2. The hold ended at 10:15.
3. Red Cab sees that no booking is possible, and starts a return of 12,000 yen.
4. The list "Payments to check" shows a row: the provider company, 12,000 yen, late, Returning.
5. Stripe confirms the return.
6. The row says Returned.
7. Aiko gets the email "Payment returned".

## Rejected options

| Option | Why it lost |
| --- | --- |
| Accept a late payment when the slot is free | The rule for a free slot is not defined, and a provider may get a booking it did not expect. |
| Accept an unmatched payment when the hold is live | It needs a second way to make a booking, and Red Cab has no saved amount to check. |
| A person reviews each double payment before the return | Most double payments need no decision, and a wait leaves the tourist with no money. |
| Keep the payment page open and return the late payment | The tourist sees a charge and a return, and support has more work. |
| Do nothing and let support answer each tourist | The tourist waits with no money and no booking. |

## Delivery \{#delivery\}

| Pull request | What it builds | Migration |
| --- | --- | --- |
| 2a | `StripeProvider#refund`, the return of a late payment that has a saved payment, and the rules for a dashboard refund and a dispute. | None |
| 2b | The table of return cases, the unmatched payment and the team list. | One new table |
| 3 | The end of the payment page at the hold end. | None |

## Out of scope

- The change that ends the payment page at the hold end, in pull request 3.
- A partial return that Red Cab starts.
- Two checkout sessions of one tourist.
- A change to the tourist payment page of the web.

## Open questions

| Question | Who answers | Status |
| --- | --- | --- |
| Does a person review a double payment above an amount? | Owner | Proposed, not agreed: no, the return is automatic. |
| Which channel alerts the team about each case? | Owner | Proposed, not agreed: the list. The error report covers only the three cases above. An email may follow later. |
| Must the replay of failed events be on before pull request 2a ships? | Owner | Proposed, not agreed: yes. |

## Related decisions

- [Payments D18 — Red Cab sends emails about refunds, the provider setup and the bill](./payments-decisions.md#money-emails)
- [Payments D20 — Red Cab returns a payment that cannot become a booking](./payments-decisions.md#return-payment-without-booking)
- [Payments D21 — A payment retry sends the same Stripe parameters](./payments-decisions.md#payment-retry-same-parameters)
- [Payments D22 — A payment page ends with its hold, and a late or double payment goes back](./payments-decisions.md#late-and-double-payment)
