---
name: contrsign-daily-plan
description: Use when someone asks what is on today or tomorrow, to plan their day, for a morning briefing, or what needs their attention in ContrSign — visits on the calendar, follow-ups due, customers waiting for an answer, overdue tasks and overdue money, read together and put in the order to work them.
---

# Planning the day in ContrSign

The person wants one short list they can work from top to bottom. Read
first; change nothing unless they ask.

## What to read

1. **Customers waiting for an answer.** `list_customer_messages` with
   `unhandledOnly: true`. These go first: someone is waiting.
2. **Visits.** `list_upcoming_appointments` (default is the office's today
   and tomorrow; pass `days` for a longer look). Each row says whether the
   customer confirmed. `onlyUnconfirmed: true` lists just the ones to chase.
3. **Follow-ups.** `list_followups` with `date` set to the office's today,
   and again with `status: "PENDING"` and `toDate` set to the office's
   yesterday for the ones already missed. This list holds the dated
   reminders. A follow-up written in the app as a note on the customer, and
   the call-back a rehash files, are not in it: they are on the customer's
   `get_lead_activity`. Say that the app's own Follow-ups list may hold
   more.
4. **Tasks.** `list_tasks` with `overdue: true`.
5. **Money.** `list_invoices` with `overdue: true` (past their due date)
   and `list_payment_requests` with `overdue: true` (sent and not fully
   paid — a payment request has no due date, so it is "waiting", not
   "late").

Run the reads that the connection offers. If one is missing, the person has
no access to that area: leave it out and say so in one line.

## How to answer

- Lead with what cannot wait: unanswered customers, visits in the next few
  hours, visits tomorrow that are not confirmed.
- Then follow-ups due today, then the overdue ones, oldest first.
- Then overdue tasks, then overdue invoices and payment requests still
  waiting, largest first.
- One line each: who, what, when, and the one next step. Give times in the
  office's clock.
- Say "nothing waiting" for an empty group in a few words; do not pad.

## Next steps you can offer

- Confirm a visit: `send_appointment` sends the customer the confirmation.
- Mark a follow-up done or move it: `update_followup`.
- Answer a customer: see the customer-messages skill.
- Remind about a payment: `remind_payment_request`.

Each of the first, third and fourth reaches a customer. Offer them; do them
only when the person says so.
