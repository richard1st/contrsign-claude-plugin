---
name: contrsign-job-costs
description: Use when a cost has to be recorded on a ContrSign job — a store receipt, materials, a permit, a rental or mileage — or when an expense has to be approved, reimbursed, returned to the store, billed on to the customer, or when someone asks what a job has cost so far.
---

# Job costs in ContrSign

## Log an expense

`create_expense` with `description` and `amount`, and the job: `projectId`,
or `leadId` / `customerName` and the tool finds that customer's job. If the
customer has several jobs it asks which; if they have none, there is no job
yet — one opens when a contract is signed.

- `vendor` and `category`: pick from `list_expense_vocab`, the names this
  office already uses, so the reports stay clean.
- `date`: the day of the purchase, not today, when the receipt says so.
- `billable: true` when the customer pays for it, with `markupPercent` if
  the office adds one.

From a photo of a receipt, read the store, the date, the total and what was
bought; ask for whichever you cannot read. Never guess an amount.

## The receipt itself

`add_expense_receipt` attaches the image or PDF to the expense (the office's
Google Drive must be connected). `visibleToCustomer` decides whether the
customer sees it on their payment request; leave it off unless asked.
`list_expense_receipts` lists an expense's receipts and
`update_expense_receipt` shows, hides or removes one.

## Approve, reimburse, change

- A new expense waits for approval. `set_expense_status` approves or
  rejects it, or marks it reimbursed once the person who paid was paid
  back.
- `update_expense` corrects it. An expense the customer has already paid
  for is locked.
- `delete_expense` archives one entered by mistake.

## Something went back to the store

`return_expense` with the `amount` the store gave back (less than the
expense for a partial return or a restocking fee). The expense stays as it
was; a return row is added. If the customer had paid for it, the result
says what they are owed back — offer to record that with
`create_refund`.

## Bill it to the customer

`bill_expense_to_customer` turns a billable expense into a payment request
at cost plus markup **and sends it to the customer in the same step**. Say
the amount and the customer, and do it on the person's word.

## What has the job cost

`list_expenses` with `projectId` for the lines, added up. `get_project_full`
shows what the customer was billed and has paid, and only how many expenses
and bids the job has — not their amounts. Money paid to subcontractors is
on their bids: see the subcontractor-bids skill.
