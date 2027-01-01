<p align="center">
  <a href="https://aacf.adriansaxton.com">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="assets/aacf-logo-dark.png">
      <img src="assets/aacf-logo.png" alt="AACF: AI Adoption Controls Framework" width="420">
    </picture>
  </a>
</p>

<p align="center">
  <strong>Controls, levels and cross-references for organisations adopting AI</strong><br>
  <a href="https://aacf.adriansaxton.com">Website</a> · <a href="https://aacf.adriansaxton.com/assess/">Self-assessment</a> ·
  <a href="https://aacf.adriansaxton.com/downloads/">Downloads</a> · <a href="ROADMAP.md">Roadmap</a> · <a href="CHANGELOG.md">Changelog</a><br>
  <a href="https://doi.org/10.5281/zenodo.24171718"><img src="https://zenodo.org/badge/DOI/10.5281/zenodo.24171718.svg" alt="DOI 10.5281/zenodo.24171718"></a>
</p>

# AI Adoption Controls Framework (AACF)

What an organisation needs in place to adopt AI well, who owns it, how far along it is, and how that lines up with
the standards it answers to.

This repository holds the framework itself: the source of every control, criterion and cross-reference. To browse it,
take the self-assessment or download the matrix, workbook and reference guide, use the website:
https://aacf.adriansaxton.com

## What is in it

- **93 controls in 11 domains**, each with an objective, five level descriptors (Level 3 is the foundation every
  organisation should have), numbered Level 3 criteria, assessment questions, expected evidence, an accountable
  owner, dependencies and guidance on reaching Level 3.
- **Six overlays** for criteria that apply only to some organisations: public body, provides AI to others, regulated
  or high-impact use, generative AI, agentic AI, builds or tunes its own models.
- **An assessor rulebook**, a statement of intended use and claims, and a register of what the framework does not
  cover (`framework/rulebook.md`, `framework/intended-use.md`, `framework/residual-gaps.md`).
- **Cross-references** to these sources (coverage of mapped items, not a compliance finding):
  - ISO/IEC 42001
  - NIST AI RMF 1.0
  - NIST AI 600-1
  - EU AI Act
  - CSA AI Controls Matrix (AICM) v1.1.1
  - GDS AI Playbook
  - Algorithmic Transparency Recording Standard
  - AI Cyber Security Code of Practice
  - JSP 936 Part 1
  - MITRE AI Maturity Model
  - UNESCO AI Maturity Framework
  - UK Data and AI Ethics Framework
  - OWASP Top 10 for LLM Applications 2026
  - OWASP Top 10 for Agentic Applications 2026
- **A JSON Schema** (`data/aacf.schema.json`) for `data/aacf.json`. The file's shape has its own version,
  `meta.schema_version`, separate from the framework version: tools can check it before reading.
- **An OSCAL catalog** (`data/aacf-oscal-catalog.json`, NIST OSCAL 1.2.3) for compliance tools that read OSCAL: each
  domain is a group, each control carries its Level 3 criteria as statement items, and cross-references are properties.
- **An MCP server** at `https://aacf.adriansaxton.com/mcp` (read-only, no sign-in) so AI assistants can query the
  controls and cross-references directly: [how to connect](https://aacf.adriansaxton.com/connect/), code in
  [adriansaxton/aacf-mcp](https://github.com/adriansaxton/aacf-mcp).
- **A worked example** of a completed assessment (`examples/westmere/`, a fictional organisation).

## Repository layout

| Path | What |
|---|---|
| `framework/` | The source of truth: `meta.yaml`, `domains/*.yaml`, `mappings/*.yaml`, rulebook, intended use |
| `data/` | Every control in plain machine-readable form: `aacf.json` (its shape described by `aacf.schema.json`), `aacf-controls.csv`, and `aacf-oscal-catalog.json` (NIST OSCAL catalog format) |
| `examples/westmere/` | Worked example (fictional organisation) |
| `_build/validate.py` | Checks the YAML against the framework's rules |

## Checking a change

```
pip install -r requirements.txt
python3 _build/validate.py
```

Edit the YAML in `framework/`. The validator checks IDs, required fields, levels, dependencies, cross-reference
formats and writing style, and must pass before a change is accepted.

## Using it

A result is a framework assessment, not certification or a legal compliance opinion. See
`framework/intended-use.md`.

## Common questions

**Does it assess a whole organisation or a single AI system?**

The organisation, or a defined part of it such as a division or a group of services. Many criteria apply to each use of AI, so an assessor checks that the practice is applied across the uses in scope, sampling where there are many. It is not a test of one AI system. [How an assessment works](https://aacf.adriansaxton.com/method/).

**Does every organisation have to meet every control?**

No. Six overlays switch on criteria that apply only to some organisations, such as public bodies or users of agentic AI, and a conditional criterion counts only when its overlay applies. Each control has its own target, normally Level 3; a lower target needs a recorded reason, an approver and a review date. Inside the organisation, GOV-03 makes approval routes proportionate to risk, using the risk tiers it sets under RSK-01 and RSK-02. [See the overlays](https://aacf.adriansaxton.com/overlays/).

**How does it tell a control that exists from one that works?**

Through the levels. Level 3 means the practice is documented, owned and applied across the organisation. Level 4 means it is measured, assured and reported, and exceptions are caught. Live AI is monitored (MON-02) and measured against baselines (MON-01), and assurance reviews also run after material change (MON-05). [How the levels and scoring work](https://aacf.adriansaxton.com/method/).

**Does it cover agentic AI and AI bought from suppliers?**

Yes. The agentic AI overlay adds five criteria (GOV-06.6, RSK-07.4, SEC-02.6, SEC-06.6, MON-02.8): a record of what each agent can act on, a person's approval for consequential actions, threat modelling and testing before release, and a log of every action with a way to stop each agent at once. RSK-09 covers due diligence on AI in bought products, including supplier updates that add AI to products already in use. Deeper agentic criteria are on the roadmap. [See the roadmap](https://aacf.adriansaxton.com/roadmap/).

**How does it handle AI safety?**

As something managed across the life of each use of AI, not as a separate domain. Before go-live, impact assessments cover safety (RSK-03), testing works to agreed acceptance criteria and operating limits and, for generative AI, covers harmful output (TEC-06), and human oversight is tested and has the authority to stop a use (RSK-07). Where AI could contribute to physical harm, a hazard analysis feeds the safety case (GOV-07). In live use, monitoring covers misuse and unexpected behaviour (MON-02), and serious incidents have a defined point to suspend the use (MON-09). Safety testing in live use and the safety of models an organisation builds itself are on the roadmap. [See where safety is managed](https://aacf.adriansaxton.com/safety/).

**Can I use it from an AI assistant?**

Yes. A free, read-only MCP server lets any assistant that supports the Model Context Protocol, such as Claude, look up controls, criteria and cross-references, and run a self-assessment in conversation. It needs no sign-in, stores nothing, and your assessment answers are never sent to it. [Connect an AI assistant](https://aacf.adriansaxton.com/connect/).

**Has it been independently reviewed?**

A review is under way: a qualified reviewer is sampling the high-impact cross-references. When it is complete, what was reviewed, how and by whom will be published here and in the repository. [See the roadmap](https://aacf.adriansaxton.com/roadmap/).

## Feedback and contributions

Ideas and questions: [Discussions](https://github.com/adriansaxton/AACF/discussions). Something wrong, unclear or missing, or a
cross-reference that is over-claimed: [issues](https://github.com/adriansaxton/AACF/issues). See CONTRIBUTING.md.

## Citing

Use GitHub's "Cite this repository" button (from CITATION.cff), or cite the DOI
[10.5281/zenodo.24171718](https://doi.org/10.5281/zenodo.24171718), which always points to the latest version. Each version also has its own DOI on
Zenodo.

## Licence

The framework (all content in this repository except `_build/validate.py`) is copyright 2026-2027
Adrian Saxton and licensed under the **Creative Commons Attribution-ShareAlike 4.0 International** licence
(CC BY-SA 4.0): full legal code in [LICENSE](LICENSE), summary at https://creativecommons.org/licenses/by-sa/4.0/.
You may share and adapt it for any purpose, including commercially, provided you give appropriate credit, indicate if
changes were made, and distribute your contributions under the same licence. The validator is MIT
([LICENSE-CODE](LICENSE-CODE)). The AACF name, logo and website design are not covered by these licences; see
NOTICE.md.

Suggested credit: "AI Adoption Controls Framework (AACF) v1.3.1 by Adrian Saxton, https://github.com/adriansaxton/AACF, licensed under
CC BY-SA 4.0."

Version 1.3.1. Copyright 2026-2027 Adrian Saxton.
