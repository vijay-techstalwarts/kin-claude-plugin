---
name: approvals-triage
description: Use when a manager or HR person wants to go through what's waiting on them in Kin, for example "what needs my approval", "clear my inbox", "approve all the leave for next week", or asks about a teammate's request.
---

# Going through approvals in Kin

1. `pending_approvals`. Group by kind (leave, attendance fixes, expenses, timesheets, other requests) and show a
   compact table: person, what, dates or amount, how long it has waited.
2. Add context that helps decide, without being asked twice:
   - Leave: `who_is_off` for the same dates with team=true, so overlaps are visible. Mention a low balance.
   - Expenses: the category limit from `kin_get /api/expense-categories` if the amount looks high.
   - Attendance fixes: the person's `attendance_month` for that day if the times look unusual.
3. Suggest a decision only when it's clear-cut, and say why. Leave judgement calls to the person.
4. When they decide, draft one `decide_approvals` call for the whole group (approve or reject; a note is optional
   and is sent to the requester, so keep it kind and short). Show the list it returns and ask to confirm.
5. On yes, `confirm_action`, then report how many went through and any Kin refused, with Kin's reason.

Never approve or reject anything the person hasn't explicitly chosen. Rejections need a short reason in the note.
