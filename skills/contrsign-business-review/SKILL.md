---
name: contrsign-business-review
description: Use when someone asks how the business did in ContrSign — this week, last month, year to date or between two dates — leads, signed contracts, money collected and money outstanding, or why and where leads are being lost and which sources are worth their cost.
---

# Reviewing the numbers in ContrSign

## The numbers

`get_stats` gives, for a range on the office's calendar: leads created,
contracts signed (count and value, cancelled ones left out), money
collected, and what is outstanding on invoices and payment requests.

- Pass a `period` — today, yesterday, this_week, last_week, this_month,
  last_month or ytd — or `fromDate` and `toDate`.
- To compare, call it twice (this month and last month) and put the two
  side by side.
- Use these numbers as they are. Do not add up lists of records to get a
  total the tool already gives; a list is paged and will come up short.

## Lost leads

`get_lost_analysis` for the same kind of range: how far each lost lead got
before it was lost (never reached, after the visit, after the estimate,
after the contract was sent, after signing), the value that was on the
table, and the breakdown by source and by service.

Read it for the one or two things worth acting on: a stage where most
leads stop, a source that brings leads that never close.

## How to answer

- Say the range and the location first ("November, Dallas Office").
- Numbers before commentary. Money with its currency; counts as counts.
- Call a change a change only when the numbers show it. With few leads, a
  swing of two or three is noise: say so.
- A connection covers one location. Do not present its numbers as the
  whole company's.
- Report on the business — sources, services, stages. Do not score or rank
  named members of the team.

## Going deeper

A number raises a question about the records behind it: `list_contracts`
with `status: "SIGNED"` for what was signed, `list_leads` with a status for
the leads themselves, `list_payments` for what came in.
