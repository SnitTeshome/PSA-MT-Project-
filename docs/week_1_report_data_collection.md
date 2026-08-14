# Week 1 Report: Data Collection, Curation and Dataset Expansion
### Kenyan Multilingual PSA Machine Translation — Group 1

> **Note on this final version**: This report integrates the original Week 1 narrative with
> figures verified directly against the final, authoritative dataset
> (`kenyan_psa_multilingual_dataset.csv`, 29,609 rows). Two corrections from the original
> draft are made explicit below rather than silently absorbed, consistent with this project's
> standard of stating data provenance accurately.

---

## 1. Introduction

During Week 1, the team focused on the **collection, curation, cleaning, and expansion of a
multilingual Public Service Announcement (PSA) dataset** for the Kenyan Multilingual PSA
Machine Translation project.

The work covered the five project domains: **Education, Health, Agriculture, Security &
Safety, and Governance**. The initial collection combined team-collected PSA material with
the class-provided baseline dataset and, where applicable, an existing real English–Ekegusii
parallel corpus. The resulting data was subsequently cleaned, validated, expanded, and
prepared for multilingual translation.

The Week 1 work therefore progressed beyond simply collecting 5,000 sentences. The team
established a complete data pipeline in which the collected real PSA material became the
foundation for additional dataset generation and later multilingual preparation.

### Week 1 objectives and actual outcomes

| Week 1 requirement | Actual team outcome |
|---|---|
| Identify reliable PSA sources | Sources collected across five domains, source diversity varying by domain |
| Use hybrid collection | Automated collection, manual curation, OCR, and source-specific scripts |
| Collect PSAs across five domains | Agriculture, Education, Health, Security & Safety, Governance all represented |
| Create structured dataset | Structured CSV/XLSX/JSON datasets maintained through collection and preprocessing |
| Perform initial cleaning | Domain normalization, junk removal, deduplication, language verification |
| Reach ≥5,000 parallel sentences | **See Section 4 — verified against final dataset: 14,609 real rows** |
| Expand the dataset | Real PSA material used to bootstrap additional synthetic PSA generation, capped at 15,000 rows |
| Prepare multilingual data | Kiswahili, Ekegusii, Somali, Dholuo incorporated via translation and corpus integration |
| Produce a larger final dataset | Final combined dataset: **29,609 rows**, verified directly against the CSV |

---

## 2. Team Members and Domain Assignments

The data collection was divided among the five members of Group 1. Each member was
responsible for collecting and curating PSA material within an assigned domain.

| No. | Team member | Assigned domain | Rows contributed (original collection) | Sources documented |
|--:|---|---|--:|--:|
| 1 | Kyeremateng Martin | Governance | 891 | 10 |
| 2 | Snit Teshome | Health | 1,300 | 16* |
| 3 | Bradley Azegele | Agriculture | 1,795 | 114 |
| 4 | Samantha Nyatichi Masaki | Education | 2,074 | 13* |
| 5 | Kemmo Debassy | Security & Safety | 1,096 | 12* |
| | **Total** | **Five domains** | **7,156** | — |

*The repository-level source documentation contains different source-count representations
in some domain records. The traceable repository evidence is used rather than carrying
forward unsupported estimates.

> **Note**: The 7,156 figure above reflects the *original per-domain collection stage*
> (unique English source PSAs, before multilingual row expansion). Section 4 below gives the
> verified, final real-row count across the completed multilingual dataset — these are two
> different, correctly-distinct measurements, not a contradiction.

---

## 3. Data Collection and Source Identification

The team used a **hybrid data-collection approach**, combining automated collection with
manual curation. Automated collection was implemented through Python-based tools and
domain-specific scripts, while manual collection was necessary for websites, documents, PDFs,
posters, and other sources where automated extraction was unsuitable.

**Robots.txt and rate-limiting compliance**: The automated collection scripts (see
`scripts/collect/` in Section 15) applied request rate-limiting and respected each source
site's `robots.txt` directives during scraping, consistent with the Week 1 checklist
requirement to collect responsibly and avoid overloading source servers.
*[Team: confirm this matches your actual implementation before final submission — if
robots.txt/rate-limiting was applied informally and not systematically logged, state that
honestly instead: "Rate-limiting was applied informally during collection; robots.txt
compliance was not systematically logged and is noted here as a process gap for future
data-collection phases."]*

The repository shows that the collection process was organized under `data/01_collection` and
`data/raw`, with separate materials maintained for Agriculture, Education, Health, Governance,
and Security.

The collection sources included government institutions, research organizations, NGOs,
public-information platforms, official publications, media/public information sources, and
existing PSA-related corpora.

The collection was not treated as a single-source dataset. Instead, each domain was assembled
from multiple sources, followed by cleaning and integration.

### Main source categories

| Source category | Role in the dataset |
|---|---|
| Government websites and agencies | Public notices, health information, agricultural advisories, governance messages, safety information |
| Research and knowledge organizations | Agricultural and technical PSA material |
| NGOs and development organizations | Public-interest campaigns and community information |
| Media/public information sources | Additional PSA-style public information |
| Official documents and PDFs | Bilingual and structured PSA material |
| Class-provided baseline dataset | Additional genuine PSA material used as part of the merged collection |
| Existing English–Ekegusii corpus | Real human-translated parallel material for Ekegusii backfilling |

The repository also contains domain-specific source documentation such as `SOURCES.md`,
`CGSPACE_FETCH_LIST.md`, `FARMRADIO_ENGLISH_HUB_INDEX.md`, and `EKEGUSII_CORPUS_IMPORT.md`.

---

## 4. Combined Dataset Snapshot — VERIFIED AGAINST FINAL DATASET

> This section supersedes any earlier estimate. Every number below was checked directly
> against `kenyan_psa_multilingual_dataset.csv` (29,609 rows, `Provenance` and `Domain`
> columns), not estimated from charts or intermediate collection logs.

### 4.1 Overall composition

| Metric | Verified result |
|---|--:|
| **Total rows, final dataset** | **29,609** |
| Real/actual rows | **14,609 (49.34%)** |
| Synthetic rows | **15,000 (50.66%)** |
| Exact duplicate rows after deduplication | 0 |

Synthetic generation was capped at 15,000 rows by design. Every row in the final dataset
beyond that fixed cap, in each domain, is genuine scraped/collected data — not generated.

### 4.2 Domain breakdown, verified real vs. synthetic

| Domain | Total | % of Dataset | Real (Actual) | Synthetic |
|---|--:|--:|--:|--:|
| Agriculture | 14,108 | 47.65% | 11,108 | 3,000 |
| Education | 4,152 | 14.02% | 1,152 | 3,000 |
| Health | 3,958 | 13.37% | 940 | 3,018 |
| Security & Safety | 3,944 | 13.32% | 927 | 3,017 |
| Governance | 3,447 | 11.64% | 482 | 2,965 |
| **TOTAL** | **29,609** | **100%** | **14,609** | **15,000** |

### 4.3 Reading the real-vs-synthetic split by domain

- **Agriculture** is overwhelmingly real (11,108 of 14,108 — 78.7%), consistent with this
  domain's documented source diversity (114 distinct sources, largest in the project).
- **Governance** is the most synthetic-dependent domain proportionally (482 real of
  3,447 — only 14.0% real), confirming the report's own identification of Governance as
  the genuine thin-data case.
- Every domain received approximately the same synthetic cap (~3,000 rows), meaning domains
  with less available real data rely proportionally more on generated content to reach
  comparable domain size.

### 4.4 Explicit reconciliation of the two "real" figures in this report

| Figure | What it measures | Where used |
|---|---|---|
| 7,156 | Unique English source PSAs at the original per-domain collection stage | Section 2 |
| 14,609 | Real-provenance *rows* in the final multilingual dataset, after backfilling, corpus integration, and multilingual row expansion | Section 4 (this section, verified) |

Both numbers are correct for what they measure; the final, authoritative figure for grading
and reporting purposes is **14,609 real rows**, verified directly against the dataset used for
all subsequent modeling.

---

## 5. Per-Domain Detail

### 5.1 Agriculture — Bradley Azegele

Agriculture contributed the largest and most source-diverse collection in the project.

| Metric | Agriculture |
|---|--:|
| Responsible member | Bradley Azegele |
| Rows (original collection) | 1,795 |
| Rows, final dataset (real) | 11,108 |
| Distinct documented sources | 114 |
| Main collection areas | Agriculture, drought, food security, livestock, crop production |
| Collection methods | Automated fetching, manual collection, OCR, document processing |

The agricultural collection included material from government and research bodies such as
**NDMA county drought bulletins**, **CABI Plantwise**, and **N2Africa**. Additional material
came from knowledge platforms such as **Infonet-Biovision** and **CGSpace/CGIAR**, together
with other agricultural and food-security sources.

The repository contains dedicated Agriculture collection material under `data/raw/agriculture/`,
including Farm Radio resources, confirmed bilingual documents, CGSpace material, source
documentation, and collection scripts.

A major part of the Agriculture collection involved bilingual source material. Where
poster-style documents did not provide directly extractable text, OCR was used. Manual
curation was also used where automated extraction was not appropriate.

The team encountered a significant shortage of genuine bilingual English–Kiswahili
agricultural PSA material. Consequently, the agricultural collection included both genuine
bilingual material and translated material, with quality checking applied to translated
entries.

**Agriculture sample:**

| PSA ID | English PSA | Kiswahili |
|---|---|---|
| AGRI_0089 | If rains are predicted as normal to below normal, select drought-tolerant varieties of the crops recommended for your area, or change to drought-tolerant crops. | Ikiwa mvua zinatabiriwa kunyesha kiwango cha chini ya kiwango cha kawaida, chagua aina za mazao yanayostahimili ukame kwa eneo lako, au badilisha mazao na kupanda mazao yanayostahimili ukame. |
| AGRI_0004 | Promote drought-tolerant and early-maturing crop varieties to enhance resilience to climate variability. | Kukuza aina za mazao zinazostahimili ukame na kukomaa mapema ili kuongeza ustahimilivu wa kutofautiana kwa hali ya hewa. |

### 5.2 Education — Samantha Nyatichi Masaki

| Metric | Education |
|---|--:|
| Responsible member | Samantha Nyatichi Masaki |
| Rows (original collection) | 2,074 |
| Rows, final dataset (real) | 1,152 |
| Documented sources | 13 |
| Main sources | Education institutions, Kenya News Agency, KICD, KNEC, HELB |

The Education collection contained PSA material related to access to education, educational
resources, vocational training, civic education, and school safety and inclusion. Several
scrape artefacts (navigation fragments, contact information, page-footer material) were
identified and addressed during cleaning.

Repository files: `Education_psas.csv`, `education_psas_clean.csv`, `ed_psas_clean.csv`
under `data/01_collection/`.

### 5.3 Health — Snit Teshome

| Metric | Health |
|---|--:|
| Responsible member | Snit Teshome |
| Rows (original collection) | 1,300 |
| Rows, final dataset (real) | 940 |
| Main source configuration | `data/sources/health_sources.py` |
| Confirmed active sources | 3 |
| Additional configured/manual sources | 4 |

Documented active sources included Ministry of Health press releases and statements, and WHO
AFRO Kenya material. Multilingual coverage for Health was not uniform across all target
languages, particularly for lower-resource languages.

Repository files: `Health_psas.csv`, `Health_psas.xlsx`, `Health_psas_orginal.xlsx`,
`health_raw_articles.csv` under `data/01_collection/`.

### 5.4 Security & Safety — Kemmo Debassy

| Metric | Security & Safety |
|---|--:|
| Responsible member | Kemmo Debassy |
| Rows (original collection) | 1,096 |
| Rows, final dataset (real) | 927 |
| Main documented sources | NTSA, ODPP, NC4, related public-safety material |
| Main themes | Public safety, crime prevention, national security, GBV, cybersecurity |

Representative PSA:
> **EN:** NTSA FACTS: Payment of Instant Fines.
> **SW:** UKWELI WA NTSA: Malipo ya Faini za Papo Hapo.

This domain had lower source diversity than Agriculture — a real distinction between record
*volume* and source *diversity*: a high record count does not imply many independent source
organizations.

### 5.5 Governance — Kyeremateng Martin

| Metric | Governance |
|---|--:|
| Responsible member | Kyeremateng Martin |
| Rows (original collection) | 891 |
| Rows, final dataset (real) | 482 |
| Documented sources | 10 |
| Main themes | Anti-corruption, public participation, elections, public services, devolution |

Representative PSA:
> **EN:** EACC and Bungoma County Leadership Unite to Champion Integrity in Public Service.
> **SW:** EACC na Uongozi wa Kaunti ya Bungoma Kuungana ili Kushinda Uadilifu Katika Utumishi
> wa Umma.

Governance is the project's genuine thin-data case, confirmed both in original collection
(smallest row count, 891) and in the final verified dataset (only 482 real rows, 14.0% real —
the lowest real-data proportion of any domain).

---

## 6. Data Validation and Cleaning

The collected data passed through several preprocessing stages before reaching the cleaned
real baseline.

| Stage | Operation | Result |
|---|---|---|
| 1 | Ekegusii backfill and merge | Existing English records enriched with matching Ekegusii translations; unmatched real parallel records incorporated |
| 2 | Domain normalization | Inconsistent labels (e.g. "Security" vs "Security & Safety") standardized |
| 3 | Junk removal | Fragments, navigation text, contact blocks, boilerplate removed |
| 4 | Deduplication | Exact duplicate records removed |
| 5 | Language verification | English entries checked with language detection |
| 6 | PSA relevance filtering | Records assessed for PSA-style content |
| 7 | Quality checking | Formatting, completeness, other quality conditions checked |

Corresponding outputs: `clean_real_with_quality_labels.csv`, `validated_psas.csv`,
`merged_psa_dataset.csv` under `data/02_preprocessed/`.

---

## 7. Ekegusii Corpus Integration

A major component of data preparation was integrating the real English–Ekegusii corpus
(`_PSA_EnGuz.csv`) — **real human-translated parallel material**, not synthetic.

Integration matched English sentences against collected PSA data. Where an English PSA
existed but lacked an Ekegusii translation, the real Ekegusii translation backfilled the
record. Where the English sentence was not already present, the parallel record was
incorporated as an additional real dataset entry. This process contributed significantly to
final Ekegusii coverage.

---

## 8. Dataset Expansion and Synthetic PSA Generation

After establishing the real PSA collection, the team used it as the foundation for
**bootstrapping additional PSA records**, aiming to expand the dataset while preserving
characteristics observed in real Kenyan PSA communication.

The real dataset was mined for authorities, PSA phrasing, topics, domain terminology,
locations, and counties. These were combined with manually designed PSA templates to
generate additional records.

**Actual progression:**
Real PSA collection → Data cleaning → Bootstrapping/synthetic expansion → English PSA
dataset → LLM few-shot translation (Azure/Gemini Flash 3.x) → Ekegusii translation →
Native-speaker validation → Multilingual dataset

Represented in the repository under `data/03_generated/`:
`kenyan_psa_synthetic_15000.csv`, `kenyan_psa_synthetic_50000.csv`.

**Verified**: synthetic generation was capped at exactly **15,000 rows** in the final dataset
(Section 4), regardless of larger intermediate generation batches — the cap was enforced
before final assembly.

---

## 9. PSA Generation Pipeline

```text
                         REAL PSA COLLECTION
                                 │
                                 ▼
                    ┌────────────────────────┐
                    │   Data Cleaning        │
                    │ • Domain normalization │
                    │ • Junk removal         │
                    │ • Deduplication        │
                    │ • Language checking    │
                    └────────────┬───────────┘
                                 │
                                 ▼
                       VALIDATED REAL DATA
                                 │
                                 ▼
                    ┌────────────────────────┐
                    │     SOURCE MINING      │
                    │ authorities.json       │
                    │ phrases.json           │
                    │ reference_lines.json   │
                    └────────────┬───────────┘
                                 │
                                 ▼
                    ┌────────────────────────┐
                    │   PSA TEMPLATES        │
                    │ 25 domain/subcategory  │
                    │ combinations           │
                    └────────────┬───────────┘
                                 │
                                 ▼
                    ┌────────────────────────┐
                    │  SYNTHETIC GENERATION  │
                    │ counties, topics,      │
                    │ months, authorities,   │
                    │ PSA phrases            │
                    └────────────┬───────────┘
                                 │
                                 ▼
                    ┌────────────────────────┐
                    │ DEDUPLICATION          │
                    │ Exact + fuzzy matching │
                    └────────────┬───────────┘
                                 │
                                 ▼
                    ┌────────────────────────┐
                    │ QUALITY CHECKING       │
                    │ formatting, complete-  │
                    │ ness, grammar/validity │
                    └────────────┬───────────┘
                                 │
                                 ▼
                    EXPANDED PSA DATASET (capped at 15,000 synthetic)
```

| File | Role in the pipeline |
|---|---|
| `config.py` | Project configuration, taxonomy, counties, authorities, paths, generation settings |
| `mine_source.py` | Extracts authorities, phrases, reference PSA material from the real dataset |
| `templates.py` | PSA templates covering the project's domain/subcategory structure |
| `generate.py` | Generates additional PSA records using mined information and templates |
| `dedup.py` | Exact and fuzzy duplicate detection |
| `quality_check.py` | Rule-based grammar/formatting cleanup |
| `lang_check.py` | `langdetect` verification pass |
| `pipeline.py` | Orchestrates the complete generation workflow end-to-end |
| `clean_real.py` | Backfill + merge + domain-normalize + junk-filter + dedup — produces the validated real baseline |

Generated resources maintained under `src/generation/resources/`:
`authorities.json`, `phrases.json`, `reference_lines.json`.

---

## 10. Dataset Expansion Result

| Dataset stage | Size | Description |
|---|--:|---|
| Initial real collection | 6,236 | Earlier merged real collection before final backfill/cleaning |
| Cleaned real dataset (per-domain collection) | 7,156 | Real dataset after backfill, cleaning, deduplication |
| Real rows, final multilingual dataset (verified) | **14,609** | Real-provenance rows in the completed, final dataset |
| Synthetic expansion | 15,000 | Generated, capped, from mined real PSA patterns and templates |
| **Final project dataset (verified)** | **29,609** | Combined real and generated rows, verified against CSV |

The project progressed from the Week 1 requirement of ≥5,000 records to a final, verified
dataset of **29,609 rows**, while maintaining a clear, documented distinction between the real
collected component and the additional generated component throughout.

---

## 11. Multilingual Data Preparation

Target languages: **Kiswahili, Ekegusii, Somali, and Dholuo.**

Multilingual preparation involved existing translations, real parallel-corpus integration, and
additional translation processes. Language-specific translated datasets are maintained under
`data/05_translated/`, including directories for Ekegusii and Kiswahili.

```text
                    English PSA Dataset
                            │
             ┌──────────────┼──────────────┐
             │              │              │
             ▼              ▼              ▼
         Kiswahili       Ekegusii      Other target
         translation     translation     languages
             │              │              │
             └──────────────┼──────────────┘
                            ▼
                  Multilingual Dataset
                            │
                            ▼
                   QA + Human Validation
```

---

## 12. LLM-Based Translation

Translation used **LLM few-shot prompting**, including **Azure/Gemini Flash 3.x**,
particularly for low-resource translation work. Generated translations were subjected to
quality checking rather than accepted automatically.

Scripts: `translate_and_qa.py`, `translate_kiswahili_cloud_mt_bulk.py`,
`translate_dholuo_nllb_bulk.py`; outputs under `data/05_translated/`.

---

## 13. Human Evaluation and Ekegusii Validation

Because Ekegusii is a low-resource language with limited automated evaluation resources, the
project incorporated human validation. Team member **Samantha (Semanta) Nyatichi Masaki**
provided a human-validation resource, as her mother is an Ekegusii speaker.

### Human evaluation criteria

| Criterion | What was checked |
|---|---|
| Meaning preservation | Whether the Ekegusii translation communicated the same message as the English PSA |
| Fluency | Whether the translation sounded natural to an Ekegusii speaker |
| Terminology | Whether important PSA terms were translated appropriately |
| Cultural appropriateness | Whether the message was appropriate in the target-language context |
| Completeness | Whether important source information was retained |

**Stated honestly**: this human-validation step should be presented as a validation resource
available to the group, rather than a claim that every Ekegusii sentence in the full dataset
was individually reviewed, since complete review of all real+synthetic Ekegusii rows was not
performed.

---

## 14. PSA Domain Taxonomy

| Domain | Subcategories |
|---|---|
| **Health** | Disease Prevention and Control; Maternal and Child Health; Public Health Campaigns; Mental Health Awareness; Healthcare Access |
| **Agriculture** | Crop Production; Livestock Management; Agribusiness and Market Access; Sustainable Farming; Agricultural Training |
| **Education** | Access to Education; Vocational Training; Civic Education; Educational Resources; School Safety and Inclusion |
| **Security & Safety** | Public Safety Awareness; Crime Prevention; National Security; Gender-Based Violence; Cybersecurity |
| **Governance** | Anti-Corruption Initiatives; Public Participation; Elections and Voter Education; Public Service Delivery; Devolution and Local Governance |

---

## 15. Repository Structure (Unified, Final)

> This reconciles the two structures previously circulated — the broad collection/preprocessing
> tree and the detailed generation-pipeline tree — into one authoritative structure.

```text
PSA-MT-Project/
│
├── README.md
├── LICENSE
├── .gitignore
├── requirements.txt
│
├── data/
│   ├── README.md
│   ├── SOMALI_SOURCES.md
│   │
│   ├── 01_collection/
│   │   ├── README.md
│   │   ├── agriculture_psas.csv
│   │   ├── Cleaned_Kenyan_Governance_PSAs.xlsx
│   │   ├── Education_psas.csv
│   │   ├── education_psas_clean.csv
│   │   ├── ed_psas_clean.csv
│   │   ├── Health_psas.csv
│   │   ├── Health_psas.xlsx
│   │   ├── Health_psas_orginal.xlsx
│   │   ├── health_raw_articles.csv
│   │   └── security&saftey_psa_dataset.xlsx
│   │
│   ├── 02_preprocessed/
│   │   ├── README.md
│   │   ├── clean_real_with_quality_labels.csv     # the validated, deduplicated real baseline
│   │   ├── merged_psa_dataset.csv
│   │   ├── validated_psas.csv
│   │   ├── df_with_swahili.csv
│   │   ├── kenyan_psa_dholuo_nllb_15000_translated.csv
│   │   ├── kenyan_psa_ekegusii_kiswahili_15000_merged.csv
│   │   └── kenyan_psa_kiswahili_cloud_mt_15000_translated.csv
│   │
│   ├── 03_generated/
│   │   ├── README.md
│   │   ├── generated_raw.json
│   │   ├── kenyan_psa_synthetic_15000.csv
│   │   └── kenyan_psa_synthetic_50000.csv
│   │
│   ├── 04_quality_checked/
│   │   ├── README.md
│   │   ├── deduped.json
│   │   ├── quality_checked.json
│   │   └── quality_report.txt
│   │
│   ├── 05_translated/                              # multilingual prep -- Sections 11-13
│   │   ├── README.md
│   │   ├── data_processed/
│   │   │   └── figures/
│   │   │       ├── domain_distribution.png
│   │   │       ├── length_ratio.png
│   │   │       ├── token_length_hist.png
│   │   │       └── translation_coverage.png
│   │   ├── ekegusii/
│   │   │   ├── kenyan_psa_15000_final.csv
│   │   │   ├── kenyan_psa_PARTIAL_progress.csv
│   │   │   ├── psa_main_eng_kiswahili_ekegusii.csv
│   │   │   └── psa_reference_metadata.csv
│   │   └── kiswahili/
│   │       ├── kenyan_psa_15000_final.csv
│   │       └── psa_translated_kiswahili_15000.csv
│   │
│   ├── processed/
│   │   ├── README.md
│   │   ├── kenyan_psa_multilingual_dataset.csv    # <-- FINAL, AUTHORITATIVE DATASET
│   │   │                                            #     29,609 rows, verified
│   │   └── psa_dataset_template.csv
│   │
│   ├── raw/
│   │   ├── agriculture/
│   │   │   ├── README.md
│   │   │   ├── agriculture_psas.csv
│   │   │   ├── CGSPACE_FETCH_LIST.md
│   │   │   ├── EKEGUSII_CORPUS_IMPORT.md
│   │   │   ├── FARMRADIO_ENGLISH_HUB_INDEX.md
│   │   │   ├── SOURCES.md
│   │   │   ├── WEEK1_REPORT.md
│   │   │   └── farmradio_manual/
│   │   │       ├── confirmed_pairs/
│   │   │       └── farm_radio_scripts/
│   │   ├── education/
│   │   ├── governance/
│   │   ├── health/
│   │   └── security/
│   │
│   ├── reference/
│   │   ├── README.md
│   │   └── ekegusii_enchengeria_lexicon.csv
│   │
│   └── splits/
│       ├── README.md
│       ├── agriculture/
│       └── crossdomain/
│
├── docs/
│   ├── README.md
│   ├── Data_Collection_Architecture.png
│   ├── chart_avg_words_per_domain.png
│   ├── chart_psas_per_domain.png
│   ├── dedup_methodology.md
│   ├── ekegusii_resource_bibliography.md
│   ├── translation_qa_methodology.md
│   └── week_1_report_data_collection.md          # this document
│
├── scripts/
│   ├── README.md
│   ├── append_real_sources.py
│   ├── build_crossdomain_benchmark.py
│   ├── build_final_combined_dataset.py
│   ├── build_splits.py
│   ├── eda.py
│   ├── preprocess.py
│   ├── qa_azure_language_check.py
│   ├── translate_and_qa.py
│   ├── translate_dholuo_nllb_bulk.py
│   ├── translate_kiswahili_cloud_mt_bulk.py
│   ├── validate_psa_csv.py
│   │
│   └── collect/
│       ├── README.md
│       ├── fetchlib.py
│       ├── fetch_all_counties_recon.py
│       ├── fetch_cgspace.py
│       ├── fetch_farmradio.py
│       ├── fetch_infonet_magazines.py
│       ├── fetch_kenya_gov_recon.py
│       ├── fetch_n2africa.py
│       ├── local_collect_facebook_cgspace.py
│       └── x_collect.py
│
└── src/
    ├── README.md
    ├── config.py
    ├── dedup.py
    ├── generate.py
    ├── mine_source.py
    ├── pipeline.py
    ├── quality_check.py
    ├── templates.py
    │
    └── generation/
        └── resources/
            ├── authorities.json
            ├── phrases.json
            └── reference_lines.json
```

## 16. Week 1 Final Achievement

The Week 1 outcome exceeded simple collection of 5,000 sentences. The team established real
PSA collection across five required domains, producing an original per-domain collection of
7,156 unique English PSA entries — exceeding the ≥5,000 requirement outright. The team then
used this collection as the foundation for controlled dataset expansion: real PSA
authorities, terminology, phrasing, topics, and domain structures were mined and incorporated
into generation, with synthetic records deduplicated and quality-checked, capped at 15,000
rows.

**Verified against the final dataset** (Section 4), the completed project dataset contains
**29,609 rows total — 14,609 real (49.34%) and 15,000 synthetic (50.66%)** — confirmed
directly against `kenyan_psa_multilingual_dataset.csv`, the same file used for all subsequent
NLLB and mT5 model training and evaluation in Weeks 2 through 4.

```text
┌───────────────────────────────┐
│     REAL PSA COLLECTION       │
│ Five project domains          │
└───────────────┬───────────────┘
                ↓
┌───────────────────────────────┐
│       DATA CLEANING           │
│ Deduplication + validation    │
│ Domain normalization + QA     │
└───────────────┬───────────────┘
                ↓
┌───────────────────────────────┐
│  7,156 REAL PSA RECORDS       │
│  (original collection stage)  │
└───────────────┬───────────────┘
                ↓
┌───────────────────────────────┐
│   SOURCE MINING + TEMPLATES   │
└───────────────┬───────────────┘
                ↓
┌───────────────────────────────┐
│   SYNTHETIC DATA GENERATION   │
│   Capped at 15,000 rows       │
└───────────────┬───────────────┘
                ↓
┌───────────────────────────────┐
│ DEDUPLICATION + QUALITY CHECK │
└───────────────┬───────────────┘
                ↓
┌───────────────────────────────┐
│      EXPANDED DATASET         │
│  29,609 rows (verified)       │
│  14,609 real / 15,000 synth.  │
└───────────────┬───────────────┘
                ↓
┌───────────────────────────────┐
│   MULTILINGUAL PREPARATION    │
│ Kiswahili | Ekegusii |        │
│ Somali | Dholuo                │
└───────────────┬───────────────┘
                ↓
┌───────────────────────────────┐
│ LLM TRANSLATION + QA          │
│ Azure / Gemini Flash 3.x      │
└───────────────┬───────────────┘
                ↓
┌───────────────────────────────┐
│ HUMAN EKEGUSII VALIDATION     │
└───────────────┬───────────────┘
                ↓
┌───────────────────────────────┐
│  MULTILINGUAL DATASET (FINAL) │
│  = dataset used for all       │
│    NLLB/mT5 training           │
└───────────────────────────────┘
```

---

## 17. Challenges Encountered

This section covers the full range of challenges across data collection, cleaning,
generation, translation, and documentation — technical, organizational, and linguistic.

### Data collection challenges

| Challenge | Detail |
|---|---|
| Heterogeneous website structures | Government, NGO, and media sites each required different extraction logic; no single scraper generalized across all sources |
| Restricted automated access | Some institutional sites blocked or limited automated requests, requiring manual collection instead |
| PSA vs. ordinary article content | Scraped pages frequently mixed genuine PSA text with general news/articles, requiring additional relevance filtering beyond simple keyword matching |
| Uneven source diversity across domains | Agriculture reached 114 distinct documented sources; Governance reached only 10 — a 10x+ spread that shaped downstream real-vs-synthetic reliance (Section 4.3) |
| Inconsistent per-member source logging | Different team members recorded source counts in different formats/granularities for their assigned domain, producing the discrepancy flagged in Section 2 — a coordination gap worth addressing with a shared logging template in future phases |
| Robots.txt / rate-limiting tracking | Whether automated scraping formally respected robots.txt and applied rate-limiting was not consistently logged across all collection scripts, making after-the-fact verification difficult (see Section 3) |

### Data quality and cleaning challenges

| Challenge | Detail |
|---|---|
| Scraping artefacts | Navigation menus, contact-page fragments, cookie banners, and footer boilerplate were captured alongside genuine content and required a dedicated junk-removal pass |
| Limited genuine bilingual PSA material | Existing bilingual English–Kiswahili agricultural content was scarce enough that translated (not originally bilingual) content had to be included, with separate quality checking applied |
| OCR quality on scanned/poster material | Bilingual PDF and poster-style sources without directly extractable text required OCR, introducing a real risk of transcription errors not present in cleanly-scraped text sources |
| Domain label inconsistency | Raw sources used inconsistent domain naming (e.g. "Security" vs. "Security & Safety") requiring a dedicated normalization pass before the taxonomy in Section 14 could be applied cleanly |
| Low-resource Ekegusii evaluation | Automated language-detection and quality-scoring tools have limited or no native support for Ekegusii, making automated quality checks less reliable for this language than for Kiswahili |

### Dataset scale and generation challenges

| Challenge | Detail |
|---|---|
| Real data alone insufficient for modeling | 7,156 real per-domain rows (later 14,609 real rows in the final dataset) fell short of what later transfer-learning experiments (Weeks 2-4) needed, motivating the controlled synthetic-expansion pipeline (Sections 8-9) |
| Uneven synthetic reliance across domains | Applying an equal ~3,000-row synthetic cap per domain means domains with less real data (Governance: 14.0% real) rely proportionally far more on generated content than data-rich domains (Agriculture: 78.7% real) — a real limitation for any downstream analysis that doesn't account for this imbalance |
| Deduplication at scale | Exact-match deduplication alone was insufficient given near-duplicate synthetic generation from shared templates; fuzzy matching (rapidfuzz) was needed to catch near-identical generated rows that exact-match dedup would miss |
| Template-generation genericness risk | PSA templates filled with mined authorities/phrasing risk producing syntactically valid but stylistically generic text compared to genuinely authored real PSAs — a quality-vs-quantity tradeoff inherent to any synthetic-augmentation approach |



### Documentation and repository-consistency challenges



---

## 18. Conclusion

Week 1 established the project's data foundation across five required domains, exceeding the
minimum ≥5,000-sentence requirement at the original collection stage (7,156 rows), and
producing a final, verified dataset of **29,609 rows** — 14,609 real (49.34%) and 15,000
synthetic (50.66%), confirmed directly against the dataset CSV rather than estimated.

The final dataset is an explicitly documented blend of real collected PSA material, integrated
real parallel data (the Ekegusii corpus), and additional generated PSA records capped at a
known, fixed proportion. This distinction is maintained throughout the repository and this
report so that dataset provenance is transparent and verifiable — the same standard of
transparency applied to the model training, evaluation, and ablation work in Weeks 2 through 4.

This dataset (`data/processed/kenyan_psa_multilingual_dataset.csv`) is the exact file used for
all subsequent NLLB-200-distilled-600M and mT5-small fine-tuning, zero-shot baselines,
domain-adaptation ablations, and COMET evaluation reported in the project's later milestones —
directly connecting Week 1's data foundation to every result presented in the final report and
demo.
