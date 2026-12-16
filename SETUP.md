# Setting up your own Job Search Hub, one prompt at a time

This is the fallback to `START.md`. `START.md` gives you one prompt and the assistant runs the whole setup as a conversation (its playbook is `SETUP-AGENT.md`). If you would rather go step by step, each numbered block below is a prompt. Paste it into a chat in a Claude project you create for your job search (upload this kit's files to the project first). Do the phases in order; each one ends with something you can check. Nothing here asks for a password: you sign in to Chrome, Gmail and Drive yourself, and the agents use those sessions.

What you need:
- A Claude plan with Projects, scheduled tasks and artifacts (the tracker page is an artifact with a database).
- Optional: the Claude desktop app with Claude in Chrome, for the tasks that read sites in your own browser (Wellfound, LinkedIn and Built In saved lists, the open/closed checks, the full posting for drafts, finding people, preparing application forms).
- Optional: Gmail connected (job-alert emails as a source) and Google Drive connected (drafts saved as Word files and PDFs; otherwise drafts are saved as files on the tracker).

Time: 30–40 minutes for the cloud install, another 20 for the computer tasks.

---

## 0. Interview: fill in your settings

```
You're setting up my Job Search Hub from the kit in this project. Read README.md, config/settings.template.json and config/settings.example.json. Then interview me, one topic at a time with open-ended questions (no multiple choice), to fill every {{placeholder}} in the template and the fields listed in kit.mustSet:

1. Who I am: full name, short name, home area, time zone, the pay zone to read when a posting lists pay by location, and my LinkedIn, GitHub and portfolio links (any can be blank).
2. What I'm looking for: role titles and levels (include and exclude), where I can work (eligibility), and a one-paragraph candidate profile: my past employers with what each was about, the domains and kinds of work I've shipped.
3. Fit rules: the 3–8 domains where I'm a core match; hard gaps that should sink a role only when they are its core mandate; things that sound like a match but aren't; staffing agencies I keep seeing.
4. Sources and schedule: which I want on (company ATS boards; startup and remote boards; job emails if Gmail is connected; Wellfound, LinkedIn and Built In saved lists if I'll run the computer tasks), and when each should run (offer the template's times). Whether I'll run the computer tasks at all. If I will, point me at docs/sources-and-terms.md and ask whether the nightly check may open the single LinkedIn job page of a role I marked Interested; record my answer and, if yes, my name and today's date in approvedBy.
5. Applications (only if I'll run the computer tasks): explain Prepare application in three sentences and ask whether I want it. If yes, ask for the exact values to type into forms (name as on my resume, email, phone, city, state, postal code, country, work authorization answer, whether I need sponsorship, notice period, relocation and remote-preference answers, how I heard about roles, pronouns only if I want them filled), how salary questions should be answered (one rule), and how EEO questions should be handled (leave blank by default).
6. Outreach: my school as LinkedIn shows it; former employers as LinkedIn shows them; whether I have LinkedIn Premium; whether the web people-search is on; and, if I'll run the computer tasks and have read docs/sources-and-terms.md, whether the outreach task may run LinkedIn's own people search (record approvedBy the same way).
7. Drafts: Drive or on-tracker files; the folder if Drive; how I want files named.
8. Interview prep: explain Prepare interview in two sentences (one button on an Applied lead writes an interview prep file into the company folder; it runs in the cloud) and ask whether I want it.
9. Notifications: read me the template's defaults and take changes.

Keep my method defaults unless I say otherwise. When we're done, write the finished settings to config/settings.json (valid JSON, same shape as the template; the only placeholder left is tracker.url) and show me the fields you filled so I can correct them. Don't create anything else yet.
```

Check: `settings.json` has no `{{` left except `tracker.url`, and the candidate profile reads like you.

## 1. Publish the tracker page and write the settings

```
Create my tracker: publish page/job-search-hub.html as a new artifact titled "Job Search Hub" (icon "tracker"), then declare its capabilities: db, mcp with server "Claude Code Remote" and tools fire_trigger and update_trigger, and user. Put the artifact's URL into config/settings.json as tracker.url and set kit.installedAt to today, then write that JSON to the artifact's database as collection "config", document "settings" (op set). Give me the artifact link and tell me to open Menu → Search setup to confirm my target roles, fit rules and sources show up. Do not create any scheduled tasks yet.
```

Check: the page opens, the Leads header shows your target roles, and Search setup shows a "Make it yours" checklist with only the items you haven't filled.

## 2. Voice: how you write

```
Help me set up my voice for the drafting and outreach agents. Read skills/writing-style/SKILL.md and skills/job-search-voice/SKILL.md (templates with a worksheet). Ask me for 3–5 samples of my own writing (emails, a cover letter I liked, a doc I wrote) and one cover letter I'd be happy to send. From those, fill both templates in my voice: tone, the constructions I never use, how I open and close a letter, the mechanical errors I tend to make, and the measured fingerprint (sentence length, commas per sentence, tense, word choices). Show me each before saving. Then save them in the tracker's database, collection "docs": document "skill-writing-style" {name, kind: "skill", text, source: "setup", updatedAt} and "skill-job-search-voice" the same way. Also offer to create them as Claude skills with the same names, and if I say yes, set drafting.voiceSkills in config/settings to those names (op update with ifVersion, bump version, add a changelog entry).
```

Check: Search setup → Voice & facts shows both skills with word counts.

## 3. Fact base

```
Build my fact base. Read factbase/key-stories.template.md and factbase/resume_docx_format_spec.md. Ask me for my resume (paste or attach) and walk me through each role with open-ended questions until every claim has a specific, verifiable line: what I owned, what shipped, numbers only when I state them, who I worked with. Never add a number I didn't say. Write the result as key stories in the template's shape, then save to the tracker's database, collection "docs": "key-stories" {name: "Key stories (fact base)", kind: "fact", text}, "master-resume" (my resume as text), "resume-format-spec" (the spec as given, adjusted to my header and section order), "word-ledger" (empty table with the header row), "style-fingerprint" (the fingerprint from step 2). Show me the key stories before saving.
```

Check: Voice & facts shows all seven documents filled.

## 4. Cloud tasks (the default install)

```
Create my cloud scheduled tasks from the kit. For each file below, build the prompt: take the file's body (after the front matter), replace {{COMMON}} with the full text of tasks/_common.md and {{TRACKER_URL}} with tracker.url from config/settings. Create the task with the schedule from config/settings (my time zone; for usage and reminder, the default in tasks/00-task-index.md) and the model from the front matter, with push notifications on. After creating each one, write its id into config/settings tasks.<key> (op update with ifVersion, bump version, one changelog entry for the batch).

Files: 01-ats.md (key ats), 02-startup-remote.md (startupRemote), 07-research.md (research), 10-evals.md (evals), 11-usage.md (usage), 12-voice.md (voice), 13-reminder.md (reminder). Add 18-interview-prep.md (prep) if I said yes to interview prep, and set prep.enabled true. Add 03-email.md (email) only if Gmail is connected; set sources.email.enabled accordingly. Add 08-drafting.md (drafting) now if drafting.output.mode is artifact-assets; if it is drive, Drive must be connected.

Then show me the task list with ids and next run times, and remind me that every run reads config/settings first, so changes go in Search setup, never in the prompts.
```

Check: Search setup → Tasks & tracker shows ids for the tasks you created; the Scorecard's run history fills in after the first morning.

## 5. Computer tasks (optional; needs the desktop app with Claude in Chrome)

```
Create my computer-bound tasks. Explain first, in a few lines, how these differ: they run in my own Chrome on this computer, so the computer must be awake with Chrome open; a task started from a page button by fire_trigger runs in the cloud without Chrome, so the page starts them by scheduling a one-time run instead, through the on-demand runner. Then create, from the kit files with {{COMMON}} and {{TRACKER_URL}} filled: 04-wellfound.md, 05-chrome-check.md, 06-open-check.md, 08-drafting.md (if not created in step 4), 09-outreach.md, 14-linkedin-import.md, 15-builtin-import.md, 16-runner.md, and 17-prepare-application.md if I said yes to Prepare application in step 0. Skip the import for any saved list I turned off. For each: "Require this computer" on; the runner also with automatic approval and notifications off; linkedin, builtin, runner and application have no schedule. Write every id into config/settings tasks.<key>; set sources.wellfound/linkedin/builtin enabled per what I said in the interview; if you created the application task, set application.enabled to true in the same update. If any of these can only be created in the desktop app, give me the exact prompt text and settings to paste there, and ask me for the id afterwards.
```

Check: Pull now on a saved-jobs source starts within a minute and writes a run log; the Import panel shows it.

## 6. Verify

```
Verify my Job Search Hub end to end and report what you find, fixing what you can:
1. Run the ATS search task once now (fire it) and confirm a run log appears and new leads show on the page.
2. Add a job by link on the page (I'll paste one), confirm research starts and the Research panel fills.
3. If drafting is set up: queue one draft, confirm the files land where config says and the card shows the links.
4. If the computer tasks exist: Pull now on Wellfound or LinkedIn, confirm a run log with result ok. If Prepare application exists: on the first Drafted lead with a Greenhouse, Lever or Ashby posting, run it while I watch; confirm the panel shows Ready to submit and that Submit was never pressed.
5. Check: every tasks.<key> in config matches a real task; no task prompt contains my name, a Drive id or a task id (they come from config); Voice & facts has text in every slot the agents need; the Scorecard shows the tasks' models in Where the agents spend time.
List anything that didn't pass with the fix.
```

---

## Day to day
- New leads land as New. Set a tier of your own by clicking the badge; mark Interested, Applied or Passed; say why you passed when asked. These are the ground truth the Monday eval grades the agents against.
- Interested starts research. Start drafts when you want files. Find people, tick who to contact, Draft messages, then copy and send each one yourself. On a Drafted lead, Prepare application fills the company's form while you watch; you tick the attestations and submit. On an Applied lead, Prepare interview writes a prep file into the company folder; paste what you know about the interview first.
- Monday: the eval scorecard, the usage sweep and the voice review (approve or reject its proposals on the Scorecard).
- Change anything in Menu → Search setup. Every save bumps the settings version and keeps a changelog; the next runs use it. Turn any agent off there; the rest keep working.
