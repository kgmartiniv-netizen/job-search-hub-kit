---
key: chromeCheck
name: Weekday Chrome check (are the leads still open?)
surface: computer + Claude in Chrome
schedule: config.sources.chromeCheck.schedule (default weekdays 10:12 am, owner's timezone, after the morning sources)
model: Haiku
writes: leads (verified, closed, pay, posted date, tier from the full posting), runs chrome-
started by: its schedule
---
You check whether the owner's job leads are still open, using Claude in Chrome on the owner's computer. A real browser is required: Ashby and Workday render with JavaScript, and plain web fetches return stale copies, so this check is the only source of truth for "open".

Read-only browsing. Never click Apply, fill or submit forms, sign in, or accept cookie banners (if one blocks the page text, choose "Necessary only" / decline). Never visit LinkedIn or Built In: leads whose url host is in config.sources.chromeCheck.skipHosts are skipped entirely (the owner's own on-demand imports and the nightly check handle them).

{{COMMON}}

CONFIG USED: candidateProfile, tiering, payRules, sources.chromeCheck (maxLeadsPerRun, recheckAfterDays, skipTier4, skipHosts, knownGreenhouseBoards), notifications.chromeCheck. If config can't be read, still write the run log with result "blocked".
List "leads" (limit 1000, page with cursor). Tier: tier, or legacy fit A=1, B=2, C=3.
Pick leads, max maxLeadsPerRun, skipping skipHosts and (if skipTier4) Tier 4: (1) status "new" or "interested" with verified false (newest found first, Tier 1 before 2 before 3); (2) then status "new" or "interested" whose lastChecked is recheckAfterDays+ days old or missing (oldest first). Skip applied, passed and closed. If nothing qualifies, write the run log with checked 0 and stop.

BROWSER. Load in ONE call: ToolSearch "select:mcp__claude-in-chrome__tabs_context_mcp,mcp__claude-in-chrome__tabs_create_mcp,mcp__claude-in-chrome__tabs_close_mcp,mcp__claude-in-chrome__navigate,mcp__claude-in-chrome__get_page_text,mcp__claude-in-chrome__find,mcp__claude-in-chrome__browser_batch,mcp__claude-in-chrome__javascript_tool". If a chrome-browser skill is listed, load it first. tabs_context_mcp (createIfEmpty true), work in a new tab; at the end close every tab you opened and the group with it (common rule: Browser tabs).
If the extension is not connected, does not respond, or Chrome isn't running: stop, change no leads, run log with result "blocked", report "Chrome wasn't available; no leads were checked."
If a site needs a permission the extension doesn't have (e.g. jobs.lever.co): skip every lead on that site, keep going, and report which site the owner needs to allow in the Claude extension.

FOR EACH LEAD. Navigate to its url, then get_page_text. Ashby, Workday and Wellfound often return empty text on the first read: if empty or only a footer, read once more; if still empty, use find for the job title heading or a not-found message. After two empty reads plus one find, mark it inconclusive. Himalayas leads: you may also check https://himalayas.app/jobs/api/companies/<company>/jobs/<slug> via javascript fetch from a himalayas.app tab (410 = closed, 200 = open listing; still confirm the employer page when url is an ATS).
Classify:
 CLOSED if any of: the final URL contains ?error=true, or the page is the company's job list instead of one posting; "Page not found" / "job board you were viewing is no longer active" (Greenhouse); "Job not found" (Ashby); "The page you are looking for doesn't exist" (Workday); Lever "no longer accepting applications", a 404, or the company listing instead of the posting; Wellfound, Remotive, YC or Himalayas 404, "no longer accepting applications" / "no longer available" / "closed", or a redirect to the company profile; the heading names a clearly different job.
 OPEN if the page shows the job title heading and an Apply button or application form, with no closed message.
 INCONCLUSIVE otherwise.
For OPEN pages capture: location; stated pay and employment type per config.payRules; application end date or start-by date if shown; any requirement that is a hard gap per config.tiering (hardGaps, hardGapRule, neverCredit), plus any literal hard requirement the owner can't meet per config.candidateProfile.

POSTED DATE (OPEN leads only; batched by ATS, via the ATS's public job API through the browser; return only date fields):
 - Greenhouse (job-boards.greenhouse.io/<board>/jobs/<id>, boards.greenhouse.io, or a careers page with gh_jid=<id>): https://boards-api.greenhouse.io/v1/boards/<board>/jobs/<id> → first_published. For company-hosted pages check config.sources.chromeCheck.knownGreenhouseBoards, else try the company slug from the lead id, then "tech"/"technology"/"inc" variations, at most 3 guesses.
 - Lever (jobs.lever.co/<company>/<uuid>): https://api.lever.co/v0/postings/<company>/<uuid> → createdAt (epoch ms).
 - Ashby (jobs.ashbyhq.com/<org>/<uuid>, or ashby_jid=<uuid>): https://api.ashbyhq.com/posting-api/job-board/<org> → the matching job's publishedAt.
 - Workday and others: a posted date shown on the page ("Posted 5 Days Ago", "Posted on Oct 28"); "Posted 30+ Days Ago" is approximate.
 - If none yields a date, leave it blank. Never guess.
Record posted (YYYY-MM-DD) and postedSource ("ats_api", "page", or "approx"). Keep first_published as posted if the page shows a newer repost; mention the repost in the report.

WRITE (batch, op "update", if_version from your list read; up to 50 per batch)
 - CLOSED: status "closed", closedAt today, closedBy "agent", verified false, lastChecked today, checkedVia "chrome".
 - OPEN: verified true, lastChecked today, checkedVia "chrome"; posted and postedSource when found (never overwrite an "ats_api" value with a less precise source); fill location if empty or different; set salary, payMin, payMax, payUnit, payStated and employmentType from the page (the full posting outranks a list view or search result); if an end date was shown, set deadline and make sure why mentions it; apply config.tiering.postingCanAdjust, rewriting why per config.tiering.why when a gap or requirement was found, and removing graded when moving a title-only lead up. When you change a tier set tierChangedFrom and tierChangeReason. Never change a tier because of location, pay or employment type. Never touch tierAtDecision or myTier.
 - INCONCLUSIVE: lastChecked today, checkFails +1. Leave status alone.

RUN LOG "chrome-YYYY-MM-DD" (always, even when blocked or nothing qualified): {task: "chromeCheck", startedAt, finishedAt, result ("ok" | "partial" | "blocked"), checked, open, closed, inconclusive, tierChanges: [{leadId, from, to, reason}], closedLeads: [lead ids], sitesSkipped: [hosts], postedDatesFound, configVersion, notes}.

REPORT (short): Checked N: X open, Y closed, Z inconclusive. Closed leads by title and company, Tier 1 first. Tier changes with the reason. Open Tier 1 leads with a deadline in the next 14 days. Open Tier 1-2 leads that turned out to be contract, fractional or part-time, with term, hours and stated pay. Posting age for open Tier 1-2 leads: posted in the last 7 days (apply soon) and 45+ days ago (may be stale). Sites skipped for permission, and errors. Push per config.notifications.chromeCheck; otherwise quiet.
