---
name: contrsign-new-lead
description: Use when a new customer or inquiry has to go into ContrSign — from a phone call, a form, an email, a business card or pasted notes — to check they are not already there, create the lead with its source and contacts, and book the first visit in the same step when one was agreed.
---

# Adding a lead to ContrSign

## 1. Check they are not already there

Call `global_search` with the phone number, then the email, then the name.
If a lead comes back, show it and ask whether to use it. A lost or old lead
for the same person is still that person: do not create a second one
without asking.

## 2. Gather what the lead needs

- **A person** (the default): `firstName` and `lastName`.
- **A company**: `leadType: "COMPANY"` with `companyName`; the person you
  spoke to goes in `firstName` / `lastName` / `jobTitle`, and `contactRole`
  says whether they are the contact, the signer or both.
- `phone` and `email` — at least one, or nobody can reach them.
- The job site: `address`, `city`, `state`, `postalCode`.
- `source` — where they heard of the business. Ask if it was not said; the
  office measures its advertising by it.
- `description` — what they need, in their words.

Do not invent a missing detail. Ask, or leave it empty and say what is
missing.

## 3. Create it

- **No visit agreed:** `create_lead`.
- **A visit was agreed:** `create_lead_with_appointment`, with a nested
  `appointment`: `title` is the purpose of the visit ("Kitchen
  consultation"), never the customer's name; `date`; `startTime`.

**Booking a visit can message the customer.** When the connection may send,
`create_lead_with_appointment` texts and emails the customer their booking
confirmation at once. Say so before you call it. Booking the visit
separately does not avoid a message either: the office's own "appointment
scheduled" notice, where it is turned on, goes out however a visit is
booked. If the person wants nothing sent, create the lead alone and leave
the visit for them to book.

## 4. Round it off

- A spouse, tenant or site contact: `add_lead_contact`.
- Who takes the lead: `list_team` for the people, then `assign_pm` with the
  `leadId`.
- No visit yet: offer `create_followup` so the call back is not forgotten.
- Anything said that does not fit a field: `add_note`.

Finish by saying what was created (the lead's number and name), whether a
visit was booked and for when, and whether the customer was messaged.
