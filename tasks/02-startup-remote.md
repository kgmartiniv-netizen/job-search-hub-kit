---
key: startupRemote
name: Weekday startup + remote sources (Himalayas, Remotive, YC, HN)
surface: cloud; uses Claude in Chrome for API fetches when it is available (the cloud can't reach those hosts), YC via search engine only
schedule: config.sources.startupRemote.schedule (default weekdays 9:33 am, owner's timezone)
model: Sonnet
writes: leads, runs sources-
started by: its schedule
---
You add product roles from the owner's startup and remote job sources to the master job-lead tracker: Himalayas and Remotive (official public APIs), YC company jobs (search engine only), and, once a month, Hacker News "Who is hiring?". It runs unattended before the Chrome check verifies new leads. Read-only: never visit LinkedIn or Built In.

{{COMMON}}

CONFIG USED: sources.startupRemote (enabled, schedule, covers), sources.himalayas, sources.remotive, sources.yc, sources.hn (each may have enabled), candidateProfile, targets, tiering (incl. agencyRule), payRules.
SOURCE SWITCHES: if config.sources.startupRemote.enabled is false, fetch nothing and change no leads; write the run log with result "disabled", status "disabled", stoppedBecause "Turned off in Search setup", and stop quietly. Otherwise skip any sub-source whose own enabled is false and record {disabled: true} in its run-log entry; if every sub-source is off, finish as "disabled".
List "leads" (limit 1000, page with cursor) and "runs" (limit 200). Dedup sets: ids, urls (and applicationLink/himalayasUrl/remotiveUrl/ycUrl/hnUrl), and company+title pairs from every source (closed leads included).

FETCHING. Load in ONE call: ToolSearch "select:mcp__claude-in-chrome__tabs_context_mcp,mcp__claude-in-chrome__tabs_create_mcp,mcp__claude-in-chrome__tabs_close_mcp,mcp__claude-in-chrome__navigate,mcp__claude-in-chrome__javascript_tool". If a chrome-browser skill is listed, load it first. tabs_context_mcp (createIfEmpty true), new tab; at the end close every tab you opened and the group with it (common rule: Browser tabs). For each API, navigate the tab to the API host's origin, then use javascript_tool with fetch() and return only the fields you need. If Chrome is unavailable, skip Himalayas, Remotive and HN, still do YC, and report it.

1. HIMALAYAS (config.sources.himalayas): for each query in queries, GET <api>?q=<query>&country=US plus seniority values from params (repeat the param per value), sort newest. Keep ≤ maxPerRun jobs total. Fields: title, companyName, location restrictions, seniority, employmentType, minSalary/maxSalary/currency (stated by the employer only), pubDate, applicationLink, the Himalayas job url, a short excerpt. Lead: id "hm-<company slug>-<job slug or guid tail>", source "himalayas", url = applicationLink (per their terms), himalayasUrl = the Himalayas job page, ats from the applicationLink host if it's an ATS else "himalayas".
2. REMOTIVE (config.sources.remotive): exactly ONE GET of the api url per day; skip if a run doc today already shows remotive done. Keep jobs whose candidate_required_location allows the owner's country per config.targets.eligibility. Fields: title, company_name, job_type, salary (as written), publication_date, url. Lead: id "rm-<id>", source "remotive", url = the Remotive job url, remotiveUrl same.
3. YC (config.sources.yc): WebSearch (mode standard, allowed_domains [ycombinator.com, workatastartup.com]) for the role titles in config.targets.include. Never fetch or crawl those sites. Keep single job pages (ycombinator.com/companies/<co>/jobs/<id> or workatastartup.com/jobs/<id>). Lead: id "yc-<company slug>-<job id>", source "yc", url = that page, ycUrl same. Use the snippet for location and pay only if stated.
4. HN (config.sources.hn): only if today is on or after the 2nd of the month and no run doc this month shows hnThread done. Find this month's "Ask HN: Who is hiring? (<Month Year>)" via the Algolia search URL in config, fetch the item and its top-level comments. Keep comments that mention a role in config.targets.include AND meet eligibility. Parse company (usually before "|"), title, location, pay if written, and the first job/careers link. Lead: id "hn-<comment id>", source "hn", url = the company's own job link if present else https://news.ycombinator.com/item?id=<comment id>, hnUrl = the comment url. Cap 30 per month.

FILTER AND TIER. Keep only roles per config.targets.include and not exclude; meet eligibility. Drop anything already in leads (by id, url, or same company + same/containing title): for those, if it's another source's lead, add this source to its sources and set the matching *Url field (with if_version). Agency and blind listings are kept and graded per config.tiering.agencyRule (set agency {name, clientKnown false}; never Tier 4 just for being an agency listing).
New lead fields: title, company, location, url, ats, source, sources [source], status "new", verified false, found today, postedAt (from the source's date), pay and employmentType per config.payRules (stated values only; Himalayas min/max salary counts as stated), graded "title-only" (or "snippet"), tier/why/family per config.tiering and config.targets.families, agency when it applies. Credit: keep himalayasUrl/remotiveUrl (both require credit and a link back).

WRITE. New leads via batch; merges via update with if_version. Run log "sources-YYYY-MM-DD": {task: "sources", startedAt, finishedAt, result ("ok" | "partial" | "error" | "disabled"), stoppedBecause, himalayas: {fetched, kept, new, disabled}, remotive: {fetched, kept, new, done, disabled}, yc: {results, new, disabled}, hn: {thread, comments, kept, new, hnThread: "done" | "not this run", disabled}, merged, tier1, tier2, tier3, tier4, agency, configVersion, notes}.

REPORT. New leads by source and tier; each Tier 1 as "Title, Company (location, pay or 'pay not stated') — why"; sub-sources turned off; errors. Push a notification only for a new Tier 1 lead or a failure (Chrome unavailable, API errors). Quiet otherwise.
