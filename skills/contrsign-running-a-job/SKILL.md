---
name: contrsign-running-a-job
description: Use once a ContrSign job is under way — checking a project's status, changing its stage, adding and updating tasks, moving the schedule when the job slips, assigning who manages it, sending the customer their portal link, and preparing the completion form for the customer to sign off the finished work.
---

# Running a job in ContrSign

A job (a project) opens when the customer's contract is signed. There is no
tool that creates one on its own.

## Where the job stands

`get_project_full` with the project's id: the job with its contracts,
invoices, payment requests, payments, appointments and tasks in one read.
Answer a status question from it: what is done, what is open, what is next,
and whether anything is overdue or unpaid.

Find the job with `global_search` (the customer's or the job's name) or
`list_projects`.

## Tasks

- `create_task` with `title`, the `projectId`, and `dueDate` (`dueTime`
  when it has one). Pass `leadId` too when it concerns the customer.
- `update_task` changes the status, the date or the wording. A task that
  will not happen is cancelled with `status: "CANCELLED"`; `delete_task`
  archives one that should never have existed.
- `add_task_comment` posts on the task's thread and notifies the people on
  the task.
- `list_tasks` with `projectId`, or `overdue: true`.

## The schedule slipped

`shift_project_schedule` moves every open task on the job by a number of
days (`days: 7` is a week later, a negative number is earlier). Dates,
reminders and the job's window all move. Say how many tasks will move and
by how much before doing it.

## Stage and people

- `update_project` changes the job's `status`, `budget`, name or manager.
  Closing or cancelling a job needs the right permission and may file an
  approval request.
- `assign_pm` puts a project manager on the job (`list_team` for the
  people).
- `add_note` with `projectId` writes on the job's timeline.

## The customer's portal

`send_customer_portal_link` sends the customer the link to their own page
for the job. It reaches the customer: do it when asked. The link is never
shown here.

## Finishing

1. `create_completion` with `projectId` and `title` makes the completion
   form. Pull its lines from the signed work with `fromContractIds` (ids
   from `list_contracts` for the job) rather than typing them again.
2. `send_completion` sends it to the customer to review and sign. Name what
   goes out and to whom, and send on the person's word.
3. `list_completions` shows the job's forms and whether each was signed.
4. The final payment: see the getting-paid skill.
5. Once signed off and paid, `update_project` with `status: "COMPLETED"`.
