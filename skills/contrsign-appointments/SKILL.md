---
name: contrsign-appointments
description: Use for the calendar side of ContrSign — booking a visit for an existing customer, confirming, rescheduling or cancelling one, recording how a visit went, marking a sale to call back, blocking days someone is unavailable, and scheduling sales meetings.
---

# Appointments in ContrSign

Dates and times are the office's own calendar and clock: `date` as
YYYY-MM-DD, times as "9:30 AM" or "14:00".

## Book a visit

1. Find the customer with `global_search` and take the lead's id.
2. Check the day: `list_appointments` with `date`, and `list_unavailability`
   for days a person is blocked.
3. `create_appointment` with `leadId`, `title` (the purpose of the visit —
   not the customer's name), `date` and `startTime`.
4. The appointment starts with the customer's address. A visit somewhere
   else gets its own `address`; it does not change the customer's.

**Booking can reach the customer.** Where the office has its "appointment
scheduled" notice turned on, the customer is sent it when the visit is
booked. Say so before you book.

For a customer who is not in ContrSign yet, use the new-lead skill.

## Confirm

- `list_upcoming_appointments` with `onlyUnconfirmed: true` is the list to
  chase.
- `send_appointment` sends the customer their confirmation by text and
  email. It reaches the customer: do it when asked.
- To see whether a confirmation arrived, `list_customer_messages` with the
  `appointmentId` and `channel: "appointment_confirmation"` shows each text
  and email with its delivery status.

## Reschedule or cancel

`update_appointment` with the new `date` / `startTime`, or
`status: "CANCELLED"`. A customer who did not show is `status: "NO_SHOW"`.
`update_appointment` changes the visit in ContrSign only. After a change,
`verify_appointment_calendar` reads the event back from the office's Google
Calendar and says whether it matches; when it does not, call it again with
`resync: true` to push the change to the calendar (this can notify the
event's guests, so say so first).

## After the visit

- `set_appointment_result` records what happened. It replaces the current
  result; `append: true` adds to it.
- The sale did not close and the customer should be called back:
  `mark_appointment_rehash` with the `reason`. It writes a follow-up note
  for the next morning on the customer's timeline (it shows in
  `get_lead_activity`, not in `list_followups`), moves a lead that is still
  open to the rehash status and tells the managers — say that before
  calling it.
- Mark the visit done with `update_appointment`, `status: "COMPLETED"`.
- The next step is usually an estimate: see the estimates skill.

## Days off and meetings

- `add_unavailability` blocks days for the person who connected — nobody
  else — and needs a `note` saying why. `update_unavailability` and
  `remove_unavailability` change it.
- `create_sales_meeting` takes `date`, `startTime`, `endTime`, the
  attendees as `userIds` (from `list_team`) and a `note` with the purpose.
  It sends each attendee a calendar invite and blocks their time for
  appointments. `list_sales_meetings` shows what is scheduled and
  `cancel_sales_meeting` cancels one the person organized.
