# Doc templates

Per-issue shipping design is not a `write-doc` page. Use `implementation-specs/` in this repo.

Contents:
- The facts ledger (all doc types)
- Explainer
- Decision entry
- Domain page, with the front door and the model page
- Engineering convention
- Feature design doc
- Runbook

Every section has two parts: what goes in it, and a filled example.
- The examples of the runbook are illustrative. The names in them are not real columns or rulings.
- A section with nothing to say is left out, and no section is renamed.

## Facts ledger (all doc types)

Write `scratchpad/facts-{slug}.md` before the draft. One row per fact.

```markdown
# Facts: {slug}

| # | Fact | Source | Checked | In the page |
| --- | --- | --- | --- | --- |
| 1 | | doc path, code path, or "user stated" | code / user / derived / unverified | section name, after draft |
```

- Checked: how the fact was confirmed.
- In the page: empty until the draft exists; then section + row or step (not line numbers).
- Proposed rules go to `## Open questions` as "proposed, not agreed".

## Explainer (`74-explainers/`)

```markdown
---
title: "{Plain title}"
description: "{One sentence for SEO and sidebar.}"
---

## TL;DR

-

## About this document

Non-normative explainer. Authoritative rules live in requirements and business rules.

| Topic | Document |
| --- | --- |
| Glossary | [Glossary](/docs/70-79-business/business-rules/glossary) |
| | |

---

## {First section}

```

Section hints:

- **TL;DR**: At most five bullets, one fact each. Write last.
- **Body sections**: plain-English prose. Link decision entries and glossary terms instead of redefining them.
- **Diagrams**: Use skill `mermaid-diagram`. One sentence summary above each diagram.

## Decision entry (`{domain}-decisions.md`)

Add the entry at the end of the numbered entries, before *Open questions*.

```markdown
## D{n} — {Title} ({YYYY-MM-DD}) \{#{slug}\}

{One sentence: the ruling.}

- {One rule. One sentence.}
- {Another rule.}
- Replaces: {Only when it replaces a ruling that the code still follows.}
- Structure: [{Model page}](./models/{page}.md)

### Why \{#{slug}-why\}

- {The use case or the problem. One sentence.}

### What changes with it \{#{slug}-changes\}

- {A lasting effect on code, data or another domain.}

### Options we did not choose \{#{slug}-options\}

| Option | Why not chosen |
| --- | --- |
| {Option} | {Reason} |
```

Section hints:

- **Number**: the last number plus one. Never reuse a number and never renumber.
- **Date**: the day the principal developer approved the ruling.
- **Anchor**: the slug never changes after the entry is published.
- **Small entry**: a short ruling may omit the three sub-sections. A big ruling keeps all three.
- **Rule index**: add one row to the *Rule index* table of the front door.
- **Old rules**: name an old rule only in a *Replaces* bullet.

## Domain page (`{nn}-{domain}/`)

The front door is `index.md`. A model page is `models/{slug}.md`. A use-case page is `use-cases/{slug}.md`.

Front door skeleton:

```markdown
---
title: {Domain} domain
sidebar_label: {Domain} domain
sidebar_position: 1
description: Start here. {One sentence.}
doc_type: domain-overview
normative: {false while draft, true when current}
status: {draft | current}
context: {domain}
last_reviewed: {YYYY-MM-DD}
---

## TL;DR \{#{domain}-overview\}

-

## About this document

| Topic | Document |
| --- | --- |
| Precedence of documents | [Documentation system](../../00-09-meta/conventions/documentation-system.md#precedence) |
| Rulings | [{Domain} decisions](./{domain}-decisions.md) |
| Column truth | The DBML file in `red-cab-api/docs/db/` |

## Words used in this doc \{#words\}

## The model on one page \{#model\}

## Reading order \{#reading-order\}

## Rule index \{#rule-index\}

## Do not do \{#do-not-do\}

## Open questions \{#open-questions\}
```

Model page skeleton:

```markdown
---
title: {Model name}
sidebar_label: {Short label}
description: {One sentence.}
doc_type: model-spec
normative: true
status: current
context: {domain}
last_reviewed: {YYYY-MM-DD}
---

## TL;DR

-

## About this document

| Topic | Document |
| --- | --- |
| Rulings | [{Domain} decisions](../{domain}-decisions.md#{slug}) |
| Column truth | The DBML file in `red-cab-api/docs/db/` |

## Words used in this doc \{#words\}

## Structure \{#structure\}

## States \{#states\}

## Contract \{#contract\}

## Worked example \{#worked-example\}
```

Section hints:

- A model page holds what stays true after the spec ships: tables in words, states, the endpoint contract and payloads.
- A model page links to the decision entry for the reason. It does not repeat the reason.
- Move content here from an implementation spec when the spec reaches `implemented`.
- A front door of a new domain starts with `status: draft` and with *First questions* in place of the rule index.

## Engineering convention

Follow the nearest page in the same folder for heading order. Include links to `domain-to-code-mapping.md` when the page affects api or web layout.

Skeleton when no sibling exists:

```markdown
---
title: "{Convention title}"
description: "{One line.}"
---

## TL;DR

-

## About this document

| Topic | Document |
| --- | --- |
| Domain to code | [Domain to code mapping](/docs/20-29-backend/conventions/domain-to-code-mapping) |

---

## When to use this

## Rules

## Examples

## Related docs
```

## Feature design doc (`30-49-domains/{nn}-{domain}/{feature}.md`)

Use it to say what one feature does, before any issue exists.
- The readers are engineers and the business owner.
- One page per feature, and every later change edits the same page.
- A new feature gets a new page under its domain.
- The page holds no technical design.
  - No table, column, service, file, route or error code appears on it.
  - The GitHub issue holds the technical approach, the database changes and the money handling.
- A ruling that changes also gets a decision entry, and the page links to it.

The sections, in this order, and no others:

```markdown
# {Feature name, a noun phrase}

{One sentence: what the feature lets a person do.}

**Status: Planned.**         (or Live)

## TL;DR                      (only when the page passes 1,000 words)
## Words used in this doc
## Problem
### Worked example: {one person}
## Context
## User stories
## Rules
### Money                     (only when the feature moves money)
## Direction
### Worked example: {the same person}, after the change
### What {the person} sees    (only when the screen has more than one state)
## Rejected options
## Out of scope
## Open questions
## Related decisions
```

| Section | What goes in it |
| --- | --- |
| Status line | `Planned` when nobody can use the feature, `Live` when they can. On a live page, a new rule ends with "(planned)". |
| TL;DR | At most five bullets, one fact each. Write it last. |
| Words used in this doc | A table with Word and Meaning, usually 3 to 6 rows. |
| Problem | Who suffers and what they suffer, then the goal. |
| Context | What happens today and what limits the design, in a few bullets. |
| User stories | `US-1: As {role}, I want {goal}, so {reason}.` The role is a person, never "a user". |
| Rules | A table with Rule, Applies to and Example. `Applies to` holds a story number or "always". |
| Money | The same table, for who pays, who refunds and how much. Examples use yen amounts. |
| Direction | The solution in business words, then one bullet for each change a person sees. |
| Rejected options | A table with Option and Why it lost. |
| Out of scope | One line for each thing the feature does not do. |
| Open questions | A table with Question, Who answers and Status. A rule that nobody agreed is "proposed, not agreed". |
| Related decisions | One link for each decision entry behind the rules. |

- A section with nothing to say is left out.
- Aim for under 120 lines.
- A full example is the page `docs/30-49-domains/33-bookings/cancellation-requests.md`.

## Runbook (`90-99-engineering-meta/` or the area it belongs to)

A runbook holds the steps a person runs by hand, so the next person runs them the same way.
- Each step is one action, with its command or click under it.
- The check after the steps says what a good result looks like.

```markdown
# {Task, a verb phrase: Deploy red-cab-api to staging}

## Words used in this runbook
## When to run this
## Before you start
## Steps
## Check the result
## If it goes wrong
## Who to tell
```

- `## When to run this`: the trigger, in one sentence, and who asks for it.
- `## Before you start`: the access you need, the backup you take, and the person you tell first.
- `## Steps`: numbered, one action each, with the command in a fenced block under the step.
- `## Check the result`: the command or screen that shows the task worked, with the expected value.
- `## If it goes wrong`: how to undo each step, in reverse order.
- `## Who to tell`: the people or channels that need to know it is done.
