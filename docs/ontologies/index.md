---
hide:
  - navigation
  - footer
  - toc
---

# Ontologies

The ENERO Foundry Assembly evaluate energy-related ontologies for compliance with the [ENERO Principles](../principles/index.md).<br>
Each evaluation reviews an ontology against the principles and records whether each one is
fully met, partially met, not yet implemented, or not yet evaluated.

## Evaluation status legend

| Symbol | Status                         | Criterion                                                                                            |
|--------|--------------------------------|------------------------------------------------------------------------------------------------------|
| 🟢     | Compliant                      | All MUST requirements met, SHOULD requirements largely met                                           |
| 🟡     | Compliant with recommendations | All MUST requirements met, relevant SHOULD requirements not met                                      |
| 🟠     | Non-compliant, fixable         | At least one MUST requirement not met. Fixable without a breaking change                             |
| 🔴     | Non-compliant                  | At least one MUST requirement not met. Fixable only with a breaking change or a fundamental decision |
| ⚫      | Not applicable / cannot assess |                                                                                                      |

**Breaking change:** a change that alters IRIs, removes terms without deprecation, restructures the class hierarchy in a way that affects reusing ontologies, or requires consent of third parties (e.g. relicensing). Adding annotations, files, documentation or release artefacts is not a breaking change.

**Multiple findings:** if a principle has several findings, the most severe one determines its status.


## Results Overview

| Ontology                                             | [P1](../principles/1_open.md) | [P2](../principles/2_format.md) | [P3](../principles/3_release_versioning.md) | [P4](../principles/4_documentation.md) | [P5](../principles/5_collaboration.md) | [P6](../principles/6_scope.md) | [P7](../principles/7_foundation.md) | [P8](../principles/8_naming.md) | [P9](../principles/9_definitions.md) | [P10](../principles/10_ai_usage.md) |
|------------------------------------------------------|:-----------------------------:|:-------------------------------:|:-------------------------------------------:|:--------------------------------------:|:--------------------------------------:|:------------------------------:|:-----------------------------------:|:-------------------------------:|:------------------------------------:|:-----------------------------------:|
| [Open Energy Ontology (OEO)](oeo.md)                 |              🟢               |               🟢                |                     🟢                      |                   🟢                   |                   🟢                   |               🟡               |                 🟢                  |               🟢                |                  🟢                  |                  ⚫                  |
| [Climate and Energy Policy Ontology (CEPO)](cepo.md) |              🟢               |               🟢                |                     🟢                      |                   🟡                   |                   🟢                   |               🟢               |                 🟢                  |               🟢                |                  🟢                  |                  ⚫                  |

## Looking for specific ontologies?

Explore the [NFDI4Energy Collection](https://terminology.tib.eu/ts/ontologies?collection=NFDI4Energy)
in the [TIB Terminology Service](https://terminology.tib.eu).<br>
The collection is open for contributions. <br>

## Suggest an ontology for evaluation

Would you like to see an energy-related ontology assessed against the ENERO Principles? <br>
Start a thread in our [GitHub Discussions](https://github.com/ENEROFoundry/ENEROFoundry/discussions/)
or open an issue in the [ENERO Foundry repository](https://github.com/ENEROFoundry/ENEROFoundry/issues/new?template=issue_template_ontology_candidate.md).
