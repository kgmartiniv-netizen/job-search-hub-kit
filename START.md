# Start here

You have the Job Search Hub kit. It is a job-search system you run on your own Claude account (or another LLM that can hold files, run scheduled tasks and publish a page; see `OTHER-LLMS.md`): one tracker page over a private database, and a set of scheduled agents that find roles, verify they are open, research the ones you mark Interested, draft your resume and cover letter in your own voice, prepare application forms while you watch, find people to contact, and grade themselves every Monday against your decisions. Nothing submits, messages, signs in or creates accounts for you.

## Three steps

1. **Make a project** for your job search in Claude (Projects › New) and upload every file in this kit to it, keeping the folder names (`config/`, `tasks/`, `page/`, `skills/`, `factbase/`, `docs/`). A folder your LLM can read works the same way.
2. **Paste the prompt below** into a new chat in that project. The assistant reads `SETUP-AGENT.md` and sets the hub up with you, one topic at a time. It will ask for your resume, a few samples of your writing, which sources you want, how often the agents should run, and where drafts should go. Have those handy. Expect 45–60 minutes in two or three sittings; you can stop after any phase and pick up later with "continue my Job Search Hub setup".
3. **Use it.** New leads land on the tracker each morning. You set tiers and statuses; the agents do the rest and wait for you at every step that matters.

## The prompt

```
Set up my Job Search Hub from the kit in this project. Read SETUP-AGENT.md first and follow it exactly: one phase at a time, open-ended questions only, show me each thing before you save it, and never create a scheduled task, publish a page or write to a database without telling me what you are about to do. Start with Phase 0.
```

## What you need

- A Claude plan with Projects, scheduled tasks and artifacts with a database (the tracker is an artifact). Other LLMs: see `OTHER-LLMS.md`.
- Optional, for the tasks that read sites in your own browser (saved-job lists, open/closed checks, finding people, preparing application forms): the Claude desktop app with Claude in Chrome.
- Optional: Gmail connected (job-alert emails as a source); Google Drive connected (drafts as Word files in a folder; otherwise they attach to the tracker).

No passwords are ever typed by an agent. You sign in to Chrome, Gmail and Drive yourself.

## If something goes wrong

Each phase in `SETUP-AGENT.md` ends with a check you can see on the page. If a check fails, say so in the chat ("Phase 4 check failed: no run log") and the assistant retries that phase. `SETUP.md` has the same phases as separate prompts, for pasting one at a time.
