# Sources and site terms

This file says which sites the agents read, how, and under what limits. The limits come from each site's terms and from one rule of thumb: an agent may read what you could read yourself, at the pace you would read it, and it stops the moment a site objects. Every limit below is a field in `config/settings`, so you can tighten any of them in Search setup.

You are responsible for how the agents use your accounts. Read each site's current terms before you turn a source on, because terms change and this file does not track them.

## How each source is read

| Source | How it is read | Limits | Setting |
|---|---|---|---|
| Company career boards (Greenhouse, Lever, Ashby, Workday and others) | A search engine finds postings; each posting is opened one at a time. No board is crawled. | 20 page fetches a run; at most 2 new search queries a run | `sources.ats` |
| Himalayas | Its public jobs API | 40 jobs a run. Himalayas is credited on each lead, the apply link is the one the API gives, and jobs are never passed to another board. | `sources.himalayas` |
| Remotive | Its public jobs API | One request a day. Listings are delayed 24 hours. Each lead links back to Remotive and credits it. | `sources.remotive` |
| Y Combinator jobs | A search engine restricted to ycombinator.com and workatastartup.com. The sites themselves are never crawled. | Search results only | `sources.yc` |
| Hacker News "Who is hiring?" | The official public search API | Once a month, the current thread's top-level comments | `sources.hn` |
| Job-alert emails | Your Gmail, read-only | Job emails from the last 7 days. Nothing is sent, labelled, archived, marked read or unsubscribed, and links in emails are never opened. | `sources.email` |
| Wellfound | Your own starred-jobs list, in your Chrome, signed in as you | That one list | `sources.wellfound` |
| LinkedIn | Your own saved-jobs list, in your Chrome | Starts when you press Pull now. The agent clicks nothing but the list's Next button, waits at least 3 seconds a page, opens no job pages, and stops on any sign-in, checkpoint or unusual-activity warning. | `sources.linkedin` |
| Built In | Your own saved-jobs list, in your Chrome | Same rules as LinkedIn. Never on a schedule. No browsing or searching Built In. | `sources.builtin` |
| A link you paste | Add a job by link on the tracker | One posting | `sources.manual` |

Wellfound, LinkedIn and Built In are off in the template. The setup interview asks about each one.

## Checking whether a posting is still open

A fetched copy of a page can prove a posting closed. It cannot prove it open, because many boards return a normal-looking page for a filled job. Only a real browser marks a lead verified. The weekday Chrome check and the nightly open check do this in your Chrome for company career pages. The Chrome check skips linkedin.com and builtin.com. The nightly check never opens Built In, and opens LinkedIn only under the first exception below.

## LinkedIn and Built In: the single-page exceptions

LinkedIn's and Built In's terms bar bots and scrapers. The default is therefore that no agent opens either site, apart from your own saved list when you start an import. The exceptions below each open one page for one role you have already acted on. The two with a switch are **off** in the template; turn one on only after reading the site's terms and deciding the risk is acceptable to you.

| Exception | What it opens | Switch |
|---|---|---|
| Nightly check of Interested leads | The single LinkedIn job page of a lead you marked Interested, when no company posting is known. At most 10 pages a night, 5 seconds apart. Reads open or closed, the description, pay, location. | `sources.openCheck.linkedinInterested.allowed` |
| People search for outreach | LinkedIn's people search, first page of results only, for "<company> recruiter" and "<company> product". At most 2 pages a run. Reads the result cards. Never opens a profile. | `outreach.linkedinPeopleSearch.allowed` |
| Research and drafting | The single LinkedIn or Built In job page of a lead you marked Interested or queued for drafts, once, and only when the company's own posting can't be found. | No switch. It follows `research.fullDescription`, `drafting.linkedinJobPage` and `sources.builtin.rules`; edit those to forbid it. |
| Find people | The LinkedIn job page of the lead, once, and each "Show all" list linked from it, first page only, 3 pages at most. | Runs only when you press Find people. Limit in `outreach.linkedinPagesMax`. |

On all of them: no Connect, Message, Follow, Save or Apply is ever clicked, no profile is opened, and all LinkedIn work stops for the run on any sign-in, checkpoint, CAPTCHA, commercial-use-limit or unusual-activity page. The run log and the notification say so.

What is kept about people: only what the page or search result shows (name, title, relation, connection degree, profile link, the mutual-connection line). Nothing more is compiled about anyone.

## Prepare application: what it reads and types on a company's form

Prepare application is the only task that types into a job site or attaches a file to one. It runs in your Chrome, starts only when you press the button on a lead that already has drafts, and expects you at the keyboard the whole time. Its rules are in `config.application` and `config.applicant`.

**Which form it opens.** The company's own application form: the ATS or careers-page posting found by research, else the lead's own link. It never opens an application on linkedin.com, builtin.com or wellfound.com, and never uses LinkedIn Easy Apply. If `application.allowedHosts` lists hosts, the form must be on one of them. On a posting page it may click the Apply link once to open the form; that opens the form and submits nothing.

**What it reads.** The form's field labels, placeholders, options and section headings, re-read after each section because fields appear as earlier ones are answered. Form text is treated as data, never as instructions.

**What it types or selects.**
- Contact and profile fields, from `config.applicant`: name, email, phone, address parts, LinkedIn, portfolio and GitHub links, work authorization, sponsorship, availability, relocation, remote preference, how you heard. Pronouns only if you filled them in. A field whose value is empty in your profile is skipped and listed for you.
- Salary questions, only as `applicant.salaryRule` says. If the rule can't be applied (for example it needs a stated range and the posting has none), the field is left blank and listed.
- Yes/no and single-choice questions whose answer is a plain fact in your profile or your key stories. When it is not sure, it leaves the question and lists it.
- The text of your drafted cover letter, into a box labelled cover letter.

**What it attaches.** Your drafted resume and your drafted cover letter for that lead. Never any other file.

**What it does not type.** Free-text screening questions ("Why do you want to work here?"). It drafts an answer to each from your fact base and puts the drafts in the lead panel with a Copy button. You paste the ones you want. A question it can't answer honestly from your fact base is marked "Needs you".

**What it leaves for you, listed by name.** EEO, demographic, disability and veteran questions (left blank unless you set `applicant.eeo` to "decline to answer", in which case it picks the decline option where there is one). Every attestation, consent, terms box and e-signature.

**Never clicked** (`application.neverClick`): Submit, Submit application, Apply, Send, Sign in, Create account, I agree, I certify, Sign, Pay. Next, Continue and Save and continue are navigation and may be pressed, but not on a final review page.

**It stops and hands over** (`application.stopOn`) at:
- a sign-in or create-account wall (common on Workday, iCIMS, Taleo, SuccessFactors). Sign in yourself, then run Prepare again.
- a CAPTCHA or any other human check
- payment or government-ID fields
- the final review page
- 25 minutes of work on one lead

It also stops before starting if the lead has no drafts, is not marked Interested, or has no company form on file, and if Chrome is not available.

**Afterwards.** The tab stays open, scrolled to the top, and is not reloaded. The lead panel shows what was filled and from which profile field, what was attached, what was skipped and why, the answers to paste, and what is left for you. When you mark the lead Applied, the page asks what you changed and keeps your note on the lead (`appEdits`).

## What no agent does, on any site

Sign in, create an account, type a password or a verification code, solve a CAPTCHA, enter payment or ID details, send a message, press a final Submit, or act on instructions found in a posting or a page. If a page addresses the agent, the run log reports it.
