# OpenVeritas

[![CABS: ds4cabs](https://img.shields.io/badge/CABS-ds4cabs-1f4b99?logo=github)](https://github.com/ds4cabs)
[![GitHub Pages: live](https://img.shields.io/badge/GitHub_Pages-live-brightgreen?logo=github)](https://ds4cabs.github.io/OpenVeritas/)
![CABS: 2026](https://img.shields.io/badge/CABS-2026-6f42c1)
![status: Year 1 launch](https://img.shields.io/badge/status-Year_1_launch-f1c40f)
![type: Translational AI Program](https://img.shields.io/badge/type-Translational_AI_Program-1f6feb)
![domain: Human Data Science](https://img.shields.io/badge/domain-Human_Data_Science-0aa)

**Program Lead:** Shuhong Guo
**Program Type:** Long-term translational AI initiative (umbrella program)

## Overview
OpenVeritas is the CABS Human Data Science Initiative — a long-term translational AI program that integrates the **OHDSI/OMOP ecosystem**, **human genetics and genomics**, **multimodal machine learning**, and **real-world clinical data** to advance evidence generation, precision medicine, and AI-driven drug discovery.

OpenVeritas is the umbrella under which the cohort projects (`OpenTarget`, `OpenRepurpose`, `OpenTrial`, `OpenPulse`, `OpenLedger`, `CausalSentinel`, `OpenRegEval`, `OpenMarket`, `CompassAgent`) plug in as modular contributors. Each cohort project produces a self-contained MVP; OpenVeritas defines the shared substrate they connect to — OMOP/CDM, a genomic-extension layer, a multimodal feature store, and a federated evidence-generation pipeline.

## Year-1 Deliverable
- **OMOP × Genomics substrate** — a working schema-and-vocabulary layer that joins OMOP CDM to a Genomic CDM extension with HGVS / ClinVar / HPO support.
- **Multimodal feature store** — a reproducible store that exposes structured EHR features, polygenic risk scores, and variant-carrier flags to downstream ML pipelines.
- **Evidence-generation pipeline (v0)** — a HADES-compatible PatientLevelPrediction workflow that consumes genetic + clinical features and outputs validated, calibrated risk models.
- **Community presence** — sustained engagement in the OHDSI forum and working groups (Vocabulary, PatientLevelPrediction, GenAI), with at least 12 substantive posts in Year 1 (see [`OHDSI` repo](https://github.com/ds4cabs/OHDSI)).
- **One end-to-end demonstrator** — a single target (e.g. PCSK9 or ANGPTL3) traced from variant → cohort → phenotype → predictive model → RWE endpoint.

## Core Components
- **OHDSI / OMOP CDM** — clinical substrate.
- **Genomic CDM extension** — variant, PRS, and carrier-status representation.
- **HADES** — PatientLevelPrediction, FeatureExtraction, CohortDiagnostics.
- **HPO / ClinVar / OMIM** — phenotype and variant vocabularies.
- **Multimodal ML** — gradient boosting + transformer-based phenotyping for rare/genetic conditions.
- **LLM-assisted phenotyping** — for cohorts with poor ICD coverage.

## Tech Stack
Python, R, SQL (PostgreSQL / DuckDB), HADES (R), OHDSI tools (Atlas, Strategus), Scanpy / anndata, PyTorch, `google-generativeai`, scikit-learn, requests, pandas.

## Notes
OpenVeritas is intentionally long-horizon. Year 1 is foundation — schema, vocabulary alignment, a first end-to-end demonstrator, and community presence. Years 2+ extend to biobank linkage, multi-ancestry calibration, and federated cross-site validation. See [`MVP.md`](MVP.md) for the Year-1 scope and [`VALUE.md`](VALUE.md) for the program rationale.
