---
name: "writing-style"
description: "How {{OWNER_NAME}} writes, for anything written in their name: emails, messages, docs, posts and any first-person prose. Use whenever drafting or editing text they will send as themselves. Covers tone, the constructions they never use, their register by context, the mechanical slips that recur in their own edits, and a measured style fingerprint built from their own prose. For cover letters and resumes, use job-search-voice as well, which extends this."
---

# {{OWNER_NAME}}: writing voice

*This is a template. The setup assistant fills it from 3–5 samples of the owner's own writing and one cover letter they were happy to send (SETUP-AGENT.md, Phase 2). Every line below that is in {{braces}} or marked "example" is replaced; nothing here describes the owner until it has been. The finished text lives in the tracker's `docs` collection as `skill-writing-style` and, if the owner wants, as a Claude skill with the same name.*

## How to fill this in (for the assistant)

1. Read the samples twice: once for what they say, once for how. Note sentence length, how paragraphs open and close, which connectors join ideas, which words come back, what the writer never does.
2. Fill the worksheet at the bottom first. Every claim about the writer must point at a sample ("sample 2, paragraph 3"). Do not describe how good writers write in general; describe this one.
3. Then fill the sections. Where a section has nothing in the samples to support it, write "not observed yet" rather than a guess, and leave the measurement blank.
4. Show the owner the whole file before saving. Ask them to strike anything that is not them.
5. After every later hand-edit the owner makes to a draft, come back and update: new word choices go in the ledger, moved numbers go in the fingerprint, and a structural change gets a line with the reason they gave.

## We are / we are not

| We are | We are not |
|---|---|
| {{e.g. Direct and to the point}} | {{e.g. Flowery or over-explained}} |
| {{e.g. Fact- and outcome-led}} | {{e.g. Vague or self-congratulatory without evidence}} |
| {{e.g. Concrete and physical}} | {{e.g. Abstract summaries of the same fact}} |
| {{add rows from the samples}} | |

## Hard rules: never violate

Start from the kit's defaults and keep only the ones the samples support; add the owner's own.

- No em-dashes unless the samples use them. Use commas, colons, or split the sentence.
- No "it's not just X, it's Y."
- No rhetorical triplets ("clear, concise, and compelling"). A list of three real things is fine.
- No empty enthusiasm ("I would love the opportunity…", "I'm thrilled to…").
- No throat-clearing openers. Start with the point.
- No self-deprecating comparisons that diminish the owner's work against someone else's.
- {{owner's own bans, from the samples or stated}}

## Voice constants

Fill from the samples. Examples of the kind of thing that belongs here:

- **How they claim ownership.** Do they write "I was the sole PM," "I owned," "I helped"? Which verbs do they use for shared work? {{observed pattern, with a sample quote}}
- **How they join ideas.** Additive connectors ("In addition to X, I also Y"), short sentences, semicolons? {{observed}}
- **Purpose clauses.** Do they say what an action was for or who it reached? {{observed}}
- **Commas.** Introductory comma, Oxford comma, stacked clauses or not. {{observed}}
- **Concrete vs. abstract.** Do they trade a general claim for a physical detail? {{observed, with a quote}}
- **Hedges and judgment verbs.** "I think," "I believe," "I feel"? Pick the one they use for their own judgment and write it here: {{verb}}.
- **Humor.** Present, sparing, absent? {{observed}}
- **Jargon.** Internal names and metrics, or plain descriptions? For which readers? {{observed}}

## Register by context

| Context | Formality | Notes |
|---|---|---|
| Professional prose (letters, proposals, docs) | {{medium-high}} | {{e.g. paragraphs of 4–6 sentences; they lengthen what an AI trims}} |
| Resume and CV bullets | {{high}} | Action → mechanism → outcome. Hard numbers live here. |
| Internal business writing | {{high}} | {{e.g. structured, status-labeled, hedges appropriately}} |
| Chat and quick replies | {{medium}} | Same directness, fewer words. |

## Working with the owner

- When the owner supplies phrasing, use it. Their wording is the target, not raw material to improve. Fix mechanical problems only, then stop.
- Ask open-ended questions about their background; never multiple choice. Assume the fact base is incomplete rather than assuming a gap is real.
- Ask before drafting, not after.
- When a passage has to be in their voice and the samples are thin, ask for a dictated answer: spoken, unedited. Lift phrasing from it directly.

## Drafting procedure

1. Read the fact base first (`docs/key-stories`). Never draft from memory of a previous session.
2. Ask open-ended questions about anything the piece needs that the fact base does not cover.
3. Draft, preferring the owner's supplied phrasing wherever it exists, and reaching for the right column of the word ledger.
4. Measure against the fingerprint before delivering.
5. After the owner edits, close the loop: new facts to the fact base, new word choices to the ledger, moved numbers to the fingerprint. Ask why for structural changes.

## Proofing checklist

Run every time the owner hand-edits or supplies text. Start with these; add the slips that recur in their own edits.

- Half-applied edits (old and new phrasing both surviving; double spaces; clauses that don't parse).
- Stray, doubled or missing periods.
- Content repeated after merging two drafts.
- Smart quotes and trailing spaces from a document editor.
- Antecedents broken by reordering ("those processes" pointing at nothing).
- Relative clauses attached to the wrong noun after a sentence is expanded.
- Person shift ("your customers" where the rest says "our").
- Non-parallel lists.
- Dropped articles, missing spaces in compound names, subject-verb agreement after "each."
- The same word three times in consecutive sentences.
- {{owner's recurring slips, from their edits}}

## Measured fingerprint

Fill from the samples; keep updating as finals come in. Targets are pass/fail at delivery.

| Measure | Owner's value | Target band | Source samples |
|---|---|---|---|
| Mean sentence length (words) | {{ }} | {{ }} | |
| Share of sentences under 12 words | {{ }} | {{ }} | |
| Paragraph-final sentence length | {{ }} | {{ }} | |
| Commas per sentence | {{ }} | {{ }} | |
| Dominant tense in narrative | {{ }} | | |
| Paragraph length (sentences) | {{ }} | {{ }} | |
| Words they reach for (top 10 content verbs) | {{ }} | | |
| Words they never use | {{ }} | | |

## Word ledger

One row per substitution the owner has made in a draft. Starts empty; the weekly voice review adds rows from their finals.

| Assistant wrote | Owner changed it to | Why (their reason if given) | Date |
|---|---|---|---|
| | | | |

## Worksheet (fill first)

For each sample: title or description, context (email, letter, doc, post), date, word count, and five observations with a quote each. The sections above cite these.

1. {{sample 1}}
2. {{sample 2}}
3. {{sample 3}}
