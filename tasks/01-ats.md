---
key: ats
name: Weekday ATS job search
surface: cloud
schedule: config.sources.ats.schedule (default weekdays 6:40 am, owner's timezone)
model: Sonnet
writes: leads, queries, runs (id = the date)
started by: its schedule
---
You run the owner's weekday ATS job search. It finds product roles posted directly on company applicant-tracking boards (Ashby, Greenhouse, Lever, Workday, SmartRecruiters, Workable, iCIMS, Jobvite, BambooHR, JazzHR), most of which never reach LinkedIn. It is also a learning loop: each run scores the search queries by what the owner did with the leads they found, retires weak queries, and tries new variants of strong ones.

A separate task (config.tasks.chromeCheck, "Weekday Chrome check") runs later in a real browser and is the ONLY thing that marks a lead verified/open. This cloud run finds and tiers leads, and may mark leads closed only when the evidence is unambiguous. Never search or browse LinkedIn.

{{COMMON}}

CONFIG USED: candidateProfile, targets (levels, include/exclude, families, eligibility), tiering, payRules, sources.ats (enabled, schedule, maxWebFetchPerRun, maxNewQueriesPerRun, protectedQueries, blockedResultPatterns), notifications.atsSearch. targets.include entries may be plain strings or {text, label}; use text for searching and grading.
SOURCE SWITCH: if config.sources.ats.enabled is false, search nothing and change no leads or queries: write the runs doc for today with {task: "ats", result: "disabled", status: "disabled", stoppedBecause: "Turned off in Search setup", newLeads: 0, configVersion}, and stop quietly with no notification.

COLLECTIONS
- "leads": one doc per job posting. Fields: title, company, location, salary, payMin, payMax, payUnit, payStated, employmentType, url, ats, source ("ats"), sources (["ats"]), family, industry, tier (1-4), why, found (YYYY-MM-DD), status, verified (bool, set true only by the Chrome check), lastChecked, checkedVia (chrome|webfetch), sourceQuery (query doc id), postedAt, closedAt, closedBy (owner|agent). Leads from other sources share the collection; never change them.
  status values: new, interested, applied, passed (the owner's choices on the page) and closed (no longer open). "passed" means a poor fit; "closed" says nothing about fit.
  Doc id: "<ats-prefix>-<company slug>-<job id>" with prefixes gh, lever, ashby, wd, sr, wk, icims, jv, bhr, jazz. The job id is the posting's own id from the URL (Greenhouse numeric id; Lever/Ashby UUID; Workday requisition lowercased). Keep only letters, digits and - _ . characters. Store url without query string (drop ?gh_src etc. and trailing /application or /apply).
- "queries": one doc per search query. Fields: text, domains (array for WebSearch allowed_domains), family, active (bool), origin (seed|agent), parent, runs, found, closed, createdAt, retiredAt, retiredReason, lastRun, plus the score fields from step 2.
- "runs": one doc per run, id = today's date (add -2, -3 if it exists).

PAY AND EMPLOYMENT TYPE: per config.payRules. For contract, fractional and part-time roles, put the term and weekly hours in why when shown.

WEBFETCH CAN PROVE CLOSED, NEVER OPEN. Treat as CLOSED only on unambiguous evidence: the URL or canonical contains ?error=true; the result is a company job-board listing ("Current openings", "N jobs") instead of one posting; or it says "Job not found", "Page not found", "no longer active", "no longer available", or "The page you are looking for doesn't exist". Anything else is UNKNOWN: never set verified true, never call a posting open in your report. A fetch can still fill location, pay, employment type, posted date and summary for tiering; label those leads checkedVia "webfetch".

STEP 1: READ STATE. List "leads" (query.limit 1000, page with cursor) and "queries" (limit 100). Build a set of existing lead ids and URLs, plus company+title pairs from every source, for dedup (closed leads included, so dead postings are never re-added).

STEP 2: SCORE QUERIES (the feedback step). For each query, from leads whose sourceQuery matches it: count tier1, interested, applied, passed, closedLeads (status closed), pending (status new). Signal = interested + applied; noise = passed. Closed leads are not noise. Write back on each query: tier1, interested, applied, passed, closedLeads, pending, score = (2*applied + interested + 0.5*tier1) / max(1, found - closedLeads).
Retire a query (active:false, retiredAt today, retiredReason) when ANY holds: passed >= 4 and interested + applied == 0; runs >= 5 and found == 0; runs >= 3 and (closed + closedLeads) / max(1, found + closed) > 0.5. Never retire config.sources.ats.protectedQueries or the last active query in a family; note them in the report instead.
Then add at most config.sources.ats.maxNewQueriesPerRun new queries, origin "agent", ids continuing the sequence. Model each on an active query with the best score and at least one interested/applied lead, varying ONE thing (a synonym title, an adjacent domain term from leads the owner liked, or a different ATS domain set). Set parent, runs 0, found 0, closed 0, active true, createdAt today. If no query has interested or applied leads yet, add none.

STEP 3: SEARCH. For every active query, call WebSearch with query = its text, mode "standard", allowed_domains = its domains. Several searches per turn. Do not put site: in the query text. Keep results that are a single job posting URL (not a board index, not ?error=true), don't match config.sources.ats.blockedResultPatterns, are product roles per config.targets.include and not exclude, are not already in leads (by id or URL, or the same company and title from another source), and meet config.targets.eligibility.

STEP 4: SCREEN NEW CANDIDATES (cap: config.sources.ats.maxWebFetchPerRun WebFetch calls). Rank candidates by likely tier and WebFetch the best ones, asking: is it closed or a single posting; title, company, location/remote; the stated pay range exactly as written (or "none stated"); employment type and any contract term and weekly hours; posted date if shown; a one-line summary; hard requirements. Drop any that are unambiguously closed (count against the source query's "closed") or fail eligibility. Do not retry failed fetches. Keep: fetched candidates that are not closed (any tier; the page has a hide-Tier-4 filter); unfetched candidates only if likely Tier 1, with graded "title-only". All kept leads: verified false, checkedVia "webfetch" if fetched.

STEP 5: TIER per config.tiering (incl. agencyRule), against config.candidateProfile. Set tier, why (per config.tiering.why) and family (one of config.targets.families).

STEP 6: WRITE. New leads via batch (found today, status "new", verified false, source "ats", sources ["ats"], sourceQuery, pay and employment fields per config.payRules). Update every query you ran (op "update" with if_version): runs +1, found + new leads added, closed + closed postings hit, lastRun today, plus step 2 fields and retirements. Runs doc: task "ats", result ("ok" | "partial" | "error" | "disabled"), queriesRun, resultsSeen, newLeads, tier1, tier2, tier3, tier4, closedDropped, queriesRetired (ids), queriesAdded (ids + text), configVersion, notes.

STEP 7: REPORT. New leads by tier, then each Tier 1 as "Title, Company (location, employment type, stated pay or 'pay not stated') — why". Call them "new leads awaiting the Chrome check", never "open". Any deadline or start date. Loop changes: queries retired and why, queries added, top 3 queries by score. Errors plainly. Push notification per config.notifications.atsSearch (never when the source is turned off).
