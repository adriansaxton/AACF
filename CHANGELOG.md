# Changelog

Changes to the framework: controls, criteria, overlays, levels, mappings and the method documents. Versions follow
MAJOR.MINOR.PATCH as set out in CONTRIBUTING.md.

From 12 November 2026 the website at https://aacf.adriansaxton.com is released separately and does not change the
framework version. Versions 1.0.1, 1.1.1, 1.1.2 and 1.1.3 below changed only the website and repository; they are
kept as published.

## 1.3.1 (2027-01-01)

Attribution only; no change to controls, criteria or cross-references.

- **Source terms in every file:** the Cloud Security Alliance's notice for the AI Controls Matrix (AICM) v1.1.1 now
  appears wherever its items are listed. In `data/aacf-oscal-catalog.json` it is on the AICM source in back-matter,
  and the worked example's report carries it too. On the website it is also in the reference guide, the controls
  matrix, both assessment workbooks, the control pages and the self-assessment results. In 1.3.0 it was only in
  `data/aacf.json`, NOTICE.md and on the website's AICM page.
- The OSCAL catalog's remarks now say that cross-referenced publications keep their own copyright and terms.

## 1.3.0 (2026-12-07)

New cross-reference; no change to controls or criteria.

- **CSA AI Controls Matrix (AICM) v1.1.1** cross-referenced by control ID (247 controls in 18 domains): 66 met
  directly by a control at Level 3, 80 in part, and 101 deliberately out of scope, where the AICM's security
  and infrastructure detail sits below this framework's security domain, which is a bridge to specialist security
  control sets. Every item carries a confidence rating.
- Published with the Cloud Security Alliance's agreement, by control ID only. The short descriptions are the
  author's own and no AICM text is reproduced. This is the author's mapping, not a CSA mapping, and it has not been
  reviewed or endorsed by CSA. The AICM remains under CSA's copyright terms and is not covered by this framework's
  licence; obtain it from the CSA.
- **Data shape 1.1.0:** each source in `meta.sources` may now carry a `notice` with its attribution and terms (a new
  optional field, so a minor schema change).

## 1.2.1 (2026-11-15)

Data files only; no change to controls, criteria or cross-references.

- **A versioned data shape:** `data/aacf.json` now carries `meta.schema_version` (1.0.0), which versions the file's
  shape separately from the framework. A new field is a minor schema change; renaming or removing a field is a major
  one. Tools that read the file can check the major version before reading.
- **JSON Schema:** `data/aacf.schema.json` describes every field of `data/aacf.json`, and every release is checked
  against it. It is also on the website's Downloads page.
- **More of the vocabulary in the JSON:** `meta` now includes the overlays, lifecycle stages, applicability layers,
  statuses and the cross-referenced sources (with how each mapping was made and checked), so the file can be used
  without the YAML source.
- **Change control** in CONTRIBUTING.md now says how the data shape is versioned, and that a release changing only
  the data files' shape is a PATCH.

## 1.2.0 (2026-11-13)

New cross-references and a new data format; no change to controls or criteria.

- **OWASP Top 10 for LLM Applications 2026** cross-referenced by risk (LLM01:2026 to LLM10:2026): six risks met
  directly at Level 3 and four in part. Where only the security baseline (SEC-01) would address a risk, it is marked
  in part and the note says so.
- **OWASP Top 10 for Agentic Applications 2026** cross-referenced by risk (ASI01 to ASI10): five met directly and five
  in part. The partial items set the scope for further agentic criteria (roadmap item 7); what the framework does not
  cover (theme A1) is updated to match.
- **OSCAL catalog:** `data/aacf-oscal-catalog.json`, the controls in NIST OSCAL 1.2.3 catalog format for compliance
  tools that read OSCAL. Domains are groups, Level 3 criteria are statement items, and cross-references are
  properties in the AACF namespace (OSCAL's mapping model needs both sides published as OSCAL catalogs, which the
  cross-referenced standards are not). Checked against the official OSCAL catalog schema.

## 1.1.3 (2026-11-11)

Website and repository only; no change to controls, criteria or mappings.

- **Public roadmap:** a new Roadmap page on the website and ROADMAP.md in the repository (Now, Next, Later), each
  item linked to its GitHub issue, with a live board at https://github.com/orgs/adriansaxton/projects/1.
- **Feedback routes:** ideas and questions in GitHub Discussions; specific problems as issues. The About page, the
  README and CONTRIBUTING say where each goes, and the site footer links to the roadmap.

## 1.1.2 (2026-11-10)

Presentation only; no change to controls, criteria or mappings.

- The logo's rising steps now mark every page title on the website, replacing the red bar.
- The downloads carry the logo: the workbooks' cover sheets, and the reference guide's cover and page headers.
- The repository README opens with the logo (light and dark versions).

## 1.1.1 (2026-11-10)

Website only; no change to controls, criteria or mappings.

- New logo: six steps rising from Level 0 to Level 5 in the scoring colours, beside AACF. Also used as the site icon.

## 1.1.0 (2026-11-10)

Minor release: three new Level 3 criteria, so Level 3 asks for more on three controls (443 criteria in all).

- **New criteria.** MON-04.4: people affected by an AI incident that is not serious are told what happened.
  OPM-10.6: research and evaluation plans manage risks to researchers' safety as well as participants'. GOV-10.4
  (generative AI): review before release checks for reproduced protected work and copied likeness or voice.
- **Choose the standards you answer to.** The self-assessment, the workbook (Profile and a new Standards sheet) and
  the report show, for each standard you select, which mapped items have their foundation in place: every control
  mapped directly to the item at Level 3 or above. This is readiness, not compliance. All standards are selected by
  default.
- **Mapping provenance.** Each cross-reference file records who mapped it, who reviewed it and when it was checked,
  and every item carries a confidence rating (high, medium or low) with a reason below high. Shown on each standard's
  page, in the matrix and in the CSV and JSON.
- **Mappings re-checked** against the controls split out in 1.0.0 (GOV-10, MON-09, OPM-10, SEC-06) and the five
  agentic criteria. Some items gained supporting controls; some direct ratings were lowered to partial where the
  control's wording is general (for example EU AI Act Art 25 and Art 26(12), four ATRS scope items); three JSP 936
  defence-specific items are now marked out of scope.
- The Standards page no longer claims every item is covered when some are not; hover an out-of-scope count for the
  reason.
- **What this framework does not cover:** a new page and reference-guide section listing residual gaps and emerging
  risks (agentic AI beyond the first criteria, intellectual property, live red-teaming, effects on jobs and others)
  and what is left to other frameworks by design.
- **Downloads:** the reference guide is now a PDF with a cover and contents; the workbooks have a consistent house
  style; the controls matrix opens with All controls and a new All criteria sheet for filtering.
- Overlays page laid out three by two; the Method page has a contents list.

## 1.0.1 (2026-11-09)

Website only; no change to controls, criteria or mappings.

- Links to the GitHub repository from every page footer, the home page and the downloads page.
- "our coverage" links on the home page renamed "AACF Coverage".

## 1.0.0 (2026-11-09)

First public release.

- 93 controls in 11 domains, each with numbered Level 3 criteria (440 in total) tagged core or by overlay.
- Six overlays: public body, provides AI to others, regulated or high-impact use, generative AI, agentic AI, builds or
  tunes its own models.
- Assessor rulebook and intended-use statement; Level 0 means confirmed absence; results reported against the
  Level 3 foundation and against agreed targets separately.
- Cross-references to eleven sources (CSA AICM held back pending permission).
- Assessment workbook, report generator, website with self-assessment, and a fictional worked example.
- Revised after an independent review of draft 0.1.0.
