---
name: payroll-check
description: Use when HR wants to review a draft payroll run in Kin before approving it, for example "check this month's payroll", "why is someone's net pay different", "add a bonus", "set LOP for", or "make a pay batch for people above 1 lakh".
---

# Reviewing a payroll run in Kin (HR)

Approving and paying payroll always happens in Kin itself, never from Claude. Claude helps review and prepare.

1. `kin_get /api/payroll/runs` and pick the run (usually the latest draft). Then `kin_get /api/payroll/runs/{id}`.
2. Review against last month (the previous run) and flag, in a short table:
   - net pay changed by more than 10% and why (LOP days, bonus, arrears, joiner or leaver part month)
   - loss-of-pay days that don't match `attendance_month` / approved leave
   - zero or negative net pay, missing bank or PAN (Kin marks these), people on notice or exited
   - statutory oddities for the country Kin runs payroll in: for India, PF on wages above the cap, ESI for gross above the limit, PT for the wrong state; elsewhere, any tax or social-security line that looks off against the company's own rules
3. Changes to a draft run: `set_payroll_lines` (LOP days, bonus, other deductions, with a note). Batches for paying in
   parts: `create_pay_batch` by people or by rule (net/gross/ctc above or below an amount). Both only draft; show the
   before and after from the summary and confirm only on a clear yes.
4. Finish with what changed and a reminder that the run still needs approval in Kin › Payroll.

Keep salary figures inside the conversation with the HR person. Don't summarise individual pay into anything shared.
