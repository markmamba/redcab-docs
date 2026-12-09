---
title: "Add the provider money pages: Stripe, card and bills"
sidebar_label: "Web · Provider money pages"
issue: "https://github.com/markmamba/red-cab-web/issues/227"
repos:
  - red-cab-web
status: implemented
phase: 2
context: PAY
related:
  - "docs/30-49-domains/34-payments/payments-decisions.md"
  - "docs/60-69-initiatives/61-2026/implementation-specs/pay/api-382-provider-money-reads.md"
---

## TL;DR

- Ships the setup checklist, the Stripe page, the Connect OAuth return page and the card page.
- Ships the payments overview with the bill list, the bill detail and the failed card banner.
- Corrects the Publish button and removes the payout words.
- Ships in two pull requests, after `red-cab-api` issue #382 merges.
- Does NOT ship team pages, tourist pages or Japanese text.
- Breaking change: No.

## Problem

A provider company has no page to finish the setup or to read a bill.

- `app/provider.routes.js` has no payment route.
- The listing page has no text for three hidden reasons of Payments.
- `CatalogListingService.canPublish` turns Publish off for a reason that the API accepts.
- The provider booking pages show "Net payout" and a filter value that the API refuses.

## User stories

- US-1: As a provider Owner, I want a checklist, so I know what stops my listings.
- US-2: As a provider Owner, I want to connect or create a Stripe account, so tourists can pay me.
- US-3: As a provider Owner, I want to save a card, so Red Cab can charge the monthly bill.
- US-4: As a provider Owner, I want to read each bill line, so I know why Red Cab charged me.
- US-5: As a provider Owner, I want a warning for a failed charge, so my listings stay visible.
- US-6: As provider Staff, I want to read the state and the bills, so I can tell my Owner.

## Governing docs

| Kind | Document | Why |
| --- | --- | --- |
| Decision | [Payments D19 — What a provider company reads and does about money](/docs/30-49-domains/payments/payments-decisions/#provider-money-reads) | Owner and Staff views. |
| Decision | [Payments D16 — Connect an existing Stripe account](/docs/30-49-domains/payments/payments-decisions/#existing-account-oauth) | The two ways to connect. |
| Decision | [Payments D17 — The grace days and the team overrides](/docs/30-49-domains/payments/payments-decisions/#unpaid-bill-grace-rules) | The banner. |
| Spec | [api-382 — Provider money reads](./api-382-provider-money-reads.md) | The responses. |
| Convention | [Frontend](../../../../50-59-frontend/51-conventions/frontend.md) | How to code it. |

## Design decisions

| # | Decision | Alternatives considered | Rationale |
| --- | --- | --- | --- |
| 1 | The bill list is on the overview page. | A separate list page. | A company has one bill each month. |
| 2 | No entry rule changes. The current rule opens these pages for the access word `active` only. | A new rule. | Setup starts after approval. |
| 3 | Pages hide Owner controls with `ProvidersCompanyService.canManageCompany`. | Read the code `provider_owner_required`. | The web never reads that code. |
| 4 | Staff see no card fields and no change button. They see "Ask your Owner". | Disabled buttons. | A hidden control is the current pattern. |
| 5 | The checklist does not block the card step before the Stripe step. | A locked card step. | The API accepts both orders. |
| 6 | The last step says "Setup is complete". | "Your listings are live". | No response says it for the whole company. |
| 7 | Every Stripe address comes from the API. The web opens it with `window.location.assign`. | Build an address. | The API owns the Stripe calls. |
| 8 | After a Stripe page, the page shows a short wait note and a button "Check again". | A timer that reads again. | Stripe sends the state to the API later. |
| 9 | The portal shows the API message for a `409` or a `422`. | A code for each failure. | The portal is English only. |
| 10 | All times use `providerCompany.service_timezone`, and the banner names the zone. | A fixed zone. | The web never hardcodes a zone. |
| 11 | The web shows API amounts only. It adds no total of its own. | Sum the lines. | The web never computes money. |
| 12 | "Pay this bill" opens `invoice_url`. "Change card" opens the card page. | One button. | A saved card does not charge the bill at once. |
| 13 | A failed read of money data on the dashboard shows a short notice. The rest of the dashboard stays. | The error boundary. | The dashboard also serves other work. |

## Web contract

| Surface | Route | Loader | API module | Auth |
| --- | --- | --- | --- | --- |
| Provider | `/providers` | `clientLoader` | the three money modules, for `active` only | `provider-required-policy` |
| Provider | `/providers/payments` | `clientLoader` | merchant account, billing account, statements | same |
| Provider | `/providers/payments/stripe` | `clientLoader` | merchant accounts | same |
| Provider | `/providers/payments/stripe/connected` | `clientLoader` for the company only | merchant accounts | same |
| Provider | `/providers/payments/card` | `clientLoader` | billing account | same |
| Provider | `/providers/payments/bills/:statementId` | `clientLoader` | statements | same |

Every page exports `meta` with `noindex, nofollow` and a `handle.breadcrumb`.

### API modules

| Module | Method | Call | Payload |
| --- | --- | --- | --- |
| `providers-payments-merchant-accounts-api.js` | `show` | `GET providers/payments/merchant_accounts` | None |
| same | `create` | `POST providers/payments/merchant_accounts` | `return_url`, `refresh_url` |
| same | `createOauthAuthorization` | `POST .../merchant_accounts/oauth_authorizations` | None |
| same | `createOauthConnection` | `POST .../merchant_accounts/oauth_connections` | `code`, `state` |
| `providers-payments-billing-account-api.js` | `show` | `GET providers/payments/billing_account` | None |
| same | `createCardSetup` | `POST .../billing_account/card_setups` | `return_url` |
| `providers-payments-commission-statements-api.js` | `index` | `GET providers/payments/commission_statements` | `page`, `page_size`, `status` |
| same | `show` | `GET .../commission_statements/:statementId` | None |

The answers have these root keys.

| Call | Root key |
| --- | --- |
| merchant account `show` and OAuth connection | `merchant_account` |
| merchant account `create` | `merchant_onboarding_handoff` |
| OAuth authorization | `oauth_authorization` |
| billing account `show` | `billing_account` and `commission_rate` |
| card setup | `card_setup_handoff` |
| statements | `commission_statements` with `meta`, or `commission_statement` |

Each handoff holds the Stripe address in `url`.

The return addresses start with `window.location.origin`.

| Call | Field | Path |
| --- | --- | --- |
| merchant account `create` | `return_url` | `/providers/payments/stripe?from=stripe` |
| merchant account `create` | `refresh_url` | `/providers/payments/stripe?link=expired` |
| card setup | `return_url` | `/providers/payments/card?from=stripe` |

### The Stripe page

The page picks its content from `status` and `connection`.

| State | Message | Owner buttons |
| --- | --- | --- |
| `null` | How tourists pay you, and what you need | "Connect my Stripe account" (OAuth), "I do not have Stripe yet" (create) |
| `onboarding`, `created` | Finish your Stripe setup | "Continue on Stripe" (create), "Connect an account I already have" (OAuth) |
| `onboarding` or `restricted`, `oauth` | Fix the account in your Stripe dashboard | "Open Stripe dashboard", "Connect again" (OAuth) |
| `restricted`, `created` | Stripe needs more information | "Continue on Stripe" (create), "Connect an account I already have" (OAuth) |
| `disabled`, reason `application.deauthorized` | Red Cab was removed from your Stripe account | "Connect again" (OAuth) |
| `disabled`, other reason | Stripe turned off this account | "Connect an account I already have" (OAuth), "Continue on Stripe" (create) |
| `verified` | Your Stripe account is connected | "Next: add a card", "Open Stripe dashboard" |
| any other `status` or `connection` | We cannot show the Stripe state | None |

- A `verified` account has no button that changes it.
- `has_requirements_due` adds the line "Stripe asks for more information".
- `?link=expired` adds "The Stripe link ended, so please continue again."
- "Open Stripe dashboard" is a constant link to `https://dashboard.stripe.com`, in a new tab.
- `?from=stripe` shows "This can take a few seconds." and the button "Check again".
- Staff see the state and the Staff text from the table below.

The `status` badge has these labels.

| `status` | Label |
| --- | --- |
| `onboarding` | Setting up |
| `restricted` | Restricted |
| `disabled` | Turned off |
| `verified` | Connected |

The page also shows these texts.

| Place | Text |
| --- | --- |
| State `null`, explanation | Tourists pay you directly on Stripe. The money goes to your Stripe account and then to your bank. Red Cab does not hold your money. |
| State `null`, title of the list | What you need |
| State `null`, item 1 | Your company name and address |
| State `null`, item 2 | The name of the company representative, in kana and kanji |
| State `null`, item 3 | A bank account of the company |
| State `null`, item 4 | An identity document issued in Japan |
| Staff | Only an Owner can connect or change the Stripe account. Ask your Owner. |
| Failed read | We could not load your Stripe account. Please reload the page. |
| No Stripe address, also on the card page | We could not open Stripe. Please try again. |

### The Connect OAuth return page

The page sends `code` and `state` exactly one time.

- The API accepts a `state` only once.
- The call is not in a `clientLoader`, because a loader can run again.
- An effect with a `useRef` guard makes the call.

| Case | What the page does |
| --- | --- |
| `code` and `state`, Owner | Calls the connection, then replaces the address with `/providers/payments/stripe`. |
| `error=access_denied` | Says "You did not allow the connection." It makes no call. |
| `code` or `state` is missing | Says "Please start the connection again." |
| `422` or `409` | Shows the API message and the link "Back to the Stripe account page". |
| Staff | Says "Ask your Owner." It makes no call. |
| Any other `error` value | Says "This Stripe link has ended. Please start the connection again." |
| Another failure | Says "We could not connect your Stripe account. Please try again." |

After a failure, the page removes the query from the address and keeps the message.

- It uses `window.history.replaceState`, so the loader does not run again.
- During the call, it says "We are connecting your Stripe account."
- The API message is the first value that exists: `messages.base`, a field message, `title`, `message`.

### The card page

- It shows the commission rate as a percentage before the button.
  - With `commission_rate: null`, it shows no rate line.
- It says that the Owner types the card on a Stripe page.
- The Owner button is "Add card", or "Change card" when `card_status` is `active`.
- `?from=stripe` follows design decision 8, with the note "A new card can take a few seconds to show."
  - Pull request 2 makes this change, because pull request 1 says "This can take a few seconds."

The card page shows these texts.

| Place | Text |
| --- | --- |
| Page title | Card for the monthly bill |
| Title of the explanation | How Red Cab earns |
| Explanation | You pay nothing to join. Red Cab sends you one bill each month. The bill is a commission on your completed bookings, after refunds. |
| Rate line | The current commission rate is [percent] |
| Card fields | Card, Expires |
| Note for the Owner | You type the card on a Stripe page. Red Cab never sees the card number. |
| Staff, saved card | A card is saved. Ask your Owner to change it. |
| Staff, no card | No card is saved yet. Ask your Owner to add it. |
| Failed read | We could not load your card state. Please reload the page. |

### The setup checklist

The checklist is on the dashboard, for a company with the status `approved`.

| Place | Text |
| --- | --- |
| Title | Finish your setup |
| Step 1 | Red Cab approved your company |
| Step 2 | Connect your Stripe account |
| Step 3 | Add a card for the monthly bill |
| Step badge | Done, Not done |
| Step 2 button, no account | Start |
| Step 2 button, account exists | Continue |
| Step 3 button | Add card |
| Not complete | Tourists cannot see your listings until you finish these steps. |
| Not complete, Staff | The line above, and "Ask your Owner." |
| Complete | Setup is complete. |
| Failed read | We could not load your setup state. Please reload the page. |

The checklist stays on the dashboard after the setup is complete.

### The overview and the bill detail

The overview shows the Stripe state, the card, the rate and the bill list.

- It says "Red Cab sends the bill on the 1st of each month".
- The list uses `ListPagination`, with `page` in the address.

| Statement `status` | Label |
| --- | --- |
| `draft` | Being prepared |
| `open` | Waiting for payment |
| `paid` | Paid |
| `failed` | Not paid |
| `carried` | Added to the next bill |

- `billing_month` is a civil date, so use `DateTimeUtils.formatCivilDate`.
- The detail shows `lines_total_jpy`, `carried_in_jpy`, `carried_out_jpy` and `amount_due_jpy`.
- Each line shows the booking number, the completion date, the amount, the refund, the base, the rate and the commission.
- A line with `kind: "adjustment"` has the label "Later refund".
- The detail shows the invoice link only when `invoice_url` is present.
- On a phone, each line is a stacked block, not a wide table.

### The failed card banner

The banner is on the dashboard and on the overview.

- It reads the statements with `status: "failed"`.
- The hide time of one statement is the later of `grace_ends_at` and `listings_shown_until`.
- The banner uses the statement with the earliest hide time.
- A failed statement with no hide time is used only when no failed statement has one.
  - Then the banner shows the first sentence of the warning and no date.
  - The banner also shows the first sentence only when the Service Timezone is missing.
  - A failed statement never gives "no banner".

| Case | Text | Owner buttons |
| --- | --- | --- |
| Hide time is later than now | We could not charge your card for the [month] bill of [amount]. Your listings are hidden on [date and time] ([zone]), in [n] days. | "Pay this bill", "Change card" |
| Hide time is now or earlier | Your listings are hidden because the [month] bill of [amount] is not paid. Confirmed bookings stay. | "Pay this bill", "Change card" |

- `[date and time]` has the form `10 Dec 2026, 04:03`, in the Service Timezone.
- `[n]` rounds up to whole days.
- Staff see the text and "Ask your Owner to pay this bill."
- The service takes the current time as an argument, so a test can set it.

### The listing page

Add the three codes with these texts.

| Code | Text |
| --- | --- |
| `merchant_account_not_verified` | Connect your Stripe account. |
| `billing_card_not_active` | Add a card for the monthly bill. |
| `unpaid_bill_overdue` | Pay your unpaid Red Cab bill. |

The title of the hidden reasons depends on the listing status.

| Listing status | Title |
| --- | --- |
| `draft` | Tourists cannot see this listing until you fix these items. |
| `published` | Tourists cannot see this listing. |

Three codes do not turn Publish off: `no_active_pricing_policy`, `billing_card_not_active` and `unpaid_bill_overdue`.

- Every other code turns it off, and also a code that the web does not know.
- The page still shows every reason.

### The provider booking pages

- The list shows `gross_amount_jpy` with the label "Amount", in place of "Net payout".
- The detail removes the rows "Net Payout Amount Jpy" and "Payout Queued At".
- The constants remove the status `payout_queued` and its filter option.
- The provider copy text removes `net_payout_amount_jpy`.

### Files to create or modify (Web)

Pull request 1 is the setup.

- `app/provider.routes.js`: the routes `payments/stripe`, `payments/stripe/connected` and `payments/card`.
- `app/routes/provider/provider-payments-stripe-page.jsx`, `provider-payments-stripe-connected-page.jsx` and `provider-payments-card-page.jsx`.
- `app/api/providers-payments-merchant-accounts-api.js` and `providers-payments-billing-account-api.js`.
- `app/domains/payments-provider-merchant-account/` and `app/domains/payments-provider-billing-account/`.
- `app/domains/providers-company/providers-company-setup-checklist-view.jsx`.
- `app/routes/provider/provider-dashboard-page.jsx`: the checklist.
- `app/domains/catalog-listing/`: the constants and `canPublish`.

Pull request 2 is the bills.

- `app/provider.routes.js`: the routes `payments` and `payments/bills/:statementId`.
- `app/routes/provider/provider-payments-page.jsx` and `provider-payments-bill-detail-page.jsx`.
- `app/api/providers-payments-commission-statements-api.js`.
- `app/domains/payments-commission-statement/`: the constants, the service, the views and the banner.
- `app/routes/provider/provider-dashboard-page.jsx`: the banner and the link "Payments".
- `app/domains/bookings-booking/`: the payout words.

## Data / domain touchpoints

- Bounded context: PAY, with two corrections in CAT and BKG.
- The web stores nothing.

## Worked example

1. Taro opens the dashboard and sees two steps that are not done.
2. He chooses "Connect my Stripe account" and clicks Allow on Stripe.
3. The return page sends `code` and `state`, then opens the Stripe page with "connected".
4. He saves a card on Stripe, returns, and chooses "Check again".
5. The dashboard says "Setup is complete".
6. Later a charge fails, and the banner gives the hide date and "Pay this bill".

## Out of scope

- Team pages and tourist pages.
- Japanese text.
- A portal navigation bar.
- An action that charges a failed bill again.
- A name of the Stripe account, which the API does not give.

## Known limits

- The web server log records the OAuth `code` and `state`.
  - The `state` works once, and the `code` needs the Red Cab secret key.
- "Hidden now" uses the clock of the browser.
- The bill emails use their own time zone setting, and its default is Japan time.

## Tasks

### Web

- [x] Pull request 1: setup.
- [x] Pull request 2: bills.
- [x] Pull request 2: the new wait note on the card page.

### Docs

- [x] Set spec `status: implemented` after merge.

## Acceptance criteria

- [ ] An Owner finishes the setup from the dashboard.
- [ ] Staff see no card field, no change button and no invoice link.
- [ ] The return page makes one connection call, and none after a denial.
- [ ] Each state of the Stripe table has a test.
- [ ] The banner has a test for both cases, an open "show again" window and two failed statements.
- [ ] Publish is on when the only reason is `billing_card_not_active`.
- [ ] No provider page shows the word "payout".
  - "Payouts to your bank" on Stripe is not part of any page.
- [ ] The pages work at a width of 375 pixels.
- [ ] No client-side money calculation.

## Verification

```bash
npm run lint
npm run test
npm run build
```

## Review record

| Date | Reviewer | Outcome |
| --- | --- | --- |
| 2026-12-08 | Opus review of the design claims | The plan holds, with six changes that the principal developer approved. |
