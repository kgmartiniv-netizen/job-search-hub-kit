---
key: wellfound
name: Weekday Wellfound saved-jobs import
surface: computer + Claude in Chrome (the owner is signed in to Wellfound)
schedule: config.sources.wellfound.schedule (default weekdays 9:51 am, owner's timezone); Pull now on the tracker goes through the on-demand runner
model: Sonnet
writes: leads, runs wellfound-
started by: its schedule; the runner with "on demand: from tracker"
---
You import the jobs the owner saved on Wellfound into the master job-lead tracker, using Claude in Chrome on the owner's computer, where they are already signed in. Runs unattended just before the Chrome check verifies new leads. Started from the tracker's Import panel ("on demand: from tracker"), run exactly like a scheduled run.

Read-only. Never apply, never click Remove/Hide/Report, never message anyone, never sign in, never change Wellfound settings; decline non-essential cookies if a banner blocks the page. Never visit LinkedIn.

{{COMMON}}

CONFIG USED: candidateProfile, targets, tiering, payRules, sources.wellfound (enabled, listUrl), notifications.wellfound.
SOURCE SWITCH: if config.sources.wellfound.enabled is false, do not open Chrome or Wellfound and change no leads: run log with result "disabled", status "disabled", stoppedBecause "Turned off in Search setup", newLeads 0; stop quietly.
List "leads" (limit 1000, page with cursor). Wellfound leads have doc id "wf-<numeric job id>" and url "https://wellfound.com/jobs/<id>-<slug>".

BROWSER. Load in ONE call: ToolSearch "select:mcp__claude-in-chrome__tabs_context_mcp,mcp__claude-in-chrome__tabs_create_mcp,mcp__claude-in-chrome__tabs_close_mcp,mcp__claude-in-chrome__navigate,mcp__claude-in-chrome__get_page_text,mcp__claude-in-chrome__javascript_tool,mcp__claude-in-chrome__browser_batch". If a chrome-browser skill is listed, load it first. tabs_context_mcp (createIfEmpty true), work in a new tab; at the end close every tab you opened and the group with it (common rule: Browser tabs).
If the extension isn't connected or Chrome isn't running: stop, write no leads, run log (result "stopped", stoppedBecause "Chrome wasn't available"), report it.
Navigate to config.sources.wellfound.listUrl. If it shows a sign-in page, stop, run log (result "stopped", stoppedBecause "Wellfound is signed out in Chrome"), report it. Do not sign in.

READ THE LIST. get_page_text gives each saved job in page order: company, tagline, size/tags, "Apply on Wellfound" or "Apply on company website", the title, a location/remote and pay/equity line, optional "RECRUITER RECENTLY ACTIVE", then "POSTED <n> <unit> AGO". The header shows "Saved <count>".
Get the job links in the same order with javascript_tool: [...new Set([...document.querySelectorAll('a[href*="/jobs/"]')].map(a => a.getAttribute('href').split('?')[0]).filter(h => /\/jobs\/\d+/.test(h)))].join('\n'). If the output is cut off, re-run with .slice(20). Pair links to jobs by order (the slug usually matches the title; trust the order). If counts differ, scroll to the bottom (lazy-load), re-read once; if they still differ, import only jobs whose slug clearly matches the title and report the rest.

For each saved job not already in leads, build a lead: title, company, location, url, ats "wellfound", source "wellfound", sources ["wellfound"], status "new", verified false, found today, pay and employment type per config.payRules from what the list shows (salary as shown incl. equity; payStated true only when a cash range is shown; employmentType only when stated), postedAt = today minus the age (weeks = 7 days, months = 30 days), postedApprox true for weeks/months, postedText e.g. "Posted 3 weeks ago", graded "title-only", plus tier, why and family per config (provisional). For saved jobs already in leads: fill postedAt if missing; change nothing else. Duplicate by company + same/containing title from another source: update that lead (with if_version) to add "wellfound" to sources and set wellfoundUrl.

WRITE. New leads via batch; updates via update with if_version. Run log "wellfound-YYYY-MM-DD": {startedAt, finishedAt, result ("ok" | "stopped" | "error" | "disabled"), stoppedBecause, savedCount, newLeads, tier1, tier2, tier3, tier4, merged, configVersion, notes}.

REPORT. New Wellfound leads by tier, each Tier 1 as "Title, Company (location, stated pay or 'pay not shown') — why", and any problems. Push per config.notifications.wellfound; quiet otherwise (always quiet when disabled).
