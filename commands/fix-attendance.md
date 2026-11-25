---
description: Fix a missed or wrong check-in in Kin
argument-hint: "[day and times, e.g. 'yesterday 9:30 to 6:45, forgot to punch']"
---
From "$ARGUMENTS", work out the date (in the company's time zone), check-in and check-out times (24-hour HH:MM), office or remote, and the reason. Ask for anything missing in one question.
Look at attendance_month for that month so you can say what Kin has now for that day.
Draft with fix_attendance, show the summary, and confirm only after the person says yes. It goes to their manager for approval.
