---
name: leave-planner
description: Use when someone wants to plan or take time off with Kin, for example "I want a long weekend", "apply leave next week", "how many days do I have", "best dates for a trip in December", or wants to cancel leave.
---

# Planning and applying leave in Kin

1. Read `leave_balances` and `holidays` for the year (and `leave_requests` scope mine for anything already booked).
2. If they asked for ideas ("long weekend", "a week off in December"), find dates that use holidays and weekends
   well: show 2 or 3 options as a small table (dates, days of leave used, total days off, which leave type).
   Check `who_is_off` for those dates with team=true and mention if teammates are already away.
3. Before drafting, settle: leave type (from `leave_types`, prefer the one with balance that fits the reason, for
   example sick leave for illness), exact dates, half day (first or second half) if any, and a short reason.
4. Draft with `apply_leave`. Show the summary (dates, days Kin counted, type, reason) and ask to confirm.
5. On yes, `confirm_action`. Then tell them it went to their manager for approval (unless Kin says otherwise).

Kin counts working days by the company's own rules (weekends, holidays, sandwich rules). Use the day count in
Kin's draft, not your own arithmetic. If Kin refuses (not enough balance, overlapping request, notice period),
give its reason and offer an alternative such as another leave type or fewer days.

To cancel: `leave_requests` scope mine, pick the request with them, `cancel_leave`, show, confirm.
