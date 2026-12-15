# GreenCatalyst AI

### AI-Assisted Materials Discovery for Sustainable Hydrogen Production

![Research Status](https://img.shields.io/badge/Research-Active-2E7D32)
![Software Status](https://img.shields.io/badge/Software-Planned-blue)
![Research Area](https://img.shields.io/badge/Focus-Clean%20Energy-00897B)
![AI Integration](https://img.shields.io/badge/Claude-Integration%20Proposed-D97757)
![Open Science](https://img.shields.io/badge/Open%20Science-Commitment-4CAF50)

**Electrocatalysis · Green Hydrogen · Materials Informatics · Scientific AI · Reproducible Research**

GreenCatalyst AI is a proposed research software initiative built around ongoing experimental work on transition-metal-based electrocatalysts for sustainable hydrogen production. The project aims to connect artificial intelligence with experimental materials chemistry, crystallographic analysis, synchrotron spectroscopy, electron microscopy, and electrochemical characterization.

Our long-term vision is to make the discovery and characterization of energy materials more systematic, interpretable, accessible, and reproducible. By combining experimentally grounded research with AI-assisted scientific workflows, we seek to investigate affordable alternatives to precious-metal-based catalysts and contribute to the development of low-carbon energy technologies.

> **Project status:** Experimental materials research is ongoing. The integrated AI software platform, Claude API workflows, public datasets, and evaluation framework described below are planned deliverables, not claims of released or validated software.

---

## Table of Contents

- [Background and Motivation](#background-and-motivation)
- [Research Objectives](#research-objectives)
- [Scientific Research Scope](#scientific-research-scope)
- [Proposed AI Architecture](#proposed-ai-architecture)
- [Why Claude?](#why-claude)
- [Environmental Impact](#environmental-impact)
- [Validation and Evaluation](#validation-and-evaluation)
- [Development Roadmap](#development-roadmap)
- [Planned Repository Structure](#planned-repository-structure)
- [Open Science and Responsible AI](#open-science-and-responsible-ai)
- [Research Support and Collaboration](#research-support-and-collaboration)
- [References](#references)

## Background and Motivation

Decarbonizing energy-intensive industrial processes requires technologies capable of replacing fossil-derived feedstocks and reducing dependence on carbon-intensive energy systems. Hydrogen produced through water electrolysis powered by low-emissions electricity represents one potential pathway, particularly in industrial applications where direct electrification is difficult.

A major challenge in water electrolysis is the oxygen evolution reaction (OER), a kinetically demanding anodic process that contributes to the energy requirements of the overall system. Although precious-metal-based materials can exhibit attractive catalytic properties, their cost and supply constraints motivate the investigation of transition-metal-based alternatives.

Developing such materials is not simply a matter of increasing catalytic activity. Practical catalysts must also demonstrate durability, structural stability under operating conditions, material availability, and compatibility with scalable electrochemical systems.

At the same time, materials discovery increasingly depends on heterogeneous experimental datasets. X-ray diffraction, electron microscopy, X-ray absorption spectroscopy, compositional measurements, and electrochemical testing each provide complementary but incomplete information. Integrating these results into a physically consistent scientific interpretation remains a time-consuming task.

GreenCatalyst AI is motivated by the intersection of these two challenges: developing more sustainable energy materials and improving the efficiency and reliability of scientific discovery.

## Research Objectives

The proposed initiative has five complementary objectives:

1. **Earth-abundant electrocatalysts:** Investigate nickel-, manganese-, and iron-based materials for alkaline water electrolysis, with an emphasis on reducing dependence on precious-metal catalysts.
2. **Structure–property relationships:** Examine how crystal structure, local coordination, compositional distribution, nanoscale morphology, and lattice distortion influence electrochemical behavior.
3. **AI-assisted scientific analysis:** Develop workflows that help researchers organize experimental evidence, generate testable hypotheses, and compare competing structural models.
4. **Reproducible computational tools:** Create documented, reusable analysis scripts and machine-readable records of data processing, model parameters, and scientific decisions.
5. **Resource-aware experimentation:** Explore whether AI-assisted prioritization can reduce unnecessary experiments, avoid repeated analysis, and improve the use of limited research resources.

## Scientific Research Scope

### 1. Transition-metal nanostructures

The initial experimental case study concerns multicomponent Ni–Mn–Fe nanoplates. These materials provide a research platform for examining relationships among composition, crystal structure, nanoscale geometry, and catalytic behavior.

Questions of interest include:

- How do changes in elemental composition influence phase formation and lattice parameters?
- How can competing crystallographic interpretations be distinguished using complementary experimental techniques?
- What relationships exist among local atomic coordination, compositional heterogeneity, and nanoscale strain?
- How do catalyst structures evolve during electrochemical operation?
- Which structural descriptors are most informative for evaluating catalytic performance and durability?

These questions represent ongoing research directions. Specific phase assignments, mechanistic conclusions, and performance claims will be released only after appropriate experimental validation and institutional approval.

### 2. Multimodal materials characterization

| Technique | Scientific purpose | Proposed AI-assisted task |
| --- | --- | --- |
| X-ray diffraction (XRD) | Crystal structure, lattice parameters, phase evolution | Candidate indexing, peak comparison, model consistency checks |
| Synchrotron XRD | High-resolution structural characterization | Comparison of closely spaced features and candidate diffraction patterns |
| TEM / HRTEM | Morphology and local crystal structure | Organization of image measurements and competing indexing hypotheses |
| FFT / GPA | Spatial frequencies and local strain | Reproducible analysis scripts, parameter logging, uncertainty reporting |
| XANES | Electronic and local chemical environments | Reference comparison and evidence tracking |
| EXAFS | Local coordination and interatomic distances | Fit configuration, model comparison, and parameter plausibility checks |
| EDS / APT | Elemental distribution and compositional heterogeneity | Structured comparison of spatial composition measurements |
| Electrochemistry | Activity, kinetics, and operational stability | Standardized processing and performance reporting |

The system is intended to complement established scientific analysis methods, not replace instrument-specific expertise or independently establish material structures.

### 3. Electrochemical energy conversion

The initial application is the oxygen evolution reaction in alkaline environments, with potential extension to anion exchange membrane water electrolysis (AEMWE).

Planned analysis modules will support consistent reporting of overpotential, current density, Tafel slopes, stability, and full-cell voltage where appropriate. Electrode loading, electrolyte conditions, temperature, resistance correction, and measurement protocols will be recorded so that comparisons remain scientifically meaningful.

## Proposed AI Architecture

The proposed system separates numerical computation, AI-assisted reasoning, and human scientific judgment.

```mermaid
flowchart TD
    A[Experimental measurements] --> B[Data ingestion and metadata]
    B --> C[Deterministic scientific analysis]
    C --> D[Structured evidence records]
    D --> E[Claude-assisted interpretation]
    F[Reference structures and literature] --> E
    E --> G[Competing hypotheses and uncertainty]
    G --> H[Researcher review]
    H --> I[Targeted validation experiments]
    I --> A
    H --> J[Approved reproducible research outputs]
```

### Scientific data and numerical analysis

Planned Python modules will ingest supported data formats, preserve source files, and produce standardized datasets. Numerical analysis will rely on established scientific software and explicit computational routines rather than unverified values generated by a language model.

Potential dependencies include NumPy, SciPy, pandas, matplotlib, pymatgen, ASE, xraylarch, and FEFF-based calculations where appropriate. These dependencies are proposed and will be selected and tested during development.

### Evidence representation

Each analysis record is intended to contain its source identifier, acquisition conditions, processing settings, computed results, uncertainty estimates where available, and known limitations. The aim is to preserve the distinction between direct measurements, model-dependent quantities, and scientific interpretations.

### AI-assisted reasoning

Claude would receive selected, authorized evidence records and reference information to help construct structured interpretations. The model would be asked to identify supporting and contradictory observations, propose alternative explanations, flag missing information, and suggest discriminating follow-up analyses.

### Human-in-the-loop validation

Researchers will review all substantive scientific conclusions. Hypotheses generated by AI will remain provisional until independently evaluated against experimental measurements and physically meaningful computational models.

## Why Claude?

The proposed use of Claude is central to the scientific workflow rather than a general-purpose writing or summarization feature. Multimodal materials research requires the integration of long technical documents, structured numerical results, images, code, and competing physical explanations.

We propose to use Claude for the following tasks:

- **Cross-modal evidence synthesis:** Compare experimental observations from multiple characterization techniques while retaining the provenance and limitations of each source.
- **Hypothesis generation and comparison:** Construct alternative explanations for ambiguous experimental observations and identify the evidence needed to distinguish them.
- **Scientific programming:** Assist in building, reviewing, documenting, and testing reproducible analysis routines.
- **Literature-grounded research:** Extract and organize relevant scientific information from accessible publications, with citation verification performed by researchers.
- **Experiment prioritization:** Suggest measurements that may resolve key uncertainties, subject to laboratory feasibility and researcher review.
- **Research accessibility:** Develop educational explanations, tutorials, and reusable scientific workflows for early-career researchers.

A particular goal is to investigate whether a structured LLM-assisted workflow can outperform conventional manual evidence organization in consistency, traceability, and time efficiency, without compromising scientific accuracy.

### Proposed scientific AI task

For an approved dataset containing XRD features and local coordination measurements, the assistant would be asked to:

1. Summarize the observations without changing the reported numerical values.
2. Identify plausible structural models consistent with the available evidence.
3. State which observations support or challenge each model.
4. Highlight assumptions and missing reference data.
5. Recommend an independent validation measurement or computation.
6. Return a structured result that a researcher can audit and revise.

No AI output will be treated as an experimental observation. Numerical claims and structural assignments must remain traceable to validated sources.

## Environmental Impact

The environmental motivation of GreenCatalyst AI extends beyond the synthesis of a single catalyst. It encompasses material selection, electrochemical energy efficiency, catalyst durability, and the responsible use of scientific resources.

| Environmental challenge | Proposed contribution | Candidate indicator |
| --- | --- | --- |
| Dependence on scarce precious metals | Investigate transition-metal alternatives | Precious-metal content and catalyst loading |
| Electricity demand for electrolysis | Study materials that may reduce anodic energy losses | Overpotential and cell voltage at defined current densities |
| Catalyst degradation | Investigate structural changes during operation | Voltage drift and retained performance over time |
| Experimental resource consumption | Prioritize informative measurements and reuse analysis workflows | Number of experiments, material use, and instrument time |
| Research accessibility | Publish approved reusable tools and examples | Reproducible examples and externally reusable modules |
| AI resource consumption | Minimize unnecessary inference and duplicated computation | API calls, tokens, and computational runtime |

These are intended outcomes and evaluation indicators, not demonstrated environmental benefits. The climate impact of electrolytic hydrogen depends on electricity sourcing, materials supply chains, device lifetime, and system-level operating conditions. Nickel and other transition metals also carry environmental and supply-chain burdens. We will avoid assuming that a catalyst is sustainable solely because it does not contain precious metals.

Where sufficient data become available, the project will explore transparent system boundaries for environmental comparisons and report uncertainties rather than asserting unsupported carbon savings.

### Alignment with sustainable development goals

The project's intended research outcomes are relevant to UN Sustainable Development Goals 7 (Affordable and Clean Energy), 9 (Industry, Innovation and Infrastructure), 12 (Responsible Consumption and Production), and 13 (Climate Action). This alignment describes research motivation, not formal UN endorsement or verified achievement of the goals.

## Validation and Evaluation

A central research question is whether the proposed AI integration produces measurable improvements over non-AI workflows. We intend to compare manual analysis, deterministic software-assisted analysis, and deterministic analysis augmented by Claude on representative, authorized datasets.

| Evaluation area | Planned measurement |
| --- | --- |
| Numerical accuracy | Agreement with independently computed or verified values |
| Scientific consistency | Expert assessment of structural and chemical plausibility |
| Evidence grounding | Proportion of claims linked to supporting source records |
| Error and hallucination rate | Unsupported statements and incorrect reference attributions |
| Reproducibility | Ability to regenerate figures and analysis outputs |
| Research efficiency | Time required to reach a reviewed analysis result |
| Experiment prioritization | Expert assessment of proposed follow-up measurements |
| Resource efficiency | Token usage, runtime, and avoidable repeated calculations |

Evaluation datasets, scoring rubrics, and acceptance criteria will be defined before benchmarking where feasible. Negative results and failure cases will be retained rather than selectively omitted. Model identifiers, prompt versions, numerical dependencies, and configuration settings will be recorded to support reproducibility.

## Development Roadmap

The following is a proposed six-month development plan, subject to available resources, experimental progress, and research approvals.

| Phase | Planned activities | Expected deliverable |
| --- | --- | --- |
| Month 1 | Define data formats, metadata schema, and disclosure boundaries | Data specification and repository foundation |
| Month 2 | Develop initial diffraction and spectroscopy utilities | Tested analysis modules and example inputs |
| Month 3 | Integrate Claude API for evidence-grounded reasoning | Prototype research assistant and structured output schema |
| Month 4 | Evaluate against independent calculations and reviewed datasets | Validation report and documented failure cases |
| Month 5 | Extend to electrochemical analysis and experiment prioritization | Integrated case-study workflow |
| Month 6 | Prepare approved examples, documentation, and release materials | Initial reproducible software release, subject to approval |

### Current status

- [x] Experimental research on transition-metal nanoplates is underway.
- [x] Complementary materials characterization and model comparison form part of the existing research workflow.
- [ ] Establish the public software repository and data schema.
- [ ] Implement and test an integrated Claude API workflow.
- [ ] Define and execute a benchmark against non-AI baselines.
- [ ] Release approved examples, documentation, and reusable modules.

## Planned Repository Structure

The following layout describes the intended repository after implementation. It does not represent existing files other than this README.

```text
GreenCatalyst-AI/
├── README.md
├── LICENSE                     # Pending license selection and approval
├── requirements.txt
├── configs/
├── data/
│   └── examples/               # Synthetic or approved public datasets
├── src/
│   ├── diffraction/
│   ├── spectroscopy/
│   ├── microscopy/
│   ├── electrochemistry/
│   └── ai_assistant/
├── notebooks/
├── benchmarks/
├── tests/
└── docs/
```

**Installation:** No public executable release is currently claimed. Installation commands and dependency versions will be documented after the first tested release.

## Open Science and Responsible AI

GreenCatalyst AI is intended to support scientific transparency through reusable code, explicit assumptions, and auditable outputs. The planned public release will prioritize general-purpose analytical utilities, synthetic examples, and datasets that are authorized for distribution.

Unpublished laboratory measurements, proprietary experimental protocols, collaborator information, and patent-sensitive findings will not be publicly disclosed or transmitted to external AI services without appropriate authorization. API credentials will be kept outside source control.

The project will follow these principles:

- Maintain a clear distinction between experimental measurements, computational results, and AI-generated hypotheses.
- Require human verification of numerical values, citations, and substantive scientific conclusions.
- Record model versions, prompts, code dependencies, and processing parameters where relevant.
- Minimize unnecessary AI inference through caching, structured inputs, and deterministic preprocessing.
- Publish known limitations, uncertainty, and negative evaluation results.
- Respect research ethics, intellectual property, data governance, and applicable AI service policies.

A software license will be selected before public code distribution, subject to institutional and collaborator requirements. No license or open-data rights are implied for unpublished experimental materials.

## Research Support and Collaboration

We are interested in research support that enables the development and evaluation of AI-assisted scientific workflows for materials chemistry and clean-energy research.

Access to Claude API resources would support prototyping, structured scientific reasoning, software development, systematic evaluation, and the creation of reusable research tools. Resource needs will be estimated from pilot workloads, including input/output token volumes, number of experiments analyzed, model comparisons, and repeated benchmark runs.

The proposed outcomes include an auditable materials-analysis workflow, evaluated AI-assisted reasoning methods, documented research software, and approved examples that other researchers can adapt. The initial energy-materials case study is intended to provide a foundation for broader applications in materials characterization and sustainable technologies.

Collaboration with researchers in electrochemistry, materials science, scientific computing, and responsible AI is welcome. Contribution guidelines and contact details will be added when the repository is ready for public contributions.

This project is not currently presented as funded, endorsed, or formally affiliated with Anthropic. Claude integration and research support are proposed.

## References

- [Anthropic — AI for Science Program](https://support.claude.com/en/articles/11199177-anthropic-s-ai-for-science-program)
- [United Nations — Sustainable Development Goals](https://sdgs.un.org/goals)
- [International Energy Agency — Hydrogen](https://www.iea.org/energy-system/low-emission-fuels/hydrogen)
- [Materials Project](https://materialsproject.org/)
- [XrayLarch documentation](https://xraypy.github.io/xraylarch/)
- [pymatgen documentation](https://pymatgen.org/)

---

**GreenCatalyst AI — Towards experimentally grounded, reproducible, and resource-aware materials discovery for a cleaner energy future.**
