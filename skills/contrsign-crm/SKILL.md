---
name: contrsign-crm
description: Use for any work in a ContrSign contractor CRM through its tools — finding a customer, reading a record, changing one, or sending something — so records are found by the right id, changes stay inside the connected location, and nothing reaches a customer by surprise. The ground rules every other ContrSign skill builds on.
---

# Working in ContrSign

ContrSign is a contractor's CRM. A job moves through it in this order:
lead (the customer) → appointment → estimate → contract → project, with
invoices and payment requests along the way.

## Before you act

- **Know the location.** A connection made by signing in works in one
  location of the company, and says which one when it starts. If the person
  asks about another location, say this connection does not cover it.
- **Know the level.** The person chose what this connection may do: look
  only; look and make changes; or look, change and send to customers. Only
  tools that level allows are offered. If a tool for the request is missing,
  say what the connection cannot do rather than working around it.
- **Find the record first.** Tools take a record's long `id`, not the number
  on screen (L-0107, EST-0042) and not a name. Start from `global_search`
  with the name, phone, email or number, then use the id it returns. If two
  customers match, ask which one.
- **Each id is one kind of record.** A note's id goes to the note tools, a
  follow-up's id to the follow-up tools. For everything on one customer use
  `get_lead_activity` with the lead's id; for everything on one job use
  `get_project_full`.
- **Dates are the office's.** "Today" and "tomorrow" are the office's
  calendar days. Pass dates as YYYY-MM-DD and times as the office's clock
  ("9:30 AM" or "14:00").

## Doing the work

- **Read before you answer about money.** For "what is unpaid on this job",
  use `get_project_full` or `list_payment_requests` for the project; do not
  estimate from the contract alone.
- **Create, then let the person review.** Estimates, contracts, invoices and
  payment requests are created as drafts. Say that a draft was created and
  what its total is.
- **A line item's `amount` is the unit price** and `qty` multiplies it.
- **Sending reaches a real person.** The send tools email or text a customer
  or contractor and cannot be undone. Send only when the person asked for it,
  and name what will go out and who will receive it first.
- **The office may ask to confirm a send.** A location can have the person
  confirm each send in their own app before it goes out. If a send comes back
  "Not sent", nothing went out: tell the person, and send again only if they
  ask.
- **Payments are records.** No tool charges a card or moves money. The
  payment tools record a payment or refund that already happened, or send the
  customer a request to pay.
- **Delete means archive.** Notes, tasks and expenses can be archived. Leads
  cannot be deleted through the tools.
- **An approval request is not a failure.** A result that says it was
  queued for approval means the office requires a sign-off and a request
  was filed. Say so, and run the same call again only after the person says
  it was approved.

## Writing to customers

- Write in the customer's own language when the conversation shows it.
- Never say or hint that the office knows whether or when the customer
  opened, viewed or read a document, or that they started to sign. Those
  facts are for the office's eyes only.
- A customer's own act may be named: they approved, signed, paid or wrote.

## When a call is refused

The error says what was sent and what the tool takes, and for an id of the
wrong kind, what that id really is. Correct the call from the error instead of
repeating it. If a feature is switched off for the location, say so; it is
changed in ContrSign's settings, not from here.
