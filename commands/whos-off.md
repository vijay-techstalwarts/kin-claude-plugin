---
description: See who is on leave today, this week, or on any dates
argument-hint: "[today | this week | next week | a date or range]"
---
Work out the date range from "$ARGUMENTS" (default: today; "this week" is the company's working days of the current week, in the company's time zone).
Call who_is_off for that range (team=true if the person is a manager and didn't ask about the whole company).
Show a short table: person, dates, half day if any. Colleagues only see "On leave", not the type of leave, unless they are the person's manager or HR; keep it that way.
Mention holidays in the range from the holidays tool.
