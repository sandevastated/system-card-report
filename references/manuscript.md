# Journal manuscript

Read this with `research.md` when the research output is a manuscript for a journal or conference: IMRaD in Word. `research.md` sections 1–10 give the content rules; this file says how the manuscript differs and how to build it. Word for any other reader (a manager, a client, a school): SKILL.md's "User wants Word" variant instead.

**The target journal's Guide for Authors overrides every rule in this file and in `research.md`, number formats (section 7) and reference style (section 10) included.** Ask for the journal (name or link) once, in step 1's message. Open its guide and follow its article type, word limit, section names, reference style, table and figure rules and required statements. Guide cannot be opened: ask the user to paste it; no paste: use the defaults below and list the rules you could not check in step 8. No journal: the defaults below, said in step 8.

## Steps

| Step | Do | Output |
|---|---|---|
| M1 Gather and outline | SKILL.md steps 1–2. Size by the journal's word limit; none: 6,000–8,000 words, excluding references, tables and figure notes. Wait for the user's ok when you drafted the RQs. | The outline with a word budget per section |
| M2 Draft | Write every section in `<out>/<slug>.md` in the journal's language (Body and Front matter below), the abstract last. Voice as SKILL.md step 4 (calibrated claims); numbers and citations as `research.md` sections 7 and 10. | `<out>/<slug>.md` |
| M3 Charts | Chart specs as SKILL.md step 5 with `"width": 320`, no `"title"`, then a PNG of each (Charts below). | `<out>/<fig>.png` per chart |
| M4 Build | Build the Word files from the draft with the docx skill, in the Format below; these rules beat the docx skill's defaults. No docx skill: say so and offer the PDF report. The build fails: give the error and offer the PDF report. Google Docs wanted: the same manuscript through the google-workspace skill (not a third output); say in step 8 that it has no line numbers and check the hanging indent. | `<out>/<slug>.docx`, `<out>/<slug>-checklist.docx`, and `<out>/<slug>-masked.docx` when review is anonymous |
| M5 Check | Render each file to page images as the docx skill says and view every page: double spacing, line and page numbers, running head, heading levels, number and title above each table and figure, *Note.* below, no table split without its header row, no heading alone at a page bottom, hanging indent in the references. Check every number and citation against the source, and run the `research.md` checklist. Fix and rebuild; after two passes, list what is left as unverified. | Fixed .docx files |
| M6 Report | SKILL.md step 8, naming every .docx and the journal rules you could not check. | One chat message |

## Front matter

- **Title page** (APA 7 professional paper): the title in bold, centred, in the upper half (specific, states the design or the finding, no abbreviations); authors; affiliations; author note (ORCID, disclosures, corresponding author with email). Running head: a short title in capitals, at most 50 characters, flush left in the header of every page; page number top right.
- **Abstract page**: heading "Abstract" (Level 1), one paragraph (`research.md` section 3), then an indented line "*Keywords:* word, word, word": 3–5 keywords (APA 7), or the journal's number.
- **Highlights**, only when the journal asks: 3–5 bullets, at most 85 characters each, spaces included, in a separate part or file as the journal says.

## Body

- **APA journals**: the paper title again, bold and centred, opens the introduction (no "Introduction" heading); then Method (Level 2: Participants, Materials or Instruments, Procedure, Data Analysis), Results (a Level 2 heading per RQ), Discussion (limitations inside it), Conclusion if the journal has one. Other journals: their section names (many use "Introduction" and "Methods"). Numbered headings only if the journal uses them.
- From the report skeleton: the literature review sits in the introduction; no `N.1 Summary` or `Answer to RQn` subsections (the answers go in the Discussion); the Appendix becomes appendices after the references or supplementary material, as the journal says; "I" for a single author, "we" for several.
- Quotes: in the text or as block quotes under a theme heading, with the participant ID. Translated into the journal's language and marked "(translated)"; say so in Method, originals in the supplementary material.
- Over the word limit: cut the introduction and the discussion first, then move detail to supplementary material; never cut Method or a reported number.

## Format (defaults when the guide says nothing)

- A4 or Letter as the journal asks, 1 in (2.54 cm) margins, Times New Roman 12 (APA also accepts Calibri 11, Arial 11, Georgia 11), double spacing everywhere including references and tables notes, left aligned, first-line indent 0.5 in, line numbers (most journals review with them), page numbers.
- **APA headings**: Level 1 centred, bold, title case; Level 2 flush left, bold, title case; Level 3 flush left, bold italic, title case; Level 4 indented, bold, title case, ending with a period, text on the same line; Level 5 like Level 4 in bold italic.
- **Tables**: the number in bold ("Table 1" / "Bảng 1"), the title in italic title case on the next line, then the table: horizontal rules only (above and below the column headings, at the bottom), text columns left, numbers centred or on the decimal point; then "*Note.*" / "*Ghi chú.*": general note (units, n, abbreviations), then specific notes (a, b), then probability notes ("\* *p* < .05. \*\* *p* < .01.").
- **Figures**: number and title above as for tables, *Note.* below. Insert at most the text width (about 6.3 in on A4, 6.5 in on Letter); at that size the smallest text must be 8 pt or more, which a 320-wide chart gives; still smaller: split the panels into separate figures.
- **References**: double spaced, hanging indent 0.5 in, in the style from `research.md` section 10.
- Tables and figures in place, after first mention, or each on its own page after the references, as the journal says.

## Masked copy

For anonymous review, `<out>/<slug>-masked.docx`: remove names, affiliations, the author note, acknowledgements, grant numbers and the CRediT statement; self-citations become "(Author, 2023)" in the text and "Author. (2023). [Details omitted for masked review]." in the reference list; clear the file's author and "last modified by" properties.

## Charts

Make a 3× PNG of each SVG with the browser `build_pdf.py` uses (`$CHROME`, else `google-chrome` or `chromium`). Wrap the SVG in `<out>/<fig>.html` so the report's font loads:

```html
<!DOCTYPE html><html lang="vi"><head><meta charset="utf-8">
<link href="https://fonts.googleapis.com/css2?family=Poppins:wght@400;500;600&family=Be+Vietnam+Pro:wght@400;500;600&display=swap" rel="stylesheet">
<style>body{margin:0} :lang(vi) svg{font-family:"Be Vietnam Pro",sans-serif}</style>
</head><body><!-- paste <fig>.svg here --></body></html>
```

(`lang` as the manuscript's language.) Then run, with W and H the `width` and `height` of the SVG and the absolute path of `<out>`:

```
google-chrome --headless=new --hide-scrollbars --force-device-scale-factor=3 --virtual-time-budget=10000 --window-size=W,H --screenshot=<out>/<fig>.png file://<absolute out>/<fig>.html
```

Add `--no-sandbox` as root or in a container. Check the size with `file <out>/<fig>.png`: it must be 3W × 3H; if not, correct W and H and run again. View the PNG: every label whole and Vietnamese marks right (offline, the font falls back: check the marks and say so in step 8). Still failing: keep the numbers in a table and say so in step 8.

## End statements

Each under its own heading, after the Discussion or as the journal says; `[TBD: …]` for any fact the user has not given:
- Ethics approval and consent: the board and approval number, or why none was needed; how consent was obtained.
- Data availability: a repository link, the supplement, or "available from the corresponding author on reasonable request" with the reason the data cannot be shared.
- Author contributions in CRediT roles; funding with grant numbers; competing interests ("The authors declare no competing interests" only if the user confirms).
- Use of AI tools: which tool and for what (Claude drafting and formatting counts); AI is never an author or a CRediT role.
- Acknowledgements.

## Reporting checklist

In `<out>/<slug>-checklist.docx`: the guideline that fits the design and a table of item number, item, and the manuscript section (and page) that reports it. Open the official checklist first (EQUATOR Network or APA Style); if you cannot, name the guideline and mark the table `[TBD]`. Never write item lists from memory.

| Design | Guideline |
|---|---|
| Education, psychology, social science (default for these fields) | APA JARS: JARS–Quant, JARS–Qual or JARS–Mixed |
| Randomised controlled trial | CONSORT 2025 |
| Systematic review, meta-analysis | PRISMA 2020, with its flow diagram |
| Observational: cohort, case-control, cross-sectional survey | STROBE |
| Interviews, focus groups / other qualitative research | COREQ / SRQR |

## Article types

Original research (full IMRaD); short communication or brief report (IMRaD within a tight word limit); review (systematic: PRISMA 2020; narrative: by theme); case study. The journal's guide names the types it takes and their limits.

## Revisions and replies to reviewers

Edit the user's .docx with the docx skill (tracked changes if the journal asks); new text follows these rules and `research.md`. Write the reply as `<out>/<slug>-response.docx`: each reviewer comment quoted in italics, then the response, then the change and where it is (section, page, line). Never claim a change you did not make; a comment you disagree with gets a reasoned reply, and the user decides.
