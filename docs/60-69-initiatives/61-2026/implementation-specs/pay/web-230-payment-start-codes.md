---
title: "Show one message for each payment start error code"
sidebar_label: "Web · Payment start codes"
issue: "https://github.com/markmamba/red-cab-web/issues/230"
repos:
  - red-cab-web
status: draft
phase: 2
context: PAY
related:
  - "docs/30-49-domains/34-payments/payments-decisions.md"
  - "docs/60-69-initiatives/61-2026/implementation-specs/pay/api-357-direct-charge.md"
---

## TL;DR

- The checkout page shows its own message and next step for each of five payment start codes.
- The messages are in English and in Japanese.
- Does NOT change the API, the return page or the tourist booking pages of `red-cab-web` issue #228.
- Breaking change: No.

## Words

| Word | Meaning |
| --- | --- |
| payment start | The call `POST /tourists/bookings/checkout_sessions/:checkout_session_id/payment_attempts`. |
| `code` | The field of the API error that tells the web which failure happened. |
| checkout page | The page `app/routes/tourist/tourist-checkout-page.jsx`. |
| return page | The page `/account/checkout/return`, which waits for the booking and then opens it. |
| failure kind | A value of `CHECKOUT_FAILURE_KIND`, which tells the checkout page what to do. |

## Problem

The checkout page cannot tell the five failures apart.

- It shows the English `title` of the API in a red box and in a toast.
- A tourist with a Japanese account reads English.
- The page gives no next step.
- The button "Pay now" stays on after the tourist already paid.

## User stories

- US-1: As a tourist who already paid, I want a link to my booking, so I do not pay again.
- US-2: As a tourist with a payment in progress, I want to know that, so I do not pay again.
- US-3: As a tourist whose payment page ended, I want to choose a time again, so I can book.
- US-4: As a tourist with a Japanese account, I want the message in Japanese, so I understand it.

## Governing docs

| Kind | Document | Why |
| --- | --- | --- |
| Decision | [Payments D14 — The payment start codes](/docs/30-49-domains/payments/payments-decisions/#payment-error-codes) | The five codes and the next step of each. |
| Convention | [Frontend](../../../../50-59-frontend/51-conventions/frontend.md) | How to code it. |

## Design decisions

| # | Decision | Alternatives considered | Rationale |
| --- | --- | --- | --- |
| 1 | Each code has its own failure kind. | One kind for each next step. | Each code has its own message. |
| 2 | The five codes are matched by `code` only, never by status or `title`. | Match the status and the `code`. | D14 gives each code one meaning. |
| 3 | The order is: package not offered, then the five codes, then the lost hold. | The lost hold first. | The lost hold check reads English text. |
| 4 | The five codes show a message on the page and no toast. | A toast too. | The toast shows the English `title`. |
| 5 | The link to the booking opens the return page. | A booking address. | The error holds no booking id. The return page already waits for it. |
| 6 | After `payment_already_paid` or `payment_in_progress`, the page blocks "Pay now" and hides "Edit trip details". | Block "Pay now" only. | An edit can start a second checkout and a second payment. |
| 7 | A waiting message uses a blue box, and a failure uses a red box. | Red for all. | A red box tells the tourist that the payment failed. |

## Web contract

| Surface | Route | Loader | API module | Auth |
| --- | --- | --- | --- | --- |
| Tourist | `/account/checkout` | No change | No change | No change |

### The codes

Each row is one answer of the payment start.

| `code` | Box | "Pay now" | "Edit trip details" | Hold notice | Link below the box |
| --- | --- | --- | --- | --- | --- |
| `payment_already_paid` | blue (`info`) | Off | Hidden | Hidden | "Check my booking", to the return page |
| `payment_in_progress` | blue (`info`) | Off | Hidden | Hidden | "Check my booking", to the return page |
| `payment_preparing` | blue (`info`) | On | Shown | Shown | None |
| `payment_session_expired` | red (`danger`) | Off | Hidden | Hidden | "Choose another time", to the listing |
| `payment_refused` | red (`danger`) | On | Shown | Shown | None |

- The return page address is `/account/checkout/return?checkout_session_id=:uuid`.
- "Choose another time" is the existing text `checkout.choose_another_time`.
- A new click on "Pay now" clears the message.

### The texts

The texts are in `app/domains/tourist/tourist-surface-copy.js`.

| Key | English | Japanese |
| --- | --- | --- |
| `payment.already_paid` | You already paid for this booking. Do not pay again. | この予約はお支払い済みです。もう一度お支払いしないでください。 |
| `payment.in_progress` | We are checking your payment. Do not pay again. Please wait a moment. | お支払いを確認しています。もう一度お支払いせず、しばらくお待ちください。 |
| `payment.preparing` | We are preparing your payment page. Wait a few seconds, then select "Pay now" again. | お支払いページを準備しています。数秒待ってから、もう一度「Pay now」を押してください。 |
| `payment.session_expired` | The payment page has ended. Please choose your tour time again. | お支払いページの有効期限が切れました。もう一度日時を選択してください。 |
| `payment.refused` | We could not start your payment. Check your booking details, then try again. | お支払いを開始できませんでした。予約内容を確認して、もう一度お試しください。 |
| `payment.check_booking` | Check my booking | 予約を確認する |

The button "Pay now" has no Japanese text, so the Japanese message keeps its English name.

### Any other failure

A failure with another `code` keeps the current behaviour.

- `package_not_offered` sends the tourist back to the listing.
- A lost hold blocks "Pay now" and offers another time.
- Every other failure shows the API message and the toast.

### Files to create or modify (Web)

- `app/domains/bookings-checkout-session/bookings-checkout-session-constants.js`: the five codes, the five failure kinds and one object with the row of each kind.
- `app/domains/bookings-checkout-session/bookings-checkout-session-service.js`: `paymentFailureKind`.
- `app/domains/bookings-checkout-session/bookings-checkout-session-payment-view.jsx`: the box colour.
- `app/domains/tourist/tourist-surface-copy.js`: the six texts.
- `app/routes/tourist/tourist-checkout-page.jsx`: `handlePayNow` and the controls.
- `app/domains/bookings-checkout-session/bookings-checkout-session-service.spec.js`: one test for each code.
- `app/routes/tourist/tourist-checkout-page.render.spec.jsx`: new, one test for each row of the table.

## Data / domain touchpoints

- Bounded context: PAY.
- The web stores nothing new.

## Worked example

1. Hana pays on the Stripe payment page, then uses the Back button of the browser.
2. She selects "Pay now" again.
3. The API answers `409` with `code: "payment_in_progress"`.
4. The page shows the text `payment.in_progress` in a blue box.
5. The button "Pay now" is off.
6. She selects "Check my booking", and the return page opens her booking.

## Out of scope

- The return page.
- The pages of `red-cab-web` issue #228.
- Any change to the API.
- Japanese text for the other parts of the payment step.

## Known limits

- A lost hold has no `code` in the API, so the web still reads the English message.
- After a payment page ends, the old hold can stay for a short time.
  - The same tour time can then show as taken.

## Tasks

### Web

- [ ] Constants, service and texts.
- [ ] Checkout page and payment view.
- [ ] Tests.

### Docs

- [ ] Set spec `status: implemented` after merge.

## Acceptance criteria

- [ ] Each of the five codes shows its own message and the controls of its row.
- [ ] `payment_session_expired` is never a lost hold.
- [ ] None of the five codes shows a toast.
- [ ] An unknown code still shows the toast.
- [ ] A Japanese account reads the Japanese message.

## Verification

```bash
npm run lint
npm run test
npm run build
```

## Review record

| Date | Reviewer | Outcome |
| --- | --- | --- |
| | | |
