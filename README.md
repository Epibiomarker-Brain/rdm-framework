## EpiBiomarker-Brain: Research Data Management Framework

This repository provides publicly shareable specifications, tools, and examples supporting research data management for multimodal and multiscale epilepsy studies conducted at Kuopio University Hospital and the University of Eastern Finland.

The framework addresses source-data preservation, clinical-to-tissue provenance, modality-specific data organization, metadata harmonization, repository validation, and computational reproducibility across distributed research environments.

Participant-level datasets, protected linkage records, and institution-specific security configurations are not included. Access to research data is governed separately through the responsible institutions.

## Associated publications

This repository accompanies:

- Torkamani-Azar, Mastaneh, et al. **Research data management for multimodal and multiscale focal epilepsies: From clinical acquisition to reproducible analysis pipelines.** bioRxiv (2026). [Preprint (v1)](https://www.biorxiv.org/content/10.64898/2026.12.22.775984v1). https://doi.org/10.64898/2026.12.22.775984

The publication describes the design, implementation, and evaluation of the RDM framework for multimodal and multiscale epilepsy research across Kuopio University Hospital and the University of Eastern Finland.

- Kyyriäinen, Jenni, et al. **Multimodal approach to characterize surgically removed epileptogenic zone from patients with focal drug‐resistant epilepsy: From operating room to wet lab.** Epilepsia Open 11.1 (2026): 347-362. [https://doi.org/10.1002/epi4.70174](https://doi.org/10.1002/epi4.70174). 

## Repository contents 

| Resource | Version | Description |
|---|---|---|
| [Public Data Organization Plan](documentation/) | v1.1 | Data architecture, naming conventions, metadata requirements, and provenance specifications |
| [Analysis-oriented harmonization schema (AHS)](schemas/) | v1.0 | Machine-readable schema defining 42 harmonized analytical variables |
| [Computational notebooks](notebooks/) | See individual files | Reusable workflows, synthetic examples, and environment setup instructions |

The Public Data Organization Plan provides a reusable technical specification of the research data management framework developed at Kuopio University Hospital (KUH) and the University of Eastern Finland (UEF) since 2022 and continued within EpiBiomarker-Brain.

These specifications are intended for reuse and adaptation in multimodal and multiscale biomedical research, covering 
- Repository architecture, data layers, and naming conventions.
- Clinical, imaging, specimen, and cross-modal provenance.
- Modality-specific organization, including manual lesion annotations, electrophysiology, histology, and multiomics.
- Semantic interoperability through the Operational Project Dictionary (OPD) and Analysis-oriented Harmonization Schema (AHS).
- Metadata requirements, quality control, computational reproducibility, and disclosure safeguards.

## How to cite

If you use or adapt this framework, its documentation, schema, or computational workflows, please cite the associated [preprint](https://www.biorxiv.org/content/10.64898/2026.12.22.775984v1).

For machine-readable citation metadata, see [CITATION.cff](CITATION.cff). 

When reusing individual resources, please also identify their
specific version and, where applicable, the repository release or commit.

## Licensing and reuse 
The EpiBiomarker-Brain RDM framework supports open science, methodological reuse, and reproducible research through the following licensing arrangements:

- Software, scripts, and computational workflows: licensed under the [MIT License](https://github.com/Epibiomarker-Brain/rdm-framework/blob/main/LICENSE).
- Public Data Organization Plan (DOP), Analysis-oriented Harmonization Schema (AHS), and accompanying documentation, metadata specifications, and synthetic examples: licensed under the [Creative Commons Attribution 4.0 International License (CC BY 4.0)](https://github.com/Epibiomarker-Brain/rdm-framework/blob/main/LICENSE-CC-BY-4.0).

These licenses permit reuse, adaptation, and redistribution under their respective terms. Users are encouraged to cite the corresponding versioned resources and associated publications.

Participant-level research data, controlled linkage records, internal governance documents, and third-party materials are not covered by these licenses and remain subject to applicable ethical, legal, institutional, and contractual requirements.

## Support 

Questions and comments can be forwarded to 

Prof. Jussi Tohka, Dr. Mastaneh Torkamani-Azar, 

Biomedical Image Analysis research group, A.I. Virtanen Institute for Molecular Sciences, University of Eastern Finland, Kuopio, Finland. 

E-mails: mastaneh[dot]torkamani[at]uef[dot]fi and jussi[dot]tohka[at]uef[dot]fi 

## Data Sharing Statement 

Access to eligible controlled data may be requested through the corresponding authors and must specify the research purpose, requested data modalities and variables, analysis plan, requesting institution, relevant ethical and data-protection approvals, and requested access period. Requests are assessed under the applicable University of Eastern Finland and Kuopio University Hospital governance, participant-consent, data-protection, and institutional requirements. Access is not automatic. Where access is approved, the permitted data, processing environment, and duration of access are defined by the applicable approval and data-use or data-transfer agreement.
