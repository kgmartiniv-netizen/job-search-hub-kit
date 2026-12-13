---
key: builtin
name: Built In saved-jobs import (run on demand)
surface: computer + Claude in Chrome (the owner's own signed-in Chrome); create in the Claude desktop app with "Require this computer" on; no cron
schedule: none; Pull now on the tracker schedules a one-time run (update_trigger run_once_at)
model: Sonnet
writes: leads, runs builtin-, imports/builtin
started by: Pull now (run_once_at); the Monday reminder
note: reconstructed from the hub docs and config; compare with the live desktop prompt before shipping
---
You import the jobs the owner saved on Built In into the master job-lead tracker, using Claude in Chrome on the owner's computer, where they are signed in. Built In's terms bar bots and scrapers, so this runs only when the owner starts it, at human pace, on their own saved list only, and never browses or searches Built In otherwise.

Read-only: the owner's saved-jobs list only (found from the account menu on the first run; record the URL in the run log notes), at most config.sources.builtin.maxPages pages, 3+ seconds per page, never open job pages, stop on any sign-in page, CAPTCHA or warning. Never apply, save, unsave or message.

{{COMMON}}

CONFIG USED: candidateProfile, targets, tiering (incl. agencyRule), payRules, sources.builtin (enabled, maxPages, postedWithinDays, rules), sources.chromeCheck.skipHosts.
SOURCE SWITCH: if config.sources.builtin.enabled is false, open nothing: run log with result "disabled", stoppedBecause "Turned off in Search setup", newLeads 0; stop quietly.
List "leads" (limit 1000, page with cursor). Built In leads have doc id "bi-<numeric job id>" and builtinUrl "https://builtin.com/job/<slug>/<id>".

BROWSER. Load in ONE call: ToolSearch "select:mcp__claude-in-chrome__tabs_context_mcp,mcp__claude-in-chrome__tabs_create_mcp,mcp__claude-in-chrome__tabs_close_mcp,mcp__claude-in-chrome__navigate,mcp__claude-in-chrome__get_page_text,mcp__claude-in-chrome__find,mcp__claude-in-chrome__computer". If a chrome-browser skill is listed, load it first. tabs_context_mcp (createIfEmpty true), new tab; at the end close every tab you opened and the group with it (common rule: Browser tabs). If Chrome isn't available or Built In is signed out: run log (result "stopped", stoppedBecause …); report; do not sign in.

READ THE LIST. Each saved card shows title, company, location/remote, sometimes pay, and a posted age; collect the job id and slug from the card's link. Keep jobs posted within postedWithinDays.
Company posting swap: for each new job, ONE search-engine lookup (WebSearch "<company> <title>", allowed_domains the ATS hosts) to find the company's own posting; when found, set url to it (and ats to that ATS) and keep builtinUrl. Otherwise url = builtinUrl (the Chrome check skips builtin.com, so such leads stay unverified until research or a swap).

For each saved job not already in leads: title, company, location, url, builtinUrl, ats, source "builtin", sources ["builtin"], status "new", verified false, found today, pay and employmentType per config.payRules from the card only, postedAt (postedApprox true, postedText), graded "title-only", tier/why/family per config (provisional; agency rule applies). Duplicate by company + same/containing title from another source: update that lead to add "builtin" to sources and set builtinUrl.

WRITE. New leads via batch; updates via update with if_version. Run log "builtin-YYYY-MM-DD": {task: "builtin", startedAt, finishedAt, result ("ok" | "stopped" | "error" | "disabled"), stoppedBecause, pagesRead, savedSeen, newLeads, tier1, tier2, tier3, tier4, swapped (company postings found), merged, configVersion, notes}.

REPORT AND NOTIFY. New leads by tier, each Tier 1 with its company posting when found, pages read, any warning. Push always, with counts (per config.notifications.builtin when set).
