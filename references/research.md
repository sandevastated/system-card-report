# Research mode: structure, evidence and citations

Read this, together with `structure-and-voice.md`, when the work answers research questions rather than evaluating a subject against a baseline. Two outputs: a **research report** (the system-card look, PDF) and a **journal manuscript** (IMRaD in Word).

- Sections 1–2 and 4–10 apply to both; HTML classes, `[Figure X.Y.A]` captions and section numbering are report-only; sections 3 and 11 say what the manuscript changes.
- Where this file and `structure-and-voice.md` differ (citations, cover, where limitations go), this file wins; otherwise SKILL.md's priority order and tie-break apply.
- Ask the open questions (output, citation style, journal, RQs) together in step 1's list. No RQs given: draft them from the user's aim and confirm them with the outline.

Not covered: theses, dissertation chapters, research proposals (docs or docx skill), posters (pptx), LaTeX or camera-ready PDF (offer the Word manuscript). Revising a manuscript or replying to reviewers: edit the user's file with the docx skill (reply letter: each comment → the change and where); new text follows this file.

---

## 1. Kinds of research

| Kind | Evidence | Notes |
|---|---|---|
| **Empirical / action research** | Data the user collected: experiment, quasi-experiment on a class, survey, interviews, observation, test scores | The user is often also the teacher or designer: name that in Limitations. |
| **Desk research / literature review** | Published sources: papers, reports, official statistics | No sources supplied: gather them first (the deep-research skill if available, else web search) and keep a search log: where, queries, date, found → screened → kept; stop when new queries return no new relevant sources. Open every source you cite. |
| **Market / user research** | Interviews, usability tests, surveys, analytics, market data, competitor material | Findings are **insights**: insight → evidence (participants, data) → recommendation. Market figures carry their source and year. With fewer than about 15 participants, call findings directional. RQs: the stakeholder's questions. |
| **Mixed** | Any of the above together | Say how the strands were combined. |

## 2. Document skeleton

| Order | Part | Notes |
|---|---|---|
| 1 | Cover (report only) | Wordmark, title ("Báo cáo nghiên cứu: …" / "Research report: …"), date, optional `.authors` line, rule, domain. |
| 2 | Summary (report) / Abstract (manuscript) | Section 3. |
| 3 | Table of contents (report only) | As in evaluation mode. |
| 4 | 1 Introduction | Context, problem, the gap, research questions, scope. |
| 5 | 2 Literature review / Background | Required for desk research and whenever the user gives sources; optional in a short empirical or user-research report. |
| 6 | 3 Methodology | Section 5. |
| 7 | 4 … N Findings | One section per research question, in question order. |
| 8 | Discussion | Answers read together and against prior work; implications. |
| 9 | Limitations | Threats to validity and what each one weakens. |
| 10 | Conclusions | One answer per question with its confidence; future work; recommendations for market/user research. |
| 11 | References | Section 10. Unnumbered heading. |
| 12 | Appendix | Instruments (questionnaire, interview guide, test, rubric), codebook, full tables, search log. |

Renumber when a part is dropped so numbers stay continuous. The short report variant keeps the Appendix when the Methodology points to it. In the report each top-level part starts a new page.

## 3. Summary page (report) and abstract (both)

**Abstract**, 150–250 words or the journal's limit, no citations, written last. In this order: context and why it matters → aim or research questions → method in one sentence (design, n or number of sources, period, setting) → the main results with their key numbers → the conclusion and its implication. Labelled parts (Background, Objective, Methods, Results, Conclusions) if the journal asks. Add 3–6 keywords that are not already in the title.

**Report summary page** (heading "Tóm tắt" / "Summary"), prose, no bullets:
1. The abstract paragraph.
2. "Báo cáo này trả lời N câu hỏi nghiên cứu:" / "This report answers N research questions:", then one paragraph per question in section order, opening with its short name in bold ("Về **mức cải thiện điểm Writing**, …"): answer → evidence and size against the comparison → "Tuy nhiên," / "However," the main limit → implication, only if the data or user gives one, else `[TBD: implication]`. Link the section.

## 4. Introduction and literature review

**Introduction**: context → what is known → the gap → the aim. Then the research questions as a numbered list, RQ1, RQ2… (CH1, CH2… in Vietnamese), each answerable with the evidence the report has; hypotheses under their question (H1a, H1b) when the design tests them. Scope: who, where, when, and what is left out.

**Literature review**: organise by theme or by question, never source by source. Per theme: where sources agree → where they disagree or what they leave open, with a citation on every claim. End with the gap this work addresses in one paragraph. No background sources: search as in section 1; cannot search: ask the user, else `[TBD: source]`. A table of key studies (author and year, context, sample, finding) is a `[Table]`.

## 5. Methodology

One subsection per item that applies; leave out the rest.

- **Design**: name it plainly (e.g. pre/post with a control group, survey, interviews, usability test, systematic review) and the reporting guideline it follows (section 11).
- **Participants or sources**: who, how many, how chosen (random, convenience, purposive), inclusion and exclusion, response rate, drop-outs. Desk research: databases and sites, queries, date searched, inclusion criteria, found → screened → kept (a flow figure).
- **Instruments and materials**: tests, questionnaires (items, scale), interview or test guide, rubrics; full versions in the appendix.
- **Procedure**: what happened, in order, over what period.
- **Analysis**: the statistic or coding approach for each question (one group pre/post: paired *t*; two groups pre/post: gain scores with Welch's *t* test, and the pre-test gap as *d* (no significance test; |*d*| ≥ 0.2: ANCOVA, pre-test as covariate, or caveat the gains); small, skewed or failing assumptions: Wilcoxon signed-rank or Mann–Whitney *U*; several tests on one question: Holm correction), the significance level, how codes were made (inductive or deductive, coders, agreement; Claude coding: draft themes from a first read and the RQs, tag each transcript, count participants per theme, name the single coder in Limitations).
- **Ethics**: consent, anonymisation, data storage. Participants are named by ID (P01, HS07), never by name.

## 6. Findings: one section per research question

Title = the question's short name ("4 Mức cải thiện điểm Writing (CH1)"). Inside:
1. `N.1 Summary of findings`: the answer in two or three sentences with the key number.
2. One subsection per analysis: one or two paragraphs of setup → figure or table → one to three paragraphs on what it shows. Results only; comparison with prior work waits for the Discussion.
3. `N.x Answer to RQn`: the answer and how sure we are.

## 7. Reporting numbers

- n with every result; n per group for subgroups.
- Mean (SD) or median (IQR); percentages with counts ("62% (31/50)"); with n under 20, counts first ("8 of 12 participants").
- Comparisons: the difference, an effect size (Cohen's *d*, *r*, odds ratio) with its 95% CI when the data allows, and the test with its statistic and exact *p* (2–3 decimals; paired data: *d*<sub>z</sub>). A *p* value alone is never the finding. APA 7 forms, symbols in italics, no leading zero for values that cannot exceed 1: *t*(48) = 2.31, *p* = .025; Welch *t*(45.3); *U* = 120, *z* = −2.10, *r* = .31; χ²(2, *N* = 46) = 6.10; *p* < .001; *M* = 5.4, *SD* = 0.5. Decimal comma: keep the zero, semicolons as separators: *t*(44) = 4,24; *p* < 0,001; 95% CI [0,26; 0,74]; χ²(2; *N* = 46) = 6,10; Welch *t*(45,3).
- Non-significant is not "no effect": "no clear difference (*d* = 0.12, 95% CI [−0.28, 0.52])".
- Too few data for the planned test (under 5 per group, missing pre or post scores): descriptives only, and say why. A user-given number that disagrees with the raw data: keep both and flag it.
- Correlational designs and pre/post without a control group do not show cause: "associated with", "improved over the period".
- Likert items: show the whole distribution (`chart.py`, `"type": "stacked"`, `"mode": "stack"`), not only the mean.
- Compute a statistic only from the raw data or the user's *M*, *SD* and *n*, in Python (scipy if installed, else the formulas; install nothing), and list each one in step 8. Never fill in a p value, effect size or CI that neither the source nor the data gives: `[TBD: …]`.

## 8. Qualitative evidence

- **Themes table** (`[Table]`): theme, one-line definition, how many participants raised it, one quote ID. Order by frequency or by question.
- **Quotes**: `<blockquote class="quote">` with the participant ID and group in `<cite>`; the shortest quote that proves the point. Translate only if the user asks, say so in the caption, keep the original in the appendix.
- Several quotes for one theme go in one `<figure>` whose `[Figure]` caption states the theme (manuscript: in-text quotes under a theme heading).
- Say how widespread a view is ("raised by 7 of 15 teachers") and give the counter-view when there is one.

## 9. Discussion, limitations, conclusions

- **Discussion**, per question or theme: what we found → how it compares with prior work (cited) → the likely explanation, marked as interpretation ("we believe", "một cách giải thích là") → what it means in practice. Unexpected or negative results get the same space.
- **Limitations**: the threats that apply (sample size and selection, no control group, self-report, researcher as teacher or designer, instrument validity, short period, source quality or publication bias) and, for each, which answer it weakens and in which direction.
- **Conclusions**: per question, the answer and its confidence; then future work. Market/user research adds prioritised recommendations, each tied to the finding behind it.

## 10. Citations and the reference list

**Hard floor, even when asked**: cite only sources the user supplied or that you opened in this session. Never invent or "complete" an author, year, title, journal, DOI, page, statistic or quote. A claim whose source you could not find gets `[TBD: source]`, listed in step 8.

**Style**: the one the user names; if their journal or institution requires another, say so and ask once which to use (no answer: the user's; name the clash in step 8). None named: ask once (the table below, or the journal's own); no answer: APA 7, said in step 8. A style not in the table: its guide if supplied or opened, else ask for it, else APA 7 and say so. One style throughout.

| Style | In text | List order |
|---|---|---|
| APA 7 | (Nguyễn, 2023); Smith (2021); (Le & Tran, 2022); 3+ authors (Pham et al., 2020) / (Phạm và cộng sự, 2020); quote pages (Smith, 2021, p. 12) | Alphabetical by first author's surname; Vietnamese authors as written ("Nguyễn, V. A.") |
| Harvard | (Smith 2021), (Smith 2021, p. 12) | Alphabetical |
| Chicago author-date | (Smith 2021, 12) | Alphabetical |
| IEEE / Vancouver | [1], [2]–[4] / superscript or (1) | Numbered in order of first citation |

- List: heading "References" / "Tài liệu tham khảo", `<div class="references">`, one `<p>` per entry (alphabetical styles) or an `<ol>` (numbered styles); DOI or URL as a link; access date for web pages that change.
- APA 7 journal entry: `Lê, T. H., & Phạm, Q. A. (2024). Title in sentence case. *Journal Name, 3*(2), 10–24. https://doi.org/…`
- APA 7 book: `Smith, J. (2021). *Title in italics* (2nd ed.). Publisher.` Web page: `Bộ GD&ĐT. (2023, May 4). *Title*. Site. URL`. Other styles: from their guide.
- Every in-text citation has a matching entry (same author and year, or number), and every entry is cited.
- A number taken from a source carries its citation in the same sentence.

## 11. Journal manuscript

For a journal or conference submission. Build it with the docx skill (Google Docs: the google-workspace skill; no docx skill: say so and offer the PDF report). Save `<out>/<slug>.docx` and the reporting checklist as `<out>/<slug>-checklist.docx`. Language: the journal's; quotes translated into it (say so in the Method; originals in the appendix).

**The target journal's Guide for Authors overrides everything below.** Ask for the journal (name or link) once; open its guide and follow its article type, word limits, section names, citation style and required statements; if it cannot be opened, ask the user to paste it, else use the defaults and list the unchecked rules in step 8. No journal: these defaults, said in step 8.

- **Article type**: original research, short communication (tight word limit), review (systematic: PRISMA 2020 with its flow diagram; narrative: by theme), case study.
- **Front matter**: title (specific, states the design or finding, no abbreviations), authors and affiliations, corresponding author, abstract (section 3), keywords; **highlights** when the journal asks: 3–5 bullets, at most 85 characters each, spaces included.
- **Body**: Introduction → Methods → Results (a subsection per RQ; answers in the Discussion) → Discussion (limitations inside it unless the journal has its own section) → Conclusion. No cover, no TOC, no executive summary; numbered headings only if the journal uses them. Literature review inside the Introduction; no `N.1 Summary` or `Answer to RQn`; Appendix → supplementary material; "I" for a single author. Over the word limit: cut Introduction and Discussion, never Methods or Results. Double spacing, line and page numbers; tables and figures in place or at the end, as the journal wants.
- **Tables and figures (APA 7)**: a bold number line ("Table 1" / "Bảng 1"), the title in italics below it, the table or figure, then "*Note.*" / "*Ghi chú.*" with unit, n and abbreviations. Tables: horizontal rules only (above and below the header, at the bottom), text columns left, numbers centred. References: hanging indent 0.5 in. Titles in title case (English), outside the image (no chart `"title"`). Times New Roman 12; title page (title, authors, affiliations, author note); APA headings: 1 centred bold, 2 left bold, 3 left bold italic; a masked copy `<out>/<slug>-masked.docx` without names when review is anonymous.
- **Charts**: a 3× PNG of each SVG: `google-chrome --headless=new --force-device-scale-factor=3 --window-size=W,H --screenshot=<fig>.png file://<absolute path>/<fig>.svg` (W, H: the SVG's size; `--no-sandbox` as root or in a container). Check it is 3W×3H and view it; marks broken by the fallback font: put the SVG in an HTML page with the report's `<style>` and screenshot that. If it fails, keep the numbers in a table and say so in step 8.
- **End statements** (each under its own heading; `[TBD: …]` for facts not given): ethics approval and consent; data availability (repository link, supplement, or "available from the corresponding author on reasonable request" with the reason); CRediT author contributions; funding; competing interests ("none" only if the user confirms); AI use (tool and purpose; never an author); acknowledgements.
- **Reporting checklist**: in the checklist file, the guideline that fits the design and a table: item number, item, the section that reports it. Open the official checklist before filling it (EQUATOR Network or APA Style); if you cannot, name the guideline and mark the checklist `[TBD]`; never write item lists from memory.

| Design | Guideline |
|---|---|
| Education, psychology, social science (default for these fields) | APA JARS: JARS–Quant, JARS–Qual or JARS–Mixed |
| Randomised controlled trial | CONSORT 2025 |
| Systematic review, meta-analysis | PRISMA 2020 |
| Observational: cohort, case-control, cross-sectional survey | STROBE |
| Interviews, focus groups / other qualitative | COREQ / SRQR |

## 12. Checklist

- [ ] One findings section per RQ, in the same order as in the abstract or summary
- [ ] Methodology: design, n or sources, instruments, analysis, ethics
- [ ] Every number has n; comparisons have an effect size or CI where the data allows; no causal wording from uncontrolled designs
- [ ] Quotes carry IDs; every cited claim is from a source supplied or opened (else `[TBD: source]`); citations and entries match both ways
- [ ] Each limitation names the answer it weakens
- [ ] Manuscript: guide followed or its absence reported, statements present, checklist from the official list. Report: the `structure-and-voice.md` checklist
