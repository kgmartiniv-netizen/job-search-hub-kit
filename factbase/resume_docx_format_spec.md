# Resume DOCX format spec (docx.js)

The one-page resume the drafting agent builds, as a `docx` (npm) build. It is saved to the tracker's `docs` collection as `resume-format-spec` during setup (Phase 3), adjusted to the owner's own header and section order; the drafting agent reads it before every build. Keep the measurements unless the owner's own resume calls for different ones; the point is that every tailored variant looks like the same document.

## Page setup
- Size: Letter, 12240 × 15840 DXA (portrait)
- Margins: top 0 (the header band starts at the page edge; see Header), bottom 720 DXA (0.5in), left/right 792 DXA (0.55in)
- Content width available for tables: 10656 DXA (7.4in)

## Fonts and colors
- Font throughout: Calibri
- Accent color: `{{ACCENT_HEX, default 1F2A44 (navy)}}`
- Body text color: explicit `000000`

## Type sizes (docx.js `size` is half-points)
- Section headings (PROFESSIONAL SUMMARY, CORE SKILLS, …): 22 (11pt), bold, accent color, spacing before 140 / after 70, bottom border single, size 6, accent color, space 2
- Body text (summary, bullets, skills, role titles and dates, education): 20 (10pt)

```js
function sectionHeading(text) {
  return new Paragraph({
    spacing: { before: 140, after: 70 },
    border: { bottom: { style: BorderStyle.SINGLE, size: 6, color: ACCENT, space: 2 } },
    children: [new TextRun({ text: text.toUpperCase(), bold: true, size: 22, font: "Calibri", color: ACCENT })],
  });
}
```

## Bullets (Professional Experience and Core Skills)
- Indent: `left: 316, hanging: 201` (DXA)
- Bullet character "•"; spacing before 0 / after 40, line 240 auto; 10pt; color `000000`

```js
const BULLET_INDENT = { left: 316, hanging: 201 };
numbering: { config: [{ reference: "bullet-list", levels: [{ level: 0, format: LevelFormat.BULLET, text: "•", alignment: AlignmentType.LEFT, style: { run: { font: "Calibri", size: 20 }, paragraph: { indent: BULLET_INDENT } } }] }] }
```

## Core Skills table
- A real `Table`, 2 columns × N rows, equal widths (5328 DXA each), no visible borders
- Cell margins top/bottom 30, left/right 80 DXA; each cell a bulleted paragraph as above

## Role header rows (title | company | location … dates)
- `Table`, no borders, 2 columns: 7672 DXA left / 2984 DXA right; cell margins 0
- Left cell: bold title run + regular " | Company | Location" run in one paragraph, spacing before 90 / after 30, 10pt. Dividers are ` | ` with one space each side.
- Right cell: italic date range, right-aligned
- Company parentheticals in the short form: `Company (now Parent)`.
- After every build, confirm each role header renders on one line (`pdftotext -layout`).

## Professional Summary
Plain paragraph, 10pt, spacing after 60, line 240 auto.

## Education
Degree line bold 10pt, spacing after 0; school and date line regular 10pt.

## Header: a colored band with icon links
A band in the accent color across the top of the page, bleeding to both page edges; the text inside lines up with the 0.55in body margins.
- **Left:** the owner's name in capitals, 21pt bold (size 42), white, `characterSpacing: 38`. Under it one 9pt line (size 18, spacing before 50) in a soft tint of the accent (default `D6DDEA`), an icon before each item and four spaces between items: pin + `{{city, state postal}}`, phone + `{{phone}}`, mail + `{{email}}` as a `mailto:` link, same color, no underline.
- **Right:** up to three stacked 9pt bold white links, each with an icon, word only, never the URL: globe + `Portfolio` → `config.owner.portfolioUrl`, code brackets + `GitHub` → `config.owner.githubUrl`, profile card + `LinkedIn` → `config.owner.linkedinUrl`. Skip any link whose config value is empty.
- Icons: stroke-only line art on a 24×24 viewBox (`fill="none"`, stroke width 2.2, round caps and joins), rendered to 96×96 PNG and placed inline as an `ImageRun` at 11×11 px followed by one space:
  - pin `<path d="M12 21s-6-5.3-6-10a6 6 0 0 1 12 0c0 4.7-6 10-6 10z"/><circle cx="12" cy="11" r="2"/>`
  - phone `<path d="M5 4h4l2 5-2.5 1.5a11 11 0 0 0 5 5L15 13l5 2v4a2 2 0 0 1-2 2A16 16 0 0 1 3 6a2 2 0 0 1 2-2"/>`
  - mail `<rect x="3" y="5" width="18" height="14" rx="2"/><path d="m3 7 9 6 9-6"/>`
  - globe `<circle cx="12" cy="12" r="9"/><path d="M3 12h18M12 3a14 14 0 0 1 0 18M12 3a14 14 0 0 0 0 18"/>`
  - code `<path d="m8 8-4 4 4 4M16 8l4 4-4 4M14 5l-4 14"/>`
  - profile `<rect x="3" y="3" width="18" height="18" rx="3"/><circle cx="12" cy="10" r="3"/><path d="M7 18a5 5 0 0 1 10 0"/>`
- Build: a borderless one-row, two-column `Table` with cell shading in the accent, width 12240 DXA and indent −792 DXA so it bleeds past the side margins; cell margins top 300 / bottom 200; left cell left 792 / right 120, right cell left 120 / right 792; both `VerticalAlign.CENTER`; columns 9640 / 2600 DXA. No spacer paragraph after it; the first section heading's `before: 140` gives the gap. `ExternalHyperlink` around each link run.
- ATS note: some parsers skip table text. Name, phone and email are still real text and the PDF keeps the links clickable; if an upload form drops contact info, fill those fields by hand.

If the owner prefers a plain header (centered name 15pt bold, one 9pt contact line), say so here and skip the band; everything else stays.

## Build and verify
1. `node build.js` with the `docx` npm package and the spec above.
2. Convert to PDF (LibreOffice headless) and confirm `Pages: 1`. Keep the PDF: it is delivered next to the .docx (see Output files below).
3. **Headroom check:** `pdftotext -bbox <file>.pdf out.html`, take the largest `yMax`; it must be ≤ 730pt, because Word lays out slightly larger than LibreOffice and a 751pt build has opened as two pages. Cut by relevance until it fits; never shrink the header or the type.
4. Confirm each role header is one line.

## Cover letter: same band, one page
The letter uses this layout so every letter matches the resume and the other letters.
- Page setup, fonts, colors and the band header exactly as the resume, built with the same code. Never a different header on the letter, never a plain name line.
- After the band, in this order, all in the body font, color `000000`, left-aligned, no indents:
  1. Date: `Month D, YYYY` (the drafting date), 11pt (size 22), spacing before 320 / after 200.
  2. Greeting: `Dear <Company> Hiring Team,` or `Dear <First name> <Last name>,` when the posting names the hiring manager, 11pt, spacing after 200.
  3. Body paragraphs per the job-search-voice rules: 11pt, line 264 auto (1.1), spacing after 200, no first-line indent, no blank paragraphs between them.
  4. Sign-off: `Sincerely,` 11pt, spacing after 480. Then the owner's name, 11pt, spacing after 0. No bold, no title line, no repeated contact details (they are in the band).
- No section headings, tables, bullets or bold runs in the body.
- Checks: `Pages: 1` and last text line yMax ≤ 730pt, like the resume; if the letter runs over, cut words from the body (the voice rules cap it at 550), never the type, the spacing or the band. `pdftotext` shows the date, the greeting with the right company and the name at the end. Letter and resume of the same lead carry the same band.

## Output files and names
Every resume and letter is delivered in every format in `config.drafting.output.formats` (default `docx` and `pdf`): the `.docx` that was built and the PDF converted from it after the checks above (LibreOffice headless; Calibri renders through the metric-compatible Carlito, so page breaks match). Same base name from `config.drafting.output.resumeName` / `letterName`, `.pdf` extension for the PDF. The PDF is the one Prepare application uploads. No DRAFT marker: the first build of a lead has no suffix; later builds for the same lead get `_v2`, `_v3`, … on every format per `config.drafting.output.redraftSuffix`, resume and letter numbered separately, never overwriting. The owner's own finals keep the clean name.
