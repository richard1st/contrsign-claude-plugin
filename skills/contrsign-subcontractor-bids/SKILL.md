---
name: contrsign-subcontractor-bids
description: Use when work on a ContrSign job goes to a subcontractor — drafting a bid for a contractor, sending it, answering their counter-offer, changing an agreed price, recording what was paid to them or what was bought on their behalf, and seeing what is still owed to a contractor.
---

# Subcontractor bids in ContrSign

A bid is the office's offer of work to a subcontractor, on one job. It goes
draft → sent → accepted (or countered) → paid out.

`list_bids` lists the bids and their state; `get_bid` reads one.

## Draft

1. Find the job (`global_search`, then the project's id).
2. `list_contractors` — the office's contractors with their contact
   details. Use the saved name, email and phone.
3. `create_bid` with `projectId`, `vendorName`, `amount`, and a `title` and
   `description` of the work. It is a draft.
4. `update_bid` changes it until the contractor has answered.

## Send

`send_bid` emails or texts the contractor their link (`deliver` picks the
way; "none" only makes the link). It reaches a real contractor and fixes
the offered price: name the contractor, the job and the amount, and send on
the person's word. An expired bid is sent again with a new `expiresAt`.

## Their answer

- They countered: `accept_bid_counter` takes their price and terms;
  `reject_bid_counter` declines — quietly by default; `mode: "notify"`
  with a `message` also tells the contractor, when the person asks for
  that.
- Agreed by phone or on paper: `mark_bid_accepted`.
- Not going ahead: `cancel_bid` (only before it is accepted).

## The price changes after it is agreed

`adjust_bid_total` adds to or takes from an accepted bid: `delta` (+500
adds, -500 reduces) and a `reason`. It emails the contractor unless
`notifyVendor` is false — say so first. This is the contractor's change
order; a change to the **customer's** price is a change order on the
contract.

## Paying the contractor

Nothing here moves money: it records what was paid.

- `list_bid_payments` — what was paid, what is committed and what remains.
- `add_bid_payment` with `bidId` and `amount` records a payment (or, with
  `markPaid: false`, one approved and not yet paid).
- `set_bid_payment_status` approves a requested payment or marks it paid.
- `record_bid_expense` records materials or fees the office paid for the
  contractor and takes them off what is still owed. `list_bid_expenses`
  lists them.

## Approval requests

Sending, cancelling, adjusting and paying can need a manager's sign-off. A
result that says it was queued for approval means the request was filed — that is
a success. Tell the person, and run the same call again only once they say
it was approved.
