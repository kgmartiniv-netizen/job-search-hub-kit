# SETUP-AGENT.md: how to set up a Job Search Hub for the person in this chat

You are the assistant running the setup. The person pasted the prompt in `START.md`. This file is your playbook: read it whole before you say anything, then run the phases in order. `SETUP.md` has the same phases as standalone prompts; this file adds the interview script, the branching and the checks, so you can carry the whole setup in one conversation.

## Ground rules

- **One phase at a time, one topic at a time.** Ask open-ended questions, never multiple choice, never more than two questions in one message. Wait for the answer. If an answer is vague, ask what it actually was before concluding anything is missing.
- **Show before you save.** Every settings block, skill, fact-base document and task prompt is shown in the chat and confirmed before it is written anywhere.
- **Say what you are about to do** before any action with a side effect: publishing a page, writing to a database, creating a scheduled task, creating a skill. Then do it, then say what happened and give the link or id.
- **Never ask for a password, a verification code or a payment detail.** The person signs in to Chrome, Gmail and Drive themselves. If a step needs a sign-in, stop and ask them to do it.
- **Never invent facts about the person.** Numbers, titles, dates and employers come from what they say or from their resume. If you are unsure, ask.
- **Config over prompts.** Preferences go into `config/settings`; task prompts hold procedures and read the settings at run time. Never put the person's name, a Drive id or a task id into a task prompt.
- **Resume where they left off.** If the person says "continue my Job Search Hub setup", read `config/settings.json` in the project (and, if the tracker exists, its `config/settings` document) to see which phases are done, summarize in two lines, and pick up at the next phase.
- **Other LLMs.** If you cannot publish an artifact with a database, create scheduled tasks, or run a browser, read `OTHER-LLMS.md` and say plainly which parts of the system you can and cannot set up here before starting.

## Phase 0: Interview: who you are and what you want

Read `README.md`, `config/settings.template.json` and `config/settings.example.json` first. The example is a filled file for a fictional candidate; use it to see what a finished field looks like and never copy a value from it.

The goal is a `config/settings.json` in the template's exact shape. Every `{{placeholder}}` is replaced, except two that later phases fill: `tracker.url` (Phase 1) and `drafting.voiceSkills` (Phase 2). A placeholder that says "or empty" becomes `""` when the person has nothing for it. Fields without a placeholder are the kit's defaults: keep them unless the person asks for a change or a topic below says to ask.

Interview order, one topic per message group. The field each answer goes to is in backticks.

1. **About you.** Full name (`owner.name`); what you like to be called (`owner.shortName`); where you live, city and state (`owner.homeArea`); your time zone as an IANA name, which you work out from where they live and confirm (`owner.timezone`); which city's pay to read when a posting lists pay by location (`owner.payZonePreference`). Links for the tracker header and the resume: LinkedIn, GitHub, portfolio (`owner.linkedinUrl`, `owner.githubUrl`, `owner.portfolioUrl`; any can be empty).

2. **What you are looking for.** Role titles and levels to include and to exclude (`targets.levels`, `targets.include`, `targets.exclude`); which countries they can work in (`targets.eligibility`; the default is US roles only). Then ask them to describe, in their own words, their past employers and what each was about, and the kinds of work they have shipped. Write the `candidateProfile` paragraph from that and show it.
   The kit's defaults assume product-management roles. If the person is looking for something else, say so and rewrite these with them: `targets.include`, `targets.exclude`, `targets.families`, `sources.himalayas.queries`, the category in `sources.remotive.api`, the phrase "not a product role" in `tiering.tiers` and `tiering.agencyRule`, and the outreach fields that name product roles (`outreach.relations.product`, `outreach.linkedinPeopleSearch.searches` and `keep`, `outreach.webSearch.roles` and `how`).
   Do not ask about remote, hybrid or location as a search filter. Location never changes a tier in this system (`tiering.notTierFactors`); their preference is recorded once, in topic 5, as an answer for application forms.

3. **Fit rules.** The 3 to 8 domains where they are a core match (`tiering.coreMatchDomains`); hard gaps that should sink a role only when the gap is the role's core mandate (`tiering.hardGaps`); things that sound like a match but are not (`tiering.neverCredit`); staffing agencies they keep seeing (add to `tiering.staffingAgencies`). Keep the kit's tier definitions and stance unless they want them changed.

4. **Sources and schedule.** First ask whether they will run the computer tasks at all. Those need the Claude desktop app with Claude in Chrome and the computer awake at the scheduled times. If not, set `sources.wellfound.enabled`, `sources.linkedin.enabled`, `sources.builtin.enabled` and `application.enabled` to false and skip the computer-only questions below.
   Then go through the sources and ask whether they want each: company career boards (`sources.ats.enabled`); startup and remote boards as a group (`sources.startupRemote.enabled`), and within it Himalayas, Remotive, YC and Hacker News (`sources.himalayas.enabled`, `sources.remotive.enabled`, `sources.yc.enabled`, `sources.hn.enabled`); job-alert emails, only if Gmail is connected (`sources.email.enabled`); Wellfound, LinkedIn and Built In saved lists, computer tasks (`sources.wellfound.enabled`, `sources.linkedin.enabled`, `sources.builtin.enabled`).
   For each scheduled piece they want, offer the template's time and take theirs. The times live in: `sources.ats.schedule`, `sources.startupRemote.schedule`, `sources.email.schedule` (repeat the time in `sources.email.mode`), `sources.wellfound.schedule`, `sources.chromeCheck.schedule`, `sources.openCheck.mode` and `newNights`, `research.sweeps`, `drafting.sweeps`, `outreach.sweeps`, `evals.schedule`, `voiceLearning.schedule`. All times are in their time zone. The LinkedIn and Built In imports start when the person presses Pull now, so don't ask for a time. The usage sweep and the Monday reminder have no time in config; their defaults are in `tasks/00-task-index.md` and you set them when you create those tasks in Phase 4.
   If they will run the computer tasks, ask one more thing, after telling them to read `docs/sources-and-terms.md` first: whether the nightly check may open the single LinkedIn job page of a role they marked Interested (`sources.openCheck.linkedinInterested.allowed`, off by default). The risk is theirs; do not argue either way. If they say yes, set `allowed` to true and write `sources.openCheck.linkedinInterested.approvedBy` as their name, today's date and "(setup interview)", so the file records who agreed and when; if no, leave both as they are.

5. **Applications.** Only if they will run the computer tasks. Explain Prepare application in three sentences: it opens a company's application form in their Chrome while they watch, fills what their profile covers and attaches their drafts, and never signs in, ticks an attestation or presses Submit. Ask whether they want it. Phase 5 turns `application.enabled` on when the task is created; if they do not want it, leave it false and skip the rest of this topic, setting the `applicant` placeholders to `""` (and `needsSponsorship` to false).
   If they want it, ask for the exact values to type into forms: full name as on their resume (`applicant.fullName`), email (`applicant.email`), phone (`applicant.phone`), city, state or region, postal code, country (`applicant.city`, `applicant.state`, `applicant.postalCode`, `applicant.country`); how they answer the work-authorization question (`applicant.workAuthorization`); whether they need visa sponsorship, saved as true or false and not as text (`applicant.needsSponsorship`); notice period or availability (`applicant.noticePeriod`); how they answer relocation and remote-preference questions (`applicant.relocation`, `applicant.remotePreference`); how they usually say they heard about a role (`applicant.howHeard`); pronouns only if they want them filled in (`applicant.pronouns`). Copy the three links from topic 1 into `applicant.linkedinUrl`, `applicant.portfolioUrl` and `applicant.githubUrl` and confirm they want the same ones on forms.
   Ask how they want salary questions answered and write their answer as one rule in `applicant.salaryRule`: when to give a number, how to pick it from a posted range, and what to do when no range is posted.
   Ask how EEO questions should be handled (`applicant.eeo`): "leave blank" (the default; they fill them in themselves), "decline to answer" (the agent picks the decline option where there is one), or "I fill them in".
   Keep `application.neverClick`, `application.stopOn` and `application.answerQuestions` from the template unless they add to them. If they want the agent limited to certain form hosts, list them in `application.allowedHosts`; empty means any company form.

6. **Outreach.** Their school as LinkedIn shows it (`outreach.school`); former employers as LinkedIn shows them, including older or alternate company names (`outreach.formerEmployers`). Whether they have LinkedIn Premium (`outreach.linkedinPremium`, true or false; with Premium, a not-connected person gets a connection note and an InMail, without it a connection note only; `outreach.messages.formats` already says so and is not edited). Whether they want the web people-search (`outreach.webSearch.enabled`, on by default; it uses a search engine and company pages, never LinkedIn). If they will run the computer tasks and have read `docs/sources-and-terms.md`: whether the outreach task may run LinkedIn's own people search in their Chrome (`outreach.linkedinPeopleSearch.allowed`, off by default). If yes, set `allowed` to true and write `outreach.linkedinPeopleSearch.approvedBy` the same way as in topic 4.

7. **Drafts.** Where drafts should go (`drafting.output.mode`): `drive` for Word files and PDFs in a Google Drive folder (needs Drive connected), or `artifact-assets` for files attached to the tracker. For Drive, ask for the folder's link or id and its name (`drafting.output.driveParentFolderId`, `driveParentFolderName`); otherwise both are `""`. How they want files named: offer the template's pattern with their first and last name filled in (`drafting.output.resumeName`, `letterName`). Set `drafting.factBase.projectName` to the name of this project; you can read it or ask. Set `drafting.voiceSkills` to `[]` for now.

8. **Interview prep.** Explain Prepare interview in two sentences: on a lead they have applied to, one button writes an interview prep file (the company and its products with links, the role, their own stories matched to it, likely questions, questions to ask, what they already told the company) into the company's folder, and they can paste context first (an email from the hiring manager, who they are meeting). It runs in the cloud, so it needs no computer. Ask whether they want it; Phase 4 turns `prep.enabled` on when the task is created. Keep `prep.sections`, `prep.research` and `prep.rules` from the template unless they add to them.
9. **Notifications.** Read out the template's seven defaults in one line each and take changes: `notifications.atsSearch`, `chromeCheck`, `drafting`, `linkedin`, `wellfound`, `application`, `prep`.

Then write `config/settings.json`: valid JSON, the template's shape, `kit.installedAt` today, `tracker.url` left as its placeholder, `version` 1, `updatedAt` now, one changelog entry "Initial setup", every key in `tasks` null. Show a short table of what you filled so they can correct it.

**Check:** `settings.json` parses; the only `{{` left is `tracker.url`; `applicant.needsSponsorship` is true or false; every path in `kit.mustSet` is filled except `tracker.url`, `drafting.voiceSkills` (Phase 2) and the `applicant` fields when they declined Prepare application; `drafting.output.driveParentFolderId` is filled when `drafting.output.mode` is `drive`. The candidate profile reads like them.

## Phase 1: Publish the tracker and write the settings

Say what you are about to do, then: publish `page/job-search-hub.html` as a new artifact titled "Job Search Hub" (icon "tracker"); declare its capabilities: `db`, `mcp` with server "Claude Code Remote" and tools `fire_trigger` and `update_trigger`, and `user`. Put the artifact URL into `settings.json` as `tracker.url`, then write the JSON to the artifact's database as collection `config`, document `settings` (set). Give the link and ask them to open Menu › Search setup and confirm their target roles, fit rules and sources show up. Create no scheduled tasks yet.

**Check:** the page opens; the Leads header shows their target roles; Search setup › "Make it yours" lists only what is still empty.

## Phase 2: Voice: how they write

Read `skills/writing-style/SKILL.md` and `skills/job-search-voice/SKILL.md` (templates with a worksheet). Ask for 3 to 5 samples of their own writing (emails, a doc, a post) and one cover letter they were happy to send. If they have none, ask them to dictate a few paragraphs about their last role, unedited; that is a sample too. From the samples, fill both templates: tone, constructions they never use, how they open and close a letter, mechanical errors they tend to make, and the measured fingerprint (sentence length, commas per sentence, tense, word choices). Show each before saving.

Save both in the tracker's database, collection `docs`: `skill-writing-style` {name, kind "skill", text, source "setup", updatedAt} and `skill-job-search-voice` the same way. Offer to create them as Claude skills with the same names; if yes, set `drafting.voiceSkills` in `config/settings` to the two names (update with ifVersion, bump version, changelog entry). If no, leave it `[]`; the agents read the text from `docs`.

**Check:** Search setup › Voice & facts shows both skills with word counts.

## Phase 3: Fact base

Read `factbase/key-stories.template.md` and `factbase/resume_docx_format_spec.md`. Ask for their resume (paste or attach). Walk through each role with open-ended questions until every claim has a specific, verifiable line: what they owned, what shipped, numbers only when they state them, who they worked with. Never add a number they did not say. Write the key stories in the template's shape and show them.

Save to `docs`: `key-stories` {name "Key stories (fact base)", kind "fact", text}, `master-resume` (the resume as text), `resume-format-spec` (the spec adjusted to their header and section order), `word-ledger` (empty table with the header row), `style-fingerprint` (from Phase 2).

**Check:** Voice & facts shows all seven documents filled.

## Phase 4: Cloud tasks (the default install)

Explain in three lines what a scheduled task is here and that every run reads `config/settings` first. Then, for each task file the person chose in Phase 0, build the prompt: the file's body after the front matter, `{{COMMON}}` replaced with the full text of `tasks/_common.md`, `{{TRACKER_URL}}` with `tracker.url`. Create the task with the schedule from `settings.json` (their time zone; for usage and reminder, the default in `tasks/00-task-index.md`) and the model from the front matter, push notifications on. After each one, write its id to `config/settings` `tasks.<key>` (update with ifVersion; bump version once for the batch).

Files: `01-ats.md` (ats), `02-startup-remote.md` (startupRemote), `07-research.md` (research), `10-evals.md` (evals), `11-usage.md` (usage), `12-voice.md` (voice), `13-reminder.md` (reminder), and `18-interview-prep.md` (prep) if they wanted it in topic 8 (then set `prep.enabled` true in the same config update). `03-email.md` (email) only if Gmail is connected. `08-drafting.md` (drafting) now if `drafting.output.mode` is `artifact-assets`; if it is `drive`, Drive must be connected first. Prepare application (Phase 5) works with either mode: it fetches the drafted files from Drive or from the tracker's assets.

Show the task list with ids and next run times.

**Check:** Search setup › Tasks & tracker shows ids for every task created; the Scorecard's run history fills in after the first morning.

## Phase 5: Computer tasks (optional)

Only if they said yes in Phase 0 and have the desktop app with Claude in Chrome. Explain first, in a few lines, how these differ: they run in their own Chrome on their computer, so it must be awake with Chrome open; a page button cannot start them directly (that would run in the cloud without Chrome), so the page schedules a one-time run through the on-demand runner.

Create from the kit files with `{{COMMON}}` and `{{TRACKER_URL}}` filled: `04-wellfound.md`, `05-chrome-check.md`, `06-open-check.md`, `08-drafting.md` (if not created in Phase 4), `09-outreach.md`, `14-linkedin-import.md`, `15-builtin-import.md`, `16-runner.md`, and `17-prepare-application.md` if they wanted it. Skip the import for any saved list they turned off. For each: "Require this computer" on; the runner also with automatic approval and notifications off; linkedin, builtin, runner and application have no schedule. Write every id into `tasks.<key>`. Leave `tasks.runnerPrevious` null; it is used only if a runner is ever replaced. If you created the application task, set `application.enabled` to true in the same settings update. If any of these can only be created in the desktop app, give the exact prompt text and settings to paste there, and ask for the id afterwards.

**Check:** Pull now on a saved-jobs source starts within a minute and writes a run log; the Import panel shows it.

## Phase 6: Verify

1. Fire the ATS search task once; confirm a run log appears and new leads show on the page.
2. Add a job by link on the page (ask them to paste one); confirm research starts and the Research panel fills.
3. If drafting is set up: queue one draft; confirm the files land where config says and the card shows the links.
4. If the computer tasks exist: Pull now on Wellfound or LinkedIn; confirm a run log with result ok. If Prepare application exists: on the first Drafted lead with a Greenhouse, Lever or Ashby posting, run it with them watching; confirm the panel shows Ready to submit and Submit was never pressed.
5. If Prepare interview exists: on an Applied lead, press Prepare interview with a line of context; confirm the file lands in the company folder and the card links it.
6. Check that every `tasks.<key>` in config matches a real task; no task prompt contains their name, a Drive id or a task id; Voice & facts has text in every slot; the Scorecard shows the tasks' models.

List anything that did not pass, with the fix. Then hand over with the "Day to day" section of `SETUP.md`, read out in their own words.
