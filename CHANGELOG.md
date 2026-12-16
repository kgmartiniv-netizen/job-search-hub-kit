# Changelog

## 0.4.0 (2026-12-15)
- Drafts are saved as .docx plus PDF (`drafting.output.formats`), with no DRAFT marker in the file names (`resumeName`, `letterName`; later builds get `_v2`, `_v3` per `redraftSuffix`). The lead gets `draftResumePdfUrl` and `draftLetterPdfUrl`; the card's rail shows a PDF link next to each file.
- The cover letter has a layout of its own in the format spec (same band header as the resume, then date, greeting, body, sign-off, one page), so letters no longer vary from run to run (task 08, `factbase/resume_docx_format_spec.md`).
- Prepare application uploads the PDF by default (`application.uploadFormat`), and for the letter takes the newest PDF in the company folder with the letter's base name, since the owner may have edited the letter and saved their own PDF (task 17).

## 0.3.0 (2026-12-13)
- Prepare interview: task 18 writes an interview prep file (company and products with links, the role, the owner's stories matched to it, likely questions, questions to ask, what they already told the company) into the company folder from a button on Applied leads, with a context box for what the agent can't see. `config.prep`, `notifications.prep` and `tasks.prep` in the settings template; cloud task, started directly by the page. Page and demo re-synced (demo config v23, a prepared Applied lead, a scripted run).
- Browser tabs: every Chrome task notes the tabs it was given, works only in tabs it opened, and closes them all (and the tab group) before finishing, success or error; the owner's own tabs are never touched. Prepare application still leaves the form tab open. Rule in `tasks/_common.md`; the eleven Chrome prompts reference it.

## 0.2.0 (2026-12-09)
- Conversational setup: `START.md` (one prompt) and `SETUP-AGENT.md` (the assistant's playbook, Phases 0–6 with the interview script). `SETUP.md` stays as the paste-one-at-a-time fallback.
- Prepare application: task 17 fills a company's application form in the owner's Chrome while they watch and stops before Submit; `config.applicant` and `config.application` in the settings template; the page shows it on Drafted leads. Off by default until the task is created.
- Settings template at the current config shape: owner links, `notifications`, `tasks.application` and `tasks.runnerPrevious`, `outreach.linkedinPremium`, `approvedBy` on the two LinkedIn opt-in switches (both off by default).
- Page and demo re-synced: Appearance & version section (light, dark, system), owner link pills, Tier Stack favicon and footer, the fictional candidate John Smith with a mix of lead stages, user-facing notes on every demo toast.
- New: `skills/` templates, `factbase/` templates, `docs/evals.md`, `docs/sources-and-terms.md`, `OTHER-LLMS.md` rewritten for the conversational setup.

## 0.1.0 (2026-11-21)
- First cut: tracker page, demo, 16 task prompts, settings template, architecture doc.
