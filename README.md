# ISO 37120 Ontology Module

The **ISO 37120 Ontology Module** is a domain-specific extension of the [Meta Mesh Ontology (MMO)](https://github.com/MetaMeshOntology/meta-mesh-ontology). It focuses on the semantic representation of urban indicators, sustainability metrics, and quality-of-life dimensions in alignment with the ISO 37120: Sustainable Cities and Communities — Indicators for City Services and Quality of Life. The module is based on the [Core Domain Framework (CDF)](https://github.com/MetaMeshOntology/core-domain-framework) and fully aligns with the architectural and ontological principles of the MMO system.

## 🔍 Purpose and Scope

This module provides ontologically grounded classes for the **semantic modeling of sustainability indicators and urban performance metrics as defined in ISO 37120**, including but not limited to:

- Core and supporting indicators for sustainable urban development
- Environmental, social, and economic performance dimensions
- Data sources, measurement methods, and reporting structures
- Cross-links between urban metrics, SDG targets, and policy frameworks

It supports **interoperable semantic modeling** across domains such as urban planning, governance, environmental monitoring, and data-driven sustainability assessment, enabling consistent integration of city-level data into semantic knowledge frameworks.

## 🧠 Ontological Structure

The module follows the architecture of the MMO:

MMO Core Classes -> Core Domain Framework (CDF) -> ISO 37120 Module Classes

All classes in this module:
- Are subclasses of appropriate CDF superdomain entities
- Follow the MMO class definition format based on the Two-Part Definition Rule
- Are annotated with rich metadata

Currently, the module provides the foundational ontology structure and includes five initial data points as proof of concept.
In future iterations, it will evolve toward a comprehensive integration of all relevant healing and recovery data points within the MMO framework.

## 🧪 Validation and FAIR Compliance

The ontology is:
- Syntax-validated with RDF validation tools
- Published in RDF/XML (OWL) format
- Released under a permissive Creative Commons license
- Designed for FAIR compliance

## 📖 Citation

If you use this ontology module in your work, please cite:

> Meta Mesh Ontology – ISO 37120 Module  
> Version 1.0.0 (2025-09-20)  
> MetaMeshOntology GitHub  
> [https://github.com/MetaMeshOntology/ISO37120-module](https://github.com/MetaMeshOntology/ISO37120-module)

For background on the MMO framework and evaluation, also cite:

Blitz R, Richter M, Kerber A, Leenings R, Thun S, Opel N.
Meta Mesh Ontology for Cross-Domain Mental Health Knowledge Integration:
Development and Evaluation Study.
JMIR Ment Health. 2026;13:e96311.
https://doi.org/10.2196/96311

For reproducibility, also identify the artifact release or Git commit used in your work.

## 🛠 Contributing

Contributions are welcome! Please open issues or submit pull requests via GitHub. All changes should conform to the naming conventions, definition rules, and modular structure of the MMO system.

## 📬 Contact

To get involved or reach out to the maintainers, join our [Slack Workspace](https://metameshontology.slack.com).  
You can directly join the ISO 37120 discussion channel here: [#ISO37120-module](https://metameshontology.slack.com/archives/C09NELBJVH9).  
Maintained by the [Meta Mesh Ontology Team](https://github.com/MetaMeshOntology).

---

## 📄 License

Shield: [![CC BY 4.0][cc-by-shield]][cc-by]  
This work is licensed under a  
[Creative Commons Attribution 4.0 International License][cc-by].  

[![CC BY 4.0][cc-by-image]][cc-by]

[cc-by]: http://creativecommons.org/licenses/by/4.0/  
[cc-by-image]: https://i.creativecommons.org/l/by/4.0/88x31.png  
[cc-by-shield]: https://img.shields.io/badge/License-CC%20BY%204.0-lightgrey.svg

