---
name: contrsign-estimates
description: Use when an estimate or proposal has to be written, changed, re-priced, renewed or sent in ContrSign — turning visit notes or a scope of work into priced line items the customer can read, on a draft the office reviews before it goes out.
---

# Estimates in ContrSign

An estimate belongs to a lead. It is created as a draft; nothing reaches
the customer until it is sent.

## Before writing

1. Find the customer: `global_search`, then the lead's id.
2. Read what is already there: `list_estimates` with `leadId`. Change an
   open draft rather than adding a second one for the same work.
3. Learn the office's prices and wording: `list_services` is their priced
   service list. Use their prices; never invent one. If a price is not
   there, ask.
4. `list_estimate_templates` lists the office's designs; pass one as
   `templateId` if the person names it.

## Write it

`create_estimate` with `leadId`, `title`, and `items`. Each item:

- `title` — the line's name, as the customer will read it.
- `scope` — what is included. A short opening sentence, then one bullet per
  piece of work, then "Not included:" where it matters. Plain text is fine:
  lines starting with "-" become bullets.
- `amount` — the **unit price**. `qty` multiplies it (default 1).
- `taxable` — whether sales tax applies to the line.

Leave `taxRate` out: the rate is worked out from the job's city and state.
`validUntil` is the offer's last day. A payment schedule (`paymentStages`)
is optional and must add up to the estimate's total.

Write the scope in the language the customer is written to. One line per
trade or room reads better than one long line.

## Change it

`update_estimate` works until the customer has decided. Passing `items`
replaces all the lines, so send the full list, changed. An accepted,
rejected or expired estimate is locked.

A photo on a line: `add_line_item_photo` (needs the office's Google Drive
connected).

## Send it

- `send_estimate` texts and emails the customer the link. Say what will go
  out, to whom and for how much, and send only on the person's word.
- An expired estimate is sent again with a new `validUntil` of today or
  later.
- `get_estimate_link` returns the link itself, for the person to send their
  own way.

After creating or changing an estimate, state its number, its total and
that it is a draft (or that it was sent, and how).

## When the customer says yes

The contract is made from the estimate: see the contracts skill.
