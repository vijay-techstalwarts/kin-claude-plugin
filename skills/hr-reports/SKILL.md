---
name: hr-reports
description: Use when HR or an admin asks for numbers or a report from Kin, for example headcount, attrition, joiners and leavers, leave taken, attendance, late marks, payroll cost, PF/ESI/PT/TDS figures, or wants a chart or summary for leadership.
---

# HR reports from Kin

Kin has a library of ready reports (people, leave, attendance, payroll, statutory). Use it before anything else.

1. `list_reports` to find the right report id and the period it needs (month YYYY-MM, from/to, year, fy YYYY-YY or
   date). Filters: departmentId, locationId (from `list_departments_and_locations`), status active/exited/all.
2. `run_report`. Read the columns and rows, then answer the question asked: the number first, then a short table
   or a chart if the client can draw one. Say which report and period the numbers came from.
3. For a trend, run the same report for each period and compare. Keep the periods the person asked for.
4. If a report doesn't exist for the question, say so and build it from reads that do exist (`kin_get` lists them),
   stating how you calculated it.

Rules:
- Only use numbers that came from Kin in this conversation. Never fill gaps with estimates.
- Report results can include salaries. Share them only with the HR person asking, and don't paste full salary
  tables into documents meant for a wider audience unless they ask.
- Attrition = leavers in the period ÷ average headcount in the period. Show the formula when you give the figure.
