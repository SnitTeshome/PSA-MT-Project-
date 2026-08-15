# Kenyan PSA Machine Translation — English/Kiswahili → Ekegusii, Somali, Dholuo

![License: MIT](https://img.shields.io/badge/license-MIT-blue.svg)
![Languages](https://img.shields.io/badge/languages-EN%20%C2%B7%20SW%20%C2%B7%20Ekegusii%20%C2%B7%20Somali%20%C2%B7%20Dholuo-informational)
![Status](https://img.shields.io/badge/status-Week%204%20complete-success)
![Documentation](https://img.shields.io/badge/docs-comprehensive-brightgreen)

**DSA 4020A — Natural Language Processing | Semester Project**

**Prepared under the supervision of Dr. Edward Ombui**

---

## 1. Project Overview

This project develops a proof-of-concept, deployable machine translation system for **Kenyan Public Service Announcements (PSAs)**.

The primary translation task focuses on translating between **English/Kiswahili and Ekegusii**, with broader evaluation of translation backends for **Somali and Dholuo**.

The project focuses particularly on **Ekegusii**, a Bantu language spoken by roughly 2.2 million people and characterized by extremely limited digital and parallel-language resources. The project therefore investigates whether pretrained multilingual transformer models can be adapted to this low-resource setting through transfer learning, data augmentation, and targeted evaluation.

The final deliverable consists of:

- A curated multilingual Kenyan PSA dataset
- Data collection, preprocessing and EDA pipelines
- Fine-tuned **mT5-small** and **NLLB-200-distilled-600M** models
- Dictionary-prompted translation experiments
- Automatic evaluation using BLEU, chrF and COMET
- Manual error analysis
- Preliminary native-speaker validation
- Working translation demonstrations
- Comprehensive technical documentation

The project was developed over **four weeks**, covering data collection, processing and EDA, transfer-learning-based modeling, evaluation, deployment and documentation.

### What is a PSA?

A **Public Service Announcement (PSA)** is a short, clear and action-oriented message intended to inform, warn or guide members of the public.

Examples include:

- Health and disease-prevention messages
- Agricultural advisories
- Education announcements
- Public-safety warnings
- Government and civic information
- Disaster and emergency messages

PSAs are typically directive or advisory in tone and are commonly produced by government agencies, NGOs, development organizations and public-information institutions.

---

## 2. Team Members

### Group One

| # | Name | Role / Domain |
|---|---|---|
| 1 | Snit Teshome | Health-domain data collection; Kiswahili production translation |
| 2 | Bradley Azegele | Agriculture-domain data collection |
| 3 | Kyeremateng Martin | Governance-domain data collection |
| 4 | Kemo Dibassy | Security & Safety-domain data collection |
| 5 | Samantha Nyatichi Masaki | Education-domain data collection; dataset-level Ekegusii human validation |

### Project Information

- **Course:** DSA 4020A — Natural Language Processing
- **Duration:** 4 weeks
- **Supervisor:** Dr. Edward Ombui
- **Project type:** Semester project
- **Primary focus:** Low-resource machine translation for Kenyan PSAs

### Technology Stack

- Python
- Hugging Face `transformers`
- Hugging Face `datasets`
- `accelerate`
- pandas
- BeautifulSoup
- Selenium
- MLflow
- SacreBLEU
- COMET
- Streamlit
- PyTorch

---

## 3. Sub-Objectives

| # | Sub-objective | Points |
|---|---|---:|
| 1 | Curate a high-quality multilingual dataset (≥5,000 sentences per language pair) | 25 |
| 2 | Explore few-shot cross-lingual transfer using pretrained models such as mT5 and NLLB | 30 |
| 3 | Evaluate translation accuracy and cultural appropriateness | 20 |
| 4 | Deploy the model as a digital public good | 15 |
| — | Overall quality, documentation and presentation | 10 |

---

## 4. Project Pipeline

The project followed a four-week pipeline:

```text
Publicly Available Kenyan PSA Sources
                │
                ▼
      Data Collection & Curation
                │
                ▼
       Cleaning & Validation
                │
                ▼
       Synthetic Data Generation
                │
                ▼
        Deduplication & QA
                │
                ▼
          EDA & Analysis
                │
                ▼
       Train / Validation / Test
                │
                ▼
       Transfer Learning Models
          ┌─────┴─────┐
          ▼           ▼
       mT5-small     NLLB-200
          │           │
          └─────┬─────┘
                ▼
        Automatic Evaluation
       BLEU / chrF / COMET
                │
                ▼
          Error Analysis
                │
                ▼
       Human-Speaker Validation
                │
                ▼
          Deployment / Demo
```

---

## 5. PSA Domain Taxonomy

The dataset covers five major PSA domains, each divided into five sub-categories.

| Domain                | Sub-Categories                                                                                                                         |
| --------------------- | -------------------------------------------------------------------------------------------------------------------------------------- |
| **Health**            | Disease Prevention & Control; Maternal & Child Health; Public Health Campaigns; Mental Health Awareness; Healthcare Access             |
| **Agriculture**       | Crop Production; Livestock Management; Agribusiness & Market Access; Sustainable Farming; Agricultural Training                        |
| **Education**         | Access to Education; Vocational Training; Civic Education; Educational Resources; School Safety & Inclusion                            |
| **Security & Safety** | Public Safety Awareness; Crime Prevention; National Security; Gender-Based Violence; Cybersecurity                                     |
| **Governance**        | Anti-Corruption Initiatives; Public Participation; Elections & Voter Education; Public Service Delivery; Devolution & Local Governance |

This produces **25 domain × sub-category combinations**.

---

# 6. Repository Structure

The repository is organized into data, documentation, notebooks, experiments, scripts, source code and deployment components.


## 5. Repository Structure

```
PSA-MT-Project/
│
├── .gitignore
├── LICENSE
├── README.md
├── requirements.txt
│
├── data/
│   ├── 01_collection/
│   ├── 02_preprocessed/
│   ├── 03_generated/
│   ├── 04_quality_checked/
│   ├── 05_translated/
│   ├── processed/
│   ├── raw/
│   ├── reference/
│   ├── splits/
│   └── README.md
│
├── demo/
│   ├── app.py
│   ├── translate_psa.py
│   ├── README.md
│   ├── requirements-deploy.txt
│   │
│   └── ekegusii/
│       ├── app.py
│       ├── translation components
│       ├── data/
│       └── screenshots/
│           ├── 01_translation_directions_and_options.png
│           ├── 02_english_to_ekegusii_dictionary_hints.png
│           ├── 03_english_to_kiswahili.png
│           └── 04_english_to_somali.png
│
├── docs/
│   ├── Week 1 — Data Collection & Curation
│   ├── Week 2 — EDA & Data Cleaning
│   ├── Week 3 — Model Building
│   ├── Week 4 — Evaluation & Deployment
│   ├── results_summary.md
│   ├── human_evaluation.md
│   ├── translation_qa_methodology.md
│   ├── FINAL_Report& Documention.md
│   ├── PSA_Group1_Poster_Portrait.pdf
│   └── images/
│
├── experiments/
│   ├── model fine-tuning experiments
│   └── README.md
│
├── notebooks/
│   ├── EDA & Data Processing
│   │   ├── Merge_Real_Synthetic_PSA_Drive.ipynb
│   │   └── psa_cleaning_EDA.ipynb
│   │
│   ├── Translation & Modeling
│   │   ├── PSA_Week3_Modeling_TransferLearning44.ipynb
│   │   ├── Translate_Ekegusii_FULL_RUN.ipynb
│   │   └── PSA_Translate_FromDriveToAnyone.ipynb
│   │
│   └── full_pipeline/
│       ├── 01_NLLB_Transfer_Learning.ipynb
│       ├── 02_mT5_Transfer_Learning.ipynb
│       ├── PSA_Dataset_EDA_modeling.ipynb
│       ├── error_analysis.py
│       ├── human_eval.py
│       └── results/
│
├── scripts/
│   └── Data collection, preprocessing, translation, QA,
│       evaluation, dataset construction, and validation scripts
│
└── src/
    └── Core data collection, generation, cleaning,
        deduplication, and quality-control pipeline
```

# 7. Week 1 — Data Collection & Curation

### Objective

The first week focused on building a high-quality multilingual PSA dataset using a combination of real publicly available PSA material and controlled synthetic augmentation.

### Original Real Collection

The original collection produced **7,156 PSA records** across the five project domains.

| Domain            | Original Rows |
| ----------------- | ------------: |
| Health            |         1,300 |
| Agriculture       |         1,795 |
| Governance        |           891 |
| Security & Safety |         1,096 |
| Education         |         2,074 |
| **Total**         |     **7,156** |

### Data Sources

The collection used multiple categories of publicly available sources, including:

* Government websites and agencies
* Research and knowledge organizations
* NGOs and development organizations
* Media and public-information platforms
* Official documents and PDFs
* Class-provided baseline material
* Social-media/public-information sources

The repository documents the source-collection process under:

[`data/`](data/)

and:

[`docs/week_1_report_data_collection.md`](docs/week_1_report_data_collection.md)

### Hybrid Collection Pipeline

Data collection combined:

* Manual collection
* Automated scraping
* BeautifulSoup
* Selenium
* Source-specific collection scripts
* Deduplication
* Language detection
* Junk/removal filtering
* Relevance checking

The collection scripts are available under:

[`scripts/collect/`](scripts/collect/)

---

# 8. Synthetic Data Augmentation

Because genuine bilingual PSA data for low-resource languages such as Ekegusii is limited, the project introduced a controlled synthetic-data generation pipeline.

The generation pipeline used real Kenyan PSA data as its foundation.

```text
Real PSA Collection
       │
       ▼
mine_source.py
       │
       ├── Authorities
       ├── PSA phrases
       └── Reference information
       │
       ▼
templates.py + config.py
       │
       ▼
generate.py
       │
       ▼
Synthetic PSA Generation
       │
       ▼
dedup.py
       │
       ▼
Duplicate Removal
       │
       ▼
quality_check.py
       │
       ▼
Quality Validation
       │
       ▼
Synthetic Dataset
```

The main components are located under:

[`src/`](src/)

### Synthetic Generation Components

| File                   | Function                                                                    |
| ---------------------- | --------------------------------------------------------------------------- |
| `mine_source.py`       | Mines authorities, PSA phrases and reference information from real PSA data |
| `authorities.json`     | Stores issuing authorities identified from real PSA data                    |
| `phrases.json`         | Stores common PSA phrases and expressions                                   |
| `reference_lines.json` | Stores relevant reference information                                       |
| `templates.py`         | Defines PSA generation templates                                            |
| `config.py`            | Defines project configuration and taxonomy                                  |
| `generate.py`          | Generates synthetic PSA records                                             |
| `dedup.py`             | Removes exact and fuzzy duplicates                                          |
| `quality_check.py`     | Performs rule-based quality validation                                      |
| `pipeline.py`          | Coordinates the complete generation workflow                                |

The final synthetic component contains **15,000 records**.

---

# 9. Final Dataset

The final expanded dataset contains:

## **29,609 PSA records**

The final composition is:

| Domain            |      Total | % of Dataset |       Real |  Synthetic |
| ----------------- | ---------: | -----------: | ---------: | ---------: |
| Agriculture       |     14,108 |       47.65% |     11,108 |      3,000 |
| Education         |      4,152 |       14.02% |      1,152 |      3,000 |
| Health            |      3,958 |       13.37% |        940 |      3,018 |
| Security & Safety |      3,944 |       13.32% |        927 |      3,017 |
| Governance        |      3,447 |       11.64% |        482 |      2,965 |
| **Total**         | **29,609** |     **100%** | **14,609** | **15,000** |

Therefore:

* **49.34%** of the final dataset is real-collected data
* **50.66%** is synthetic augmentation

The final dataset and preprocessing stages are documented under:

[`data/`](data/)

---

# 10. Week 2 — Data Processing & EDA

The second week focused on cleaning, normalization, exploratory data analysis and preparation of the modeling datasets.

Two sequential processing stages were used.

### Stage A — Initial Cleaning

Notebook:

[`notebooks/psa_cleaning_EDA.ipynb`](notebooks/psa_cleaning_EDA.ipynb)

The initially collected dataset was processed from:

**6,236 raw rows → 6,163 cleaned rows**

### Stage B — Final Dataset EDA

Notebook:

[`notebooks/full_pipeline/PSA_Dataset_EDA_modeling.ipynb`](notebooks/full_pipeline/PSA_Dataset_EDA_modeling.ipynb)

The expanded dataset was subsequently analyzed and finalized at:

**29,609 rows**

### Main EDA Areas

The analysis included:

* Domain distribution
* Sentence length
* Token length
* Vocabulary richness
* Translation coverage
* Language-pair statistics
* Data-quality checks
* Domain balance
* Train/validation/test distributions

---

## Vocabulary Richness

A vocabulary analysis showed substantial differences between the languages.

| Language  | Total Words | Unique Words | Type-Token Ratio |
| --------- | ----------: | -----------: | ---------------: |
| English   |     535,606 |       14,328 |           0.0268 |
| Kiswahili |     637,712 |       13,088 |           0.0205 |
| Ekegusii  |     568,373 |   **49,390** |       **0.0869** |

The substantially higher Ekegusii type-token ratio is consistent with greater morphological variation in the dataset.

This finding motivated the use of **chrF** as an important evaluation metric because character-level comparison can be more informative than word-level BLEU for morphologically rich, low-resource languages.

---

# 11. Train / Validation / Test Splitting

The data was split using the unique **`PSA_ID`**, rather than independently splitting individual language rows.

This prevents the English and Kiswahili versions of the same PSA from appearing in different splits when they share the same Ekegusii target.

The project used grouped splitting with `GroupShuffleSplit`.

The resulting datasets are available under:

[`data/05_translated/data_processed/`](data/05_translated/data_processed/)

and:

[`data/splits/`](data/splits/)

---

# 12. Week 3 — Modeling with Transfer Learning

Two pretrained multilingual transformer models were fine-tuned:

1. **mT5-small**
2. **NLLB-200-distilled-600M**

The project used transfer learning because Ekegusii is a low-resource language with limited parallel training material.

---

## 12.1 Initial Modeling Run

The initial lighter experiment used:

* Few-shot training
* 5 epochs
* Whole data set
* mT5-small
* NLLB-200

Representative results from the initial run included:

| Model | Direction           |  BLEU |  chrF |
| ----- | -------------------- | ----: | ----: |
| NLLB  | English → Kiswahili  | 66.84 | 80.25 |
| NLLB  | Kiswahili → English  | 49.28 | 69.92 |
| mT5   | English → Kiswahili  | 69.04 | 79.17 |
| mT5   | English → Ekegusii   |  3.68 | 21.43 |

Notebook:

[`notebooks/PSA_Week3_Modeling_TransferLearning44.ipynb`](notebooks/PSA_Week3_Modeling_TransferLearning44.ipynb)

---

# 13. Full-Scale Modeling Run

The authoritative full-scale experiment was conducted using the notebooks under:

[`notebooks/full_pipeline/`](notebooks/full_pipeline/)

The models were trained for **5 epochs** using the expanded training data.

### Training Configuration

| Setting        | mT5-small     | NLLB-200-distilled |
| -------------- | ------------- | ------------------- |
| Encoder frozen | 4 of 8 layers | 6 of 12 layers      |
| Epochs         | 5             | 5                    |
| Training data  | Full dataset  | Full dataset         |
| Optimizer      | Adafactor     | AdamW                |
---
![Image](docs/images/image.png)
---

## Full-Scale Results

| Model | Direction             |      BLEU |      chrF | COMET |
| ----- | ---------------------- | --------: | --------: | ----: |
| NLLB  | English → Ekegusii     |     15.84 |     40.34 | 56.68 |
| NLLB  | Kiswahili → Ekegusii   |     17.43 |     42.29 | 59.64 |
| mT5   | English → Ekegusii     |     13.37 |     36.14 |     — |
| mT5   | Kiswahili → Ekegusii   |     13.47 |     35.86 |     — |
| mT5   | English → Kiswahili    | **77.99** | **85.78** |     — |

The complete result tables are available under:

[`notebooks/full_pipeline/results/`](notebooks/full_pipeline/results/)

and:

[`docs/results_summary.md`](docs/results_summary.md)

---

# 14. Scaling Effect

A clear improvement was observed when moving from the lighter experiment to the full-scale training configuration.

For **mT5 English → Ekegusii**:

| Experiment     |      BLEU |       chrF |
| -------------- | --------: | ---------: |
| Initial run    |      3.68 |      21.43 |
| Full-scale run | **13.37** |  **36.14** |
| Improvement    | **+9.69** | **+14.71** |

This demonstrates the importance of additional training data and training iterations in the low-resource translation setting.

---

# 15. Experiment Tracking

Experiments were tracked using **MLflow**.

Tracked information included:

* Training loss
* BLEU
* chrF
* Hyperparameters
* Epoch information
* Training time
* Model configurations
* Evaluation results

Relevant experiment outputs are available under:

[`notebooks/full_pipeline/results/`](notebooks/full_pipeline/results/)

---

# 16. GPU & Environment Troubleshooting

The full-scale experiments required GPU resources.

Two significant infrastructure issues were encountered.

### 1. Missing C Compiler

PyTorch's Triton backend attempted just-in-time compilation of certain operations but the required system-level C compiler was unavailable.

The issue was diagnosed and resolved during the project environment setup.

### 2. Interrupted / Corrupted Checkpoint Investigation

Several checkpoints initially produced degenerate repeating outputs during manual generation checks.

The issue was traced to an interrupted/resumed training run.

The team therefore:

1. Investigated the checkpoint behavior
2. Performed a clean retraining
3. Re-generated outputs
4. Manually inspected model generations
5. Verified the final checkpoints before using their results

This prevented automated metrics from being accepted without corresponding generation checks.

---

# 17. Week 4 — Evaluation, Deployment & Documentation

The fourth week focused on:

* Automatic evaluation
* Error analysis
* Human validation
* Backend comparison
* Deployment
* Documentation

---

# 18. Error Analysis

Manual inspection of generated translations identified several important issues.

### 18.1 mT5 Repetition

Under certain decoding conditions, mT5 generated repetitive output patterns.

This was mitigated using:

```text
num_beams = 4
```

together with:

```text
no_repeat_ngram_size
```

and appropriate decoding constraints.

### 18.2 NLLB Proxy Language Tag

Ekegusii does not have a dedicated native language code in NLLB.

The project therefore used a documented proxy language-tag workaround.

This limitation is explicitly acknowledged rather than presented as genuine pretrained NLLB Ekegusii coverage.

### 18.3 Freeze-vs-Full Ablation Caveat

One ablation checkpoint produced a good-looking automated score but generated visibly broken output during manual inspection.

The result was therefore **flagged rather than treated as production-ready evidence**.

---

## 19.. Human Evaluation

Human evaluation was conducted at a preliminary level during both **dataset preparation** and **post-translation model assessment**. The project used team-member/native-speaker resources to validate the quality and linguistic appropriateness of the Ekegusii data and generated translations.

However, the planned **formal structured evaluation of 100+ test sentences using independently recruited native speakers** was not completed. Therefore, the results presented below are reported as preliminary human validation rather than as the full formal human-evaluation requirement.

### 4.1 Human Evaluation Mechanism

A structured evaluation mechanism was implemented in `human_eval.py` to support evaluation of model translations using three main criteria:

- **Fluency** — whether the translation reads naturally in the target language.
- **Adequacy** — whether the translation preserves the meaning of the original PSA.
- **Cultural Accuracy** — whether the translation is appropriate for the target-language and cultural context.

The evaluation script provides two commands:

```bash
# Build: sample test sentences and generate model translations
python human_eval.py build \
    --data_dir data_processed \
    --model_path models/fine_tuned/mt5/combined/best \
    --model_type mt5 \
    --directions English_to_Ekegusii Kiswahili_to_Ekegusii \
    --n 120 \
    --out human_eval_template.csv
```
### Dataset-Level Validation

During dataset preparation, Samantha Nyatichi Masaki provided access to a native Ekegusii-speaking family resource who reviewed selected Ekegusii translations.

This was **sample-based validation**, not an exhaustive review of all 29,609 records.

### Model-Output Validation

During Week 4, a native Ekegusii speaker reviewed selected model outputs.

Before the target-language and decoding fixes:

* Outputs were judged not usable
* Some outputs were disconnected from the source meaning
* Repetition and incoherent outputs were observed

After the fixes and beam-search decoding:

* Outputs showed recognizable Ekegusii vocabulary
* Outputs were generally more relevant to the source meaning
* Repetition was reduced
* However, grammatical coherence and fluency remained inconsistent

### Important Limitation

A structured **100+ sentence independent native-speaker evaluation was prepared but not completed** within the project period.

The evaluation mechanism is available in:

[`notebooks/full_pipeline/human_eval.py`](notebooks/full_pipeline/human_eval.py)

The detailed documentation is available in:

[`docs/human_evaluation.md`](docs/human_evaluation.md)

---

# 20. Broader Translation Backend Evaluation

In addition to the fine-tuned Ekegusii models, the project evaluated translation backends for several language directions.

| Direction           | Backend             |     chrF |
| -------------------- | ------------------- | -------: |
| English → Ekegusii   | Dictionary-prompted | **54.8** |
| English → Kiswahili  | NLLB-200 zero-shot  | **74.7** |
| Kiswahili → English  | NLLB-200 zero-shot  | **67.8** |
| English → Somali     | NLLB-200            | **83.1** |
| English → Dholuo     | NLLB-200            | **53.7** |

These results are reported separately from the full-scale fine-tuning results because the experiments use different backends and evaluation configurations.

Complete backend comparison:

[`docs/week4_swahili_dholuo_summary.md`](docs/week4_swahili_dholuo_summary.md)

---

# 21. Kiswahili and Dholuo Backend Comparison

| Backend                       | Kiswahili chrF |   Dholuo chrF |
| ------------------------------ | -------------: | ------------: |
| Dedicated cloud NMT            |       **80.7** | Not supported |
| NLLB-200-distilled-600M        |           67.7 |      **53.7** |
| Open LLM, dictionary-prompted  |           39.8 |          23.0 |
| Open LLM, no dictionary        |           38.7 |          16.0 |

The production translation runs were completed as follows:

* **Kiswahili:** 15,000 / 15,000 translations
* **Dholuo:** 15,000 / 15,000 translations
* Kiswahili used a cloud translation backend with NLLB fallback after quota exhaustion
* Dholuo used NLLB-200 for the complete production run

---

# 22. Deployment

The project includes two deployment approaches.

## 22.1 Fine-Tuned Model Demo

The repository includes a Gradio-based demo:

[`demo/app.py`](demo/app.py)

It supports the project's fine-tuned Ekegusii/Kiswahili translation models.

Features include:

* PSA input
* Source-language selection
* Translation generation
* Example PSAs
* Confidence estimation
* Feedback functionality

---

## 22.2 Broader Translation Demo

The project also includes a broader Streamlit-style translation application covering validated translation directions.

The application deliberately exposes only translation directions for which the project has a validated evaluation result.

It does **not** claim to provide a complete multilingual translation matrix.

---

# 23. Application Screenshots

### Translation Directions and Options

![Translation Directions and Options](demo/ekegusii/screenshots/01_translation_directions_and_options.png)

The application allows users to select from the validated translation directions supported by the project.

### English → Ekegusii with Dictionary Hints

![English to Ekegusii Dictionary Hints](demo/ekegusii/screenshots/02_english_to_ekegusii_dictionary_hints.png)

The dictionary-prompted mechanism provides lexical hints during translation.

Example:

> **English:** Farmers should plant early to avoid drought.
> **Ekegusii:** Abaremi bagomba ogokomera bwango kugira abagire omorakera.

### English → Kiswahili

![English to Kiswahili](demo/ekegusii/screenshots/03_english_to_kiswahili.png)

### English → Somali

![English to Somali](demo/ekegusii/screenshots/04_english_to_somali.png)

---

# 24. Deployment Architecture

The deployment components are organized as follows:

```text
User
 │
 ▼
Translation Web Application
 │
 ├───────────────┐
 ▼               ▼
Fine-Tuned       Dictionary /
Transformer      Backend
Models           Translation
 │               │
 └───────┬───────┘
         ▼
 Translation Output
         │
         ▼
 Confidence / Feedback
```

The application source code is available under:

[`demo/`](demo/)

---

# 25. Dictionary-Prompted Translation

The project also investigated dictionary-prompted translation as a complementary approach for low-resource Ekegusii.

The approach incorporates bilingual lexical information into the translation prompt.

The production comparison showed that the dictionary-prompted mechanism achieved:

* **chrF: 54.8**
* **Recall: 0.90**

for the evaluated English → Ekegusii setting.

The approach is documented in:

[`docs/ekegusii_transfer_learning.md`](docs/ekegusii_transfer_learning.md)

This approach is reported separately from the fine-tuned transformer results because it represents a different translation mechanism.

---

# 26. Limitations

The project has several important limitations.

### 1. Limited Parallel Data

Ekegusii remains a highly low-resource translation setting, with limited genuine parallel training material.

### 2. NLLB Language-Tag Constraint

NLLB does not provide a dedicated Ekegusii language tag.

The project therefore uses a documented proxy-tag strategy, which remains an architectural limitation.

### 3. Moderate Translation Quality

The full-scale Ekegusii models achieved:

* NLLB English → Ekegusii: **15.84 BLEU / 40.34 chrF**
* NLLB Kiswahili → Ekegusii: **17.43 BLEU / 42.29 chrF**
* mT5 English → Ekegusii: **13.37 BLEU / 36.14 chrF**
* mT5 Kiswahili → Ekegusii: **13.47 BLEU / 35.86 chrF**

These results demonstrate improvement over the initial experiments but also show that the system is not yet equivalent to a high-resource production translation system.

### 4. Human Evaluation

The planned structured 100+ sentence human evaluation was not completed.

Current human evaluation is preliminary and qualitative.

### 5. GPU Constraints

Shared and constrained GPU access limited:

* The number of training iterations
* Hyperparameter experimentation
* Larger model experiments
* Extensive ablation studies

---

# 27. Challenges Faced

Several technical and research challenges were encountered throughout the project.

### GPU and Infrastructure

Transformer training required significant GPU resources, and environment configuration and compilation issues had to be resolved before full-scale training.

### API Quotas

Production translation using external translation services encountered quota limitations.

The project handled this using a documented fallback strategy rather than silently mixing undocumented translation sources.

### Low-Resource Language Data

The scarcity of genuine Ekegusii parallel data required:

* Synthetic augmentation
* Dictionary resources
* Transfer learning
* Native-speaker validation
* Multiple backend comparisons

### Dictionary Sourcing

Bilingual resources for low-resource languages were difficult to locate and validate.

Resources were therefore examined and selected based on their suitability for the translation task.

### Model Degeneration

Some model checkpoints produced repetitive or degenerate output.

These cases were investigated manually rather than relying only on automated evaluation metrics.

### Data Quality

The project required multiple rounds of:

* Deduplication
* Language detection
* Junk filtering
* Relevance checking
* Translation validation
* Dataset reconciliation

---

# 28. Reproducibility

The repository contains the major components required to reproduce the project pipeline.

### Install Dependencies

```bash
pip install -r requirements.txt
```

### Run Data Validation

For example:

```bash
python scripts/validate_psa_csv.py <path-to-dataset>
```

### Run the Synthetic Data Pipeline

The original generation pipeline is available under:

[`src/`](src/)

Main controller:

```bash
python src/pipeline.py
```

### Run the Fine-Tuning Notebooks

The full-scale experiments are available under:

[`notebooks/full_pipeline/`](notebooks/full_pipeline/)

including:

* `01_NLLB_Transfer_Learning.ipynb`
* `02_mT5_Transfer_Learning.ipynb`
* `PSA_Dataset_EDA_modeling.ipynb`

### Run the Demo

For the main demo:

```bash
pip install -r demo/requirements-deploy.txt
python demo/app.py
```

For the Ekegusii demo:

```bash
cd demo/ekegusii
pip install -r requirements.txt
streamlit run app.py
```

Additional requirements and backend configuration are documented in:

[`demo/README.md`](demo/README.md)

and:

[`demo/ekegusii/README.md`](demo/ekegusii/README.md)

---

# 29. Documentation

The repository contains detailed documentation for every major stage of the project.

| Document                                                                                     | Description                             |
| ---------------------------------------------------------------------------------------------- | --------------------------------------- |
| [`docs/week_1_report_data_collection.md`](docs/week_1_report_data_collection.md)             | Data collection and curation            |
| [`docs/week_2_report_EDA_and_data_cleaning.md`](docs/week_2_report_EDA_and_data_cleaning.md) | Data processing and EDA                 |
| [`docs/week_3_report_model_building.md`](docs/week_3_report_model_building.md)               | Transfer learning and modeling          |
| [`docs/week4_swahili_dholuo_summary.md`](docs/week4_swahili_dholuo_summary.md)               | Kiswahili and Dholuo backend evaluation |
| [`docs/results_summary.md`](docs/results_summary.md)                                         | Consolidated experimental results       |
| [`docs/human_evaluation.md`](docs/human_evaluation.md)                                       | Human evaluation                        |
| [`docs/translation_qa_methodology.md`](docs/translation_qa_methodology.md)                   | Translation quality assurance           |
| [`docs/ekegusii_transfer_learning.md`](docs/ekegusii_transfer_learning.md)                   | Ekegusii transfer-learning experiments  |
| [`docs/FINAL_Report& Documention.md`](docs/FINAL_Report&%20Documention.md)                   | Final project report                    |
| [`docs/PSA_Group1_Poster_Portrait.pdf`](docs/PSA_Group1_Poster_Portrait.pdf)                 | Project poster                          |

---

# 30. Key Results Summary

The main findings of the project can be summarized as follows:

| Area                                      | Key Result                                |
| ------------------------------------------ | ------------------------------------------ |
| Final dataset                             | **29,609 PSA records**                    |
| Real data                                 | **14,609 records**                        |
| Synthetic data                            | **15,000 records**                        |
| Main models                               | **mT5-small and NLLB-200-distilled-600M** |
| Best full-scale NLLB direction            | Kiswahili → Ekegusii                      |
| Best NLLB BLEU                            | **17.43**                                 |
| Best NLLB chrF                            | **42.29**                                 |
| Best mT5 BLEU                             | **77.99** for English → Kiswahili         |
| Best mT5 chrF                             | **85.78** for English → Kiswahili         |
| Best evaluated broader Ekegusii backend   | Dictionary-prompted                       |
| Dictionary-prompted Ekegusii chrF         | **54.8**                                  |
| Best Somali chrF                          | **83.1**                                  |
| Best Dholuo chrF                          | **53.7**                                  |
| Structured 100+ sentence human evaluation | **Not yet completed**                     |
| Deployment                                | **Working translation demos**             |

---

# 31. Project Contributions

The project contributes:

1. A curated Kenyan PSA dataset spanning five public-service domains.
2. A controlled synthetic PSA augmentation pipeline.
3. Transfer-learning experiments for low-resource Ekegusii translation.
4. Fine-tuned mT5 and NLLB models.
5. Comparative evaluation of multiple translation backends.
6. Character-level evaluation using chrF for a morphologically rich low-resource language.
7. Native-speaker-informed validation.
8. Error analysis of real model outputs.
9. Working translation demonstrations.
10. Reproducible project documentation and experiment records.

---

# 32. Conclusion

This project demonstrates the challenges and possibilities of applying multilingual machine translation to a low-resource Kenyan language.

The experiments show that additional data, transfer learning, decoding improvements and targeted lexical resources can substantially improve Ekegusii translation quality. The full-scale mT5 experiment improved English → Ekegusii from **3.68 BLEU / 21.43 chrF** in the lighter experiment to **13.37 BLEU / 36.14 chrF** in the full-scale run.

NLLB achieved **17.43 BLEU / 42.29 chrF** for Kiswahili → Ekegusii in the full-scale evaluation.

The broader backend comparison also demonstrated strong performance for higher-resource directions, including English → Somali and English → Kiswahili.

At the same time, the project confirms that Ekegusii remains challenging because of limited parallel data, the absence of a dedicated NLLB language tag, and limited automated evaluation resources.

The resulting system should therefore be understood as a **proof-of-concept and research-oriented digital public good**, rather than a fully production-grade translation service.

---

# 33. License

This project is released under the **MIT License**.

See [`LICENSE`](LICENSE) for the full license terms.
