---
title: "Make the instructions and the schema comments match the money flow"
sidebar_label: "API · Money flow text"
issue: "https://github.com/markmamba/red-cab-api/issues/366"
repos:
  - red-cab-api
status: implemented
phase: 2
context: PAY
related:
  - "docs/30-49-domains/34-payments/payments-decisions.md"
  - "docs/60-69-initiatives/61-2026/implementation-specs/pay/api-360-refunds-and-disputes.md"
  - "docs/60-69-initiatives/61-2026/implementation-specs/pay/api-362-monthly-commission-bill.md"
---

## TL;DR

- Changes text that still describes payouts, or a refund that Red Cab calculates.
- Changes 12 database comments with one new migration, and the matching DBML notes.
- Changes three error messages that a provider reads.
- Does NOT change a column, a route, a response shape or any logic.
- Does NOT rename the column `net_payout_amount_jpy`.
- Breaking change: No.

## Problem

The instructions and the schema comments disagree with the merged code.

- An engineer or a coding agent reads them first and builds the old flow again.
- `AGENTS.md` says that Payments owns payouts.
- The comment on `payments_refunds.amount_jpy` says that Red Cab calculates the refund from the booking.
  - The code copies the amount from a Stripe event in `app/domains/payments/refunds/create_from_event_service.rb`.

| Word | Meaning |
| --- | --- |
| provider company | The model `Providers::Company`, which is the seller. |
| refund record | One row of the table `payments_refunds`. |
| reversal | A refund that Red Cab starts when a paid checkout session cannot become a booking. |
| monthly bill | One `Payments::CommissionStatement` of one provider company. |

## User stories

- US-1: As a developer, I want instructions that match the code, so I build the correct money flow.
- US-2: As a provider owner, I want the error to name Stripe, so I know what to set up.

## Governing docs

| Kind | Document | Why |
| --- | --- | --- |
| Decision | [Payments D1 — The provider is the seller](/docs/30-49-domains/payments/payments-decisions/#provider-is-seller) | Red Cab sends no payout. |
| Decision | [Payments D4 — The commission base](/docs/30-49-domains/payments/payments-decisions/#commission-base) | The bill subtracts refunds. |
| Decision | [Payments D5 — The provider owns the cancellation policy](/docs/30-49-domains/payments/payments-decisions/#cancellation-policy-owner) | Red Cab calculates no refund. |
| Decision | [Payments D11 — The monthly bill counts completed bookings](/docs/30-49-domains/payments/payments-decisions/#monthly-bill-rules) | The bill reads the copied rate. |
| Decision | [Payments D16 — Connect OAuth](/docs/30-49-domains/payments/payments-decisions/#existing-account-oauth) | An Owner can connect an existing Stripe account. |
| Schema | The files in `red-cab-api/docs/db/` | Column notes. |
| Convention | The file `red-cab-api/db/AGENTS.md` | A comment change needs a new migration. |

## Design decisions

| # | Decision | Alternatives considered | Rationale |
| --- | --- | --- | --- |
| 1 | Change every stale statement, and not only the lines of the issue. | The issue list only. | Old refund formulas would stay in the schema. |
| 2 | One migration changes all comments, with `from:` and `to:`. | One migration for each table. | The change is one idea, and a rollback restores the old text. |
| 3 | No text says "Red Cab never refunds". | Say it. | `Payments::Charges::ReverseService` starts a reversal, and the ruling is still an open question. |
| 4 | Keep the name `net_payout_amount_jpy`. | Rename it now. | The API response holds it, so the web must change too. |
| 5 | Change the three error messages in this issue. | A new issue. | A provider reads them today. |

A refund record has three sources, and every new text must allow all three.

1. Hana pays ¥50,000, and Taro refunds ¥8,000 in Stripe.
   - A Stripe event creates a refund record of ¥8,000 with `reason: "provider_refund"`.
2. Hana's bank closes a dispute of ¥50,000 as lost.
   - The system records ¥42,000 with `reason: "dispute_lost"`, which is the amount not yet refunded.
3. Another tourist pays, and no booking can be made.
   - Red Cab reverses the full payment, and the refund record has no booking.

## Instruction text

Replace each old text with the new text.

| ID | File and line | Old | New |
| --- | --- | --- | --- |
| A1 | `AGENTS.md:122` | Charges, refunds, payouts, provider webhooks, commission rate settings | Direct charges, refund records, billing accounts, the monthly commission bill, provider webhooks, commission rate and unpaid bill settings |
| A2 | `AGENTS.md:261` | **Payments reads snapshots only.** Charge, refund, and payout managers take a `booking:` and read frozen snapshots. They never recompute commission from live settings. | **Payments reads snapshots only.** A charge copies its amount from the checkout session. The monthly bill job reads the commission rate copied onto each Booking. Payments never reads the live rate setting for an existing sale (Payments D3, D4, D11). |
| A3 | `db/AGENTS.md:14` | (charges, refunds, payout queue, provider events, commission rates) | (merchant and billing accounts, charges, refund records, commission statements, provider events, commission rate and unpaid bill settings) |
| A4 | `db/AGENTS.md:53` | (gross, commission, net, payout) | (gross, commission, net) |

The files below are in `.claude/skills/review-rails-style/rules/`.

| ID | File and line | Old | New |
| --- | --- | --- | --- |
| A5 | `domain-accuracy.md:20` | only an owner can change the payout account | only an owner can change the Stripe account |
| A6 | `domain-accuracy.md:65` | Payments commission and payouts | Payments commission and monthly bills |
| A7 | `domain-accuracy.md:164` | Payments reads booking snapshots only (`booking:` argument). | Payments reads the copied snapshots only. |
| A8 | `domain-accuracy.md:242` | in a charge, refund or payout Manager | in a charge, refund or monthly bill Manager |
| A9 | `domain-accuracy.md:269` | The provider is paid 1 yen less | Red Cab bills 1 yen too much |
| A9 | `domain-accuracy.md:277` | every payout with a fractional commission is off by 1 yen | every bill line with a fractional commission is off by 1 yen |
| A10 | `security.md:217` | or payout data | or commission data |
| A11 | `database-migrations.md:355` | (gross, commission, net, payout) | (gross, commission, net) |
| A12 | `database-migrations.md:517` | One charge for one booking. Written from the booking snapshots; amounts never change after create. | One payment attempt for one checkout session. The amount is copied from the session and never changes. |

## Database comments

The migration `db/migrate/20261207090000_update_money_flow_comments.rb` sets these comments.

| ID | Table or column | New comment |
| --- | --- | --- |
| B1 | `payments_refunds` (table) | Aggregate root: Refund. A record of money that went back to the tourist: a refund that the provider company made in Stripe, a lost dispute, or a reversal of a payment with no booking (Payments D4, D5). |
| B2 | `payments_refunds.amount_jpy` | Whole JPY returned to the tourist. A provider refund copies the amount of the Stripe event. A lost dispute holds the smaller of the dispute amount and the amount not yet refunded. A reversal holds the full charge amount. Red Cab applies no cancellation policy (Payments D5). The refunds of one booking cannot pass its gross amount (FIN-4). CHECK > 0 |
| B3 | `payments_refunds.bookings_order_id` | FK → bookings_orders.id. Set on every refund of a Booking, and not unique, because one Booking can have many refunds. NULL only on a charge reversal, when a check failed after payment and no Booking exists (CON-2, spec api-214). One reversal for each charge |
| B4 | `payments_refunds.reason` | Why the row exists, for example provider_refund or dispute_lost. A reversal holds the reason of the failed check. It does not set the amount |
| B5 | `payments_refunds.status` | rails_enum(:pending, :succeeded, :failed). Only a Stripe event makes a refund final (FIN-11). The monthly bill counts :succeeded only (Payments D4) |
| B6 | `payments_provider_merchant_accounts.providers_company_id` | FK → providers_companies.id. UNIQUE: one Stripe account for each provider company (Payments D1, D2). No row means not onboarded, and there is no :not_started status |
| B7 | `payments_provider_merchant_accounts.default_currency` | Currency of the Stripe account. It must be JPY (PAY-1, AMB-025) |
| B8 | `catalog_cancellation_policy_tiers.refund_percentage` | Whole percent 0..100 that the policy of the provider company shows for this window. Red Cab calculates no refund (Payments D5) |
| B9 | `bookings_cancellation_tier_snapshots.refund_percentage` | The same text as B8. |
| B10 | `bookings_checkout_sessions.pricing_mode_snapshot` | rails_enum(:per_person, :per_vehicle). Copied from the PricingPolicy at freeze time. Drives CON-6 seat consumption |
| B11 | `bookings_orders.refunded_at` | The time when the refunds of a completed booking reached its gross amount, from Stripe refunds or a lost dispute (Payments D4). Mandatory when :refunded |
| B12 | `bookings_orders.status` | rails_enum(:pending, :confirmed, :completed, :cancelled, :refunded). B2C card path created in :confirmed (BKG-10). :pending is corporate / pre-payment (AMB-027). When the refunds reach the gross amount, :confirmed moves to :cancelled and :completed moves to :refunded. The monthly bill counts completed bookings (Payments D11) |

## DBML notes

Each note of B1 to B12 gets the same text in its split file and in `docs/db/redcab.dbml`.

- B1 replaces the first paragraph of the `payments_refunds` table note.
- The paragraph "A REFUND IS A NEW FACT" stays.

The notes below exist only in the DBML files.

| ID | File and place | New text or change |
| --- | --- | --- |
| C1 | `payments.dbml`, header | "the Refund stub" becomes "the refund records, the billing accounts and the monthly bill". "transfer destination" becomes "the seller". Delete "RefundIssued admin alerts". |
| C2 | `payments.dbml`, project note | "a further payout attempt" becomes "a new bill line". |
| C3 | `payments.dbml`, rate setting note | "No charge, payout, or refund ever re-reads this table" becomes "No charge, refund or bill reads this table again". |
| C4 | `payments.dbml`, merchant account heading and note | "merchant destination" becomes "Stripe account". Add: "An Owner can connect an existing Stripe account (Payments D16)." |
| C5 | `payments.dbml`, refund heading | "Refund — money that went back to the tourist (Payments D4, D5)". Delete the line about the Phase 1 stub. |
| C6 | `bookings.dbml`, header | "charge / payout / refund read" becomes "the charge and the monthly bill read". |
| C7 | `bookings.dbml`, `providers_companies` stub | "payout routing" becomes "the monthly bill". |
| C8 | `bookings.dbml`, `bookings_orders` lifecycle | The two refund notes become "a full refund that the provider makes in Stripe, or a lost dispute". |
| C9 | `bookings.dbml`, `bookings_orders` money note | "charge, payout, or refund movement" becomes "charge or refund movement". |
| C10 | `bookings.dbml`, tier snapshot note, last paragraph | "The tourist reads these rows as the policy of the provider company. Red Cab calculates no refund (Payments D5). A later edit of a Catalog tier does not change an existing Booking (FR-BKG-015)." |
| C11 | `providers.dbml:109` | "the payout account" becomes "the Stripe account, the card". |
| C12 | `identities.dbml:81` | "reviews or payouts" becomes "reviews or bills". |

The file `redcab.dbml` also gets these changes (C13).

- Make the matching C1 to C12 changes where the same text exists.
- Copy these notes from the split files, because `redcab.dbml` holds older text.
  - `bookings_checkout_sessions`: `cancellation_free_cutoff_hours` and `cancellation_fee_percentage`.
  - `bookings_orders`: the two columns above, `status`, `cancellation_reason` and `cancellation_initiator`.
  - `payments_provider_events.canonical_event_type`.
- Line 883: "Verified provider and payout" becomes "Verified provider and Stripe account".
- Line 1407: "Payout-queue sweep over completed bookings (LC-6, T3)" becomes "Monthly bill lookup of completed bookings (Payments D11)".
- Line 2036: delete "the payout interlock check and".
- Line 2045: delete the words about payout states.

## API contract

No route, request or response changes shape.

| ID | File | New message |
| --- | --- | --- |
| D1 | `providers_create_manager.rb:40` | Your Stripe account is already set up. |
| D2 | `providers_create_validator.rb:51` | Please complete provider registration before you connect Stripe. |
| D3 | `providers_create_validator.rb:61` | Your provider account must be approved before you can connect Stripe. |

The three files are in `app/domains/payments/provider_merchant_accounts/`.

### Files to create or modify (API)

- `AGENTS.md`, `db/AGENTS.md`
- `.claude/skills/review-rails-style/rules/` (`domain-accuracy.md`, `security.md`, `database-migrations.md`)
- `db/migrate/20261207090000_update_money_flow_comments.rb`, `db/schema.rb`
- `docs/db/` (`payments`, `bookings`, `catalog`, `providers`, `identities` and `redcab` `.dbml` files)
- The two files of D1 to D3.

## Data / domain touchpoints

- Bounded contexts: Payments, Bookings, Catalog, Providers, Identities.
- Transaction boundaries: none.
- Snapshots: no change.

## Out of scope

- A rename of `net_payout_amount_jpy`.
- The value `settlement_model: "deferred_platform_release"` of the fake provider, which is behaviour.
- The columns `payouts_enabled` and `transfers_capability`, which are true Stripe facts.
- The words "payout account" on the IAM pages.
- A ruling for the reversal.

## Tasks

### API

- [x] Edit the instruction text (A1 to A12).
- [x] Add the migration and update `db/schema.rb` (B1 to B12).
- [x] Edit the DBML notes (C1 to C13).
- [x] Edit the three messages (D1 to D3).

### Docs

- [x] Update `domain-to-code-mapping.md`, `backend.md` and `datetime-and-timezones.md`.
- [x] Reword the lost dispute question on the payments decisions page.
- [x] Set spec `status: implemented` after merge.

## Acceptance criteria

- [x] `AGENTS.md` and `db/AGENTS.md` hold the word "payout" only inside the name `net_payout_amount_jpy`.
- [x] The diff of `db/schema.rb` changes only the version line, one table comment and 11 column comments.
- [x] The migration rolls back and runs again with no other diff.
- [x] `bin/rails test` and `bundle exec rubocop` pass.

## Verification

```bash
bin/rails db:migrate && bin/rails db:rollback && bin/rails db:migrate
bin/rails test
bundle exec rubocop
git grep -ni payout -- AGENTS.md db/AGENTS.md docs/db .claude/skills app/domains/payments
```

## Review record

| Date | Reviewer | Outcome |
| --- | --- | --- |
| 2026-12-07 | Mark | Approved the scope and the recommendations. |
