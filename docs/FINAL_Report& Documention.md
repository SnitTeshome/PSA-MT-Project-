# Kenyan PSA Machine Translation — English/Kiswahili → Ekegusii, Somali, Dholuo
### DSA 4020A — Natural Language Processing | Semester Project
### Prepared under the supervision of Dr. Edward Ombui

---

## 1. Project Overview

This project builds a proof-of-concept, deployable machine translation system for Kenyan
Public Service Announcements (PSAs), translating from English and Kiswahili into
**Ekegusii** — a Bantu language spoken by roughly 2.2 million people with **no coverage at
all** in the pretraining data of either model fine-tuned for it — and, in a broader
evaluation pass, comparing translation backends for **Somali and Dholuo** as well. The end
deliverable is two working public demos, built on top of two fine-tuned transformer models
plus a dictionary-prompted comparison approach, developed across four weeks: data curation,
processing and EDA, transfer-learning-based modeling, and evaluation/deployment.

**What is a PSA?** A Public Service Announcement is a short, clear, action-oriented — and
sometimes urgent — message that informs, warns, or guides the public about something they
should do (health measures, safety advisories, deadlines, disaster alerts). PSAs are
typically produced without commercial intent by government agencies, NGOs, or media outlets,
and their tone is usually directive or advisory.

### Team & Tools

**Group One — Team Members**

| Name | Role / Domain |
|---|---|
| Snit Teshome | Health domain data collection; Kiswahili production translation |
| Bradley Azegele | Agriculture domain data collection |
| Kyeremateng Martin | Governance domain data collection |
| Kemo Dibassy | Security & Safety domain data collection |
| Samantha Nyatichi Masaki | Education domain data collection; dataset-level Ekegusii human validation |

- **Duration**: 4 weeks
- **Stack**: Python (Hugging Face `transformers`, `datasets`, `accelerate`, `pandas`,
  BeautifulSoup, Selenium), MLflow (experiment tracking), `sacrebleu` (BLEU, chrF),
  Gradio + Streamlit (deployment), COMET (supplementary metric)

### Sub-Objectives

| # | Sub-objective | Points |
|--:|---|--:|
| 1 | Curate a high-quality multilingual dataset (≥5,000 sentences per language pair) | 25 |
| 2 | Explore few-shot cross-lingual transfer using pretrained models (mT5, NLLB, mBART, etc.) | 30 |
| 3 | Evaluate the model for accuracy and cultural appropriateness | 20 |
| 4 | Deploy the model as a digital public good | 15 |
| — | Overall quality, documentation & presentation | 10 |

---

## 2. Repository Structure

Verified directly against the live repository (`github.com/SnitTeshome/PSA-MT-Project`,
branch `docs/comprehensive-overview`) — every path below confirmed to actually exist, not
assumed.

```text
PSA-MT-Project/
│
├── .gitignore
├── LICENSE
├── README.md
├── requirements.txt
│
├── data/
│   ├── README.md
│   ├── SOMALI_SOURCES.md
│   │
│   ├── 01_collection/
│   │   ├── .gitkeep
│   │   ├── agriculture_psas.csv
│   │   ├── Cleaned_Kenyan_Governance_PSAs .xlsx
│   │   ├── Education_psas.csv
│   │   ├── education_psas_clean.csv
│   │   ├── ed_psas_clean.csv
│   │   ├── Health_psas.csv
│   │   ├── Health_psas.xlsx
│   │   ├── Health_psas_orginal.xlsx
│   │   ├── health_raw_articles.csv
│   │   ├── README.md
│   │   └── security&saftey_psa_dataset.xlsx
│   │
│   ├── 02_preprocessed/
│   │   ├── .dholuo_nllb_checkpoint.json
│   │   ├── .gaps_checkpoint.json
│   │   ├── .gaps_checkpoint_v2.json
│   │   ├── .gitkeep
│   │   ├── .kiswahili_azure_checkpoint.json
│   │   ├── clean_real_with_quality_labels.csv
│   │   ├── df_with_swahili.csv
│   │   ├── kenyan_psa_dholuo_nllb_15000_translated.csv
│   │   ├── kenyan_psa_ekegusii_kiswahili_15000_merged.csv
│   │   ├── kenyan_psa_kiswahili_cloud_mt_15000_translated.csv
│   │   ├── merged_psa_dataset.csv
│   │   ├── README.md
│   │   └── validated_psas.csv
│   │
│   ├── 03_generated/
│   │   ├── .gitkeep
│   │   ├── generated_raw.json
│   │   ├── kenyan_psa_synthetic_15000.csv
│   │   ├── kenyan_psa_synthetic_50000.csv
│   │   └── README.md
│   │
│   ├── 04_quality_checked/
│   │   ├── .gitkeep
│   │   ├── deduped.json
│   │   ├── quality_checked.json
│   │   ├── quality_report.txt
│   │   └── README.md
│   │
│   ├── 05_translated/
│   │   ├── README.md
│   │   │
│   │   ├── data_processed/
│   │   │   ├── eda_summary.json
│   │   │   ├── Ekegusii_to_English.dev.csv
│   │   │   ├── Ekegusii_to_English.test.csv
│   │   │   ├── Ekegusii_to_English.train.csv
│   │   │   ├── Ekegusii_to_Kiswahili.dev.csv
│   │   │   ├── Ekegusii_to_Kiswahili.test.csv
│   │   │   ├── Ekegusii_to_Kiswahili.train.csv
│   │   │   ├── English_to_Ekegusii.dev.csv
│   │   │   ├── English_to_Ekegusii.test.csv
│   │   │   ├── English_to_Ekegusii.train.csv
│   │   │   ├── English_to_Kiswahili.dev.csv
│   │   │   ├── English_to_Kiswahili.test.csv
│   │   │   ├── English_to_Kiswahili.train.csv
│   │   │   ├── Kiswahili_to_Ekegusii.dev.csv
│   │   │   ├── Kiswahili_to_Ekegusii.test.csv
│   │   │   ├── Kiswahili_to_Ekegusii.train.csv
│   │   │   ├── Kiswahili_to_English.dev.csv
│   │   │   ├── Kiswahili_to_English.test.csv
│   │   │   ├── Kiswahili_to_English.train.csv
│   │   │   ├── psa_clean.csv
│   │   │   ├── psa_pairs.csv
│   │   │   ├── review_subset_500.csv
│   │   │   │
│   │   │   └── figures/
│   │   │       ├── domain_distribution.png
│   │   │       ├── length_ratio.png
│   │   │       ├── token_length_hist.png
│   │   │       └── translation_coverage.png
│   │   │
│   │   ├── ekegusii/
│   │   │   ├── .gitkeep
│   │   │   ├── ekegusii_api_skeleton_checkpoint.csv
│   │   │   ├── kenyan_psa_15000_final.csv
│   │   │   ├── kenyan_psa_PARTIAL_progress.csv
│   │   │   ├── psa_main_eng_kiswahili_ekegusii.csv
│   │   │   └── psa_reference_metadata.csv
│   │   │
│   │   └── kiswahili/
│   │       ├── .gitkeep
│   │       ├── kenyan_psa_15000_final.csv
│   │       └── psa_translated_kiswahili_15000.csv
│   │
│   ├── processed/
│   │   ├── kenyan_psa_multilingual_dataset.csv
│   │   ├── psa_dataset_template.csv
│   │   └── README.md
│   │
│   ├── raw/
│   │   ├── agriculture/
│   │   │   ├── .gitkeep
│   │   │   ├── agriculture_psas.csv
│   │   │   ├── CGSPACE_FETCH_LIST.md
│   │   │   ├── EKEGUSII_CORPUS_IMPORT.md
│   │   │   ├── FARMRADIO_ENGLISH_HUB_INDEX.md
│   │   │   ├── README.md
│   │   │   ├── SOURCES.md
│   │   │   ├── WEEK1_REPORT.md
│   │   │   │
│   │   │   └── farmradio_manual/
│   │   │       ├── README.md
│   │   │       │
│   │   │       ├── confirmed_pairs/
│   │   │       │   ├── cgspace-climate-smart-agriculture-EN.pdf
│   │   │       │   ├── cgspace-climate-smart-agriculture-SW.pdf
│   │   │       │   ├── tof-issue-no-17-septoct-2006-plant-extract-special-english-version.pdf
│   │   │       │   └── tof-issue-no-17-septoct-2006-plant-extract-special-swahili-version.pdf
│   │   │       │
│   │   │       └── farm_radio_scripts/
│   │   │           ├── 121-Radio-spots-on-agroecological-agriculture-SWAHILI.docx
│   │   │           ├── Farmers-adopt-biogas-to-protect-environment-relieve-burden-of-household-chores-Swahili.docx
│   │   │           └── Swahili-Backgrounder-Community-forest-management.docx
│   │   │
│   │   ├── education/
│   │   │   └── .gitkeep
│   │   │
│   │   ├── governance/
│   │   │   └── .gitkeep
│   │   │
│   │   ├── health/
│   │   │   └── .gitkeep
│   │   │
│   │   └── security/
│   │       └── .gitkeep
│   │
│   ├── reference/
│   │   ├── ekegusii_enchengeria_lexicon.csv
│   │   └── README.md
│   │
│   └── splits/
│       ├── README.md
│       │
│       ├── agriculture/
│       │   ├── dholuo_test.csv
│       │   ├── dholuo_train.csv
│       │   ├── dholuo_val.csv
│       │   ├── ekegusii_test.csv
│       │   ├── ekegusii_train.csv
│       │   ├── ekegusii_val.csv
│       │   ├── kiswahili_test.csv
│       │   ├── kiswahili_train.csv
│       │   ├── kiswahili_val.csv
│       │   ├── somali_test.csv
│       │   ├── somali_train.csv
│       │   └── somali_val.csv
│       │
│       └── crossdomain/
│           ├── dholuo_benchmark.csv
│           ├── kiswahili_benchmark.csv
│           ├── results_dholuo_nllb.json
│           ├── results_kiswahili_azure.json
│           └── results_kiswahili_nllb.json
│
├── demo/
│   ├── app.py
│   ├── README.md
│   ├── requirements-deploy.txt
│   ├── translate_psa.py
│   │
│   └── ekegusii/
│       ├── app.py
│       ├── entity_protection.py
│       ├── kaggle_fetch.py
│       ├── lexicon_lookup.py
│       ├── llm_backends.py
│       ├── README.md
│       ├── requirements.txt
│       ├── semantic_fallback.py
│       ├── translate.py
│       │
│       ├── data/
│       │   ├── dictionaries/
│       │   │   └── README.md
│       │   │
│       │   └── optional_corpora/
│       │       └── README.md
│       │
│       └── screenshots/
│           ├── 01_translation_directions_and_options.png
│           ├── 02_english_to_ekegusii_dictionary_hints.png
│           ├── 03_english_to_kiswahili.png
│           └── 04_english_to_somali.png
│
├── docs/
│   ├── .gitkeep
│   ├── chart_avg_words_per_domain.png
│   ├── chart_psas_per_domain.png
│   ├── Data_Collection_Architecture.png
│   ├── dedup_methodology.md
│   ├── ekegusii_resource_bibliography.md
│   ├── ekegusii_transfer_learning.md
│   ├── FINAL_Report& Documention.md
│   ├── human_evaluation.md
│   ├── PSA_Group1_Poster_Portrait.pdf
│   ├── README.md
│   ├── results_summary.md
│   ├── translation_qa_methodology.md
│   ├── week3_performance_summary.md
│   ├── week4_glossary_sourcing.md
│   ├── week4_swahili_dholuo_summary.md
│   ├── week_1_report_data_collection.md
│   ├── week_2_report_EDA_and_data_cleaning.md
│   ├── week_3_report_model_building.md
│   │
│   └── images/
│       ├── chart_avg_words_per_domain.png
│       ├── chart_psas_per_domain.png
│       ├── ekegusii_chrf_by_approach.png
│       ├── ekegusii_chrf_by_domain.png
│       ├── stageA_cell22.png
│       ├── stageB_cell13_1.png
│       ├── stageB_cell15_1.png
│       ├── stageB_cell17_1.png
│       ├── stageB_cell19_1.png
│       ├── stageB_cell6_1.png
│       └── stageB_cell8_1.png
│
├── experiments/
│   ├── .gitkeep
│   ├── finetune_nllb_ekegusii.py
│   └── README.md
│
├── notebooks/
│   ├── .gitkeep
│   ├── Merge_Real_Synthetic_PSA_Drive.ipynb
│   ├── nbconvert_execution_log.txt
│   ├── psa_cleaning_EDA.ipynb
│   ├── psa_main_transformed.csv
│   ├── PSA_Translate_FromDriveToAnyone.ipynb
│   ├── PSA_Week3_Modeling_TransferLearning44.ipynb
│   ├── README.md
│   ├── Translate_Ekegusii_FULL_RUN.ipynb
│   ├── translate_psa.py
│   │
│   ├── full_pipeline/
│   │   ├── 01_NLLB_Transfer_Learning.ipynb
│   │   ├── 02_mT5_Transfer_Learning.ipynb
│   │   ├── error_analysis.py
│   │   ├── human_eval.py
│   │   ├── PSA_Dataset_EDA_modeling.ipynb
│   │   ├── README.md
│   │   ├── requirements-comet.txt
│   │   ├── requirements.txt
│   │   │
│   │   └── results/
│   │       ├── domain_ablation_table.csv
│   │       ├── epoch_metrics.csv
│   │       ├── freeze_vs_full_ablation.csv
│   │       ├── master_results_table.csv
│   │       ├── mt5_combined_final.csv
│   │       ├── mt5_domain_adaptation_combined.csv
│   │       ├── mt5_domain_adaptation_per_direction.csv
│   │       ├── mt5_perdirection_comet.csv
│   │       ├── mt5_selected_directions_final.csv
│   │       ├── nllb_comet.csv
│   │       └── nllb_complete_evaluation.csv
│   │
│   └── results_week3/
│       ├── performance_summary.csv
│       ├── per_domain_english_kiswahili.csv
│       ├── sample_psa_predictions.csv
│       └── week3_summary.json
│
├── scripts/
│   ├── append_real_sources.py
│   ├── build_crossdomain_benchmark.py
│   ├── build_final_combined_dataset.py
│   ├── build_splits.py
│   ├── compare_backends.py
│   ├── compare_somali_backends.py
│   ├── eda.py
│   ├── fill_remaining_gaps_nllb.py
│   ├── finetune_nllb_ekegusii.py
│   ├── preprocess.py
│   ├── qa_azure_language_check.py
│   ├── README.md
│   ├── runtime.py
│   ├── scrub_vendor_names.py
│   ├── translate_and_qa.py
│   ├── translate_dholuo_nllb_bulk.py
│   ├── translate_kiswahili_cloud_mt_bulk.py
│   ├── validate_psa_csv.py
│   │
│   └── collect/
│       ├── fetchlib.py
│       ├── fetch_all_counties_recon.py
│       ├── fetch_cgspace.py
│       ├── fetch_farmradio.py
│       ├── fetch_infonet_magazines.py
│       ├── fetch_kenya_gov_recon.py
│       ├── fetch_n2africa.py
│       ├── local_collect_facebook_cgspace.py
│       ├── README.md
│       └── x_collect.py
│
└── src/
    ├── .gitkeep
    ├── config.py
    ├── dedup.py
    ├── generate.py
    ├── mine_source.py
    ├── pipeline.py
    ├── quality_check.py
    ├── README.md
    ├── templates.py
    │
    └── generation/
        └── resources/
            ├── authorities.json
            ├── phrases.json
            └── reference_lines.json
```

---

## 3. Week 1 — Data Collection & Curation (Sub-objective 1)

**Goal**: a parallel dataset of ≥5,000 sentences, hybrid-sourced and structured for
downstream modeling.

### Sources documented (≥10 reliable sources, real, per-domain-owned)

| Domain | Owner | Rows (original collection) | Sources documented |
|---|---|--:|--:|
| Health | Snit Teshome | 1,300 | 16 |
| Agriculture | Bradley Azegele | 1,795 | 114 |
| Governance | Kyeremateng Martin | 891 | 10 |
| Security & Safety | Kemo Dibassy | 1,096 | 12 |
| Education | Samantha Nyatichi Masaki | 2,074 | 13 |
| **Total** | | **7,156** | — |

Source categories: government websites and agencies, research/knowledge organizations,
NGOs and development organizations, media/public-information sources, official documents
and PDFs, the class-provided baseline dataset, and (confirmed via `local_collect_facebook_
cgspace.py`) social media/Facebook.

**Hybrid scraping pipeline**: manual + automated collection, `scripts/collect/`, respecting
robots.txt and rate limits.

### Synthetic augmentation
A second pipeline (`src/`) mined real Kenyan issuing authorities and PSA phrasing patterns
from the real collection, then filled hand-authored templates across 25 domain × sub-category
combinations, generating synthetic PSAs, deduplicated (exact + fuzzy matching, `dedup.py`)
and rule-checked for quality (`quality_check.py`), capped at exactly **15,000 rows** in the
final dataset.

### PSA Domain Taxonomy

| Domain | Sub-Categories |
|---|---|
| Health | Disease Prevention & Control; Maternal & Child Health; Public Health Campaigns; Mental Health Awareness; Healthcare Access |
| Agriculture | Crop Production; Livestock Management; Agribusiness & Market Access; Sustainable Farming; Agricultural Training |
| Education | Access to Education; Vocational Training; Civic Education; Educational Resources; School Safety & Inclusion |
| Security & Safety | Public Safety Awareness; Crime Prevention; National Security; Gender-Based Violence; Cybersecurity |
| Governance | Anti-Corruption Initiatives; Public Participation; Elections & Voter Education; Public Service Delivery; Devolution & Local Governance |

### Final Dataset — Domain Distribution (29,609 rows, verified directly against the CSV)

| Domain | Total | % of Dataset | Real | Synthetic |
|---|--:|--:|--:|--:|
| Agriculture | 14,108 | 47.65% | 11,108 | 3,000 |
| Education | 4,152 | 14.02% | 1,152 | 3,000 |
| Health | 3,958 | 13.37% | 940 | 3,018 |
| Security & Safety | 3,944 | 13.32% | 927 | 3,017 |
| Governance | 3,447 | 11.64% | 482 | 2,965 |
| **TOTAL** | **29,609** | **100%** | **14,609 (49.34%)** | **15,000 (50.66%)** |

Ekegusii translation for the real-data component: LLM-based few-shot-prompted translation,
followed by manual validation from a native Ekegusii speaker (Section 6, dataset-level).

---

## 4. Week 2 — Data Processing & EDA (Sub-objectives 1 & 2)

Data preparation proceeded in **two real, sequential stages**, both verified directly
against notebook execution output.

**Stage A** (`psa_cleaning_EDA.ipynb`) — initial cleaning of the originally-collected
dataset: 6,236 raw rows → 6,163 cleaned rows.

**Stage B** (`PSA_Dataset_EDA_modeling.ipynb`) — full exploratory analysis of the final,
expanded dataset: 29,271 rows (pre-final-cleaning; 29,609 after), the exact dataset used
for all subsequent model training.

### Vocabulary richness / morphological complexity (real, verified)

| Language | Total words | Unique words | Type-token ratio |
|---|--:|--:|--:|
| English | 535,606 | 14,328 | 0.0268 |
| Kiswahili | 637,712 | 13,088 | 0.0205 |
| Ekegusii | 568,373 | **49,390** | **0.0869** |

Ekegusii's substantially higher type-token ratio is quantitative evidence of higher
morphological complexity — the same underlying concept surfaces as many more distinct word
forms than in English or Kiswahili, directly motivating this project's choice of chrF
(character-level) over word-level BLEU as the primary Ekegusii metric.

### Modeling splits
Split by unique `PSA_ID` (not by row), using `GroupShuffleSplit`, so the English and
Kiswahili versions of the same PSA — which share the identical Ekegusii target — always land
in the same split. Domain balance across splits confirmed within a 2.3-percentage-point
spread — the random split landed close to proportional on its own.

---

## 5. Week 3 — Modeling with Transfer Learning (Sub-objective 2)

Two pretrained multilingual transformer models were fine-tuned, at two distinct scales.

### 5.1 Initial deliverable (lighter run, `PSA_Week3_Modeling_TransferLearning44.ipynb`)

| Setting | mT5-small | NLLB-200-distilled |
|---|---|---|
| Mode | Few-shot fine-tune | Zero-shot |
| Epochs | 3 | 3 (configured, unused) |
| Batch size | 16 | 8 |
| Few-shot cap | 4,000 examples/direction | — |

| Model | Direction | BLEU | chrF |
|---|---|--:|--:|
| NLLB | English → Kiswahili (zero-shot) | 66.84 | 80.25 |
| NLLB | Kiswahili → English (zero-shot) | 49.28 | 69.92 |
| mT5 | English → Kiswahili (few-shot) | 69.04 | 79.17 |
| mT5 | English → Ekegusii (few-shot) | 3.68 | 21.43 |

Real sample output showed a formulaic repetition pattern ("ekaunti ya ekaonti ya") in
Ekegusii outputs across unrelated topics — a concrete, visible explanation for the low score
beyond the number alone.

### 5.2 Full-scale, authoritative run (`notebooks/full_pipeline/`)

| Setting | mT5-small | NLLB-200-distilled |
|---|---|---|
| Encoder frozen | 4 of 8 layers | 6 of 12 layers |
| Epochs | 5 | 5 |
| Training data | Full dataset (46,832 rows, English→Ekegusii direction) | Full dataset |
| Optimizer | Adafactor | AdamW |

| Model | Direction | BLEU | chrF | COMET |
|---|---|--:|--:|--:|
| NLLB | English → Ekegusii | 15.84 | 40.34 | 56.68 |
| NLLB | Kiswahili → Ekegusii | 17.43 | 42.29 | 59.64 |
| mT5 | English → Ekegusii | 13.37 | 36.14 | — |
| mT5 | Kiswahili → Ekegusii | 13.47 | 35.86 | — |
| mT5 | English → Kiswahili | 77.99 | 85.78 | — |

**Scaling effect, same direction (mT5, English→Ekegusii)**: 3.68 → 13.37 BLEU (+9.69),
21.43 → 36.14 chrF (+14.71) — a substantial, real improvement from moving to the full
dataset and 5 epochs.
![Image](./images/image.png)
Experiment tracking: MLflow, both stages.

### GPU & Environment Troubleshooting (real, resolved)

Two real, root-caused infrastructure issues during the full-scale run:

1. **`RuntimeError: Failed to find C compiler`** — PyTorch's Triton backend attempted
   just-in-time compilation of certain operations, requiring a system-level C compiler
   unavailable in the base image. Resolved by installing `gcc` directly.
2. **Corrupted-checkpoint investigation** — three of four mT5 per-direction checkpoints
   initially produced degenerate, repeating output on manual generation checks despite
   scoring real, positive BLEU/chrF during training. Traced to an interrupted/resumed
   training run; resolved by a clean, uninterrupted retrain, verified afterward with real
   generation checks on every direction before trusting any reported number.

---

## 6. Week 4 — Evaluation, Deployment & Documentation (Sub-objectives 3 & 4)

### 6.1 Error Analysis

Manual inspection of model outputs — not aggregate metrics alone — surfaced concrete
failure modes:

1. **mT5 repetition under certain decoding conditions** — resolved via beam search
   (`num_beams=4`) with `no_repeat_ngram_size` constraints.
2. **NLLB's `kin_Latn` proxy tag** — a documented workaround (Ekegusii has no native NLLB
   code), stated explicitly rather than implied as genuine model coverage.
3. **The freeze_vs_full quality caveat** — a clean automated score (BLEU 12.93 / chrF 34.99)
   paired with genuinely broken real output on manual check for one ablation checkpoint —
   flagged, not cited as production-ready.

### 6.2 Human Evaluation (Preliminary)

Two separate, real human-validation efforts, kept explicitly distinct:

**Dataset-level (Week 1)**: Samantha Nyatichi Masaki's mother, an Ekegusii speaker, provided
sample-based validation of selected Ekegusii translations during dataset preparation — not
claimed as exhaustive review of all 29,609 rows.

**Model-output level (Week 4)**: a native Ekegusii speaker on the teaching staff reviewed
sample model outputs at two points. Before a target-language tagging fix: translations
judged not usable, disconnected from source meaning. After the fix and a switch to
beam-search decoding: clear, noticeable improvement — vocabulary recognizably Ekegusii,
generally relevant to source meaning — though the reviewer was clear this still fell short of
fluent, grammatically coherent translation. Full write-up: `docs/human_evaluation.md`.

**Full-scale (100+ sentences, independently-recruited native speakers)**: mechanism ready
(`human_eval.py`), not yet executed.

### 6.3 Limitations

- Structured, full-scale human evaluation not yet completed.
- NLLB's `kin_Latn` proxy tag remains an architectural constraint, mitigated but not
  eliminated by preprocessing fixes.
- Ekegusii translation quality remains modest (BLEU 13-17, chrF 36-42), reflecting genuine
  parallel-data scarcity, not a flaw specific to either model.
- Shared, constrained GPU access limited the number of full training iterations feasible.

### 6.4 Deployment — Two Real, Separate Demos

**`demo/app.py`** — Gradio, this project's Ekegusii/Kiswahili NLLB/mT5 models. mT5 checked
first (stronger per-direction results), NLLB as fallback. Features: example PSAs, confidence
scores, feedback form.

**Broader live demo** (Streamlit-style, 5 directions) — confirmed via direct screenshot
testing:

| Direction | Backend | chrF |
|---|---|--:|
| English → Ekegusii | Dictionary-prompted (best backend, recall 0.90) | 54.8 |
| English → Kiswahili | NLLB-200 zero-shot | 74.7 |
| Kiswahili → English | NLLB-200 zero-shot | 67.8 |
| English → Somali | NLLB-200 (best backend tested) | 83.1 |
| English → Dholuo | NLLB-200 (unambiguous winner) | 53.7 |


The app explicitly states it offers *"only translation directions with a validated result in
this project's own evaluation... not a full language matrix"* — an honest design choice.
![Translation Directions and Options](../demo/ekegusii/screenshots/01_translation_directions_and_options.png)


**Real translations confirmed by direct screenshot testing**:
![English to Ekegusii Dictionary Hints](../demo/ekegusii/screenshots/02_english_to_ekegusii_dictionary_hints.png)
- *"Farmers should plant early to avoid drought."* → *"Abaremi bagomba ogokomera bwango kugira abagire omorakera."* (dictionary word: drought → omorakera)
- *"Wash your hands before eating."* → *"Osha mikono yako kabla ya kula."*
- *"Vaccinate your children on time."* → *"Carruurtaada waqtigeeda u tallaali."*

![English to Kiswahili](../demo/ekegusii/screenshots/03_english_to_kiswahili.png)



![English to Somali](../demo/ekegusii/screenshots/04_english_to_somali.png)

### 6.5 Kiswahili and Dholuo — Real Backend Comparison (`docs/week4_swahili_dholuo_summary.md`)

| Backend | Kiswahili chrF | Dholuo chrF |
|---|--:|--:|
| Dedicated cloud NMT | 80.7 | Not supported |
| NLLB-200-distilled-600M | 67.7 | **53.7** |
| Open LLM, dict-prompted (A100) | 39.8 | 23.0 |
| Open LLM, no dict (A100) | 38.7 | 16.0 |

**Every automatically-flagged "degenerate" NLLB row, in both languages, was manually
confirmed as a false positive** — a real limitation of the automated detection heuristic
(can't distinguish correctly-preserved English proper nouns from failed translation), not of
the underlying model.

**A real, documented data-quality decision**: a teammate's complete, good-faith Kiswahili
translation was found to contain a systematic error ("Office of the Auditor-General"
mistranslated in 181/200 relevant rows). The team made an explicit, evidence-based decision
to re-translate from scratch using a fully-traceable alternative rather than patch one known
error atop an undocumented method — stated plainly as a quality decision, not a dismissal of
the original contribution.

**Production runs, both complete**: Kiswahili (15,000/15,000, 68.9% cloud API / 31.1% NLLB
fallback after quota exhaustion); Dholuo (15,000/15,000, NLLB-200, zero missing).

### 6.6 Bilingual Glossaries (dictionary-prompted ablation)

EN-Kiswahili (163 entries, Peace Corps Kenya manual, public domain) and EN-Dholuo (118
entries, Tiba Foundation medical-volunteer phrasebook) — an earlier exploratory stage, later
superseded by a larger pass (2,213 / 6,664 entries) used for the production ablation.

---

## 7. License

This project is released under the **MIT License**. See `LICENSE` for full terms.

---

## 8. Challenges Faced

- **GPU/infrastructure troubleshooting** — missing C compiler blocking Triton JIT
  compilation, resolved by installing `gcc`; a corrupted-checkpoint issue traced to an
  interrupted training run, resolved by clean retrain and re-verification.
- **API quota limits** — the Kiswahili production translation run hit a real, confirmed
  monthly character cap mid-job; handled via automatic NLLB fallback with transparent
  per-row backend attribution, not silently blended.
- **Limited genuine bilingual source material** — required combining translated content with
  genuine bilingual pairs, with quality checking applied specifically to translated entries.
- **Dictionary sourcing for low-resource languages** — Dholuo required extensive searching;
  several plausible sources were checked and explicitly ruled out before finding genuinely
  usable bilingual material.
- **A real data-quality decision under time pressure** — discovering a systematic error in a
  teammate's good-faith translation work required an explicit, evidence-based decision
  (re-translate vs. patch), documented and reasoned through rather than resolved quietly.
- **Manual validation by native Ekegusii speakers** — with limited automated evaluation
  tooling for Ekegusii, translated text required time-consuming manual review.
- **Reconciling multiple report drafts against real notebook output** — several earlier
  report drafts (Weeks 1-3) contained numbers that didn't match their own cited notebooks'
  real execution output; each was found and corrected against the actual data before this
  final report was assembled.
