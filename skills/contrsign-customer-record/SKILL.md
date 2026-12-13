---
name: contrsign-customer-record
description: Use when someone asks about one customer in ContrSign — who they are, what has happened so far, what was last said and what comes next — or wants the customer's record kept up to date — a corrected phone, email or address, another contact, a note, a changed status, or the files on the record.
---

# One customer's record in ContrSign

## Brief me on a customer

1. `global_search` with the name, phone, email or number. Two matches: ask
   which.
2. `get_lead_activity` with the lead's id — visits, estimates, contracts,
   invoices, notes, follow-ups and the confirmations sent, newest first.
3. `get_sms_thread` when the last words matter.

Answer in this order, briefly: who they are and where the job is; where
they stand in the pipeline (visit, estimate, contract, job); the last
contact, by whom and when; what is open (an unsigned document, an unpaid
amount, a follow-up due); and the one next step. Give facts from the
record; say "not on the record" rather than guess.

## Keep the record right

- `update_lead` corrects the name, `phone`, `email`, address, `source` or
  `priority`. Change only what the person said changed.
- Changing a customer's address also moves the address of their job. A
  visit keeps the address it was booked with.
- `update_lead_status` moves the lead. To mark one lost, send
  `status: "LOST"` exactly, in capitals, with a `reason` — the tool does
  not insist on one, but the reason is what the office reads later, so
  always give it. It closes the lead's open follow-ups: ask first.

## Other people on the record

A spouse, a tenant, a site contact, the person who signs:
`add_lead_contact` with `leadId`, `firstName` and how to reach them;
`contactRole` says whether they are a contact, the signer or both.
`update_lead_contact` corrects one, `remove_lead_contact` archives one, and
`list_contacts` with `leadId` lists them.

## Notes

- `add_note` with `leadId` and `content` writes on the customer's
  timeline: what was said on a call, what was seen on site. Write it as the
  person told it, with the date of the conversation if it was not today.
- `update_note` corrects one; `delete_note` archives one (it can be
  restored in the app). `list_notes` with `leadId` reads them.
- A reminder with a date is not a note: use `create_followup`.

## Files

`list_files` with `leadId` lists what is on the record — photos, documents,
signed copies — and `get_file` reads one's details. Files are added in the
app or by the job camera, not from here, except a receipt on an expense and
a photo on a line of an estimate or contract.

## What this record is not

A lead is the customer; their job is a project with its own id. For the
job's tasks, costs and money use the job, found with `global_search` or
`list_projects`.
