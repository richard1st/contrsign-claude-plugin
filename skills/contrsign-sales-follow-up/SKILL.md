---
name: contrsign-sales-follow-up
description: Use when someone asks which estimates or contracts are still waiting on a customer, who to call or chase next, what is about to expire, to draft a check-in or follow-up message, to set a reminder to call back, or to mark a lead lost in ContrSign.
---

# Following up on open sales in ContrSign

## What is waiting

- Estimates out with customers: `list_estimates` with `status: "SENT"`, and
  again with `status: "VIEWED"`. `status: "EXPIRED"` lists offers that ran
  out.
- Contracts out for signature: `list_contracts` without `status`, keeping
  the rows whose status is SENT or VIEWED. The status filter takes SENT
  but not VIEWED, so filtering by it leaves contracts out.
- One customer's whole story: `get_lead_activity` with the lead's id, and
  `get_sms_thread` for what was last said by text.

## Who comes first

Order the list by what the person can act on today:

1. A customer who wrote and has no answer.
2. An offer whose `validUntil` is close, or has just passed.
3. A document sent days ago with no contact since.
4. A follow-up that is due.

`get_estimate` and `get_contract` also report whether and how often the
customer looked at the document. Use that to decide who is worth a call
now. It is for the office only — see the next section.

Give each line the customer, the document and its total, what happened
last, and one next step.

## Writing to the customer

**Never say or hint that the office knows the customer opened, viewed or
read a document, how often, or when — or that they started to sign.** Not
"I saw you had a chance to look", not "since you opened it yesterday". A
check-in is written as if no such thing were known: ask whether they have
questions, offer a call, mention the offer's last day if one is near.

What the customer did in the open may be named: they approved, signed,
paid, wrote or asked for a change.

Keep it short, in the customer's language, from a person — no pressure and
no invented deadline or discount.

## Acting on it

- Show the person the draft first, and send only on the person's word:
  `send_customer_message` (a text to the lead's phone).
- An expired estimate goes out again with `send_estimate` and a new
  `validUntil`.
- A reminder to call back: `create_followup` with `leadId`, `title` and
  `dueDate`. When done, `update_followup` with `status: "COMPLETED"`.
- A call that happened: `add_note` on the lead with what was said.
- The customer said no: `update_lead_status` with `status: "LOST"`
  (exactly, in capitals) and a `reason` in the customer's words. It closes
  the lead's open follow-ups.
  Ask before marking a lead lost.
- The customer said yes: see the contracts skill.
