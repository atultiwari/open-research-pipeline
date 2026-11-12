---
enriched: true
---
## What the original study did

Sambath et al. (Anna University, Chennai; *Biomedical Signal Processing and Control* 131, 111769, online 7 November 2026) study zero-shot histopathology interpretation with vision-language models, framed as "medical reasoning".

**We have not been able to read the paper.** It is paywalled under the Elsevier TDM user licence. Crossref, OpenAlex, Semantic Scholar and Europe PMC hold no abstract. We found no preprint on arXiv, SSRN, Research Square or medRxiv, and no code on GitHub. ScienceDirect returned HTTP 403 to both an automated fetch and the in-app browser (all checked 2026-11-12). So everything below about the method is **inferred from the 55-item reference list** (Crossref) and must be confirmed from the PDF:

- **Probable method:** CLIP-style zero-shot classification, where each class is described in text and an image goes to the closest description. The references cover description-based prompting (Menon and Vondrick, ICLR 2023; CuPL, ICCV 2023), the WaffleCLIP random-word control (Roth et al., ICCV 2023), ontology grounding with the NCI Thesaurus, and ontology-guided prompting.
- **Probable models:** CLIP and ALIGN, BiomedCLIP, PLIP, CONCH, MI-Zero, and possibly UNI or HIPT features. LLaVA-Med and PathChat are cited, possibly as generative comparators or only in the discussion (verify).
- **Probable data:** the Kather colorectal sets (NCT-CRC-HE-100K / CRC-VAL-HE-7K), EBHI (colon biopsies) and breast histology. All verify.
- **Probable evaluation:** accuracy plus calibration (Guo et al., Minderer et al.) and conformal prediction sets (Angelopoulos et al.), with SHAP, domain-shift and shortcut references (Stacke et al., skin-marking artefacts).

**Replicability:** if the inference above is right, the method can be rebuilt on open data and open weights. The paper's own numbers cannot be targeted until the PDF is read. Treat the arm below as a reimplementation of the generic descriptor-prompting pipeline. It is not a check of this paper's exact claims.

## Data

| Dataset | What | Access | How to get it |
| --- | --- | --- | --- |
| NCT-CRC-HE-100K / CRC-VAL-HE-7K | 9 colorectal tissue classes, 224 px at 0.5 µm/px; 100K patches from 86 slides and 7,180 patches from 50 other patients | Open, CC BY 4.0 | [Zenodo 1214456](https://zenodo.org/records/1214456) (`datasets/nct-crc-he-100k`). Download the 7K zip (0.8 GB) first; take a stratified 5–10k sample of the 100K zip (11.7 GB) for prompt development |
| BreakHis | Breast benign/malignant and 8 subtypes, 82 patients, 4 magnifications | Open download; page says CC BY 4.0 *and* "non-commercial research" | [UFPR VRI page](https://web.inf.ufpr.br/vri/databases/breast-cancer-histopathological-database-breakhis/) (`datasets/breakhis`) |
| SICAPv2 | Prostate biopsy patches, non-cancerous / Gleason 3 / 4 / 5 | Open, CC BY 4.0 | [Mendeley Data](https://data.mendeley.com/datasets/9xxm58dvs3) (`datasets/sicapv2`), ~2.2 GB |

EBHI (if the paper used it) is not yet in `datasets/`; add it only after confirming its host and licence.

All data stays under `data/` (gitignored) or on a Colab/Drive volume. Never commit patches or embeddings.

## Environment

- Python 3.11; PyTorch 2.x; `open_clip_torch` (QuiltNet, BiomedCLIP, PathGen-CLIP via OpenCLIP); `transformers` (PLIP, KEEP, CLIP); the CONCH package from [mahmoodlab/CONCH](https://github.com/mahmoodlab/CONCH); `timm`; `scikit-learn`, `netcal` or a hand-written ECE; `mapie` or a hand-written split-conformal routine.
- Descriptor generation: one open instruction LLM run locally (for example Qwen3-8B, Apache-2.0) so the descriptors can be regenerated exactly; record the model revision and decoding settings.
- Reference code for the descriptor and random-word baselines: [WaffleCLIP](https://github.com/ExplainableML/WaffleCLIP) (MIT).

| Model (Hugging Face id) | Licence / gating (HF API, 2026-11-12) |
| --- | --- |
| `openai/clip-vit-base-patch16` | No licence tag; OpenAI CLIP model card limits use to research |
| `microsoft/BiomedCLIP-PubMedBERT_256-vit_base_patch16_224` | MIT, open |
| `vinid/plip` | No licence on HF or GitHub (`PathologyFoundation/plip`); card says research use |
| `wisdomik/QuiltNet-B-32`, `wisdomik/QuiltNet-B-16` | MIT, open |
| `MahmoodLab/CONCH` | CC-BY-NC-ND 4.0, gated (auto); no redistribution of weights or derivatives |
| `Astaxanthin/KEEP` | MIT, open |
| `xiangjx/musk` | CC-BY-NC-ND 4.0, gated (manual approval) |
| `jamessyx/PathGen-CLIP-L` | CC-BY-NC-4.0, open |

PathChat is not publicly downloadable (no public Hugging Face repo found).

## Step-by-step replication

1. **Read the PDF first** (Atul, institutional access). Fill in the actual models, datasets, prompt templates, descriptor source and Table/Figure numbers below, and change any `verify`.
2. Download CRC-VAL-HE-7K, a stratified CRC-100K sample, BreakHis and SICAPv2. Split BreakHis by patient (the slide id is in the file name).
3. For each model, compute and cache L2-normalised image embeddings once per dataset.
4. Build the prompt conditions for each class:
   - (a) the class name in a single template;
   - (b) an ensemble of class-name templates (CONCH-style);
   - (c) LLM-generated morphology descriptors (Menon and Vondrick style: "a [class], which has [feature]");
   - (d) descriptors derived from NCIt definitions;
   - (e) the WaffleCLIP random-word and random-character controls.
5. Score each image against each class: the average text embedding over that class's descriptors, as in the source references. Predict the class with the highest score.
6. Report balanced accuracy, macro-F1 and weighted F1 per model and condition, with bootstrap 95% CIs. For BreakHis, resample patients, not images.
7. Calibrate: tune one temperature per model on the CRC-100K development sample only. Report ECE, Brier score and reliability diagrams on the test sets.
8. Conformal prediction: split-conformal (APS or LAC) calibrated on a held-out half of each test set. Report coverage at 90% and 95% and the average set size.

## Compute and cost

- Image embedding: ~15k test patches plus a 5–10k development sample × 9 models. That is 2–4 GPU-h on a Colab T4/L4, or an overnight laptop-CPU run for the ViT-B models. Cost: free on Colab, or about US$10 of Colab Pro units.
- Descriptor generation: under 1 GPU-h with an 8B open model; or a few US cents with an API model (but then results are not reproducible).
- No training is needed; everything is inference.

## Target numbers

- **Source paper:** unknown (verify): table and figure references, accuracy, ECE and conformal coverage all wait on the PDF.
- **Sanity anchors from the model papers:** check that your class-name-ensemble CONCH and PLIP numbers on CRC-VAL-HE-7K and SICAPv2 land near those reported in the CONCH paper (Lu et al., *Nat Med* 2024) and Noman et al. 2025 ([doi:10.1088/2632-2153/ae0557](https://doi.org/10.1088/2632-2153/ae0557), CRC-100K, five VLMs). Large gaps usually mean a template, normalisation or class-name mismatch.

## Known pitfalls

- **The source is unread.** Do not claim to reproduce or refute it until the PDF is checked.
- **Prompt tuning on the test set** is the commonest flaw in zero-shot pathology papers. Freeze all templates and descriptors on CRC-100K development patches before scoring any test set.
- **Pretraining overlap:** Kather and BreakHis images are widely reproduced online and in PubMed figures. They may be inside the image–text training data of PLIP (Twitter), QuiltNet (YouTube), CONCH, KEEP or PathGen-CLIP. Report per model, and do not treat zero-shot accuracy as generalisation proof.
- **BreakHis leakage:** images from the same patient at four magnifications are near-duplicates. Always split and bootstrap by patient.
- **Class-name artefacts:** "background" and "debris" in CRC-100K are easy for any model. Report macro scores both with and without the non-tissue classes.
- **Licences:** CONCH and MUSK are NC-ND, PathGen-CLIP NC, PLIP unlicensed, and BreakHis contradictory. Research use only; never publish embeddings or weights.

## Claude Code task list

1. Wait for Atul's PDF notes; update `study.yaml` `source.code_note`, this file's "What the original study did" and the target numbers.
2. Write `scripts/zs/embed.py`: cache image embeddings per model and dataset (outside the repo).
3. Write `scripts/zs/prompts.py`: generate conditions (a)–(e); save descriptor JSON with the LLM name, revision and seed (descriptor text may be committed; it is our own generated text).
4. Write `scripts/zs/score.py`: zero-shot scoring, bootstrap CIs (patient-level for BreakHis), temperature scaling, ECE/Brier and split conformal.
5. Run all models × conditions × datasets; commit only aggregate tables (CSV) and plots.
6. Compare with the PDF's numbers once available, and record any differences and their likely causes.
