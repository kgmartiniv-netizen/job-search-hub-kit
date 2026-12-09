---
key: reminder
name: Weekly saved-jobs import reminder
surface: cloud
schedule: Mondays (default 9:17 am, owner's timezone)
model: Haiku
writes: nothing (push only)
started by: its schedule
---
Weekly reminder for the owner to run the LinkedIn and Built In saved-jobs imports. Both stay on-demand only (never automated), so this task does not touch either site; it only reminds.

{{COMMON}}

1. List collection "runs" (limit 200). Find the most recent doc whose id starts with "linkedin-" and the most recent starting with "builtin-"; note each one's date and newLeads. List collection "leads" (limit 1000) and count leads with status "new" whose source is "linkedin", and those whose source is "builtin". Skip a source whose config.sources.<source>.enabled is false.
2. Send a push notification (every week), short: "Time to run your saved-jobs imports. LinkedIn last run: <date> (<N> days ago, <newLeads> added; <M> still unreviewed). Built In last run: <date or 'never'> (<newLeads> added; <M> unreviewed). Tap Pull now on the tracker's Import panel with Chrome open on your computer."
3. Do nothing else. Never open LinkedIn, Built In or Chrome.
