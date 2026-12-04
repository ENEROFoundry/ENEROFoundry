---
name: New Ontology Candidate
about: Propose an ontology for inclusion in the ENERO Foundry
title: "Evaluate <the ontology> as ENERO Foundry ontology candidate"
labels: ["status: active 🚧", "part: community 🌍", "other: help wanted 🙋"]
assignees: ""
---

## Ontology Overview

**Ontology Name:** 
**Abbreviation:** 
**Homepage:** 
**Primary Repository:** 
**Main Contact / Maintainer:** 

## Scope and Purpose

Provide a concise abstract describing the ontology’s purpose, domain coverage, 
and intended users. Highlight how it is related to the energy domain.

## Additional Information (Optional)

**Licence:** 
**Current Version / Release:** 
**Governance Model:** 
**Related Ontologies or Dependencies:** 
**Existing Users or Implementations:** 

## Legend

| Symbol | Status                         | Criterion                                                                                            |
|--------|--------------------------------|------------------------------------------------------------------------------------------------------|
| 🟢     | Compliant                      | All MUST requirements met, SHOULD requirements largely met                                           |
| 🟡     | Compliant with recommendations | All MUST requirements met, relevant SHOULD requirements not met                                      |
| 🟠     | Non-compliant, fixable         | At least one MUST requirement not met. Fixable without a breaking change                             |
| 🔴     | Non-compliant                  | At least one MUST requirement not met. Fixable only with a breaking change or a fundamental decision |
| ⚫      | Not applicable / cannot assess |                                                                                                      |

**Breaking change:** a change that alters IRIs, removes terms without deprecation, restructures the class hierarchy in a way that affects reusing ontologies, or requires consent of third parties (e.g. relicensing). Adding annotations, files, documentation or release artefacts is not a breaking change.

**Multiple findings:** if a principle has several findings, the most severe one determines its status.

## Principle Checklist

- [ ] ⚫ **P1 [Openness](https://enerofoundry.github.io/ENEROFoundry/principles/1_open/)**
  **Licence:** [e.g. CC0-1.0, CC-BY-4.0, MIT]
  [URL to licence file]
  **Licence annotation property:**
  [URL to line in source file]

- [ ] ⚫ **P2 [Common Format](https://enerofoundry.github.io/ENEROFoundry/principles/2_format/)**
  [Serialisation format(s) available, e.g. OWL/Manchester, Turtle, RDF/XML, JSON-LD]
  [URL to ontology file or release]

- [ ] ⚫ **P3 [Release and Versioning](https://enerofoundry.github.io/ENEROFoundry/principles/3_release_versioning/)**
  [owl:versionInfo present: yes / no]
  [owl:versionIRI present: yes / no]
  [Changelog / release notes URL]
  [URL to releases]

- [ ] ⚫ **P4 [Documentation](https://enerofoundry.github.io/ENEROFoundry/principles/4_documentation/)**
  [Documentation available: README / Wiki / published docs / CONTRIBUTING / CITATION]
  [URL]

- [ ] ⚫ **P5 [Collaboration and Responsiveness](https://enerofoundry.github.io/ENEROFoundry/principles/5_collaboration/)**
  [Open contribution model: yes / no]
  [Community channels: GitHub Issues, Discussions, mailing list, meetings]
  [CONTRIBUTING.md / CODE_OF_CONDUCT.md present: yes / no]
  [URL]

- [ ] ⚫ **P6 [Scope](https://enerofoundry.github.io/ENEROFoundry/principles/6_scope/)**
  [Scope statement location: README / documentation / ontology annotation]
  [URL]

- [ ] ⚫ **P7 [Foundational Ontology](https://enerofoundry.github.io/ENEROFoundry/principles/7_foundation/)**
  [BFO used: yes / no / partial]
  [Evidence: import statement, wiki, README]
  [URL]

- [ ] ⚫ **P8 [Identifier and Naming Conventions](https://enerofoundry.github.io/ENEROFoundry/principles/8_naming/)**
  [IRI pattern, e.g. numeric ID, camelCase label-based]
  [URL to naming convention documentation]

- [ ] ⚫ **P9 [Textual Definitions](https://enerofoundry.github.io/ENEROFoundry/principles/9_definitions/)**
  [Annotation property used, e.g. IAO:0000115 or rdfs:comment]
  [Coverage: all classes / all properties / classes only]
  [URL to tests or source]

- [ ] ⚫ **P10 [Usage of AI](https://enerofoundry.github.io/ENEROFoundry/principles/10_ai_usage/)**
  [AI usage disclosed: yes / no / not applicable]
  [Location of disclosure if yes]

## Workflow checklist

- [ ] I am aware of the workflow in [CONTRIBUTING.md](https://github.com/ENEROFoundry/ENEROFoundry/blob/production/CONTRIBUTING.md)
- [ ] I am aware of ENERO Foundry [principles](https://enerofoundry.github.io/ENEROFoundry/principles/)

