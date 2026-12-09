# Verified fact base: {{OWNER_NAME}}
*Current as of {{DATE}}. Every claim in a cover letter, resume, outreach message or application answer must trace to a line here or to the master resume. Nothing on this page is invented; all of it came from the owner directly. If a posting asks for something not covered here, ask the owner; never stretch an adjacent fact.*

*This is a template. The setup assistant fills it in Phase 3 of SETUP-AGENT.md by walking through the owner's resume one role at a time with open-ended questions. It is saved to the tracker's `docs` collection as `key-stories`. The weekly voice review adds facts the owner writes into their own finals; the drafting agent reads it before every draft.*

**Fact bases are wrong by omission.** Nearly every job description surfaces something material that was missing. Assume this one is still incomplete and ask open-ended questions before concluding a gap exists.

## How to fill this in (for the assistant)

- One section per employer, most recent first, with the title(s) and dates as the resume shows them.
- Under each: what the company was and sold; the owner's scope (team size, what they owned, who they reported to); then one line per accomplishment, specific enough that a stranger could verify it: what they owned, what shipped, who it was for, what changed.
- Numbers only when the owner states them. Write "(owner's figure)" after each number the first time. Never round, estimate or infer a number.
- Record how the owner phrases things when their phrasing is good; those lines are reusable.
- Record what is NOT true as well ("no pharma experience") under Known gaps. A gap written down prevents a stretched claim later.
- When the owner answers a posting-specific question in a later chat, add the fact here with the date, not only to that letter.

## Contact and basics

- Location: {{city, state}}
- Education: {{degree, school, year}}
- Target roles and levels: see `config.targets`
- Most recent compensation, if the owner wants it recorded: {{or "not recorded"}}

## {{Most recent employer}}
*{{Title}} {{dates}}*

**What the company does.** {{one or two lines}}

**Scope.** {{team size, what the owner owned, reporting line, customers}}

**Accomplishments.**
- {{What they owned → what shipped → for whom → what changed. Number only if stated.}}
- {{…}}

**Reusable phrasing (the owner's own words).**
- {{quote}}

**Reasons for leaving / status.** {{if the owner wants it recorded; use past tense for a former employer everywhere}}

## {{Earlier employer}}
*{{Title}} {{dates}}*

{{same shape}}

## Skills and tools

- {{tools, with where they were used}}
- {{methods, with evidence}}

## AI and automation in the owner's own work

- {{what they use day to day, what they have built, what they have not shipped; be exact about the boundary}}

## Known gaps (do not stretch)

- {{e.g. "No people-management as hiring manager of record."}}
- {{e.g. "No consumer growth work."}}

## Framing rules the owner has set

- {{e.g. "Describe the last employer in past tense."}}
- {{e.g. "Name customers only for roles in that industry."}}

## Posting-specific addenda

When a posting forces a new fact out, add it here with the date and the posting, then fold it into the section above on the next rewrite.

- {{date}} · {{company}}: {{fact}}
