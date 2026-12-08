# system-card-report

[![Release](https://img.shields.io/github/v/release/sandevastated/system-card-report)](https://github.com/sandevastated/system-card-report/releases/latest)
[![License: MIT](https://img.shields.io/github/license/sandevastated/system-card-report)](LICENSE)
[![Claude Code skill](https://img.shields.io/badge/Claude_Code-skill-d97757)](https://claude.com/claude-code)
![Python 3](https://img.shields.io/badge/python-3-3776ab?logo=python&logoColor=white)
![Output: PDF](https://img.shields.io/badge/output-PDF-555)

A [Claude Code](https://claude.com/claude-code) skill that writes and renders long, formal evaluation and research reports in the style of the "System Card" PDFs that Anthropic publishes. You bring the data, findings or sources; the skill turns them into a PDF with:

- a cover, an executive summary, and a table of contents with real page numbers
- decimal-numbered sections (1, 1.1, 1.1.1)
- black-header tables, with the best result in bold, the second best underlined, and `± …` uncertainty
- small-multiple bar charts, with one fixed colour per entity across the whole report
- figure captions such as `[Figure X.Y.A]` that open with a bold takeaway sentence
- a calibrated voice ("we believe"), plus separate limitations and conclusions
- in research mode: research questions, a methodology section, citations and a reference list in the style you choose, or a journal manuscript in Word (see [Research reports](#research-reports))

![Cover, executive summary and two results pages from the sample report](docs/preview.png)

Read the full 14-page sample report: [docs/sample-report.pdf](docs/sample-report.pdf). "Lumen 2.0", "Example Co." and every figure in it are fictional. Reports are written in the language of the request: ask in Vietnamese and you get a Vietnamese report, decimal commas included (`0,19%`).

This repository is not affiliated with Anthropic. The skill borrows the layout only; it never puts Anthropic's name, logo or the words "System Card" on the cover of your report.

## When the skill runs

Claude uses the skill when you ask for a report "like a system card", an evaluation report, a model or product card, a benchmark report, a risk or safety assessment, or a review that compares two or more evaluation areas against a baseline. It also runs for research reports: experiments and action research, surveys and interviews, literature reviews, market or user research, and journal manuscripts. Vietnamese requests such as "giống system card", "format báo cáo như Anthropic", "báo cáo đánh giá", "báo cáo nghiên cứu" or "bài nộp tạp chí" trigger it too.

It is not meant for short memos, one-page reviews, status updates, slide decks, dashboards, or scoring a draft.

## Installation

```bash
git clone https://github.com/sandevastated/system-card-report.git ~/.claude/skills/system-card-report
```

Requirements:

| Tool | Used for | Notes |
|---|---|---|
| Python 3 | running the two scripts | standard library only |
| Google Chrome or Chromium ≥ 131 | printing HTML to PDF | set `CHROME=/path/to/chrome` if the script can't find it |
| poppler-utils (`pdftotext`, `pdftoppm`) | finding TOC page numbers, rendering pages for the layout check | `sudo apt install poppler-utils` or `brew install poppler` |

The Lora and Poppins fonts load from Google Fonts. Vietnamese reports (`<html lang="vi">`) use Be Vietnam Pro in place of Poppins, which has no Vietnamese tone marks. Offline, the PDF still renders, with fallback fonts.

## Usage

In Claude Code, ask for example:

> Write a system-card style evaluation report from the data in `results.xlsx`, comparing version 2.0 with 1.4.

The skill works through 8 steps:

1. **Gather the material.** If core data is missing, it stops and asks. A missing date or organisation name is asked once, then marked `[TBD: …]`.
2. **Outline.** It posts the outline and colour map in chat, and waits for your OK if there are more than 4 evaluation sections.
3. **Build the HTML** from `assets/template.html`.
4. **Write the sections**, with the executive summary last.
5. **Draw the charts**, picking the type from the shape of the data (`references/charts.md`) and drawing it with `scripts/bar_chart.py` or `scripts/chart.py`.
6. **Render the PDF** with `scripts/build_pdf.py`.
7. **Check every page** and compare every number against the source.
8. **Report back** with the file paths, anything marked `[TBD]`, anything it could not verify, and every number it computed itself.

A typical results page leads with the verdict, then shows the figures; each caption opens with its takeaway in bold.

<img src="docs/page-results.png" alt="Results page: summary, method and a p95 latency chart by region" width="560">

Reports are saved to `report/` in the working folder. If that folder holds the source data (for example an Obsidian vault or a git repository), the report goes to `~/Documents/reports/<name>/` instead, unless you agree to save it there after one warning.

Reports estimated under 8 pages use a short variant without the TOC and appendix. If you want Word or Google Docs, the skill keeps the same structure and hands file creation to the docx or docs skill.

## Research reports

When the report answers research questions rather than comparing a subject with a baseline, the skill switches to research mode (rules in [`references/research.md`](references/research.md)):

- **Kinds**: empirical or action research (experiments, class studies, surveys, interviews), desk research and literature reviews (with no sources supplied, it gathers them first and keeps a search log), and market or user research (insights tied to evidence and recommendations).
- **Structure**: a summary page with an abstract and one paragraph per research question, then Introduction, Literature review, Methodology, one findings section per question, Discussion, Limitations, Conclusions, References and Appendix.
- **Evidence**: a test, effect size and fallback for each common design (including what to do when two classes start at different levels), n with every result, effect sizes and confidence intervals where the data allows, no causal wording from designs that can't support it, Likert answers as full distributions, themes tables and anonymised participant quotes.
- **Citations**: APA 7, Harvard, Chicago author-date, IEEE or Vancouver, whichever you or your target journal need (APA 7 if you don't say). The skill cites only sources you supplied or that it opened itself during the session (a search snippet or a research subagent's summary is not enough); anything else is marked `[TBD: source]`.
- **Journal manuscript** (rules in [`references/manuscript.md`](references/manuscript.md)): ask for a manuscript and the skill writes IMRaD in Word through the docx skill, in APA 7 format by default (title page with running head, heading levels, tables and figures, a masked copy for anonymous review), with abstract, keywords, highlights, the end statements journals ask for (ethics, data availability, CRediT, funding, competing interests, AI use) and the reporting checklist that fits the design (APA JARS, CONSORT 2025, PRISMA 2020, STROBE, COREQ or SRQR). Your target journal's Guide for Authors overrides these defaults. It can also revise a manuscript and draft the reply to reviewers.

Read a fictional 15-page sample in Vietnamese: [docs/sample-research-report.pdf](docs/sample-research-report.pdf), an action research study of two IELTS classes. The organisation, data and sources in it are invented.

## Using the scripts on their own

The scripts run without Claude.

**Render a PDF with a table of contents:**

```bash
python3 scripts/build_pdf.py report.html report.pdf
```

The script prints the HTML twice: the first pass finds the page each heading lands on, and the second writes the real page numbers into `<nav id="toc"></nav>`. If the HTML has no such `<nav>`, the TOC is skipped. Set `TOC_DEPTH=3` to list headings down to level 3 only.

**Draw a bar chart as SVG:**

```bash
python3 scripts/bar_chart.py fig-2-1.json fig-2-1.svg
```

```json
{
  "series": ["v1.3", "v1.4", "v2.0"],
  "y_label": "Score (↓ better)",
  "columns": 3,
  "decimals": 2,
  "panels": [
    {"title": "Fraud", "values": [1.12, 1.09, 1.10], "errors": [0.02, 0.02, 0.03],
     "y_min": 1.0, "y_max": 1.15, "y_step": 0.05}
  ]
}
```

Paste the SVG inline inside the HTML `<figure>`; don't use `<img>`, which loses the fonts. For counts, set a whole-number `y_step` so the axis shows no fractional ticks. For a report written with a decimal comma, add `"decimal_mark": ","` (both scripts). For a figure in a Word document, set `"width": 320` (default 480): the chart is narrower, so its labels come out larger once it is scaled to the page. The full list of keys is in the docstring at the top of `bar_chart.py`.

**Draw other chart types:**

```bash
python3 scripts/chart.py fig-3-2.json fig-3-2.svg
```

`chart.py` takes the same keys plus `"type"`:

- `"bars"`: paired bars for two conditions (solid and hatched), or diverging bars around 0 with signed labels.
- `"stacked"`: overlapping bars for cumulative budgets (k = 1, 10, 15), or stacked parts of a whole.
- `"hbar"`: sorted horizontal bars for long category names, with an optional dark subset over a grey total.
- `"line"`: lines on a linear or log x axis, with point labels, error bars or a shaded band.

Any type can add a dashed reference line (`"ref_line"`). [`references/charts.md`](references/charts.md) maps each data shape to a type.

![Six chart types made with chart.py from fictional data](docs/charts.png)

## Repository layout

```
SKILL.md                          instructions for Claude: the 8 steps, conflict rules, variants
references/structure-and-voice.md report skeleton, summary pattern, numbering, captions, voice, checklist
references/research.md            research mode: skeleton, methods, statistics, quotes, citations
references/manuscript.md          journal manuscripts: build steps, APA format, charts as PNG, statements, checklists, replies to reviewers
assets/template.html              all the CSS plus one example of each component (cover, table, figure, transcript, quote, footnote, references)
scripts/build_pdf.py              HTML → PDF, fills in TOC page numbers
references/charts.md              which chart type fits which data, and the chart style rules
scripts/bar_chart.py              JSON → SVG bar chart
scripts/chart.py                  JSON → SVG paired, diverging, stacked, horizontal and line charts
docs/                             README images and the sample report (not used by the skill)
```

## Contributing

Bug reports and pull requests are welcome. See [CONTRIBUTING.md](CONTRIBUTING.md) for what goes where and the checks to run. Changes in each release are listed in [CHANGELOG.md](CHANGELOG.md).

## License

[MIT](LICENSE)
