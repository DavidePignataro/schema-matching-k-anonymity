# Schema Matching on Anonymized Healthcare Data

**How does schema matching quality change when healthcare data is anonymized with k-anonymity?**

Project for the **Business Intelligence** course, University of Modena and Reggio Emilia (UNIMORE), academic year 2025/2026.
Author: **Davide Pignataro** (student ID 218561).

📓 [Open the notebook](Tesina_BI_Pignataro_218561.ipynb)

> The notebook comments and the chart labels are in Italian.

---

## Table of contents

- [Background](#background)
- [Pipeline](#pipeline)
- [Matchers compared](#matchers-compared)
- [Results](#results)
- [Conclusions](#conclusions)
- [Running the notebook](#running-the-notebook)
- [Repository structure](#repository-structure)
- [References](#references)

---

## Background

Healthcare data has to be anonymized before it can be shared, to comply with GDPR and HIPAA. Anonymization, however, makes **schema matching** harder: the task of automatically finding which columns in two different tables hold the same information.

This project measures how much four matching algorithms degrade when the data goes through **k-anonymity** with k = 2, 5 and 10. The data follows the **OMOP-CDM** model, the international standard for clinical data.

---

## Pipeline

```
 BigQuery (CMS OMOP-CDM)
        │  1. extraction: patients with 2 conditions, 2 procedures, 2 observations
        ▼
 Semantic enrichment
        │  2. numeric concept_ids → readable names (e.g. 201826 → "Type 2 diabetes mellitus")
        ▼
 Generalization hierarchies
        │  3. built automatically from the "Is a" relation in concept_relationship
        ▼
 k-anonymity (k = 2, 5, 10)
        │  4. demographic-only QIDs, clinical concepts generalized to level 4
        ▼
 Source/target pairs
        │  5. anonymized datasets + 4 scenarios generated with Valentine Fabricator
        ▼
 Schema matching
        │  6. Jaccard · DistributionBased · Sentence-BERT · Magneto
        ▼
 Metrics and charts
           7. Precision, Recall, F1, Recall@GroundTruth
```

### Data

The dataset is **CMS Synthetic Patient Data OMOP**, freely available on Google BigQuery (`bigquery-public-data.cms_synthetic_patient_data_omop`). The data is synthetic, so it doesn't describe real patients. After filtering, **416 patients** remain.

### Anonymization

| Attribute type              | Columns                                         | Treatment                                         |
|-----------------------------|-------------------------------------------------|---------------------------------------------------|
| Identifier                  | `person_id`                                     | Excluded from matching                            |
| Quasi-identifiers (QIDs)    | `gender`, `race`, `year_of_birth`               | Generalized; k-anonymity is enforced on them      |
| Sensitive attributes        | `condition`, `procedure`, `observation`         | Generalized to level 4 of the OMOP hierarchy      |

Year of birth becomes a decade (e.g. `1980-1989`) and race becomes `White`, `Non-White` or `Unknown`. Records in groups with fewer than k members are suppressed.

| Dataset    | Records | Retained |
|------------|--------:|---------:|
| Original   | 416     | 100.0%   |
| k = 2      | 410     | 98.6%    |
| k = 5      | 374     | 89.9%    |
| k = 10     | 331     | 79.6%    |

### Valentine Fabricator scenarios

Besides the anonymized datasets, the notebook generates four source/target pairs with a known ground truth, to measure how well the matchers withstand noise:

| Scenario                 | How it's built                           | Column name noise       | Data noise      |
|--------------------------|------------------------------------------|-------------------------|-----------------|
| `unionable`              | Horizontal split, same schema            | `tbl_` prefix           | No              |
| `joinable`               | Vertical split with shared columns       | `tbl_` prefix           | No              |
| `view_unionable`         | Column subset, different rows            | Abbreviations           | No              |
| `semantically_joinable`  | Horizontal split                         | Vowels removed          | Yes: typos and ±5% Gaussian noise |

---

## Matchers compared

| Matcher               | Type                         | How it works                                                                             |
|-----------------------|------------------------------|------------------------------------------------------------------------------------------|
| **Jaccard**           | Lexical (Valentine)          | Compares column values using Levenshtein distance (threshold 0.5)                        |
| **DistributionBased** | Statistical (Valentine)      | Compares value distributions using Earth Mover's Distance                                |
| **Sentence-BERT**     | Semantic                     | Embeds column name + 5 most frequent values (`all-MiniLM-L6-v2`) and measures cosine similarity (threshold 0.3) |
| **Magneto**           | Retrieval + LLM              | Jaccard proposes the top 3 candidates, then Gemini picks the right match                 |

---

## Results

### Impact of k-anonymity

![F1Score and Recall@GroundTruth as k varies](img/risultati_k_anonymity.png)

| Matcher           | F1 original | F1 at k = 2, 5, 10 | Change |
|-------------------|------------:|-------------------:|-------:|
| Magneto           | 1.000       | **0.909**          | −9%    |
| Sentence-BERT     | 0.750       | **0.800**          | +7%    |
| Jaccard           | 0.500       | 0.471              | −6%    |
| DistributionBased | 1.000       | 0.286              | −71%   |

Results are identical for k = 2, 5 and 10: on this data, what hurts matching is the generalization of values, not the number of suppressed records.

![Percentage change in F1 relative to the original dataset](img/degradazione_f1.png)

### Noisy scenarios (Fabricator)

![Matcher performance on the Valentine Fabricator scenarios](img/scenari_fabricated.png)

| Scenario                 | Jaccard F1 | DistributionBased F1 | BERT F1 |
|--------------------------|-----------:|---------------------:|--------:|
| `unionable`              | 0.500      | 1.000                | 0.800   |
| `joinable`               | 0.471      | 1.000                | 0.727   |
| `view_unionable`         | 0.571      | 1.000                | 0.800   |
| `semantically_joinable`  | 0.522      | **0.000**            | 0.727   |

The full tables with Precision, Recall and Recall@GroundTruth are in the notebook outputs.

---

## Conclusions

1. **Automatic OMOP hierarchies beat manual rules.** At k = 10 they retain 79.6% of records, versus about 40% with manual keyword matching.
2. **Magneto is the most robust matcher:** F1 = 0.909 at every k level, with Precision constant at 1.000.
3. **BERT improves after anonymization.** The generalized clinical categories are more recognizable medical terms than the original, highly specific values.
4. **DistributionBased is the most fragile:** it loses 71% of its F1 already at k = 2 and drops to zero when the data contains noise.
5. **Magneto's weak spot is the retrieval step.** Jaccard never proposes `race_concept_id` as a candidate, because values like `White` and `Non-White` have little lexical overlap. Embedding-based retrieval would fix this.

**Limitations:** the dataset is synthetic and small (416 records), the ground truth is built artificially, and Gemini's free tier (5 requests per minute) makes Magneto slow.

---

## Running the notebook

The notebook is designed for **Google Colab**.

1. Create a project on [Google Cloud](https://console.cloud.google.com/) with the BigQuery API enabled. In the extraction cell, replace `PROJECT_ID` with your project's ID.
2. Create a Gemini API key on [Google AI Studio](https://aistudio.google.com/apikey).
3. In Colab, open the **Secrets** panel (the key icon in the sidebar) and add a secret named `GEMINI_API_KEY`. Outside Colab you can use an environment variable with the same name; if it's missing, the notebook asks for it at runtime.
4. Run the cells in order. On first run, Colab asks you to sign in with your Google account to use BigQuery.

To run it locally instead of on Colab:

```bash
pip install -r requirements.txt
jupyter notebook Tesina_BI_Pignataro_218561.ipynb
```

Locally, authenticate to BigQuery with `gcloud auth application-default login` and skip the `google.colab.auth` cell.

The intermediate CSV files (`omop_patients.csv`, `omop_k*_final.csv`, `gerarchia_*.csv`, `risultati_*.csv`) are generated by the notebook and are not included in the repository.

---

## Repository structure

```
├── Tesina_BI_Pignataro_218561.ipynb   # notebook with the full pipeline and its outputs
├── img/                               # result charts
├── requirements.txt
└── README.md
```

---

## References

- Giordano, M. (2024). *Schema Matching su Dati Sanitari Anonimizzati: una Pipeline Privacy-Aware basata su OMOP-CDM.* Business Intelligence project, UNIMORE, academic year 2024/25.
- [Valentine](https://github.com/delftdata/valentine): a schema matching framework.
- [OMOP Common Data Model](https://ohdsi.github.io/CommonDataModel/)
- [Sentence-Transformers](https://www.sbert.net/)
