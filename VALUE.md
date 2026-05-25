# Why OpenVeritas Matters

## The Problem
Translational science has a structural integration gap. Observational clinical data (EHRs, claims) and human-genetics data (germline variants, polygenic risk, biobank genotypes) live in separate technical ecosystems with separate vocabularies, separate schemas, and separate communities. A scientist asking "what is the real-world phenotypic spectrum of carriers of this variant?" — the central question of modern precision medicine — has no shared substrate on which to answer it.

OHDSI / OMOP has standardized the *clinical* half at remarkable scale: hundreds of millions of patient records across a global federated network. The *genomic* half remains fragmented — Genomic CDM is a draft, biobank linkage is bespoke, and most published RWE work treats genetics as out-of-scope. The community knows the gap exists; nobody has shipped the connective tissue.

## What OpenVeritas Does
OpenVeritas builds and operates that connective tissue. It defines a working OMOP × Genomic CDM joint substrate, aligns vocabulary (HPO, ClinVar, OMIM, PGS Catalog), and delivers a reference HADES PatientLevelPrediction workflow that consumes both clinical and genetic covariates. It is not a paper; it is reproducible infrastructure plus a worked end-to-end demonstrator (target → cohort → phenotype → model → RWE endpoint).

The cohort projects (OpenTarget, OpenRepurpose, OpenTrial, OpenPulse, OpenLedger, CausalSentinel, OpenRegEval, OpenMarket, CompassAgent) are the demand side — translational questions interns ask. OpenVeritas is the supply side — the substrate against which those questions can be answered with rigor.

## Who Benefits
- **Translational scientists at biotech / pharma** — particularly groups working on genetically-defined therapeutics (siRNA, ASOs, gene therapy) who need to characterize variant carriers in real-world populations.
- **OHDSI working groups** — the Vocabulary, PatientLevelPrediction, and Generative AI workgroups all have adjacent work that would compose cleanly with OpenVeritas if the substrate existed.
- **Academic clinical-research groups** — currently building bespoke genotype-to-phenotype pipelines that don't compose across institutions.
- **Regulators and HTA bodies** — durable RWE evidence on genetically-defined sub-populations needs a federated, vocabulary-aligned substrate to be credible at scale.

## Why Now
Three things converged in 2025-2026:
- OMOP CDM v5.4 is mature and stable, with the Genomic CDM extension in active draft.
- Biobank-scale genotype data (UKBB, All of Us, FinnGen, regional biobanks) is increasingly linked to OMOP-formatted clinical records.
- LLM-assisted phenotyping has crossed the threshold where rare / genetic conditions with poor ICD coverage can be reliably surfaced from clinical text.

A credible OMOP × Genomics substrate two years ago would have required a per-site engineering team. Today it requires careful architectural work, sustained community engagement, and a single end-to-end demonstrator.

## The Bigger Picture
The pharmaceutical industry is shifting toward genetically-defined therapeutic mechanisms. siRNA, ASOs, gene therapies, and small molecules targeting genetic vulnerabilities all need real-world evidence on genetically-defined populations — for target validation, for trial design, for endpoint selection, and for post-marketing surveillance. The current state of the art is to treat each of those questions as a custom one-off project. OpenVeritas argues that the integration deserves a shared substrate, and that the OHDSI community is the right place to build it.

If OpenVeritas succeeds, the cost of asking "what does this variant do in real-world clinical data?" drops by an order of magnitude, and the answers become reproducible and federally validatable across the OHDSI network. That changes what kinds of translational questions are economically worth asking — which is the actual leverage point for precision medicine.
