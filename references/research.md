# Research mode: structure, evidence and citations

Read this, together with `structure-and-voice.md`, when the work answers research questions rather than evaluating a subject against a baseline. There are two outputs: a **research report** (the system-card look: cover, summary, TOC, numbered sections, PDF) and a **journal manuscript** (IMRaD in Word, the way journals take submissions). Content rules (sections 1–2, 4–10) apply to both; sections 3 and 11 say what differs.

## Contents
1. Kinds of research
2. Document skeleton
3. Summary page (report) and abstract (both)
4. Introduction and literature review
5. Methodology
6. Findings: one section per research question
7. Reporting numbers
8. Qualitative evidence
9. Discussion, limitations, conclusions
10. Citations and the reference list
11. Journal manuscript
12. Checklist

---

## 1. Kinds of research

| Kind | Evidence | Notes |
|---|---|---|
| **Empirical / action research** | Data the user collected: experiment, quasi-experiment on a class, survey, interviews, observation, test scores | The user is often also the teacher or designer: name that in Limitations. |
| **Desk research / literature review** | Published sources: papers, reports, official statistics | No sources supplied: gather them first (the deep-research skill if available, else web search) and keep a search log: where, queries, date, found → screened → kept. Open every source you cite. |
| **Market / user research** | Interviews, usability tests, surveys, analytics, market data, competitor material | Findings are **insights**: insight → evidence (how many participants, which data) → implication or recommendation. Market figures carry their source and year. With fewer than about 15 participants, call findings directional. |
| **Mixed** | Any of the above together | Say how the strands were combined (which came first, where they are compared). |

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

Renumber when a part is dropped so numbers stay continuous. In the report each top-level part starts a new page.

## 3. Summary page (report) and abstract (both)

**Abstract**, 150–250 words or the journal's limit, no citations, written last. In this order: context and why it matters → aim or research questions → method in one sentence (design, n or number of sources, period, setting) → the main results with their key numbers → the conclusion and its implication. A structured abstract uses these as labelled parts (Background, Objective, Methods, Results, Conclusions) when the journal asks for them. Add 3–6 keywords that are not already in the title.

**Report summary page** (heading "Tóm tắt" / "Summary"), prose, no bullets:
1. The abstract paragraph.
2. "Báo cáo này trả lời N câu hỏi nghiên cứu:" / "This report answers N research questions:", then one paragraph per question in section order, opening with its short name in bold ("Về **mức cải thiện điểm Writing**, …"): answer → evidence and size against the comparison (control group, baseline, prior work) → "Tuy nhiên," / "However," the main limit → implication, only if the data or user gives one, else `[TBD: implication]`. Link the section.

## 4. Introduction and literature review

**Introduction**: context → what is known → the gap → the aim. Then the research questions as a numbered list, RQ1, RQ2… (CH1, CH2… in Vietnamese), each answerable with the evidence the report has; hypotheses under their question (H1a, H1b) when the design tests them. Scope: who, where, when, and what is left out.

**Literature review**: organise by theme or by question, never source by source. Per theme: where sources agree → where they disagree or what they leave open, with a citation on every claim. End with the gap this work addresses in one paragraph. A table of key studies (author and year, context, sample, finding) is a `[Table]`.

## 5. Methodology

One subsection per item that applies; leave out the rest.

- **Design**: name it plainly (randomised experiment, pre/post with or without a control group, cross-sectional survey, semi-structured interviews, usability test, case study, mixed methods, systematic or narrative review) and the reporting guideline it follows (section 11).
- **Participants or sources**: who, how many, how chosen (random, convenience, purposive), inclusion and exclusion, response rate, drop-outs. Desk research: databases and sites, queries, date searched, inclusion criteria, found → screened → kept (a flow figure).
- **Instruments and materials**: tests, questionnaires (items, scale), interview or test guide, rubrics; full versions in the appendix.
- **Procedure**: what happened, in order, over what period.
- **Analysis**: the statistic or coding approach for each question, the significance level, how codes were made (inductive or deductive, coders, agreement).
- **Ethics**: consent, anonymisation, data storage. Participants are named by ID (P01, HS07), never by name.

## 6. Findings: one section per research question

Title = the question's short name ("4 Mức cải thiện điểm Writing (CH1)"). Inside:
1. `N.1 Summary of findings`: the answer in two or three sentences with the key number.
2. One subsection per analysis: one or two paragraphs of setup → figure or table → one to three paragraphs on what it shows. Results only; comparison with prior work waits for the Discussion.
3. `N.x Answer to RQn`: the answer and how sure we are.

## 7. Reporting numbers

- n with every result; n per group for subgroups.
- Mean (SD) or median (IQR); percentages with counts ("62% (31/50)"); with n under 20, counts first ("8 of 12 participants").
- Comparisons: the difference, an effect size (Cohen's d, r, odds ratio) with its 95% CI when the data allows, and the test with its statistic and exact p ("t(48) = 2.31, p = .025"; "p < .001"). A p value alone is never the finding.
- Non-significant is not "no effect": "no clear difference (d = 0.12, 95% CI −0.28 to 0.52)".
- Correlational designs and pre/post without a control group do not show cause: "associated with", "improved over the period".
- Likert items: show the whole distribution (`chart.py`, `"type": "stacked"`, `"mode": "stack"`), not only the mean.
- Compute a statistic only from the raw data and list each one in step 8. Never fill in a p value, effect size or CI that neither the source nor the data gives: `[TBD: …]`.

## 8. Qualitative evidence

- **Themes table** (`[Table]`): theme, one-line definition, how many participants raised it, one quote ID. Order by frequency or by question.
- **Quotes**: `<blockquote class="quote">` with the participant ID and group in `<cite>`; the shortest quote that proves the point. Translate only if the user asks, say so in the caption, keep the original in the appendix.
- Several quotes for one theme go in one `<figure>` whose `[Figure]` caption states the theme.
- Say how widespread a view is ("raised by 7 of 15 teachers") and give the counter-view when there is one.

## 9. Discussion, limitations, conclusions

- **Discussion**, per question or theme: what we found → how it compares with prior work (cited) → the likely explanation, marked as interpretation ("we believe", "một cách giải thích là") → what it means in practice. Unexpected or negative results get the same space.
- **Limitations**: the threats that apply (sample size and selection, no control group, self-report, researcher as teacher or designer, instrument validity, short period, source quality or publication bias) and, for each, which answer it weakens and in which direction.
- **Conclusions**: per question, the answer and its confidence; then future work. Market/user research adds prioritised recommendations, each tied to the finding behind it.

## 10. Citations and the reference list

**Hard floor, even when asked**: cite only sources the user supplied or that you opened in this session. Never invent or "complete" an author, year, title, journal, DOI, page, statistic or quote. A claim whose source you could not find gets `[TBD: source]`, listed in step 8.

**Style**: the one the user, their institution or the target journal names. None named: ask once (APA 7, Harvard, IEEE, Vancouver, Chicago author-date, or the journal's own); no answer: APA 7, said in step 8. One style throughout.

| Style | In text | List order |
|---|---|---|
| APA 7 | (Nguyễn, 2023); Smith (2021); (Le & Tran, 2022); 3+ authors (Pham et al., 2020) / (Phạm và cộng sự, 2020); quote pages (Smith, 2021, p. 12) | Alphabetical by first author's surname; Vietnamese authors as written ("Nguyễn, V. A.") |
| Harvard | (Smith 2021), (Smith 2021, p. 12) | Alphabetical |
| Chicago author-date | (Smith 2021, 12) | Alphabetical |
| IEEE / Vancouver | [1], [2]–[4] / superscript or (1) | Numbered in order of first citation |

- List: heading "References" / "Tài liệu tham khảo", `<div class="references">`, one `<p>` per entry (alphabetical styles) or an `<ol>` (numbered styles); DOI or URL as a link; access date for web pages that change.
- Every in-text citation has a matching entry (same author and year, or number), and every entry is cited.
- A number taken from a source carries its citation in the same sentence.

## 11. Journal manuscript

Use when the user wants to submit to a journal or conference, or asks for a "bài báo", "manuscript", "bài nộp tạp chí". Build it with the docx skill (or the docs skill if the user wants Google Docs); the PDF scripts are not used, charts go in as PNG made from the SVG.

**The target journal's Guide for Authors overrides everything below.** Ask for the journal (name or link) once; open its guide if you can and follow its article type, word limits, section names, citation style and required statements. No journal: use these defaults and say so in step 8.

- **Article type**: original research (full IMRaD), short communication or brief report (IMRaD, tight word limit), review (systematic: PRISMA 2020 and its flow diagram; narrative: by theme), case study, perspective (argument, no Methods). Registered Report Stage 1 = Introduction, Methods and planned analyses only.
- **Front matter**: title (specific, states the design or finding, no abbreviations), authors and affiliations, corresponding author, abstract (section 3), keywords; **highlights** when the journal asks: 3–5 bullets, at most 85 characters each, spaces included.
- **Body**: Introduction → Methods → Results → Discussion (limitations inside it unless the journal has its own section) → Conclusion. No cover, no TOC, no executive summary; numbered headings only if the journal uses them. Double line spacing, line numbers and page numbers unless the template says otherwise; tables and figures where the journal wants them (in place or at the end), each with its own caption.
- **End statements** (each under its own heading; `[TBD: …]` where the user has not given the facts): ethics approval and consent; data availability (public repository with link, in the article or supplement, or "available from the corresponding author on reasonable request" with the reason data cannot be shared); author contributions in CRediT roles; funding; competing interests ("The authors declare no competing interests" only if the user confirms); use of AI tools (which tool, for what; AI is never an author or a CRediT role); acknowledgements.
- **Reporting checklist**: name the guideline that fits the design and give, as a separate file or appendix, each item with the section where it is reported. Open the official checklist before filling it (EQUATOR Network or APA Style); if you cannot, name the guideline and mark the checklist `[TBD]`; never write item lists from memory.

| Design | Guideline |
|---|---|
| Education, psychology, social science (default for these fields) | APA JARS: JARS–Quant, JARS–Qual or JARS–Mixed |
| Randomised controlled trial | CONSORT 2025 |
| Systematic review, meta-analysis | PRISMA 2020 |
| Observational: cohort, case-control, cross-sectional survey | STROBE |
| Interviews, focus groups | COREQ |
| Other qualitative research | SRQR |

## 12. Checklist

- [ ] Each research question has one findings section and one summary or abstract mention, in the same order
- [ ] The methodology states design, n or sources, instruments, analysis and ethics
- [ ] Every number has n; comparisons have an effect size or CI where the data allows
- [ ] No causal wording from correlational or uncontrolled pre/post designs
- [ ] Quotes carry participant IDs only; no real names
- [ ] Every claim from prior work is cited; citations and reference entries match both ways
- [ ] Every reference was supplied by the user or opened in this session; anything else is `[TBD: source]`
- [ ] Limitations say which answer each threat weakens
- [ ] Manuscript: the journal's guide was followed (or its absence reported), statements present, checklist filled from the official list
- [ ] Report: the checklist in `structure-and-voice.md`, reading "evaluation area" as "research question"
