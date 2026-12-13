# Job Search Hub kit

A job-search system you run on your own Claude account: one tracker page over a private database, and a set of scheduled agents that find roles on company career boards and startup boards, de-duplicate and tier them against your own fit rules, check in a real browser whether each posting is still open, research the ones you mark Interested, draft a tailored resume and cover letter in your own voice when you ask, fill in a company's application form while you watch (Prepare application; it never submits), find people to contact and draft messages you send yourself, and grade themselves every Monday against your decisions.

Nothing submits, messages, signs in or creates accounts for you. Every send and every submit is yours.

## What's in the kit

```
README.md                  this file
START.md                   start here: three steps and the one prompt to paste
SETUP-AGENT.md             the playbook your assistant follows to set the hub up with you
SETUP.md                   the same setup as separate prompts, to paste one at a time (fallback)
OTHER-LLMS.md              what carries over to ChatGPT or Gemini, and what doesn't
LICENSE                    MIT
page/job-search-hub.html   the tracker page (publish as an artifact; it declares its database)
demo/index.html            the same page in demo mode with synthetic data; open it anywhere
config/settings.template.json   every setting, with {{placeholders}} for the fields that are yours
config/settings.example.json    a filled example for a fictional candidate
tasks/00-task-index.md     every scheduled task: surface, schedule, model, what it writes
tasks/_common.md           the rules every task shares (pasted in for {{COMMON}})
tasks/NN-*.md              18 task prompts, one per file (01 to 18)
skills/writing-style/SKILL.md      template for how you write, with a worksheet
skills/job-search-voice/SKILL.md   template for cover-letter and resume rules
factbase/key-stories.template.md   the shape of the fact base every claim must trace to
factbase/resume_docx_format_spec.md   the one-page resume build spec
docs/architecture.md       how the pieces fit, the database collections, the human gates
docs/sources-and-terms.md  which sites are read how, and why
docs/evals.md              what "good" means and how it is measured
```

## How it works, in one minute

- **One page, one database.** The tracker is a single HTML page published as a Claude artifact. Its database holds `leads`, `queries` (the search terms the ATS search learns from), `runs` (every agent run's log), `evals`, `usage`, `voice`, `imports`, `requests`, `docs` (your voice rules and fact base) and `config/settings`.
- **Config over prompts.** Every agent reads `config/settings` before doing anything. The page's Search setup edits every field in it; a save bumps the version and keeps a changelog. Prompts hold procedures, not preferences.
- **Your voice and facts live in the database.** Upload or paste your writing-style rules, cover-letter rules, key stories, resume text, format spec, word ledger and style fingerprint on the Voice & facts section. Agents read those first; Claude skills and Drive copies are fallbacks.
- **Two surfaces.** Cloud tasks need nothing but your Claude account. Computer tasks run in your own Chrome through the Claude desktop app, for sites that need your sign-in or render with JavaScript. The page starts computer tasks by scheduling them (a button-fired task would run in the cloud), through a small "runner" task.
- **Prepare application.** On a lead that already has drafts, one button opens the company's application form in your Chrome with you at the keyboard. The agent fills the fields your profile covers, attaches your drafted resume and letter, and puts draft answers to the screening questions in the tracker for you to paste. It stops before anything that needs a person: sign-in, CAPTCHA, attestations, EEO questions, Submit.
- **Prepare interview.** On a lead you have applied to, one button writes an interview prep file into the company's folder: the company and its products with links, the role as posted, your own stories matched to it, likely questions with outlines, questions to ask, and what you already told them in the letter and resume. Paste what you know first (an email from the hiring manager, who you are meeting, areas of focus) and it shapes the questions. Runs in the cloud; nothing is sent.
- **Human gates.** You set Interested/Applied/Passed and your own tier; research runs on Interested; drafts, outreach, application prep and interview prep wait for your click; you send every message and submit every application.
- **Evals.** Your choices are the ground truth. Monday's eval measures how often a good role was tiered 3–4, how often a Tier 1 was passed on, agreement with your own tiers, and whether "open" was right, and proposes rule changes you approve or reject.

## Site terms

Sources with official APIs (Himalayas, Remotive, Hacker News) are automated within their limits and credited. Company career boards are searched through a search engine and opened one posting at a time. Sites whose terms bar bots (LinkedIn, Built In) are read only from your own saved list, only when you start it, at human pace, stopping on any warning; a few single-page exceptions for roles you marked Interested are listed in `docs/sources-and-terms.md`, each switchable in Search setup and off until you turn it on. Read that file before turning those on; the risk is yours. The same file says what Prepare application reads and types on a company's form.

## Start

Open `START.md`. It has three steps and one prompt to paste; your assistant then sets the hub up with you in conversation. If you would rather paste the setup one prompt at a time, `SETUP.md` has the same phases as separate prompts.

## Credit

Built by Kiel Groeniger. Use it, change it, share it (MIT).
