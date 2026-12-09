# Running the Job Search Hub with ChatGPT or Gemini

The kit is built for Claude. The setup conversation in `SETUP-AGENT.md` assumes three things the assistant can do: publish a page that has its own database, create scheduled tasks that can use tools, and work in a browser you are signed in to. ChatGPT and Gemini each do part of that. This file says which phases of the setup carry over unchanged, which need a stand-in, and which do not carry over, with the fallback for each.

Everything about ChatGPT and Gemini below was checked on **December 8, 2026** against the vendors' own help pages (listed at the end). These products change monthly and features vary by plan and country. Where a help page did not answer a question, this file says so instead of guessing. Check your own account before relying on any limit here.

## The short version

| Setup phase | Carries over? | On ChatGPT or Gemini |
|---|---|---|
| 0. Interview (your settings) | Yes, as is | Same conversation. The result is `config/settings.json`, a plain file. |
| 2. Voice (how you write) | Yes, as is | Same conversation. Keep the two filled skill files as project files or instructions. |
| 3. Fact base | Yes, as is | Same conversation. Keep key stories and your resume text as files. |
| 1. Tracker page with a database | Needs a stand-in | A spreadsheet is the store. The kit's page runs only in demo mode outside Claude. |
| 4. Scheduled tasks | Needs a stand-in | Both assistants have schedulers, with fewer slots and fewer tools. Combine the prompts. |
| 5. Tasks in your signed-in browser | Needs a stand-in | Both have a browser agent. Run those steps while you watch, not on a schedule. |
| 6. Verify | Partly | Check each piece by hand; there is no run log or Scorecard. |
| The page's buttons, the runner, the Scorecard, usage tracking | No | Nothing to map them to. See "What does not carry over". |

If you want the whole system as designed, use Claude. If you want the method (the tiering rules, the research shape, drafts in your voice checked against your facts, the outreach limits) on the assistant you already pay for, the reduced setup at the end of this file works today.

## What carries over as is

**The interview (Phase 0).** Paste the prompt from `START.md` and tell the assistant up front: "You cannot publish the tracker or create the kit's tasks here. Run Phase 0, 2 and 3 only, and give me each result as a file." The interview only asks questions and writes `config/settings.json`. Nothing in it depends on Claude.

**Voice (Phase 2) and the fact base (Phase 3).** These are conversations that end in text: two skill files, your key stories, your resume as text, a word ledger and a style fingerprint. Save them as files in a ChatGPT project or as a Gem's knowledge files, or paste the two skill files into custom instructions. Gemini also has its own "skills" (reusable instructions); the kit's skill files can be pasted into one.

**The method.** `config/settings.json` and every prompt in `tasks/` are plain text. Any prompt works as a one-off chat message when you paste the lead or posting in with it and say "the settings are in settings.json; there is no database, so give me the result as a table row instead of writing it".

**The demo page.** `demo/index.html` opens in any browser.

### A note on uploading the kit

The kit is about 36 files. That is more than either assistant holds in one place on most plans.

- **ChatGPT projects** cap files per project by plan. OpenAI's help page lists 5 on Free, 25 on Go and Plus, and 40 on Pro, Business, Enterprise and Edu.
- **Gemini** takes up to 10 files in a prompt, and a Gem's knowledge is commonly documented at 10 files.

So upload less: `SETUP-AGENT.md`, `README.md`, `OTHER-LLMS.md`, the two config files, the two skill templates and the two fact-base templates cover Phases 0, 2 and 3 in nine files. Add task prompts later, a few at a time, or join the ones you use into one file.

## What needs a stand-in

### A page with a database (Phase 1)

What the kit expects: one page that reads and writes its own private database, which every agent also reads and writes.

- **ChatGPT.** OpenAI's help pages describe no way for a page made in ChatGPT to keep its own data between sessions and share it with scheduled tasks. Treat it as not available.
- **Gemini.** Canvas can build an app that saves data across sessions; Google gives it a database behind the scenes. Two limits matter here. Google's help page says that if the app shares data between users, anyone with the app's public link can see and edit that data, so keep any tracker app private and unshared. And Google's pages do not say a scheduled Gemini task can write into a Canvas app's data, so assume the app and the agents would not share one store.

**Fallback for both: a spreadsheet.** Make one sheet with the columns the kit uses for a lead (id, title, company, location, url, source, status, tier, my tier, why, pay, found, verified, last checked, research summary, draft links, people, notes). The full field list is in `docs/architecture.md`. Google Sheets is the natural choice with Gemini, which works with Drive. With ChatGPT, use whichever spreadsheet or notes app you have connected. You lose the page's filters, panels and buttons, and you gain a store that survives any change of assistant.

### Scheduled tasks (Phase 4)

What the kit expects: 13 tasks on schedules, each able to search the web, read a connected inbox, and write to the database.

**ChatGPT.** Scheduled tasks exist on every plan, with limits on how many can be active: OpenAI's help page lists 3 on Free and Go, 5 on Plus, 10 on Business and Edu, 15 on Pro and Enterprise. Free accounts are limited to once a day; paid plans can go hourly. Three things on that page change how you use the kit:

- A task created inside a project **cannot read that project's files**. Each task prompt has to carry what it needs: paste the relevant parts of `settings.json` and `_common.md` into the prompt itself.
- A step that sends a message or changes data outside ChatGPT may need your approval, and **the task pauses until you review it**. Tasks also pause after a stretch of inactivity.
- Event-triggered tasks (a new Gmail message from a sender, for example) exist on Plus and above. That is a reasonable stand-in for the job-emails source.

**Gemini.** There are two schedulers, and Google's help pages keep them separate.

- *Scheduled actions* in a Gemini chat: up to 10 active. Google describes them as best for daily summaries, and says the response is prepared in the hour before delivery.
- *Schedules for tasks* (the agent side of Gemini): with Google AI Pro or Ultra, time-based schedules from hourly to yearly and monitors on Gmail, up to 50 active, 15 running at once. Without a subscription or on AI Plus, once a day and 10 active. Personal accounts only, 18 and over, and Google lists the European Economic Area, Switzerland, the UK and Nigeria as not supported. Run times are approximate.

**Fallback for both: fewer, larger tasks.** You will not fit 13 schedules into 5 slots, and you do not need to.

1. *Morning sources:* one task that runs the steps of `01-ats.md` and `02-startup-remote.md` and returns new leads as rows, tiered with a one-line why. You paste the rows into your sheet, or let the task append them if it can write to the sheet without stopping for approval.
2. *Job emails:* one task, or an event-triggered one, from `03-email.md`.
3. *Monday review:* one task from `10-evals.md` suite 1, given your sheet as CSV.

Run research, drafting and outreach on demand in a chat instead of on sweeps. Drop the usage sweep (it measures Claude plan usage) and the Monday reminder.

### A browser you are signed in to (Phase 5)

What the kit expects: an agent that works in your own Chrome, under the kit's rules, sometimes on a schedule while you are away.

**ChatGPT.** OpenAI's Atlas browser has been retired. Its replacement is the ChatGPT browser extension (Chrome, Edge, Brave, Opera, Vivaldi). Since an update on October 15, 2026, the extension in Work mode can act in tabs where you are already signed in: click, type, fill forms, download files. By default it asks before using each new site. OpenAI's own extension page does not name the plans; outside write-ups disagree on whether Free and Go are included, so check your account. Nothing on OpenAI's pages documents a scheduled task driving the extension while you are away.

**Gemini.** Chrome has "auto browse". Google's help page lists it for desktop Chrome in the US and India, on personal accounts with AI Plus, Pro or Ultra, rolling out gradually. Working in your local browser, it reaches the sites you are signed in to, and your computer and Chrome must stay awake. Google says it asks before sending a message, changing data or submitting a web form, pauses for you at sign-in steps, and hands over to you for creating accounts, accepting terms and finishing payments.

**Fallback for both: attended only, and only the read-only tasks.** With you watching, the browser agent can do what these kit tasks do: pull your own saved-jobs list (`04`, `14`, `15`), open a company posting to see whether it is still open (`05`), and read a job page for research. Paste the task's rules into the request, especially the limits in `docs/sources-and-terms.md`: your own list only, human pace, stop on any warning.

Do not run these unattended on another assistant: the nightly open check (`06`), the LinkedIn exceptions, and outreach finds. On Claude they depend on stop rules that were written for Claude in Chrome.

**Prepare application (`17`).** The kit's never-click list and stop conditions are instructions in a prompt. On Claude they sit inside a task that was built around them. On another assistant they are only as good as that assistant's own behavior, which this kit has not tested. If you try it, stay at the keyboard, paste the whole of `17-prepare-application.md` and the `applicant` and `application` blocks from your settings, and treat the assistant's own "confirm before submitting" prompt as the last line of defense, not the first. The safer fallback is to skip the form-filling and use only the part that travels well: paste the form's screening questions into a chat with your fact base and ask for draft answers to paste yourself.

## What does not carry over

| Piece | Why | Honest fallback |
|---|---|---|
| The tracker page's live mode | It talks to Claude's artifact database and starts Claude's scheduled tasks. Elsewhere it has no store and shows demo data. | The spreadsheet. Or self-host; see the last section. |
| The page's buttons and the on-demand runner | They schedule a Claude task bound to your computer. There is no equivalent call. | Start each job yourself by pasting the task prompt into a chat. |
| Unattended tasks in your own browser | Neither vendor documents scheduled runs in your signed-in browser. | Run browser steps while you watch. Check "still open?" yourself for roles you care about: open the posting. |
| The rule that only a real browser marks a lead "open" | It needs a browser check on a schedule. | Keep the rule by hand. A fetched copy can prove a posting closed, never open. |
| The independent checker in drafting | It is a second agent with fresh context. | Open a new chat with only the draft, the posting and your fact base, and paste the checker step from `08-drafting.md`. |
| Word files written to your Drive folder with numbered names | Depends on Claude's file skill and Drive connector working inside a task. | Ask for the text, or a document if the assistant can make one, and save it yourself. |
| Run logs, the Scorecard, usage tracking, the settings changelog | All are collections in the artifact database, drawn by the page. | A "log" tab in your sheet if you want one. Usage tracking measures Claude's plan meter and has no meaning elsewhere. |
| Voice learning's Apply button | It edits documents in the database after you approve. | Monthly, paste three of your edited letters next to the originals and ask what changed; update your skill files by hand. |

## A reduced setup that works today

1. **Files.** Make a ChatGPT project or a Gem. Upload the nine files listed under "A note on uploading the kit".
2. **Interview, voice, facts.** Run Phases 0, 2 and 3 of `SETUP-AGENT.md` in conversation. Save `settings.json`, your two skill files, key stories and resume text back into the project.
3. **Store.** Make the spreadsheet.
4. **Finding roles.** One scheduled task for the morning sources, with your target roles, fit rules and tier definitions pasted into the prompt. Add its rows to the sheet.
5. **Open or closed.** Open the posting yourself before you spend time on it.
6. **Research.** Paste `tasks/07-research.md` with the posting text; it returns the research shape.
7. **Drafts.** Paste `tasks/08-drafting.md` steps 2 to 5 with the posting, your key stories and your voice rules. Run the checker in a fresh chat.
8. **Applications.** Paste the form's questions and ask for draft answers from your fact base. Fill in and submit the form yourself.
9. **Outreach.** Find the people yourself. Paste the WRITE section of `tasks/09-outreach.md` with their names and titles; the message limits and angles apply.
10. **Evals.** Once a month, paste `tasks/10-evals.md` suite 1 with your sheet exported as CSV.

Every gate in `docs/architecture.md` still holds in this version, because you are doing the sending and submitting by hand.

## If you want the full page on your own site

The page reaches its runtime through one accessor (`__rt()`), and the demo runtime inside `demo/index.html` shows the small API the page needs: `collection(name).onSnapshot`, `doc(id).get/set/update/delete`, and an `mcp.callTool` that starts work. Implementing that over a store of your own (Supabase, Firebase, a small server) and a job runner of your own gives you the live page anywhere. That is a build, not a setup. The kit documents the surface so it is possible; it does not do it for you.

## Sources checked (December 8, 2026)

- OpenAI Help Center, "Scheduled tasks in ChatGPT": help.openai.com/en/articles/10291617
- OpenAI Help Center, file uploads and project file limits: help.openai.com/en/articles/8555545
- OpenAI, "Browser extension" documentation: learn.chatgpt.com/docs/chrome-extension
- OpenAI Help Center, "Using the built-in browser in the ChatGPT desktop app": help.openai.com/en/articles/20001277
- Google Gemini Help, "Schedule actions in Gemini Apps": support.google.com/gemini/answer/16316416
- Google Gemini Help, "Create & manage schedules for tasks": support.google.com/gemini/answer/17094710
- Google Chrome Help, "Ask Gemini in Chrome to complete tasks for you with auto browse": support.google.com/chrome/answer/16821166
- Google Gemini Help, "Canvas safety & security in Gemini Apps": support.google.com/gemini/answer/16419134
- Google Gemini Help, "Create docs, apps & more with Canvas": support.google.com/gemini/answer/16047321

Not confirmed from a vendor page: the Gem knowledge-file count (from third-party summaries of Google's documentation), which ChatGPT plans include browser control, and whether either assistant can run a scheduled task in your signed-in browser.
