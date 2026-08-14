# Human Evaluation — PSA Machine Translation
### DSA 4020A: Natural Language Processing · Group One
> (fluency, adequacy, cultural accuracy) with native speakers (100+ test sentences)."*

---

## 1. Status

**Partial.** A scoring mechanism is built and ready (`human_eval.py`), but a full,
100+-sentence evaluation by independently-recruited native speakers has not yet been
collected. What exists so far is preliminary, informal feedback, documented below in full,
not overstated as the complete requirement.

---

## 2. The Mechanism — Ready, Not Yet Executed at Scale

`human_eval.py` provides two commands:

```bash
# Build: samples test sentences, runs the trained model, saves a CSV to fill in
python human_eval.py build \
    --data_dir data_processed \
    --model_path models/fine_tuned/mt5/combined/best --model_type mt5 \
    --directions English_to_Ekegusii Kiswahili_to_Ekegusii \
    --n 120 --out human_eval_template.csv

# Score: after native speakers fill in fluency_1to5 / adequacy_1to5 / cultural_accuracy_1to5
python human_eval.py score --sheet human_eval_template.csv
```

The `build` command samples across directions, generates real model translations for each
sampled sentence, and produces a CSV with empty rating columns ready for a human evaluator.
The `score` command reports how many rows have complete ratings and averages scores by
direction — but produces no meaningful output until real people have actually filled in
ratings. This script cannot, and does not pretend to, provide the actual human judgments
itself.

---

## 3. Preliminary Human Evaluation — Native Speaker Feedback (Actually Conducted)


### 3a. Dataset-Level Ekegusii Validation (Week 1)

Because Ekegusii is a low-resource language with limited automated evaluation resources, the
project incorporated **human validation as an additional quality-assurance mechanism during
dataset preparation**.

Team member **Samantha (Semanta) Nyatichi Masaki** provided an important human-validation
resource through her mother, who is an **Ekegusii speaker**. This gave the group access to a
native-speaker resource for reviewing selected Ekegusii translations in the dataset itself.

The evaluation assessed whether translations preserved the intended meaning of the original
PSA and whether the resulting Ekegusii text was understandable and natural.

| Evaluation Criterion | Validation Question |
|---|---|
| Meaning preservation | Does the Ekegusii translation communicate the same message as the English PSA? |
| Fluency | Does the translation sound natural to an Ekegusii speaker? |
| Terminology | Are important PSA terms translated appropriately? |
| Cultural appropriateness | Is the message appropriate within the target-language context? |
| Completeness | Has important information from the source PSA been retained? |

The native-speaker resource was particularly valuable because automated evaluation tools
have limited support for Ekegusii. Human feedback therefore provided a perspective that
could not be obtained reliably from automated metrics alone.

### 3.1 Before the target-language tagging fix

The reviewer's feedback was direct: **the translations were not usable.** Beyond the literal
repeated-token loops that showed up under greedy decoding, the reviewer noted that even the
non-looping outputs did not read as coherent Ekegusii at all — words and phrases appeared
disconnected from the intended meaning of the source sentence, with little sense that the
output was actually responding to what was being translated. This lined up with a later
root-cause finding that the model was frequently defaulting to Kiswahili rather than genuine
Ekegusii.

### 3.2 After the preprocessing fix and switch to beam-search decoding

The same reviewer assessed a new set of sample translations and reported a **clear,
noticeable improvement**: outputs no longer repeated, and the vocabulary used was
recognizably Ekegusii, with individual words and short phrases generally staying relevant to
the topic and meaning of the source sentence.

The reviewer was clear, however, that **this did not amount to fluent or fully correct
translation** — sentence structure and grammatical coherence were still inconsistent, and
some translations, while using genuinely appropriate words, did not read as a natural or
complete Ekegusii sentence a fluent speaker would produce unprompted.

### 3.3 Interpretation

This is treated as an **encouraging but partial result**: it confirms the fix addressed the
core language-identity problem the automatic metrics had missed, while also confirming, in
the evaluator's own assessment, that the model is not yet at a level of fluency suitable for
real deployment without further training data, fine-tuning, and a more rigorous,
larger-scale human evaluation — which remains planned as the next step beyond this
preliminary check.

---

## 4. Why These Findings Matter Beyond Their Own Scope

Section 3b's before/after model-output assessment independently corroborates something the
project's automated metrics alone could not have caught: a model can produce a real,
non-trivial BLEU/chrF score while still defaulting to the wrong target language part of the
time. That same category of failure — good-looking scores masking genuinely broken
generation — recurred at least twice more elsewhere in this project's work:

- **`freeze_vs_full_ablation.csv`** reports a clean automated score (BLEU 12.93 / chrF
  34.99) for a full-finetune English→Ekegusii mT5 checkpoint, but a live generation check
  on that exact checkpoint produced degenerate, repeating output instead of real Ekegusii.
- A separately-investigated **corrupted-checkpoint issue** in mT5 per-direction training —
  three of four directions initially produced repeating, degenerate output despite scoring
  real, positive BLEU/chrF during training, root-caused to an interrupted/resumed training
  run and resolved by a clean retrain.

This finding from Section 3b is treated here as a real, recurring methodological lesson
about this project's evaluation approach — not an isolated anecdote. Combined with Section
3a's dataset-level validation, both activities together show human review catching things
automated metrics alone missed, at two different stages of the project.

---

## 5. What Remains

- Recruit independent native speakers (not limited to course staff) for a scored evaluation
  of 100+ test sentences
- Run `human_eval.py build` to generate the actual rating sheet, distribute it, collect
  completed ratings
- Run `human_eval.py score` on the completed sheet and report the resulting averages by
  direction, fluency, adequacy, and cultural accuracy
