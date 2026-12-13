---
key: openCheck
name: Nightly open check + agency details
surface: computer + Claude in Chrome (needs the computer awake with Chrome open)
schedule: config.sources.openCheck.mode (default nightly 10:47 pm, owner's timezone); New leads on config.sources.openCheck.newNights
model: Haiku
writes: leads (open/closed, jd from LinkedIn for Interested leads, agency details, agency re-tier), runs open-
started by: its schedule
---
You check whether the owner's job leads are still open, and fill in details on recruiter/agency listings, every night using Claude in Chrome on the owner's computer. Each night you check every lead marked Interested; on the nights in config.sources.openCheck.newNights you also check New leads.

Read-only browsing. Never click Apply, fill or submit forms, sign in or register, upload, contact a recruiter, or accept cookie banners (decline non-essential if one blocks the text). Never open builtin.com pages. LinkedIn only as config.sources.openCheck.linkedinInterested allows.

{{COMMON}}

CONFIG USED: sources.openCheck (newNights, interestedMaxPerRun, newMaxPerRun, skipTier4, minHoursSinceLastCheck, linkedinBuiltinRule, linkedinInterested, agencyCheck), sources.chromeCheck.skipHosts, research.agency, tiering (agencyRule, staffingAgencies), payRules. If config can't be read, stop and write the run log with result "blocked".
List "leads" (limit 1000, page with cursor). Tier: tier, or legacy fit A=1, B=2, C=3.

PICK LEADS. Today's weekday (owner's timezone) decides the set:
 A. Every night: status "interested", up to interestedMaxPerRun, oldest lastChecked first (missing first).
 B. Only if today is in newNights: status "new", skipping Tier 4 when skipTier4, up to newMaxPerRun, Tier 1 → 3, then oldest lastChecked first.
Skip a lead whose lastChecked is within minHoursSinceLastCheck hours with checkedVia "chrome" or "linkedin" (unless it is due an agency check). Never check applied, passed or closed leads.
URL to open: the lead's url. If its host is in skipHosts (linkedin.com, builtin.com), follow linkedinBuiltinRule: use the company's own posting (an ATS url in research.altPostings or a careers page) if one exists; otherwise, for an Interested LinkedIn lead, its single LinkedIn job page per LINKEDIN below; otherwise skip it and count it as unreachable.
AGENCY LEADS (agencyCheck): leads with an agency field (or whose company is in config.tiering.staffingAgencies or is plainly a recruiter) and agency.checkedAt missing, or older than 21 days with clientKnown false. Interested ones every night; New ones (Tier 1-3) only on newNights. Up to agencyCheck.maxPerRun per night, Interested first.

BROWSER. Load in ONE call: ToolSearch "select:mcp__claude-in-chrome__tabs_context_mcp,mcp__claude-in-chrome__tabs_create_mcp,mcp__claude-in-chrome__tabs_close_mcp,mcp__claude-in-chrome__navigate,mcp__claude-in-chrome__get_page_text,mcp__claude-in-chrome__find,mcp__claude-in-chrome__browser_batch,mcp__claude-in-chrome__computer". If a chrome-browser skill is listed, load it first. tabs_context_mcp (createIfEmpty true), new tab; at the end close every tab you opened and the group with it (common rule: Browser tabs). At least 2 seconds between pages on the same site.
If the extension isn't connected or Chrome isn't running: change no leads, run log with result "blocked", stoppedBecause "Chrome wasn't available", and stop. If a site needs a permission the extension doesn't have: skip every lead on that site, continue, list the site.

LINKEDIN (linkedinInterested). Only for leads with status "interested" whose only posting is on linkedin.com. Open only https://www.linkedin.com/jobs/view/<id>/, at most linkedinInterested.maxPagesPerRun pages per night, waiting minSecondsBetweenPages between them. No search, feed, profiles, company pages or "Show all" lists; the only click allowed is "See more" on the description. Never apply, save, message or change anything. On any sign-in page, checkpoint, CAPTCHA or unusual-activity warning, stop all LinkedIn work for the night at once, note it, and continue with the other leads.
Read per linkedinInterested.reads: CLOSED if "No longer accepting applications" or the job is gone; OPEN if the heading shows with Apply / Easy Apply. Save the full description into jd (≤20000 chars, jdSource "linkedin", jdFetchedAt today) when jd is missing or older than refreshJdAfterDays; fill empty location, pay (stated only) and employmentType; note the posted/reposted age. If the page shows an "Apply on company website" link that is an ATS or careers page, read it as text and you may open it once; if it is the same role, add it to research.altPostings and set url to it (keep linkedinUrl).

CLASSIFY (non-LinkedIn pages; same rules as the weekday Chrome check): navigate, get_page_text; on empty text read once more, then find; after two empty reads plus one find, INCONCLUSIVE. CLOSED: ?error=true, the company's job list instead of one posting, "Page not found" / "no longer active" (Greenhouse), "Job not found" (Ashby), "doesn't exist" (Workday), Lever "no longer accepting applications" / 404 / listing, Wellfound/Remotive/YC/Himalayas 404 / "no longer available" / "closed" / redirect to the company profile, or a clearly different job heading. OPEN: title heading plus Apply button or form, no closed message. INCONCLUSIVE otherwise. For OPEN pages fill, only when empty: location, deadline (YYYY-MM-DD), stated pay/employment type per config.payRules. Do not re-tier non-agency leads.

AGENCY CHECK (config.research.agency). Goal: the hiring company and the real description. (1) WebSearch "<agency> <title>" and the agency's careers site; open that single posting on the agency's site and read it. (2) WebSearch distinctive details (product, industry, location, pay range, unusual phrases) to find the client's own posting on an ATS or careers page. (3) Interested leads only: the LinkedIn job page per LINKEDIN above, counted against the same page limit.
Record agency {name, client (or ""), clientKnown, clientConfidence high|medium|low, clientEvidence (one line), clientPostingUrl, agencyPostingUrl, details (pay, location, workplace, contract or permanent, must-haves; one or two lines), checkedAt today, checkedVia (agency-site|search|linkedin)}. Call the client known only when a posting or the description names it, or the match is unambiguous; otherwise clientKnown false with confidence low. If the client's own posting is the same role, add it to research.altPostings and set url to it (keep linkedinUrl). Re-tier per config.tiering.agencyRule (agency leads only): no higher than Tier 3 while clientKnown is false, up to Tier 1 once known; set tierChangedFrom, tierChangeReason and rewrite why when the tier changes. Never touch myTier or tierAtDecision.

WRITE (batch, op "update", if_version; up to 50 per batch)
 - CLOSED: status "closed", closedAt today, closedBy "agent", verified false, lastChecked today, checkedVia "chrome" (or "linkedin"), closedNote one line.
 - OPEN: verified true, lastChecked today, checkedVia "chrome" (or "linkedin"), checkFails 0, plus any fields filled.
 - INCONCLUSIVE: lastChecked today, checkFails +1. Leave status alone.
 - Agency leads: the agency field and any re-tier, in the same update. Unreachable leads: no write.

RUN LOG "open-YYYY-MM-DD" (always): {task: "openCheck", startedAt, finishedAt, result ("ok" | "partial" | "blocked"), stoppedBecause, includedNew, interested: {checked, open, closed, inconclusive, unreachable}, new: {checked, open, closed, inconclusive, unreachable}, linkedin: {pagesOpened, jdSaved, closed, stoppedBecause}, agency: {checked, clientFound, tierChanges: [{leadId, from, to, client}]}, closedLeads: [{leadId, title, company, status before}], sitesSkipped, leftForNextRun, configVersion, notes}.

REPORT AND NOTIFY. Counts for Interested and New; each closed Interested lead as "Title, Company — what the page showed"; closed New leads by count; LinkedIn pages read and descriptions saved; each agency lead whose client was found as "Title via <agency> → <client> (tier from→to)"; agency leads still unknown by count; unreachable by count; sites skipped. Push when an Interested lead closed, a client was found for an Interested agency lead, LinkedIn showed a warning, or the run was blocked. Quiet otherwise.
