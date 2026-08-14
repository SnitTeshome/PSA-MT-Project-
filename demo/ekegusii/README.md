# `demo/ekegusii/`

The dictionary-prompted Ekegusii translation demo, plus four NLLB-200-backed
directions (Kiswahili both ways, Somali, Dholuo) that need no extra setup at all.
Separate from `../app.py` (the fine-tuned mT5/NLLB Gradio demo) and from
`../../notebooks/PSA_Translate_FromDriveToAnyone.ipynb`.

## Install

**Requires Python 3.10+** (developed and tested on 3.12). Budget at least **4GB free
RAM** -- the NLLB-200 model plus the Ekegusii retrieval bank measured ~3.5GB RSS
together in this project's own testing; CPU-only inference, no GPU needed.

```bash
cd demo/ekegusii
pip install -r requirements.txt

# torch is CPU-only on purpose -- the plain PyPI wheel pulls multi-GB CUDA builds
# even on a machine with no GPU. Install it from the CPU wheel index instead:
pip install torch==2.12.1 --index-url https://download.pytorch.org/whl/cpu

# one-time NLTK corpus download, used by the dictionary's synonym-fallback matching:
python -m nltk.downloader wordnet omw-1.4
```

## Run

```bash
streamlit run app.py
```

The app itself handles the rest of the setup -- it tells you what's missing and
gives you options, rather than a separate pre-flight script. Specifically:

- **Kiswahili/Somali/Dholuo directions (4 of 5) work immediately**, no extra
  files or credentials -- they run a public pretrained model (NLLB-200) entirely
  locally.
- **The Ekegusii direction needs two things you have to bring yourself**, both
  explained with exact instructions inside the app's "Setup" panel on first load:
  1. **A dictionary file** -- licensed, paid-access material not included in
     this repo. See `data/dictionaries/README.md`.
  2. **An LLM backend credential** -- Cohere, AWS Bedrock, Azure OpenAI, or your
     own OpenAI-compatible endpoint. Pick one in the app; it tells you where to
     get a key for whichever you choose. Nothing is written to disk -- kept in
     the browser session only, and only sent to the provider you pick.

Without the dictionary, the Ekegusii direction stays hidden rather than running
in some silently-degraded mode -- the dictionary hints are the mechanism this
project validated, not an optional extra.

## Demo screenshots

Captured from an internally-hosted copy of this same app (identical title,
"Translation direction" selector, and per-language result layout) running with
a backend already configured, since this repo's own `app.py` is deliberately
credential-less -- see `screenshots/` for the full-resolution PNGs. Your own
run looks the same once you've filled in a backend under "Setup"; the one
difference is that copy also carries a small rate-limit badge specific to its
own public-facing deployment, not part of this repo's `app.py`.

| | |
|---|---|
| ![Translation direction dropdown showing all 5 options with each one's validated metric](screenshots/01_translation_directions_and_options.png) | **All 5 directions, with their validated metric right in the label** -- English→Ekegusii (chrF 54.8, dictionary-prompted), English→Kiswahili (chrF 74.7), Kiswahili→English (chrF 67.8, BLEU 46.4), English→Somali (chrF 83.1), English→Dholuo (chrF 53.7), all NLLB-200 zero-shot except Ekegusii. |
| ![English to Ekegusii translation with the dictionary-hints panel expanded](screenshots/02_english_to_ekegusii_dictionary_hints.png) | **English → Ekegusii**, the dictionary-prompted mechanism this project validated. "Farmers should plant early to avoid drought." → *"Abaremi bagomba ogokomera bwango kugira abagire omorakera."* The expandable **Dictionary words used** panel shows exactly which glossary entries fed the prompt (`drought → omorakera`), plus a separate **Inferred word matches** panel for the lower-confidence synonym/lemma-fallback hits -- the transparency mechanism described in [`docs/ekegusii_transfer_learning.md`](../../docs/ekegusii_transfer_learning.md). |
| ![English to Kiswahili translation via NLLB-200](screenshots/03_english_to_kiswahili.png) | **English → Kiswahili** (NLLB-200 zero-shot). "Wash your hands before eating." → *"Osha mikono yako kabla ya kula."* |
| ![English to Somali translation via NLLB-200](screenshots/04_english_to_somali.png) | **English → Somali** (NLLB-200, this project's best-performing direction by chrF). "Vaccinate your children on time." → *"Carruurtaada waqtigeeda u tallaali."* |

## What the numbers mean without the optional corpora

The retrieval bank behind the Ekegusii direction always includes
`data/splits/agriculture/ekegusii_train.csv` (repo root, already committed).
Two more sources widen it (see `data/optional_corpora/README.md`) but are
usage-restricted at their source and not shipped here. With just the built-in
agriculture split, you get this project's validated agriculture-domain numbers
(recall 0.878, chrF 49.2); general/cross-domain phrasing (greetings, small
talk, non-agriculture PSA domains) will be noticeably weaker without the extra
sources -- a known, already-documented gap, not a bug.
