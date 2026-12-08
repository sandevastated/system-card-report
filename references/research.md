# Research mode: structure, evidence and citations

Read this, together with `structure-and-voice.md`, when the work answers research questions rather than evaluating a subject against a baseline. Two outputs: a **research report** (the system-card look, PDF) and a **journal manuscript** (IMRaD in Word, built as `manuscript.md` says).

- Sections 1–10 apply to both; HTML classes, `[Figure X.Y.A]` captions and section numbering are report-only; `manuscript.md` says what the manuscript changes.
- Where this file and `structure-and-voice.md` differ (citations, cover, where limitations go), this file wins; otherwise SKILL.md's priority order and tie-break apply.
- Ask the open questions (output, citation style, journal, RQs) together in step 1's list. No RQs given: draft them from the user's aim and confirm them with the outline.

Not covered: theses, dissertation chapters and research proposals (docs or docx skill; their numbers and citations still follow sections 5, 7 and 10), posters (pptx), LaTeX or camera-ready PDF (offer the Word manuscript), statistics with no write-up (answer in chat), only gathering sources (deep-research). Revisions and replies to reviewers: `manuscript.md`.

---

## 1. Kinds of research

| Kind | Evidence | Notes |
|---|---|---|
| **Empirical / action research** | Data the user collected: experiment, quasi-experiment on a class, survey, interviews, observation, test scores | The user is often also the teacher or designer: name that in Limitations. |
| **Desk research / literature review** | Published sources: papers, reports, official statistics | No sources supplied: gather them first (the deep-research skill if available, else web search) and keep a search log: where, queries, date, found → screened → kept; stop when new queries return no new relevant sources. Open every source you cite (section 10) and note its type: peer-reviewed, grey literature (reports, theses, official statistics) or vendor material. |
| **Market / user research** | Interviews, usability tests, surveys, analytics, market data, competitor material | Findings are **insights**: insight → evidence (participants, data) → recommendation. Market figures carry their source and year; none supplied: gather them as for desk research, else `[TBD: source]`. Analytics: the period, the source and each metric's definition; whole-population data needs no significance test. With fewer than about 15 participants, call findings directional. RQs: the stakeholder's questions. |
| **Mixed** | Any of the above together | Name the design in Methodology: convergent (both strands at once, then compared), explanatory (numbers first, interviews explain them) or exploratory (interviews first, then a survey); in the Discussion, a joint-display `[Table]`: per finding, each strand's result and what they show together. |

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

**Abstract**, 150–250 words or the journal's limit, no citations, written last. In this order: context and why it matters → aim or research questions → method in one sentence (design, n or number of sources, period, setting) → the main results with their key numbers → the conclusion and its implication. Labelled parts (Background, Objective, Methods, Results, Conclusions) if the journal asks. Add 3–5 keywords (APA 7; the journal's number for a manuscript).

**Report summary page** (heading "Tóm tắt" / "Summary"), prose, no bullets:
1. The abstract paragraph.
2. "Báo cáo này trả lời N câu hỏi nghiên cứu:" / "This report answers N research questions:", then one paragraph per question in section order, opening with its short name in bold ("Về **mức cải thiện điểm Writing**, …"): answer → evidence and size against the comparison → "Tuy nhiên," / "However," the main limit → implication, only if the data or user gives one, else `[TBD: implication]`. Link the section.

## 4. Introduction and literature review

**Introduction**: context → what is known → the gap → the aim. Then the research questions as a numbered list, RQ1, RQ2… (CH1, CH2… in Vietnamese), each answerable with the evidence the report has; hypotheses under their question (H1a, H1b) when the design tests them. Scope: who, where, when, and what is left out.

**Literature review**: organise by theme or by question, never source by source. Per theme: where sources agree → where they disagree or what they leave open, with a citation on every claim. End with the gap this work addresses in one paragraph. No background sources: search as in section 1; cannot search: ask the user, else `[TBD: source]`. A table of key studies (author and year, source type, context, sample, finding) is a `[Table]`; weigh peer-reviewed work above grey and vendor material and say so where they disagree.

## 5. Methodology

One subsection per item that applies; leave out the rest.

- **Design**: name it plainly (e.g. pre/post with a control group, survey, interviews, usability test, systematic review) and the reporting guideline it follows (`manuscript.md`).
- **Participants or sources**: who, how many, how chosen (random, convenience, purposive), inclusion and exclusion, response rate, drop-outs. Desk research: databases and sites, queries, date searched, inclusion criteria, found → screened → kept (a flow figure).
- **Instruments and materials**: tests, questionnaires (items, scale), interview or test guide, rubrics; full versions in the appendix. A scale of several items: its reliability from the item data, Cronbach's α (or McDonald's ω), else `[TBD: reliability]`.
- **Procedure**: what happened, in order, over what period.
- **Analysis**: the test for each question from the table below; α = .05, two-tailed, unless the user set another level before seeing the data; several tests on one question: Holm correction. Use the fallback when a group has fewer than 15 cases, the scores are clearly skewed (|skew| > 1) or have outliers, and say why in the Method. Qualitative: inductive or deductive coding, who coded, agreement (Cohen's κ with two coders). Claude coding: draft themes from a first read and the RQs, tag each transcript, count participants per theme, and name the single coder in Limitations.

| Design | Test | Effect size | Fallback |
|---|---|---|---|
| One group, pre/post | paired *t* | *d*<sub>z</sub> = mean of the differences / their SD (name it in the Method) | Wilcoxon signed-rank, *r* = \|*z*\| / √*N* |
| Two groups, pre/post | Welch's *t* on the gain scores; first the pre-test gap as *d*, no significance test: ≤ 0.05 equivalent; 0.05–0.25 also report ANCOVA on the post-test with the pre-test as covariate; > 0.25 groups not equivalent: report both results and no causal claim | *d* (pooled SD), Hedges' *g* under 20 per group | Mann–Whitney *U* on the gains, *r* = \|*z*\| / √*N* |
| Two groups, one measure | Welch's *t* | *d* or *g* | Mann–Whitney *U*, *r* |
| Categories by group | χ² (Fisher's exact when an expected count is under 5) | Cramér's *V* | — |
| Two scores on the same people | Pearson *r* | *r* | Spearman ρ |
- **Ethics**: consent, anonymisation, data storage. Participants are named by ID (P01, HS07), never by name.

## 6. Findings: one section per research question

Title = the question's short name ("4 Mức cải thiện điểm Writing (CH1)"). Inside:
1. `N.1 Summary of findings`: the answer in two or three sentences with the key number.
2. One subsection per analysis: one or two paragraphs of setup → figure or table → one to three paragraphs on what it shows. Results only; comparison with prior work waits for the Discussion.
3. `N.x Answer to RQn`: the answer and how sure we are.

## 7. Reporting numbers

- n with every result; n per group for subgroups.
- Mean (SD) or median (IQR); percentages with counts ("62% (31/50)"); with n under 20, counts first ("8 of 12 participants").
- Comparisons: the difference, an effect size (section 5 table) with its 95% CI whenever you have the raw data or each group's *M*, *SD* and *n*, and the test with its statistic and exact *p* (2–3 decimals). A *p* value alone is never the finding. APA 7 forms, symbols in italics, no leading zero for values that cannot exceed 1: *t*(48) = 2.31, *p* = .025; Welch *t*(45.3); *U* = 120, *z* = −2.10, *r* = .31; χ²(2, *N* = 46) = 6.10; *p* < .001; *M* = 5.4, *SD* = 0.5. The language decides the decimal mark, the style the rest. Decimal comma: keep the zero, semicolons as separators: *t*(44) = 4,24; *p* < 0,001; 95% CI [0,26; 0,74]; χ²(2; *N* = 46) = 6,10; Welch *t*(45,3).
- Non-significant is not "no effect": "no clear difference (*d* = 0.12, 95% CI [−0.28, 0.52])".
- Missing scores: analyse the complete cases and report per group the n enrolled, the n analysed and whether those who left differed at pre-test. Fewer than 5 complete cases in a group: descriptives only, and say why. A user-given number that disagrees with the raw data: keep both and flag it.
- Correlational designs and pre/post without a control group do not show cause: "associated with", "improved over the period".
- Likert items: show the whole distribution (`chart.py`, `"type": "stacked"`, `"mode": "stack"`), not only the mean.
- Compute a statistic only from the raw data or the user's *M*, *SD* and *n*, in Python (scipy if installed, else the formulas; install nothing), and list each one in step 8. Never fill in a p value, effect size or CI that neither the source nor the data gives: `[TBD: …]`.

## 8. Qualitative evidence

- **Themes table** (`[Table]`): theme, one-line definition, how many participants raised it, one quote ID. Order by frequency or by question.
- **Quotes**: `<blockquote class="quote">` with the participant ID and group in `<cite>`; the shortest quote that proves the point. Translate only if the user asks, say so in the caption, keep the original in the appendix.
- Several quotes for one theme go in one `<figure>` whose `[Figure]` caption states the theme (manuscript: `manuscript.md`).
- Say how widespread a view is ("raised by 7 of 15 teachers") and give the counter-view when there is one.

## 9. Discussion, limitations, conclusions

- **Discussion**, per question or theme: what we found → how it compares with prior work (cited, when sources exist; market/user research: with the stakeholder's assumptions or earlier internal data) → the likely explanation, marked as interpretation ("we believe", "một cách giải thích là") → what it means in practice. Unexpected or negative results get the same space.
- **Limitations**: the threats that apply (sample size and selection, no control group, self-report, researcher as teacher or designer, instrument validity, short period, source quality or publication bias) and, for each, which answer it weakens and in which direction.
- **Conclusions**: per question, the answer and its confidence; then future work. Market/user research adds prioritised recommendations, each tied to the finding behind it.

## 10. Citations and the reference list

**Hard floor, even when asked**: cite only sources the user supplied or that you opened in this session. Never invent or "complete" an author, year, title, journal, DOI, page, statistic or quote. A claim whose source you could not find gets `[TBD: source]`, listed in step 8.
- **Opened**: you read, in this session, the page or file that states the claim. A search snippet or a subagent's summary (deep-research included) is a lead: open the page yourself before citing it, and take every detail from it. Only the abstract opens: cite only what the abstract says.
- **Supplied**: the source's text, or the user's own statement of what it says. A bare reference entry ("Krashen 1982") supports only the details it gives; missing details are `[TBD: …]` and claims about its content need its text or the user's word.
- The floor covers method and software citations too (a test, a coding approach, a guideline). A work seen only inside another source: "(Original, year, as cited in Secondary, year)", and list only the secondary one.
- Evaluation reports that cite sources follow this section too (footnotes allowed).

**Style**: the one the user names; if their journal or institution requires another, say so and ask once which to use (no answer: the user's; name the clash in step 8). None named: ask once (the table below, or the journal's own); no answer: APA 7, said in step 8. A style not in the table: its guide if supplied or opened, else ask for it, else APA 7 and say so. A journal named but its guide unreadable: ask which style before using APA 7. One style throughout.

| Style | In text | List order |
|---|---|---|
| APA 7 | (Nguyễn, 2023); Smith (2021); (Le & Tran, 2022); 3+ authors (Pham et al., 2020) / (Phạm và cộng sự, 2020); quote pages (Smith, 2021, p. 12) | Alphabetical by first author's surname; Vietnamese authors as written ("Nguyễn, V. A.") |
| Harvard | (Smith 2021), (Smith 2021, p. 12) | Alphabetical |
| Chicago author-date | (Smith 2021, 12) | Alphabetical |
| IEEE / Vancouver | [1], [2]–[4] / superscript or (1) | Numbered in order of first citation |

- List: heading "References" / "Tài liệu tham khảo", `<div class="references">`, one `<p>` per entry (alphabetical styles) or an `<ol>` (numbered styles); DOI or URL as a link; access date for web pages that change.
- APA 7 journal entry: `Lê, T. H., & Phạm, Q. A. (2024). Title in sentence case. *Journal Name, 3*(2), 10–24. https://doi.org/…`
- APA 7 book: `Smith, J. (2021). *Title in italics* (2nd ed.). Publisher.` Web page: `Bộ GD&ĐT. (2023, May 4). *Title*. Site name (omit when it is the author). URL`.
- The same journal article in the other styles (variants exist; the user's or the journal's guide wins):
  - Harvard: `Lê, T.H. and Phạm, Q.A. (2024) 'Title', *Journal Name*, 3(2), pp. 10–24. Available at: https://doi.org/…`
  - Chicago author-date: `Lê, Thị Hoa, and Quốc Anh Phạm. 2024. "Title." *Journal Name* 3 (2): 10–24. https://doi.org/…`
  - IEEE: `[1] T. H. Lê and Q. A. Phạm, "Title," *J. Abbrev.*, vol. 3, no. 2, pp. 10–24, 2024, doi: …`
  - Vancouver: `1. Le TH, Pham QA. Title. J Abbrev. 2024;3(2):10-24. doi:…`
- Vietnamese names: one form per author throughout (as in their most recent opened source, marks kept); sort by the guide, else by base letter ignoring marks. A journal that splits Vietnamese and foreign sources: follow its split and order.
- Every in-text citation has a matching entry (same author and year, or number), and every entry is cited.
- A number taken from a source carries its citation in the same sentence.

## 11. Journal manuscript

The manuscript (IMRaD in Word) has its own file: `manuscript.md`. Read it when the output is a manuscript, a revision or a reply to reviewers.

## 12. Checklist

- [ ] One findings section per RQ, in the same order as in the abstract or summary
- [ ] Methodology: design, n or sources, instruments, analysis, ethics
- [ ] Every number has n; comparisons have an effect size or CI where the data allows; no causal wording from uncontrolled designs
- [ ] Quotes carry IDs; every cited claim is from a source supplied or opened (else `[TBD: source]`); citations and entries match both ways
- [ ] Each limitation names the answer it weakens
- [ ] Manuscript: guide followed or its absence reported, statements present, checklist from the official list (`manuscript.md`)
- [ ] Report: the `structure-and-voice.md` checklist, except items that assume a baseline or external review when the design has none (say so in step 8)
