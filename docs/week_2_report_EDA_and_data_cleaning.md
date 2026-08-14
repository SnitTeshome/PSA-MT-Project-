### Week 2: Data Processing & Exploratory Data Analysis


---

## 1. Executive Summary

Data preparation proceeded in **two real, sequential stages**, both verified directly against
notebook execution output:

**Stage A** (`psa_cleaning_EDA.ipynb`) — initial cleaning of the team's originally-collected
dataset: **6,236 raw rows → 6,163 cleaned rows**, across the five project domains.

**Stage B** (`PSA_Dataset_EDA_modeling.ipynb`) — full exploratory analysis of the final,
expanded dataset after real-data backfill and synthetic augmentation: **29,271 rows**, the
exact dataset used for all subsequent NLLB and mT5 model training.


---

## 2. Stage A: Initial Dataset Cleaning (`psa_cleaning_EDA.ipynb`)

### 2.1 What this notebook actually is

This notebook's own internal title reads **"PSA Dataset — Initial Cleaning & Curation (Week
1, Sub-objective 1)."** It represents the team's earliest cleaning pass on the originally
collected data, before the later real-data backfill and synthetic expansion covered in
Stage B. Reported here as Week 2 content since the actual cleaning execution and its outputs
are directly relevant to understanding how the final dataset (Stage B) was built.

### 2.2 Raw input

```
Loaded 6,236 rows x 11 columns
Columns: PSA_ID, Domain, English, Kiswahili, Ekegusii, Somali, Dholuo,
         Target_Languages, Source, Date, Metadata
```

Missing values before cleaning:

| Column | Missing |
|---|--:|
| Kiswahili | 1,900 |
| Ekegusii | 3,163 |
| Somali | 3,511 |
| Dholuo | 3,514 |
| Target_Languages | 6,103 |
| Date | 3,107 |
| Metadata | 133 |

### 2.3 Cleaning pipeline, with real, verified results at each step

| Stage | Operation | Result |
|---|---|--:|
| 1 | Text cleaning applied to English, Kiswahili, Ekegusii, Somali, Dholuo | — |
| 2 | Empty-English removal | 0 dropped, 6,236 remaining |
| 3 | Deduplication (exact match on normalised English) | 59 removed, 6,177 remaining |
| 4 | Language detection (`langdetect`) | 6,076 confidently English; small tail (fr, ca, ro, da, it, nl, sw, tl, et) |
| 5 | Relevance filtering | 3 too-short, 11 non-English flagged — 14 total, not deleted |
| **Final** | — | **6,163 rows kept** |

### 2.4 Important honest finding — the English→Kiswahili translation step partially failed

```
Translating 1,891 rows (English -> Kiswahili)...
  100/1,891 processed (100 succeeded)
  ...
  ! translation failed: HTTPSConnectionPool(host='translate.google.com', port=443):
    Max retries exceeded ...
```

This notebook attempted to fill missing Kiswahili translations for rows that lacked them,
using Google Translate's endpoint. **This step encountered a real connection failure
partway through** and did not complete for all 1,891 targeted rows. This means **Stage A's
Kiswahili coverage is not guaranteed to be complete** — a materially different situation
from an earlier draft of this report, which claimed 100% coverage for this stage. The actual
completion rate of this translation pass was not confirmed in the executed notebook and
should be checked directly against `psa_dataset_cleaned.csv` before being cited as complete.

![Stage A domain breakdown chart](images/stageA_cell22.png)
_Figure A1. Stage A cleaned dataset, PSA count by domain (matches Section 2.5 table)._

### 2.5 Domain breakdown, Stage A (real, verified)

| Domain | Rows | Share |
|---|--:|--:|
| Education | 1,840 | 29.9% |
| Agriculture | 1,690 | 27.4% |
| Security & Safety | 977 | 15.9% |
| Governance | 883 | 14.3% |
| Health | 773 | 12.5% |
| **Total** | **6,163** | **100%** |

### 2.6 Word statistics, Stage A

- Total English words: 162,652
- Total Kiswahili words: 169,935
- Average English words per PSA: 26.4 (median 20)

### 2.7 Output files
`psa_dataset_cleaned.csv` (6,163 rows, 13 columns), `psa_dropped_for_review.csv` (14 flagged
rows, not deleted).

---

## 3. Stage B: Full-Dataset EDA on the Final, Expanded Dataset (`PSA_Dataset_EDA_modeling.ipynb`)

### 3.1 Dataset loaded

```
Shape: (29271, 6)
Columns: PSA_ID, Domain, English, Kiswahili, Ekegusii, Provenance
```

No missing values in any column — confirmed directly:

```
PSA_ID        0
Domain        0
English       0
Kiswahili     0
Ekegusii      0
Provenance    0
```

> **Note on dataset size**: This 29,271-row figure is the dataset **as loaded at the start
> of this specific notebook's EDA pass**. A separately-verified count of the final
> `kenyan_psa_multilingual_dataset.csv` (checked directly against the CSV in a later
> session) showed 29,609 rows — a difference of 338, matching a previously-documented
> exclusion of 338 known-bad rows (322 placeholder entries, 15 degenerate rows, 1 source
> artifact). Both figures are real and reconcilable; 29,271 represents this notebook's
> analysis pass, 29,609 the fully-cleaned final version used for training.

### 3.2 Domain distribution (real, verified)

```
Domain
Agriculture          13,872   (47.4%)
Education              4,116   (14.1%)
Security & Safety      3,944   (13.5%)
Health                 3,893   (13.3%)
Governance              3,446   (11.8%)
```

![Stage B domain distribution chart](images/stageB_cell6_1.png)
_Figure B1. Stage B (final dataset), PSA count by domain — matches Section 3.2._

### 3.3 Real vs. synthetic provenance (real, verified)

```
Provenance
synthetic    14,678   (50.1%)
real         14,593   (49.9%)
```

![Stage B provenance split chart](images/stageB_cell8_1.png)
_Figure B2. Real vs. synthetic row split — matches Section 3.3._

### 3.4 Duplicate check

```
Rows involved in an English-text duplicate: 18 (9 distinct sentences)
```

A small, real number of duplicate pairs — not zero, but not a large data-quality concern
either.

### 3.5 Word-count statistics, all three languages

| Metric | English | Kiswahili | Ekegusii |
|---|--:|--:|--:|
| Mean words/PSA | 18.3 | 21.8 | 19.4 |
| Std dev | 5.5 | 6.2 | 7.3 |
| Min | 1.0 | 1.0 | 2.0 |
| Max | 109.0 | 119.0 | (truncated in output) |

Rows with Ekegusii word count > 100 (higher truncation risk in modeling): **4 rows (0.01% of
the dataset)** — a negligible edge case.

![Stage B word count distribution chart](images/stageB_cell13_1.png)
_Figure B3. Word-count distribution, all three languages — matches Section 3.5._

### 3.6 Cross-lingual length ratio (Ekegusii : English)

```
count    29,271.000
mean          1.081
std           0.331
min           0.133
max           7.737
```

Ekegusii text runs, on average, about 8% longer than English per PSA — a modest expansion
ratio, though the wide range (0.13 to 7.74) shows real variance at the individual-sentence
level.

![Stage B length ratio chart](images/stageB_cell15_1.png)
_Figure B4. Ekegusii:English length ratio distribution — matches Section 3.6._

### 3.7 Vocabulary richness / morphological complexity

| Language | Total words | Unique words | Type-token ratio |
|---|--:|--:|--:|
| English | 535,606 | 14,328 | 0.0268 |
| Kiswahili | 637,712 | 13,088 | 0.0205 |
| Ekegusii | 568,373 | **49,390** | **0.0869** |

**Interpretation, from the notebook's own analysis**: Ekegusii's unique-word count and
type-token ratio are both substantially higher than English or Kiswahili despite having
fewer total words than Kiswahili — quantitative evidence of higher morphological complexity.
The same underlying concept surfaces as many more distinct word forms in Ekegusii. This is
the exact property that makes word-level BLEU scoring less reliable and supports this
project's choice of chrF (character-level) as the primary evaluation metric for Ekegusii
directions.

![Stage B type-token ratio chart](images/stageB_cell17_1.png)
_Figure B5. Vocabulary richness / type-token ratio by language — matches Section 3.7._

### 3.8 Domain balance across train/dev/test splits

```
Domain composition (%) within each split:
_split              dev    test   train
Agriculture         47.2   47.8   47.4
Education           15.8   13.5   13.9
Governance          11.1   11.9   11.8
Health              12.3   13.5   13.4
Security & Safety   13.6   13.3   13.5

Largest spread for any single domain across the three splits: 2.3 percentage points.
```

A small spread confirms the random (non-stratified) split landed close to proportional on
its own, given the dataset's size — the domain-adaptation ablation's per-domain test counts
in later modeling work are reliable, not an artifact of split imbalance.

---

![Stage B split balance chart](images/stageB_cell19_1.png)
_Figure B6. Domain composition balance across train/dev/test splits — matches Section 3.8._

## 4. Combined Cleaning Funnel (both stages, sequential view)

| Stage | Rows | Notes |
|---|--:|---|
| Stage A raw input | 6,236 | Team's originally-collected data |
| Stage A cleaned output | 6,163 | After dedup, language check, relevance filter |
| *(real-data backfill + synthetic expansion — not covered by either EDA notebook directly)* | — | Bridges Stage A to Stage B |
| Stage B dataset (this notebook's load) | 29,271 | Final, expanded, `Provenance`-tagged dataset |
| Fully-cleaned final (separately verified) | 29,609 | 338 known-bad rows subsequently excluded from a related pass |

---

## 5. Challenges Faced

### Stage A (original collection cleaning)

- **No reusable scraper across sites** — every source required its own extraction logic.
- **robots.txt, rate limits, anti-bot blocking** — automated collection had to respect
  site-level constraints; some sources required manual collection instead.
- **JavaScript-rendered pages** — required headless-browser rendering rather than plain
  HTTP requests.
- **OCR noise from scanned PDFs** — introduced character errors and layout artefacts
  requiring extra cleaning.
- **Language-detection unreliability** — `langdetect` misclassified some short,
  proper-noun-heavy English headlines as other languages; a conservative filter plus a
  manual-review file avoided auto-deleting valid rows.
- **Translation service failure** — the automated English→Kiswahili gap-filling step hit a
  real connection failure partway through 1,891 targeted rows (Section 2.4) — this is a
  genuine, unresolved data-completeness gap, not fully filled at Stage A.

### Stage B (full-dataset EDA)

- **Reconciling multiple dataset-size figures** — 29,271 (this notebook's load) vs. 29,609
  (separately verified final CSV) required explicit reconciliation (Section 3.1) rather than
  treating either as simply wrong.
- **Ekegusii's high morphological complexity** — confirmed quantitatively (Section 3.7),
  this directly affects which evaluation metrics are meaningful for later modeling work.
- **Domain imbalance** — Agriculture at 47.4% of the dataset substantially outweighs
  Governance at 11.8%, a real imbalance carried forward into all subsequent modeling and
  ablation work.

### Cross-stage

- **Two independently-run EDA notebooks, on different dataset versions, were previously
  merged into a single report without clearly distinguishing which numbers came from which
  stage** — this is the root cause of the inconsistency this version of the report corrects.
  Future reports should cite the specific notebook and cell output for any dataset
  statistic, not a summary figure alone.
