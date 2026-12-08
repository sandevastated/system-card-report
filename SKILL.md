---
name: system-card-report
description: Write and render a long, formal report in the style of Anthropic's "System Card" PDFs (cover, executive summary, numbered sections and captions, TOC), in two modes: evaluation (data compared against a baseline across several areas) and research (research questions answered with a method: experiment, action research, survey, interviews, literature review, market or user research, with citations; as a PDF report or a Word journal manuscript). Use whenever the user asks for a report "giống/như system card", "format báo cáo như Anthropic", "báo cáo đánh giá", "báo cáo nghiên cứu", "bài báo/bài nộp tạp chí", evaluation or research report, literature review, model/product card, benchmark report, risk/safety assessment, or a release/audit/research review, or wants to reuse "cách trình bày" of that PDF, even without saying "system card". Not for short memos, one-page reviews, staff appraisals, progress reports on one student or class, status updates, decks, dashboards or scoring a draft.
---

# System-card style report

Nearby cases: fewer than 2 evaluation areas → docs skill (a research report with one question stays here); decks or dashboards → pptx/slides or dataviz skill; code or security review → code-review or security-review; scoring a draft → audit-improve; only gathering sources, no written report → deep-research; thesis chapter or research proposal (đề cương) → docx or docs skill, with `research.md` sections 5, 7 and 10 for numbers and citations; poster → pptx; progress report on one student or class → docs.

**Mode.** **Evaluation**: a subject measured against a baseline in several areas. **Research**: research questions answered with a method (empirical or action research, desk or literature review, market or user research); read `references/research.md` before writing step 1's message (mode unclear: read it too, and add its questions marked "if research"), and in this file read "evaluation area" as "research question". Research when the user states research questions or hypotheses, a method or sample, sources to review, or wants a manuscript; both fit: ask once, no answer: research. Research output: the **report** (this workflow, PDF) or a **journal manuscript** (variant below); the user's words decide, else ask once; no answer: the report.

**When rules conflict:** hard floors, even when asked: never invent facts; never cite a source the user did not supply or you did not open yourself in this session (`research.md` section 10 defines both; evaluation reports too), nor fill in its details (author, year, DOI, page, quote): mark `[TBD: source]`; never put Anthropic's name, logo or "System Card" on the cover or title of a non-Anthropic report (the body may name Anthropic or Claude; asked for it: use "Báo cáo đánh giá" / "Evaluation report", research mode "Báo cáo nghiên cứu" / "Research report", and say so in step 8); never table text below 9pt (inline or CSS). Otherwise: the user's explicit request (wording, colours, order of area sections, page limit) > the target journal's Guide for Authors (manuscript; say so once when the request breaks it) > `references/research.md` and `references/manuscript.md` (research mode) > this file > `references/structure-and-voice.md` > template defaults. Dropping a skeleton part (executive summary, numbering, captions, limitations) needs an explicit request (the manuscript variant drops cover, TOC and summary by design); warn that it breaks the system-card format, and report it in step 8. Two rules of equal rank: keep the one that leaves the reader's takeaway correct; name it in step 8.

Files: `references/structure-and-voice.md` (content rules and checklist; **read it first**), `references/research.md` (research mode: skeleton, methods, statistics, quotes, citations), `references/manuscript.md` (journal manuscript, revisions, replies to reviewers), `assets/template.html` (CSS plus one example of each component), `scripts/build_pdf.py`, `scripts/bar_chart.py`, `scripts/chart.py`.

## Workflow

1. **Gather the material.**
   - Read the data, findings and what is compared from the files, links or text the user gives. Core data (at least one measured value or finding per evaluation area; desk research: the sources you gather below) missing: stop and ask; the user says go on without it: write `[TBD: data]` in each affected section and say so in step 8.
   - An input you cannot open or parse (scanned PDF, photo of a score sheet, a link without access): name it and the error in step 1's message and ask for a CSV or pasted text; never estimate its values.
   - Research mode: desk research with no sources supplied → gather them first and keep the search log (`research.md` section 1); no search tool or the network blocks it: ask the user for the sources, never write them from memory; citation style as `research.md` section 10 (the user's, their institution's or the journal's; none named: ask once, then APA 7).
   - Two sources give different values for one metric: keep both, mark the conflict in the text, list it in step 8.
   - Other missing facts (date, org name for the cover, a baseline): ask once; unknown or skipped: a visible `[TBD: …]`.
   - `<slug>`: a short lowercase ASCII name from the title, diacritics removed (e.g. `danh-gia-tracking`). Output folder `<out>`: the folder the user names, else `report/` in the working folder (if taken, `report-2/`…); if the working folder is a temporary scratch folder or holds the source (input files, `.obsidian/`, or a git repo holding them), use `~/Documents/reports/<slug>/` (create it; if taken, `<slug>-2/`…). If the user names a folder that holds the source, save there only on a yes after you warn that the PDF, HTML and a .json and .svg per chart will land there (and in Obsidian or git).
   - Output: one chat message listing what you have, what is missing, `<out>` and every open question; wait for the reply (a question it skips takes its default).

2. **Outline before writing.**
   - Page order: cover → executive summary → TOC → 1 Introduction → one numbered section per evaluation area → Limitations → Conclusions → Appendix. Research mode: the skeleton in `research.md` section 2 (Methodology before the findings, Discussion, References before the Appendix), sections in research-question order.
   - One section per question the reader asks; order them by how much each changes the reader's decision, biggest first. Inside each: summary of results → what we measured → results → limitations → conclusions (research mode: question order and inner structure from `research.md` sections 2 and 6).
   - Length: about 1–3 pages per area; cut any sentence that repeats another or carries no fact. Estimate the total as areas × 2 + 3 pages (research mode: questions × 2 + 7); under 8 → Short report variant.
   - Page limit: cut the appendix first, then detail subsections, never the executive summary or limitations; still over: say so in step 8.
   - Colours: one per entity, same order in every chart: `--c1`…`--c5`; further entities share `--c6` grey and get direct value labels.
   - More than 4 evaluation sections, or research questions you drafted: stop and wait for the user's ok.
   - Output: the outline in chat (numbered headings, one line each) and the colour map.

3. **Build the HTML** in `<out>` (`<skill>` = this file's folder).
   - `cp <skill>/assets/template.html <out>/<slug>.html`, keep the whole `<style>` block, replace the body; copy component markup from it.
   - Cover title: at most 3 lines (about 18 characters each); place the `<br>` yourself so no line holds one word, and shorten the title if needed. The cover names the user's org; title e.g. "Báo cáo đánh giá: …".
   - Each top-level section is `<section class="chapter">` with an `<h1>` (forces a page break). Headings carry their number in the text: `<h2 id="s2-1">2.1 …</h2>`.
   - Leave `<nav id="toc"></nav>` empty for the build script.
   - Tables: mark best `class="best"`, second `class="second"`, uncertainty as `0,19% (± 0,05%)`.
   - Captions: `<figcaption><span class="label">[Figure X.Y.A]</span> <span class="lead">Takeaway sentence.</span> How to read it…</figcaption>`.
   - Output: `<out>/<slug>.html` with the cover and numbered headings, sections still empty.

4. **Write the body sections first, executive summary last.**
   - Executive summary: a compression of the sections, same order, one paragraph per area, area name in bold, verdict → comparison → "However," caveat → action. No bullets. No baseline: say so. No caveat in the data: drop that sentence. Action only if the user or the data gives one, else `[TBD: action]`. Research mode: the summary page in `research.md` section 3 (abstract, then one paragraph per question); write the References list as you cite.
   - Language: the main language of the user's request (manuscript: the journal's), with its decimal mark (`0,19%` vs `0.19%`; statistics: `research.md` section 7); caption labels stay `[Figure]`, `[Table]`, `[Transcript]`; translate the template's fixed headings and the "However," pivot ("Tuy nhiên,"); set `<html lang>` too (`vi` swaps Poppins (no Vietnamese marks) for Be Vietnam Pro).
   - Use calibrated language ("we believe" / "chúng tôi cho rằng"); never claim more certainty than the data gives.
   - Output: every section filled, no empty `<section>` (chart figures wait for step 5).

5. **Charts.** Chart comparisons of 3+ values; exact figures go in tables, one or two numbers in prose. Pick the type from `references/charts.md`, write `<out>/<fig>.json` and run
   `python3 <skill>/scripts/<bar_chart|chart>.py <out>/<fig>.json <out>/<fig>.svg`, then paste the SVG inline in the `<figure>` (not `<img>`: it loses the font). Put the direction in `y_label` ("Điểm (↓ tốt hơn)"); for counts set a whole-number `y_step` per panel; with a decimal comma set `"decimal_mark": ","`. If none fits or the script fails, hand-write inline SVG: white background, light grid, value labels, error bars only when the data has uncertainty, the same entity colours, labels in the report's sans font (Be Vietnam Pro for `vi`). Output: an inline SVG in every chart figure.

6. **Render.** `python3 <skill>/scripts/build_pdf.py <out>/<slug>.html <out>/<slug>.pdf`. Offline: render anyway, say the web fonts fell back, and check Vietnamese marks in step 7. Install nothing. If the render fails (missing Chrome or `pdftotext` counts), deliver the HTML with the exact error and the command that will make the PDF once fixed. Output: `<out>/<slug>.pdf`.

7. **Check the result.**
   - Render every page to PNG at 40 dpi (`pdftoppm -r 40 -png <out>/<slug>.pdf <scratchpad or /tmp>/pg`) and view each with the image reader. Fix a split figure, a caption apart from its figure or a heading alone at a page bottom by moving the block or adding `class="pagebreak"`, never by shrinking text or cutting content, then re-run step 6.
   - Render TOC, table and chart pages at 100 dpi (`pdftoppm -f N -l N -r 100 -png …`); check TOC numbers against the pages, and every number in tables, charts and the executive summary against the source.
   - Run the checklist at the end of `references/structure-and-voice.md` (research mode: also the one at the end of `research.md`, including citations against references both ways) and fix what fails.
   - After two fix passes, or if you can't view the page images, list what is still unchecked as unverified in step 8.
   - Output: the fixed PDF.

8. **Report.** Output: one chat message of about 15 lines under these bold headings, each left out when empty: **Files** (where the PDF and HTML are) · **[TBD] and unverified** · **Numbers I derived** (not stated in the source, so they can check them) · **Conflicts resolved** · **Citations** (research mode: the style and why, every claim marked `[TBD: source]`).

## Variants

- **Short report (< 8 pages, or 1 evaluation area when the user asks for this look; allowed exception):** say in step 8 that it was chosen; keep cover, executive summary and numbered sections; drop the TOC (delete the `<nav>`) and the appendix (research mode: keep it when the Methodology points to it). If it renders at 8+ pages, put `<nav id="toc"></nav>` back and re-run step 6.
- **Journal manuscript (research mode; Word for a journal or conference):** follow `references/manuscript.md` steps M1–M6 in place of steps 3–8: the target journal's guide overrides; IMRaD, no cover, TOC or executive summary; build `<out>/<slug>.docx`, `<out>/<slug>-checklist.docx` and, for anonymous review, `<out>/<slug>-masked.docx` with the docx skill; step 8 names every .docx and the journal rules you could not check. Revisions and replies to reviewers: the same file.
- **User wants Word or Google Docs (any other reader):** keep the executive summary, numbered sections, captions and limitations, and use the docx skill (Google Docs: google-workspace): charts as PNG made from the SVG (`manuscript.md`, Charts), bold for best, underline for second, the format's own TOC, headings and captions numbered by hand if the format can't. Say in step 8 what was lost, and offer the PDF too.
