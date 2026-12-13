---
name: contrsign-contracts
description: Use when a contract, a change order or a discount has to be drafted, scheduled for payment, sent for signature or recorded as signed in ContrSign — from an approved estimate or from scratch — without sending or signing anything the person did not ask for.
---

# Contracts, change orders and discounts in ContrSign

## Draft a contract

`create_contract` with `leadId`, `title` and `items` (same shape as an
estimate's lines: `amount` is the unit price, `qty` multiplies it).

- **From an estimate:** pass its `estimateId`. Read the estimate first
  (`get_estimate`) and carry its lines.
- **From scratch:** leave `estimateId` out. A matching draft estimate is
  created with the contract in the same call — do not create one first.
- `startDate` / `endDate` are the work window; `validUntil` is the offer's
  last day; `signerContactId` names who signs when it is not the main
  contact.

It is a draft. Nothing reaches the customer.

## The payment schedule

Leave `paymentStages` out and the contract gets a compliant default. To set
one, each stage has a `name`, a `type` (down payment, milestone or final
payment) and an `amount` or `percentage`; together they must equal the
contract total. The down payment is checked against the legal limit of the
customer's state — if it is refused, lower it; do not split it to get
around the limit. `set_contract_schedule` replaces the schedule on a
contract whose status is DRAFT or SENT; on any other it is refused, and
the schedule is then changed in the app.

## A change order

More or less work on a signed job is a change order: `create_contract` on
the same lead with `kind: "CHANGE_ORDER"` and only the lines that change. A
credit is a negative line.

## A discount

`create_discount` adds a draft discount to an estimate, a contract or a
project (`list_discounts` shows the ones there). Then either
`send_discount` (the customer signs it) or `approve_discount` (staff
approval, where the person is allowed). `update_discount` changes one and
`cancel_discount` withdraws one, until it has been applied to a payment
request; both are refused for a discount on a contract that is already
signed. Changing the amount or wording of an approved discount sends it
back to draft, to be approved or signed again — say so first. On `create_contract`, a `discount` comes off the total, so a
schedule must add up to the total after it.

## Send for signature

`send_contract` texts and emails the customer the signing link. Name the
contract, its total and who receives it, and send on the person's word.
`get_contract_link` returns the link instead.

Only an unsigned contract can be changed (`update_contract`). The standing
terms printed on a contract are the office's own text and are not changed
from here.

## Recording a paper signature

`sign_contract` is **not** the customer signing. It records that the office
holds a contract signed on paper. It marks the contract signed, opens the
job (the project) and marks the lead won. Use it only when the person says
the signed paper exists, and say what it will do first. To have the
customer sign electronically, send the contract instead.

## After signing

The job now exists: see the running-a-job and getting-paid skills.
