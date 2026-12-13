---
name: contrsign-getting-paid
description: Use for money coming in on ContrSign jobs — who owes what and what is overdue, drafting and sending an invoice or a payment request, sending a payment reminder, recording a check or cash payment that came in, cancelling an unpaid invoice, and recording a refund.
---

# Getting paid in ContrSign

**No tool charges a card or moves money.** These tools record money that
already moved, or send the customer a request to pay.

## Who owes what

- One job: `get_project_full` — its contracts, invoices, payment requests
  and payments together. Answer "what is unpaid" from this, never from the
  contract total alone.
- Across the office: `list_invoices` with `overdue: true` is the invoices
  past their due date. A payment request has no due date: for it,
  `list_payment_requests` with `overdue: true` means sent and not fully
  paid yet. Call those "waiting to be paid", not "late". `list_payments` is
  what has come in.

Give amounts with the customer and the document number, largest first, and
for an invoice how late it is.

## Two ways to ask for money

- **A payment request** asks for a stage of a signed job (a deposit, a
  milestone, the final payment). `create_payment_request` with `projectId`,
  `title` and `lineItems` (`name`, `amount`) makes a draft.
- **An invoice** stands on its own — a service call, a small job with no
  contract. `create_invoice` with `leadId` or `projectId`, `title` and
  `items` makes a draft. `update_invoice` changes it while no money has
  come in.

## Sending

- `send_invoice` texts and emails the invoice.
- `send_payment_request` sends a draft request the customer pays by check
  or by hand. A request paid by card or bank through the office's payment
  provider is sent from the app.
- `get_invoice_link` returns the link instead of sending it.
- `remind_payment_request` sends the office's reminder for an open request.
  It skips one reminded in the last few days; the result says sent, skipped
  (and why) or failed — report it as it is.

Each reaches the customer. Name the document, the amount and the recipient,
and send on the person's word.

## Money that came in

- `mark_invoice_paid` and `mark_payment_request_paid` record a payment
  received outside the system. Leave `paidAmount` out when it is paid in
  full. For a part payment, `paidAmount` is the total collected on that
  document so far — not the amount of this payment: 400 already recorded
  and 300 just received is `paidAmount: 700`. It can only go up. A payment
  request still in draft must be sent first.
  Confirm the amount with the person first: this is the office's books.
- A payment made through the payment provider records itself. Do not mark
  it again.

## Cancelling and refunds

- `cancel_invoice` / `cancel_payment_request` cancel an unpaid one.
- A refund: `list_refunds` for the job shows refunds and any credit waiting
  to be paid back. `create_refund` records one — `sent: false` when the
  money has not gone back yet, then `mark_refund_sent`. It records the
  refund; it does not send money. `cancel_refund` undoes one recorded by
  mistake.
