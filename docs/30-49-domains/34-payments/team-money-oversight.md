---
title: Team money pages
sidebar_label: Team money pages
sidebar_position: 4
description: A team admin reads the bills, refunds and disputes of every provider company, and helps a company with an unpaid bill.
doc_type: feature-design
context: payments
last_reviewed: 2026-12-12
---

A team admin reads the money facts of every provider company, and helps a company with an unpaid bill.

**Status: Planned.**

## TL;DR

- The company page shows its Stripe and card state, and a link to its bills.
- A bill page shows the lines and the history, and it has three overrides for a failed bill.
- Each override needs a reason, and Red Cab keeps the admin, the reason and the time.
- The refund log, the dispute list and the monthly totals only show information.
- A setting page changes the warning days and the grace days of unpaid bills.

## Words used in this doc

| Word | Meaning |
| --- | --- |
| Team admin | A Red Cab staff member who signs in to the team portal. |
| Monthly bill | The Stripe invoice that Red Cab sends to a provider company each month for the commission. |
| Failed bill | A monthly bill that Stripe could not charge to the card. |
| Grace | The days between the first failed charge and the day when the listings hide. |
| Override | An action of a team admin on a failed bill: extend the grace, retry the charge, or show the listings again. |
| Dispute | A request of a cardholder to the bank to take the money of a booking back. |

## Problem

The team cannot see bills, refunds or disputes, and it cannot help a company with an unpaid bill.

- A provider company with a failed bill phones support.
- Support has no page to see the bill or to act on it.
- The goal is that a team admin reads every money fact and uses the three overrides.

### Worked example: Taro's failed bill

1. Taro runs a bus company.
2. His bill for September is ¥4,200, which is 10% of ¥42,000.
3. Stripe cannot charge his card on 1 October, so the bill fails.
4. After 14 days, his listings hide.
5. Taro phones support, and the team cannot see his bill.

## Context

- The provider company is the seller and takes the tourist's money ([Payments D1](./payments-decisions.md#provider-is-seller)).
  - Red Cab only bills its commission.
- The provider company already reads its bills on its own money pages.
- Red Cab already gives the team all the reads and the three overrides.
- One read is missing: a list of the overrides of all bills.
  - Each bill page shows its own history.
- The list of disputes shows the booking, and it does not show the dispute amount or the dispute state.
- A team admin cannot mark a bill paid outside Stripe, and cannot change an amount ([Payments D13](./payments-decisions.md#unpaid-bill-and-overrides)).

## User stories

- US-1: As a team admin, I want a company's Stripe and card state, so I see why listings hide.
- US-2: As a team admin, I want to list bills by state, month and company, so I find unpaid bills.
- US-3: As a team admin, I want to read one bill with its lines, so I can explain it.
- US-4: As a team admin, I want to use the three overrides, so I can help a company in need.
- US-5: As a team admin, I want to read the refunds that Stripe reported, so I can answer questions.
- US-6: As a team admin, I want to read the bookings with a dispute, so I know which commission waits.
- US-7: As a team admin, I want the commission total of each month, so I can check the bills.
- US-8: As a team admin, I want to change the warning and grace days, so no code change is needed.

## Rules

| Rule | Applies to | Example |
| --- | --- | --- |
| The company page has a payments section with the Stripe account state, the card state and a link to the bills of the company. | US-1 | Taro's page shows "Stripe verified, card active" and one failed bill. |
| The bill list shows the newest month first, and it filters by state, month and company. | US-2 | Ken filters "failed" to see all unpaid bills. |
| A bill has one of five states: draft, open, paid, failed or carried. | US-2 | Taro's bill is "failed" until Stripe reports a payment. |
| A bill page shows the month, the company, the lines, the amount carried in and out, the amount due, the state and the link to the Stripe invoice. | US-3 | Ken sees the ¥4,200 and the lines behind it. |
| A bill page shows the first failed time, the end of the grace, the end of "listings shown again" and the history of the overrides. | US-3 | Ken sees that the grace ends on 15 October. |
| No page changes the amount of a bill or of a line. | always | Ken cannot lower Taro's ¥4,200. |
| No page marks a bill paid outside Stripe. | always | Ken cannot mark Taro's bill paid after a bank transfer. |
| An override works only on a failed bill. | US-4 | A paid bill shows no override button. |
| "Extend the grace" adds 1 to 30 days. | US-4 | Ken adds 7 days. |
| "Retry the charge" asks Stripe to charge the card again, and the bill becomes paid only when Stripe reports the payment. | US-4 | Ken retries after Taro saves a new card. |
| "Show listings again" shows the listings for 7 days or until the bill is paid. | US-4 | Ken shows Taro's listings while Taro fixes his card. |
| Each override needs a reason of up to 500 characters, and Red Cab keeps the admin, the reason and the time. | US-4 | Ken writes "Taro is changing his card." |
| Nobody edits an override record. | always | The history of the bill always shows what Ken did. |
| Every active team admin can use an override, because team admins have no roles. | US-4 | Aiko and Ken have the same buttons. |
| The refund log shows the newest refund first, with its state, reason, amount, time, booking number and company. | US-5 | Ken finds the ¥10,000 refund of a booking. |
| The refund log filters by state and company, and it has no edit button. | US-5 | Ken filters the refunds of Taro's company. |
| A refund has one of two reasons: a refund by the provider company, or a lost dispute. | US-5 | A lost dispute shows as "Dispute lost". |
| The dispute list shows the booking number, the state, the amount, the start time and the company of each booking with a dispute. | US-6 | Ken sees that the booking of Hana has a dispute. |
| The monthly totals show one row for each month with the number of bills, the lines total, the amount due, the amount paid and the number of bills in each state. | US-7 | The row for September shows 12 bills and 2 failed bills. |
| The setting page shows the warning days, the grace days, the admin who set them and the start time. | US-8 | Ken sees "warnings on day 1, 7 and 12, hide on day 14". |
| With no saved setting, the page shows the starting values: warnings on day 1, 7 and 12, and hide on day 14. | US-8 | A new system shows these values. |
| A new setting has 1 to 10 warning days and 2 to 60 grace days. | US-8 | Ken sets warnings on day 3 and 10, and grace of 20 days. |
| Each warning day is 1 or more, appears once, and is smaller than the grace days. | US-8 | A warning on day 25 with 20 grace days is refused. |
| A new setting starts now or later, and it applies only to bills that fail after the start. | US-8 | A bill that failed on 1 October keeps its days. |
| The money pages only show information, except the three overrides and the setting. | always | The refund log has no button that changes a refund. |

## Direction

The team portal gets a payments group next to the commission rate page.

- The group has the bill list, the refund log, the dispute list, the monthly totals and the unpaid bill setting.
- The company page gets a payments section.
- The bill page has the three overrides, and each one opens a form with a reason box.

### Worked example: Taro, after the change

1. Taro phones support about his failed bill.
2. Ken, a team admin, opens Taro's company page.
3. Ken sees "Stripe verified, card active" and one failed bill, and he opens the bill.
4. The bill page shows ¥4,200, the state "failed" and the grace end of 15 October.
5. Taro says that he is changing his card.
6. Ken extends the grace by 7 days, with the reason "Taro is changing his card."
7. The bill page shows the new grace end of 22 October and one row in the history.
8. Taro saves the new card, and Ken retries the charge with a reason.
9. Stripe reports the payment, the bill becomes "paid", and the override buttons disappear.

### What the team admin sees

| Situation | The bill page shows |
| --- | --- |
| The bill is draft, open, paid or carried | The lines and the amounts, and no override button |
| The bill is failed | The lines, the grace end and the three override buttons |
| The listings show again for a short time | The end time of "listings shown again" |
| An override was used | A history row with the admin, the reason, the time and the result |
| No unpaid bill setting is saved | The setting page shows the starting values and a note |

## Rejected options

| Option | Why it lost |
| --- | --- |
| A button to mark a bill paid outside Stripe | Red Cab would hold a payment that Stripe does not know ([Payments D13](./payments-decisions.md#unpaid-bill-and-overrides)). |
| One page with the overrides of all bills | It needs a new list from the Red Cab API, and each bill page already shows its history. |
| Roles for overrides | Nobody asked for them at launch, and a role can be added later ([Payments D17](./payments-decisions.md#unpaid-bill-grace-rules)). |

## Out of scope

- A page with the overrides of all bills.
- The dispute amount, the dispute state and the dispute evidence.
- A change of an amount of a bill or of a refund.
- A refund that a team admin makes.
  - The provider company refunds in its own Stripe account.
- Emails about bills.
- The money pages of the provider company and of the tourist.

## Open questions

| Question | Who answers | Status |
| --- | --- | --- |
| How long does Red Cab keep the history of the overrides? | Lawyer | Open |
| Does the team need a page with the overrides of all bills later? | Principal developer | Proposed, not agreed: wait until a person asks |

## Related decisions

- [Payments D9 — Red Cab support passes messages only](./payments-decisions.md#support-role)
- [Payments D12 — A bank dispute holds the commission of the booking](./payments-decisions.md#dispute-holds-commission)
- [Payments D13 — The unpaid bill settings and the team overrides](./payments-decisions.md#unpaid-bill-and-overrides)
- [Payments D17 — The grace days start at the first failed charge](./payments-decisions.md#unpaid-bill-grace-rules)
