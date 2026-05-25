# OpenVeritas — Year-1 Scope (Translational AI Initiative · Umbrella Program)

**Program Lead:** Shuhong Guo
**Horizon:** Multi-year initiative. This document defines the Year-1 (2026) scope only.
**Paradigm:** Umbrella program — provides the OMOP × Genomics substrate, shared vocabulary alignment, and an end-to-end demonstrator that the cohort projects plug into.
**Database count:** **6+** (OMOP CDM, Genomic CDM extension, HPO, ClinVar, OMIM, PGS Catalog; expanding in Year 2 with UKBB / AoU linkage).

---

## The Program

**What OpenVeritas does (Year 1):** Establishes the integration layer that connects observational clinical data (OMOP CDM) to human-genetics data (germline variants, PRS, carrier status) and makes that joint substrate available to downstream ML / evidence-generation workflows.

**Year-1 Inputs:**
- Public OMOP-formatted EHR or claims sources (Synthea, Eunomia, or de-identified site data where access is available).
- Genomic features from PGS Catalog, ClinVar, and HPO-coded phenotypes.
- The OHDSI forum activity stream (driving community feedback loops; see [`ds4cabs/OHDSI`](https://github.com/ds4cabs/OHDSI)).

**Year-1 Outputs:**
- A working OMOP × Genomic CDM joint schema, documented and reproducible.
- A reference HADES `PatientLevelPrediction` workflow that consumes both clinical and genetic covariates.
- One published end-to-end demonstrator (target → cohort → phenotype → model → RWE endpoint).
- ≥ 12 substantive OHDSI forum posts establishing community presence on the genetics-meets-RWE niche.

**Core Components (6+ public substrates):**

1. **OMOP CDM v5.4** — clinical substrate; condition / drug / measurement / observation tables.
2. **Genomic CDM extension** — variant representation (HGVS), PRS, carrier-status flags.
3. **HPO (Human Phenotype Ontology)** — phenotype layer for rare / genetic conditions.
4. **ClinVar** — clinically classified variants joined to OMOP via custom concept IDs.
5. **OMIM** — gene-disease relationships and inheritance patterns.
6. **PGS Catalog** — polygenic scores referenced via model cards.
7. *(Stretch)* **UKBB / All of Us linkage** — Year 2 onwards.

**Example end-to-end traces (target the demonstrator):**

- *PCSK9 / hypercholesterolemia* — variant carriers (loss-of-function) → OMOP-defined hypercholesterolemia / cardiovascular-event cohorts → PLP model with PRS + carrier flag covariates → RWE endpoint (MACE rate by carrier status).
- *ANGPTL3 / dyslipidemia* — heterozygous LoF carriers → lipid-panel trajectories in OMOP → ML-based risk stratification.
- *INHBE / MASLD* — carrier flag → liver-disease phenotypes via HPO → outcome calibration across ancestries.

---

## Year-1 Quarterly Plan

**Q1 (2026 Jan–Mar): Foundations.**
- Schema design — OMOP × Genomic CDM joint diagram.
- Vocabulary alignment — HPO + ClinVar concept mapping into OMOP vocabulary.
- Reproducible toy dataset (Synthea + simulated genotypes) for development.

**Q2 (Apr–Jun): First demonstrator.**
- PCSK9 / hypercholesterolemia end-to-end trace.
- HADES PLP recipe with PRS + carrier-status covariates.
- OHDSI forum presence begins (see [`ds4cabs/OHDSI`](https://github.com/ds4cabs/OHDSI) pipeline).

**Q3 (Jul–Sep): Cohort-project integration.**
- Cohort projects (`OpenTarget`, `OpenRepurpose`, etc.) wired to consume features from the OpenVeritas substrate.
- Standardize the multimodal feature-store interface.

**Q4 (Oct–Dec): Validation & symposium.**
- Submit brief report to the OHDSI Global Symposium.
- Publish demonstrator dossier + reproducible code.
- Year-2 roadmap (biobank linkage, multi-ancestry calibration, federated validation).

## What's OUT (Year 1)

- Biobank linkage (UKBB / AoU / institutional) — Year 2.
- Federated cross-site PLP model fitting — Year 2.
- Multi-ancestry recalibration (PRS-CSx, etc.) — Year 2.
- Prospective clinical trial endpoints — Year 3+.
- Direct GxE (gene-by-environment) modeling at scale — Year 3+.

## Stretch Goals

- LLM-assisted phenotyping for rare / genetic conditions (hooks the existing GenAI WG).
- Pedigree / family-history representation pilot in OMOP (perennial unsolved problem in the community).
- Oncology + somatic-variant extension of the schema, riding the new Oncology ETL OnRamp.

## Realistic CV Entry / Program Pitch

*Architected OpenVeritas, the CABS Human Data Science Initiative — a translational AI program that integrates OHDSI/OMOP, human genetics, and multimodal ML for precision-medicine evidence generation.*

- Designed the OMOP × Genomic CDM joint substrate with HPO / ClinVar / OMIM / PGS Catalog vocabulary alignment.
- Delivered a reference HADES PatientLevelPrediction workflow that consumes both clinical and genetic covariates.
- Established sustained presence in the OHDSI community (Vocabulary WG, PLP WG, GenAI WG) with ≥ 12 substantive forum posts in Year 1.

## Tech Stack

Python, R, SQL (PostgreSQL / DuckDB), HADES (`PatientLevelPrediction`, `FeatureExtraction`, `CohortDiagnostics`, `Strategus`), Atlas, OHDSI Athena (vocabulary), Scanpy / anndata, PyTorch, scikit-learn, `google-generativeai`, requests, pandas, GitHub Actions.

---

## Relationship to the Cohort Projects

OpenVeritas is the **substrate**; the cohort MVPs are the **applications** plugged into it:

| Cohort project | How it consumes / feeds OpenVeritas |
|---|---|
| `OpenTarget` | Target dossier (variant + tissue + cell-type) flows back as candidate-cohort definitions |
| `OpenRepurpose` | Drug-repurposing hypotheses validated against OMOP RWE endpoints |
| `OpenTrial` | Trial-emulation cohorts defined off the OpenVeritas joint substrate |
| `OpenPulse` | Wearables + RWD ingestion feeds the multimodal feature store |
| `OpenLedger` | Provenance + audit layer for the evidence-generation pipeline |
| `CausalSentinel` | Causal-inference module on top of PLP outputs |
| `OpenRegEval` | Regulatory-evidence reporting from OpenVeritas demonstrators |

This is the convergence layer — interns build self-contained MVPs in their own repos, and OpenVeritas defines how their outputs compose into a shared scientific artifact.

---

## Reference snippet — joining OMOP and a Genomic CDM extension

```sql
-- Identify hypercholesterolemia patients (OMOP) who are also LoF carriers of PCSK9
-- using a genomic_observation extension table keyed on person_id.
SELECT
  c.person_id,
  c.condition_concept_id,
  g.variant_hgvs,
  g.clin_sig,
  g.prs_z_ldl
FROM cdm.condition_occurrence c
JOIN genomic.variant_observation g
  ON c.person_id = g.person_id
WHERE c.condition_concept_id IN (/* hypercholesterolemia concepts */)
  AND g.gene_symbol = 'PCSK9'
  AND g.clin_sig = 'pathogenic_lof';
```

## Reference snippet — HADES PLP with a genetic covariate

```r
library(PatientLevelPrediction)
library(FeatureExtraction)

covariateSettings <- createCovariateSettings(
  useDemographicsAge = TRUE,
  useDemographicsGender = TRUE,
  useConditionGroupEraLongTerm = TRUE,
  useDrugGroupEraLongTerm = TRUE,
  includedCovariateConceptIds = c(
    /* PRS_LDL custom concept */,
    /* PCSK9_LoF_carrier custom concept */
  )
)
```
