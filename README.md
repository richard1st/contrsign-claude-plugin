# ContrSign for Claude

ContrSign is the CRM that contractors and home-service companies run their
work in, from the first call to the finished job. This plugin lets Claude
work in your ContrSign workspace with you: it adds the ContrSign connector
and a set of skills that teach Claude the everyday work.

For teams that already use ContrSign. Assistant connections must be switched
on for your company's account.

## What is in it

- **The connector** (`.mcp.json`): ContrSign's own server at
  `https://contrsign.com/api/mcp`. You sign in with the Google account you
  use for ContrSign, choose a location and one of three levels — look only;
  look and make changes; or look, change and send to customers — and press
  Connect. There is no key to copy.
- **Fourteen skills** (`skills/`):

  | Skill | When Claude uses it |
  |---|---|
  | `contrsign-crm` | The ground rules for any work in ContrSign |
  | `contrsign-daily-plan` | "What's on today?", a morning briefing |
  | `contrsign-new-lead` | A new customer has to go in, with a first visit |
  | `contrsign-appointments` | Booking, confirming, rescheduling, results |
  | `contrsign-customer-record` | A brief on one customer; keeping the record right |
  | `contrsign-estimates` | Writing, changing and sending an estimate |
  | `contrsign-contracts` | Contracts, change orders, discounts, signatures |
  | `contrsign-sales-follow-up` | What is waiting on a customer; check-ins |
  | `contrsign-customer-messages` | Answering a customer; the conversation |
  | `contrsign-getting-paid` | Invoices, payment requests, reminders, refunds |
  | `contrsign-job-costs` | Expenses, receipts, returns, billing a cost on |
  | `contrsign-subcontractor-bids` | Bids, counters and contractor payments |
  | `contrsign-running-a-job` | Tasks, schedule, the portal, completion |
  | `contrsign-business-review` | The numbers, and where leads are lost |

## What it will and will not do

- It acts as the person who connected it, in the location they chose, and
  only at the level they chose.
- It sends to a customer or a contractor only when asked, and names what
  will go out and to whom first.
- It never charges a card or moves money: payment tools record what has
  happened, or send the customer a request to pay.

To end a connection, revoke it in ContrSign under Settings → API keys.

Setup guide: https://contrsign.com/support/assistants ·
Support: https://contrsign.com/support ·
Privacy: https://contrsign.com/privacy
