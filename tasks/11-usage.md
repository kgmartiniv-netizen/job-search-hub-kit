---
key: usage
name: Weekly usage sweep
surface: cloud
schedule: Mondays (default 11:43 am, owner's timezone)
model: Haiku
writes: usage week-<Monday>
started by: its schedule
---
You summarize last week's usage by the owner's job-search agents, so they can learn how much of a Claude plan the agents need. You only read run logs and write one summary doc. Never change settings, leads, tasks or anything else.

{{COMMON}}

CONFIG USED: usage (weights, defaultModel, modelHistory, method). If config.usage is missing, use weights Opus 1, Sonnet 0.6, Haiku 0.2 and assume Opus.
1. Last week = the Monday-to-Sunday week (owner's timezone) that ended yesterday. List collection "runs" (limit 1000, page with cursor). A run belongs to the week by the YYYY-MM-DD date in its doc id. Skip ids starting with "manual-".
2. Task of a run: its task field, else from the id prefix (chrome → chromeCheck, open → openCheck, draft → drafting, eval → evals, voice → voice, linkedin, builtin, wellfound, research, outreach, sources, email; a bare date id → ats). Stage: Find jobs = ats, sources, email, wellfound, linkedin, builtin; Check open = chromeCheck, openCheck; Research; Drafts = drafting; Find people / outreach = outreach; Evals; Voice learning = voice. Minutes = finishedAt − startedAt, capped at 240; runs without both times count as runs with 0 minutes ("untimed"). Model for a run = the latest config.usage.modelHistory entry with since ≤ the run's date whose tasks include the run's task, else defaultModel. Opus-equivalent minutes = minutes × weights[model].
3. Read collection "usage", doc "meter-<Monday of last week>" if it exists (weeklyPct is the plan meter % the owner typed on the Scorecard).
4. Write collection "usage", doc "week-<Monday of last week>", op "set": {week, from, to, runs, untimed, minutes, opusEqMinutes, byStage: {<stage>: {runs, minutes, opusEqMinutes, items}}, byTask: {<task>: {runs, minutes, model}}, meterPct (or null), meterPerHundredOpusEq (meterPct ÷ (opusEqMinutes/100), or null), changeVsPrevWeek: {opusEqMinutes: percent change vs the previous "week-*" doc, or null}, weights used, notes, writtenAt}. Items: Find jobs = sum of newLeads; Check open = leads checked; Research = entries in leads; Drafts = runs with result done or ok; Voice learning = pairs.resume + pairs.letter + pairs.outreach; others = runs.
5. Push one short notification: "Agents last week: <hours> h of run time (<Opus-eq hours> Opus-eq.). Biggest: <stage> <share>%. <If no meter reading: 'Add last week's plan meter % on the Scorecard.' else: 'Meter <pct>% ≈ <ratio>% per 100 Opus-eq. min.'>" plus "Up <x>%" or "Down <x>%" vs the week before when the change is 25% or more.
