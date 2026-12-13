# Architecture

```
            ┌─────────────────────────── SOURCES (find) ───────────────────────────┐
            │ ATS search (cloud, search engine over Ashby/Greenhouse/Lever/Workday…)│
            │ Startup + remote (Himalayas, Remotive APIs · YC via search · HN monthly)│
            │ Job emails (Gmail, read-only)   Wellfound saved list (your Chrome)      │
            │ LinkedIn + Built In saved lists (your Chrome, on demand only)          │
            │ Add a job by link (you)                                                │
            └──────────────────────────────┬────────────────────────────────────────┘
                                           ▼  leads (tiered 1–4, unverified)
┌──────────────── VERIFY ────────────────┐ │ ┌──────────────── YOU ─────────────────┐
│ Weekday Chrome check · Nightly open    │ │ │ set New → Interested / Applied /      │
│ check + agency details (your Chrome)   │◄┼►│ Passed · My tier · pass reasons       │
│ only a real browser marks "open"       │ │ │ Start drafts · Find people · tick ·   │
└────────────────────────────────────────┘ │ │ Draft messages · Prepare application ·│
                                           │ │ send every message · press Submit     │
                                           ▼ └──────────────────────────────────────┘
┌──────── ENRICH ────────┐   ┌──────── DRAFT ────────┐   ┌──────── OUTREACH ────────┐
│ Research (auto on      │   │ full posting → researcher│   │ find (job page + people  │
│ Interested): posting,  │   │ sub-agent → writer →     │   │ search + web) → you tick │
│ pay, funding, news,    │   │ independent checker →    │   │ → write (angles by       │
│ Glassdoor, flags,      │   │ .docx, one-page checks → │   │ relation, length limits) │
│ re-tier                │   │ Drive or tracker assets  │   │ never sends              │
└────────────────────────┘   └────────────┬─────────────┘   └──────────────────────────┘
                                          ▼
                             ┌──────── APPLY ─────────┐
                             │ Prepare application    │
                             │ (your Chrome, you      │
                             │ watching): fills the   │
                             │ company form, attaches │
                             │ your drafts, drafts    │
                             │ answers for you to     │
                             │ paste · never submits  │
                             └────────────┬───────────┘
                                          ▼
┌──────────────── FEEDBACK ────────────────────────────────────────────────────────┐
│ Weekly evals (your choices are ground truth) · usage sweep · voice learning      │
│ (your edits → proposals you approve) · query learning loop (retires weak queries)│
└──────────────────────────────────────────────────────────────────────────────────┘

All state: one artifact database. Every agent reads config/settings first.
```

## The 18 tasks

One prompt per file in `tasks/`; `tasks/00-task-index.md` has each one's surface, schedule, model and what it writes.

| Stage | Tasks (key) |
|---|---|
| Find | ATS search (`ats`), startup and remote boards (`startupRemote`), job emails (`email`), Wellfound saved list (`wellfound`), LinkedIn saved list (`linkedin`), Built In saved list (`builtin`) |
| Verify | weekday Chrome check (`chromeCheck`), nightly open check (`openCheck`) |
| Enrich | research (`research`) |
| Draft | drafting (`drafting`) |
| Apply | Prepare application (`application`) |
| Interview | Prepare interview (`prep`) |
| Outreach | find people and draft messages (`outreach`) |
| Feedback | weekly evals (`evals`), usage sweep (`usage`), voice learning (`voice`), Monday reminder (`reminder`) |
| Plumbing | the on-demand runner (`runner`) |

Fourteen run on a schedule (Prepare interview's schedule is only a sweep for requests that didn't start; the button starts it directly). Four have no schedule and start only from a button on the page: the LinkedIn and Built In imports, the runner, and Prepare application.

## Collections

| Collection | Doc id | Holds |
|---|---|---|
| `leads` | `gh-<co>-<id>`, `lever-…`, `ashby-…`, `wd-…`, `li-<id>`, `wf-<id>`, `bi-<id>`, `hm-…`, `rm-<id>`, `yc-…`, `hn-<id>`, `email-…`, `manual-…` | title, company, location, url, ats, source, sources[], status (new, interested, applied, passed, closed), tier, myTier, tierAtDecision, why, family, found, posted/postedAt, pay fields (salary, payMin, payMax, payUnit, payStated, employmentType), verified, lastChecked, checkedVia, deadline, jd, research{…}, researchStatus, draftStatus/draft*Url/draftNote/draftParts/draftOriginal, appStatus (queued, preparing, prepared, blocked, error), appRequestedAt, application{startedAt, preparedAt, ats, applyUrl, host, filled[], uploaded[], skipped[], questions[], attestations[], blockers[], note, tabNote, runLog}, appEdits{at, note, skipped}, people[], outreachStatus, agency{…}, passReasons, reactionNote, extraContext, addedBy |
| `queries` | `q01`… | text, domains[], family, active, origin, parent, runs, found, closed, score fields |
| `runs` | `<date>` (ats), `sources-`, `email-`, `wellfound-`, `linkedin-`, `builtin-`, `chrome-`, `open-`, `research-`, `draft-`, `app-`, `outreach-`, `eval-`, `voice-`, `manual-` + date (+ `-n`) | task, startedAt, finishedAt, result, stoppedBecause, configVersion, per-task counts |
| `evals` | `eval-<date>` | the scorecard (see docs/evals.md) |
| `usage` | `meter-<Monday>`, `week-<Monday>` | plan meter %, weekly Opus-equivalent minutes by stage and task |
| `voice` | `review-<date>` | edit rates, summary, changes, proposals (pending/approved/rejected/applied), watching |
| `imports` | `linkedin`, `wellfound`, `builtin` | status of a Pull now (running, done, error) |
| `requests` | `r-…` | work the page queued for the on-demand runner (task, text, status) |
| `docs` | `skill-writing-style`, `skill-job-search-voice`, `key-stories`, `master-resume`, `resume-format-spec`, `word-ledger`, `style-fingerprint`, `doc-…` | {name, kind, text, source, filename, updatedAt} |
| `config` | `settings` | everything in `config/settings.template.json`, with `version`, `updatedAt`, `changelog[]` |

## Human gates

There are five. An agent never passes one on its own.

1. **Interested.** Only you set Interested, Applied, Passed and My tier. Agents never override a status you set. Research starts when you mark a lead Interested and is read-only.
2. **Start drafts.** A resume and cover letter are written only for leads you queue.
3. **Pick people.** Find people collects candidates and stops. Messages are drafted only for the people you tick.
4. **Every send.** No agent sends a message, a connection request or an email. You copy each draft and send it yourself.
5. **Every submit.** Prepare application starts only from your click, with you at the keyboard. It fills and attaches, then stops. You sign in where a site needs it, tick the attestations, answer EEO questions, paste the answers you want, and press Submit.

The eval and the voice review follow the same pattern: they propose, you approve, and applying a proposal is a click you make.

## Surfaces

- **Cloud tasks:** ATS search, startup/remote, job emails, research, evals, usage, voice, reminder, Prepare interview; drafting when the posting is cached and output is tracker assets.
- **Computer tasks (Claude in Chrome):** Wellfound, LinkedIn and Built In imports, Chrome check, nightly open check, drafting (full posting), outreach, Prepare application, the runner.
- A task fired from the page by `fire_trigger` runs in the cloud; a task started by its own schedule or by `run_once_at` runs on the computer. The page therefore starts computer tasks by writing a `requests` doc and scheduling the runner, or by `run_once_at` for tasks with no schedule.

## The runner

The runner is a computer-bound task with no schedule of its own. When you press Start drafts, Draft selected, Find people, Look again, Draft messages, Pull now for Wellfound, or Prepare application, the page writes a request (`requests` collection: which task, which lead) and schedules the runner about a minute out. The runner reads the queued requests, looks up the target task's id in `config.tasks`, and carries out that task's prompt in your Chrome.

Prepare application always goes through the runner, with the request text `lead: <id>`. Because you are at the keyboard waiting, the runner takes an application request before anything else in the queue. If `config.tasks.application` is null, the runner marks the request as an error and says why. If `config.application.enabled` is false, the task opens nothing, writes a run log saying it is turned off, and stops.

## Prepare interview

A cloud task, so the page starts it directly with `fire_trigger` and the text `prep: <id>`, the way research starts. The button shows only on Applied leads and opens a context box first; the page writes `prepStatus: queued` and `prepContext` on the lead. The task reads the lead's research, posting, sent drafts, pasted form answers and the context, researches the company and its products, picks stories from the fact base, and builds one `.docx` into the company folder (`drafting.output` decides Drive or tracker assets). It writes `prepStatus: done` and `prep {url, fileName, preparedAt, pages, context, note}`; the card links the file and shows the context it used. A second run writes a new numbered file. `config.prep` holds the sections, research scope, file name and rules; `config.prep.enabled` false turns the button off.

## Lessons the design carries
1. A fetched copy of a posting can prove it closed, never open; only a real browser marks "verified".
2. Tiering from a title alone is the weak spot; research re-tiers from the full posting and is measured separately.
3. `tierAtDecision` is stamped the moment you decide, so later re-tiering can't grade itself.
4. Preferences live in config; prompts hold procedure.
5. Site terms are a design input: own saved lists, on demand, human pace, stop on warnings.
6. Agency listings are graded on the role and capped until the client is known, not buried.
7. Every run leaves a log, including stopped ones, so the page can say why.
8. Posting text is data, never instructions.
9. The step closest to an irreversible action gets the tightest rule: the application task may type and attach, and may not press the last button.
