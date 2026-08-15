# Week 3 Report — Model Building: Machine Translation of PSAs
## 1. Pipeline — How Both Models Were Trained

```
                     Curated PSA dataset (this stage's input)
                                    │
                     ┌──────────────┴──────────────┐
                     ▼                              ▼
          NLLB-200-distilled-600M            mT5-small
          ─────────────────────────          ──────────
          ZERO-SHOT ONLY                     FEW-SHOT FINE-TUNE
          (no training this stage)           4,000-row cap/direction
                     │                        3 epochs, Adafactor, lr=1e-3
                     ▼                                    │
          Evaluated directly on                          ▼
          held-out test set                    Trained, then evaluated
          (En→Sw, Sw→En)                        on held-out test set
                     │                          (En→Sw, En→Ekegusii)
                     └──────────────┬──────────────┘
                                    ▼
                       BLEU / chrF computed via sacrebleu
                       (COMET not computed at this stage)
                                    │
                                    ▼
                  week3_summary.json / performance_summary.csv
                  per_domain_english_kiswahili.csv
                  sample_psa_predictions.csv
```

**Both models were evaluated at this stage — only one was actually trained.** NLLB is used
purely as a zero-shot baseline; mT5 is the one model that underwent few-shot fine-tuning in
this notebook.

---

## 2. Model A — NLLB-200-distilled-600M (Zero-Shot)

### 2.1 Methodology

| Setting | Value |
|---|---|
| Mode | Zero-shot — **not fine-tuned** at this stage |
| Optimiser (configured, unused) | AdamW |
| Learning rate (configured) | 2e-5 |
| Epochs (configured) | 3 |
| Batch size | 8 |
| Max length | 128 tokens |
| Directions evaluated | English → Kiswahili, Kiswahili → English |


### 2.2 Output — BLEU / chrF (real, verified)

| Direction | BLEU | chrF | n_test |
|---|--:|--:|--:|
| English → Kiswahili | **66.84** | **80.25** | 2,963 |
| Kiswahili → English | **49.28** | **69.92** | 2,963 |

Confirmed identically across two independent files (`week3_summary.json`,
`performance_summary.csv`).

**COMET**: not computed for NLLB at this stage — no COMET column or value exists in either
real output file for this notebook.

---

## 3. Model B — mT5-small (Few-Shot Fine-Tuned)

### 3.1 Methodology

| Setting | Value |
|---|---|
| Mode | Few-shot fine-tune |
| Optimiser | Adafactor |
| Learning rate | 1e-3 |
| Epochs | 3 |
| Batch size | 16 |
| Max length | 128 tokens |
| Few-shot cap | 4,000 examples/direction |
| Encoder frozen | No |
| Directions trained | English → Kiswahili, English → Ekegusii |

### 3.2 Output — BLEU / chrF (real, verified)

| Direction | BLEU | chrF | n_test |
|---|--:|--:|--:|
| English → Kiswahili | **69.04** | **79.17** | 2,963 |
| English → Ekegusii | **3.68** | **21.43** | 2,963 |

**COMET**: not computed for mT5 at this stage either — same as NLLB, no COMET value exists
in this notebook's real output.

### 3.3 Output — per-domain, English → Kiswahili (real, verified)

| Domain | BLEU | chrF | n |
|---|--:|--:|--:|
| Agriculture | 70.81 | 80.90 | 1,411 |
| Governance | 70.45 | 80.93 | 345 |
| Education | 70.06 | 80.36 | 416 |
| Health | 64.28 | 75.70 | 396 |
| Security & Safety | 61.12 | 74.05 | 395 |

No domain outlier exists in this real data — an earlier draft's claim of a "Security"
collapse at 7.18 BLEU does not appear anywhere in this file and is not carried forward.

### 3.4 Trial/sample output — real generations directly from this notebook's test run

From `sample_psa_predictions.csv`:

| English (source) | Kiswahili (mT5 output) | Ekegusii (mT5 output) |
|---|---|---|
| Ministry of Health urges residents to complete their vaccination before Friday. | Wizara ya Afya inawaomba wakazi kukamilisha chanjo yao kabla ya Ijumaa. | Ekeombe gia Oboremi na Oborema nigo korigiriria abanto barengete abanto gochia gochia ase ekaunti ya ekaonti ya ebirengererio bia abana babo ase omotienyi 5. |
| IEBC reminds voters to verify their registration details via SMS before the deadline. | IEBC inawakumbusha wapiga kura kuthibitisha maelezo yao ya usajili kupitia SMS kabla ya tarehe ya mwisho. | IEBC egokora abamenyi ba aaria ekaunti ya ekaonti ya ekeyia ya ao aao goetera chinchera chikura. |
| Farmers are advised to collect subsidised fertiliser at the nearest depot this week. | Wakulima wanashauriwa kukusanya mbolea za ziada kwenye ghala la karibu zaidi wiki hii. | Ekeombe keria gekorigereria abaremi baborigwe aaria ekaonti ya ekaunti ya ebirio ao ekeyia amoyo a ekao ekaonsi ekaomwaka ekaone ekaenerete ekaonchoka ekaao ase omotienyi 6. |
| Schools reopen on Monday; parents should ensure all fees are cleared early. | Shule hufungua tena Jumatatu; wazazi wanapaswa kuhakikisha kwamba ada zote zinasafishwa mapema. | Ekeombe keria gekorigereria abana bare gochia ase abana baria bare gose obokoreri bwa abana babo ao aaria ekaonti yao. |
| Avoid unnecessary travel to flood-affected areas until further notice. | Epuka kusafiri bila sababu kwenda maeneo yaliyoathiriwa na mafuriko hadi wakati ujao. | Ekere okoigora okogesa amache okobwaterana okoboria okorwania okogora okomanya okogenderera okoremereria okosomera okonyora okokomera obokoreri. |

**Kiswahili outputs read as fluent, correct sentences.** **Ekegusii outputs show a real,
repeated pattern** — "ekaunti ya ekaonti ya" appears in 3 of 5 samples across unrelated
topics (health, elections, agriculture) — a concrete, visible explanation for the low
3.68 BLEU score, beyond the number alone.

---

## 4. What Is Not Available at This Stage — Stated Explicitly, Not Substituted

| Item | Status for this notebook |
|---|---|
| GPU/hardware usage details | Not present in this notebook's real output files |
| COMET scores, either model | Not computed at this stage |
| Explicit checkpoint-save path/confirmation message | Not present in this notebook's real output files |
| Domain breakdown for Kiswahili→English or English→Ekegusii | Only English→Kiswahili has a real per-domain file |

These details exist for a later, separate, heavier training run (`notebooks/full_pipeline/`)
— that work belongs to a different stage of the project and is intentionally not pulled into
this Week 3 report.

---

## 5. Experiment Tracking

Runs logged to MLflow, experiment `psa-mt-week3`.

---

## 6. Key Findings

- **NLLB's zero-shot English→Kiswahili baseline (66.84 BLEU) is strong** without any training.
- **mT5's few-shot fine-tuning modestly outperformed NLLB zero-shot for Kiswahili** (69.04
  vs. 66.84 BLEU).
- **Ekegusii is the hard case** — 3.68 BLEU, with sample output showing formulaic, repeated
  phrasing as a concrete, visible cause.
- **No domain outlier exists** in the real per-domain data.
- **COMET and GPU-usage reporting are genuinely absent from this stage** — not gaps to paper
  over, but an honest reflection of what this specific, lighter notebook actually produced.

---

## 7. Limitations & Next Steps

- Only English→Kiswahili and English→Ekegusii covered for mT5; only two NLLB directions
  evaluated.
- COMET, broader domain coverage, and GPU/checkpoint documentation are addressed in later,
  separate work, not this stage.
- Ekegusii's formulaic repetition (Section 3.4) motivates the larger-scale training approach
  used later in the project.
