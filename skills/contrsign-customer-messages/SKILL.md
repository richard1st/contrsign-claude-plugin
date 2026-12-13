---
name: contrsign-customer-messages
description: Use when a customer has written and needs an answer, when someone asks what a customer said, wants a reply or a text drafted or sent, wants to see the conversation or the calls with a customer, or asks whether a customer received their appointment confirmation in ContrSign.
---

# Customer messages in ContrSign

## Where a customer's words are

- **Texts:** `get_sms_thread` with the lead's id, newest last. Pass
  `includePortal: true` to add what the customer wrote on their appointment
  page or in the after-visit survey — those never travel by text.
- **The queue of messages waiting for an answer:** `list_customer_messages`
  with `unhandledOnly: true`.
- **One message with its appointment and every reply already sent:**
  `get_customer_message`.
- **Calls:** `list_calls`, optionally for one lead.
- **Everything on the customer:** `get_lead_activity`.

## Answering

1. Read the message with `get_customer_message`. If a reply is already
   there, say so instead of answering twice.
2. Read enough of the record to answer truthfully: the appointment, the
   estimate, what is owed. Do not promise a time, a price or a discount
   that is not in the record — ask the person.
3. Draft the reply and show it. Keep it short, in the customer's language,
   signed as the office. `get_business_profile` has the business's name,
   website and review-page links, for a message that asks for a review.
4. On the person's word:
   - `reply_to_customer_message` answers a message from the queue and files
     the reply on the same thread. Always pass an `idempotencyKey` (any
     fixed string for this reply) so a retry cannot message the customer
     twice.
   - `send_customer_message` sends a new text to the lead's phone.
5. `mark_customer_message_handled` takes the message off the queue. A
   message that needs no reply (a thank-you, a confirmed time) can be
   marked handled with a `note` saying why.

## What never goes in a message

Never say or hint that the office knows whether or when the customer
opened, viewed or read a document, or that they started to sign. What the
customer did in the open — approved, signed, paid, wrote — may be named.

## Did the confirmation arrive?

`list_customer_messages` with the `appointmentId` (or `leadId`) and
`channel: "appointment_confirmation"` lists each text and email of the
booking message and the reminder, with its status — queued, sent, delivered
or failed — and the error where it failed. A failed text usually means a
wrong number: check the lead's phone with the person.

## A request to change a visit

A customer asking for another time is answered by changing the visit
(`update_appointment`) and then telling them: see the appointments skill.
