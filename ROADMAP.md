# Roadmap

Updated 2026-12-07. Also on the website: https://aacf.adriansaxton.com/roadmap/

What is planned for the AI Adoption Controls Framework. Each item has an issue for discussion; ideas for new items are welcome in [Discussions](https://github.com/adriansaxton/AACF/discussions/categories/ideas).

Progress on GitHub, by milestone: https://github.com/adriansaxton/AACF/milestones

## Now

- **Independent review of the mappings** ([#1](https://github.com/adriansaxton/AACF/issues/1)). A qualified reviewer is sampling the high-impact cross-references to check the controls and strengths assigned. Findings will be folded into a release, with the mapping files' reviewer and date updated. The site and the README will then say what was reviewed, how, and by whom. *In progress.*

- **AACF MCP server** ([#2](https://github.com/adriansaxton/AACF/issues/2)). A public, read-only MCP server at https://aacf.adriansaxton.com/mcp, so any AI assistant that supports MCP can look up controls, criteria and cross-references directly, for example "which controls cover ISO/IEC 42001 clause 6.1.2". It serves the published release data, needs no sign-in and stores nothing. How to connect: https://aacf.adriansaxton.com/connect/ *Done.*

- **Cross-reference: OWASP Top 10 for LLM Applications** ([#3](https://github.com/adriansaxton/AACF/issues/3)). Map the OWASP Top 10 for LLM Applications to the security and technology controls, by risk ID, as a source for the detail the framework leaves to specialist security frameworks. *Done, target 1.2.*

- **Cross-reference: OWASP Top 10 for Agentic Applications** ([#4](https://github.com/adriansaxton/AACF/issues/4)). Map the OWASP Top 10 for Agentic Applications to the agentic AI overlay criteria and the security controls, giving the agentic criteria a dedicated security source. *Done, target 1.2.*

- **Cross-reference: CSA AI Controls Matrix** ([#6](https://github.com/adriansaxton/AACF/issues/6)). A cross-reference to the CSA AI Controls Matrix v1.1.1 by control ID, published with the Cloud Security Alliance's agreement. It shows where the framework's controls meet the AICM and which security detail it leaves to the AICM. *Done, target 1.3.*

- **OSCAL export** ([#14](https://github.com/adriansaxton/AACF/issues/14)). Publish the controls and criteria in OSCAL, NIST's open format for control catalogues, alongside the JSON and CSV, so compliance tools that read OSCAL can import the framework without custom work. *Done, target 1.2.*

## Next

- **Lite version** ([#5](https://github.com/adriansaxton/AACF/issues/5)). A short baseline of about twenty foundation controls with a quick self-assessment and a simple result, as a front door to the full framework. It starts with a few plain questions about the organisation, so nobody needs to know the framework's terms to begin, and the result shows who owns each gap. It will include a guide for small teams showing how the eight owner roles combine when two or three people share them. *Planned.*

- **An easier way into the self-assessment** ([#19](https://github.com/adriansaxton/AACF/issues/19)). Two ways to start the self-assessment. A guided route asks a few plain questions about the organisation and works out which parts of the framework apply. A direct route is for people who already know their setup and want to go straight to the questions. The choice of standards moves to an optional later step, and both routes will be tried with business leaders before release. *Planned.*

- **Meeting criteria through supplier assurance** ([#16](https://github.com/adriansaxton/AACF/issues/16)). For AI obtained from suppliers, show which criteria can be met with supplier evidence, contract terms or independent evaluations, and which always need the organisation's own practice. *Planned.*

## Later

- **Agentic AI: identity, delegation and limits** ([#7](https://github.com/adriansaxton/AACF/issues/7)). Further agentic criteria on the identity and credentials an agent holds, least privilege for the tools it can use, running agents in a contained environment, undoing an agent's actions, agents acting for other agents, recording in the AI inventory which agents rely on each other's output, and spending and resource limits. Theme A1 in what the framework does not cover. *Planned.*

- **Intellectual property beyond contracts** ([#8](https://github.com/adriansaxton/AACF/issues/8)). Criteria on using content the organisation does not own when prompting or grounding AI, and on the licence terms of open models and datasets it adopts. Theme A2. *Planned.*

- **Red-teaming in live use** ([#9](https://github.com/adriansaxton/AACF/issues/9)). Adversarial testing repeated while a system is live and after model or supplier changes, covering harms beyond security. Theme A3. *Planned.*

- **Effects on jobs and work design** ([#10](https://github.com/adriansaxton/AACF/issues/10)). Assessing how a use of AI changes roles before it is deployed, and planning redeployment or reskilling. Theme A4. *Planned.*

- **Environmental sustainability targets** ([#11](https://github.com/adriansaxton/AACF/issues/11)). An organisation-level target for AI's energy, compute and water use, reported to leadership, and supplier disclosure of footprint. Theme A5. *Planned.*

- **People at higher risk of harm** ([#12](https://github.com/adriansaxton/AACF/issues/12)). Specific care where AI affects children or other people at higher risk of harm, such as stricter approval or a person in the loop by default. Theme A6. *Planned.*

- **Assessor consistency trial** ([#15](https://github.com/adriansaxton/AACF/issues/15)). Two assessors score the worked example separately and compare results. Where their scores differ, the rulebook and criteria wording are tightened so that different assessors reach the same result. *Planned.*

- **Cross-reference: UK AI adoption programme outputs** ([#17](https://github.com/adriansaxton/AACF/issues/17)). Cross-reference the guidance from the UK's AI adoption programme once it is published: the AI Adoption Framework and the data readiness playbook recommended in the AI Adoption Plan for the Digital and Technologies sector, and the outputs of the AI Assurance Stakeholder Consortium, including the information that AI assurance providers need from their clients. Waiting on publication. *Waiting.*

- **Safety of models the organisation builds, tunes or provides** ([#18](https://github.com/adriansaxton/AACF/issues/18)). Criteria for organisations that build or tune their own models, or provide models to others: safety evaluation before a model is released and again after it is tuned, safeguards against misuse of models offered to others, and a recorded decision on whether and how to release. Extends the builder and provider overlays. The safety of AI an organisation uses is already covered across the controls; see https://aacf.adriansaxton.com/safety/ *Planned.*
