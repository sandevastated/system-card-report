# Changelog

All notable changes to this project are listed here. The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and versions follow [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [1.2.0] - 2026-12-08

### Added

- Research mode: reports that answer research questions with a method, for empirical and action research, desk research and literature reviews, and market or user research. `references/research.md` gives the skeleton (summary with abstract, methodology, one section per research question, discussion, limitations, references), how to report statistics, qualitative themes and quotes, and citations in APA 7, Harvard, Chicago author-date, IEEE or Vancouver, chosen by the user or the target journal.
- Journal manuscript variant: IMRaD in Word through the docx skill, with abstract, keywords, highlights, end statements (ethics, data availability, CRediT, funding, competing interests, AI use) and the reporting guideline that fits the design (APA JARS, CONSORT 2025, PRISMA 2020, STROBE, COREQ, SRQR). The target journal's Guide for Authors overrides the defaults.
- A hard floor on citations: only sources the user supplied or that were opened in the session; anything else is marked `[TBD: source]`.
- Template: an optional authors line on the cover, participant quote blocks and a reference list with hanging indent.
- `"decimal_mark": ","` in `bar_chart.py` and `chart.py`, so charts in Vietnamese and other decimal-comma reports match the text.
- A fictional sample research report in Vietnamese: `docs/sample-research-report.pdf`.

### Fixed

- `chart.py` stacked bars: when every bar has the same colour (Likert items of one group), the legend now shows that colour's shades instead of greys, and value labels switch to dark text on light shades so they stay readable.

## [1.1.2] - 2026-12-04

### Fixed

- Vietnamese reports: headings, labels and charts used Poppins, which has no Vietnamese tone marks, so letters such as ự, ế and ỗ fell back to another font and looked out of place. With `<html lang="vi">` the template now switches the sans font to Be Vietnam Pro, charts included. `SKILL.md` step 4 says to set `lang`.

## [1.1.1] - 2026-12-04

### Changed

- Transcripts now use one card per turn: plain small speaker labels, an accent border for the system being evaluated, tool calls and payloads in their own cards, `<mark>` highlights and a `.t-note` line under the box. The old all-caps labels and green Courier code are gone; code and JSON are grey monospace.
- `references/structure-and-voice.md`: rules for transcript cards, and data or flow boxes are labelled `[Figure]`, never `[Table]`.
- The sample report's transcript uses the new style.

## [1.1.0] - 2026-12-04

### Added

- `scripts/chart.py`: paired bars for two conditions (solid and hatched or light), diverging bars with signed labels, overlapping and stacked bars, sorted horizontal bars with an optional subset overlay, and line charts with log axes, point labels, error bars or shaded bands. Every type can add a dashed reference line, and bars can mark a truncated axis.
- `references/charts.md`: which chart type fits which data shape, and the style rules all charts follow.
- A gallery of the new chart types in the README.

### Changed

- `SKILL.md` step 5 picks the chart type from `references/charts.md` before drawing.

## [1.0.1] - 2026-12-04

### Security

- `scripts/build_pdf.py` keeps Chrome's sandbox on. It adds `--no-sandbox` only when it runs as root, inside a container (Docker, Podman), or with `CHROME_NO_SANDBOX=1`. If the sandbox fails to start elsewhere, the error message suggests that variable. v1.0.0 always passed `--no-sandbox`.

### Added

- Contributing guide, Code of Conduct (Contributor Covenant 2.1) and security policy.
- Issue forms for bugs and feature requests, and a pull request template.
- Badges in the README.

## [1.0.0] - 2026-12-04

### Added

- `SKILL.md`: an 8-step workflow for Claude (gather, outline, build, write, chart, render, check, report), with conflict rules, a short-report variant and a Word/Google Docs variant.
- `references/structure-and-voice.md`: report skeleton, executive-summary pattern, numbering and caption rules, voice guidelines and a final checklist.
- `assets/template.html`: the stylesheet and one example of each component, in English.
- `scripts/build_pdf.py`: HTML to PDF through headless Chrome, with a two-pass table of contents.
- `scripts/bar_chart.py`: JSON to SVG small-multiple bar charts with error bars.
- README with install steps, usage, preview images and a fictional 14-page sample report (`docs/sample-report.pdf`).
- MIT license.

[Unreleased]: https://github.com/sandevastated/system-card-report/compare/v1.2.0...HEAD
[1.2.0]: https://github.com/sandevastated/system-card-report/compare/v1.1.2...v1.2.0
[1.1.2]: https://github.com/sandevastated/system-card-report/compare/v1.1.1...v1.1.2
[1.1.1]: https://github.com/sandevastated/system-card-report/compare/v1.1.0...v1.1.1
[1.1.0]: https://github.com/sandevastated/system-card-report/compare/v1.0.1...v1.1.0
[1.0.1]: https://github.com/sandevastated/system-card-report/compare/v1.0.0...v1.0.1
[1.0.0]: https://github.com/sandevastated/system-card-report/releases/tag/v1.0.0
