---
enriched: true
---
## Where the field stands (checked 2026-11-12)

- **Source.** Lems et al., *IEEE JBHI* 2026 ([doi:10.1109/JBHI.2026.3750456](https://doi.org/10.1109/JBHI.2026.3750456); preprint [arXiv 2510.02037](https://arxiv.org/abs/2510.02037)). Dataset, nnU-Net baseline and sequestered benchmark. Its error analysis is qualitative only. The most frequent error is invasive epithelium called non-invasive, at biopsy edges or in solid tumour that resembles a DCIS core. Further errors occur in low-contrast slides, apocrine metaplasia, granulomatous inflammation, and debris or blood called necrosis.
- **Leaderboard.** [beetle.grand-challenge.org](https://beetle.grand-challenge.org/evaluation/beetle/leaderboard/) had 222 evaluated submissions on 2026-11-12. The top overall Dice is 0.927 against the baseline's 0.87. Non-invasive epithelium rose from 0.65 to 0.84 and necrosis from 0.51 to 0.79. Chasing Dice is crowded and unattractive.
- **Foundation-model segmenters on BEETLE already exist.**
  - Knowledge distillation from Virchow2 segmentation teachers, including LoRA, into compact students, evaluated on BEETLE, PUMA and IGNITE ([arXiv 2609.03947](https://arxiv.org/abs/2609.03947), September 2026).
  - TiSAM fuses SAM3 and UNI2-h features in a multi-scale decoder, and reports better cross-scanner consistency ([bioRxiv, doi:10.64898/2026.10.16.759688](https://doi.org/10.64898/2026.10.16.759688)). Whether BEETLE is one of its "four public datasets" is **verify** (abstract only; it cites BEETLE).
  - Ten pathology FMs were compared with leave-centre-out and leave-scanner-out CV on BEETLE as patch-level four-class classification ([J Imaging 2026, doi:10.3390/jimaging12080381](https://doi.org/10.3390/jimaging12080381)).
  - So "FM vs nnU-Net", "low-compute student" and "scanner generalisation" are taken.
- **Other citing work.** Label-free coreset selection with FMs uses BEETLE as one segmentation task ([arXiv 2610.05987](https://arxiv.org/abs/2610.05987)). A cross-institution similarity benchmark (MOSAIC, arXiv 2609.32876) and an IEEE conference segmentation paper (doi:10.1109/IIT.SRC67760.2026.11628966, title only) also cite it. None studies the in situ/invasive boundary or links errors to pathologist diagnoses.
- **In situ vs invasive segmentation outside BEETLE.** An IHC-guided attention U-Net reached Dice 0.70/0.79/0.75 for invasive, benign and in situ epithelium on TMAs. Pathologists scored the in situ output only 2.0 out of 5, and the authors say subclassification needs more work ([PLoS One 2025, doi:10.1371/journal.pone.0328033](https://doi.org/10.1371/journal.pone.0328033)). TMA cores, not WSIs, and no external lesion-level test.
- **BRACS with FMs.** A bioRxiv preprint (November 2026) maps BRACS lesion categories into a Prov-GigaPath embedding space as a morphological continuum ([doi:10.64898/2026.11.02.760689](https://doi.org/10.64898/2026.11.02.760689)). This is classification and embedding work, with no segmentation model.
- **TILs.** The TIGER results paper benchmarks computational TILs on 3,708 HER2+ and TNBC cases ([Nat Commun 2026, doi:10.1038/s41467-026-72956-x](https://doi.org/10.1038/s41467-026-72956-x)). TRIGS adds tumour-region-guided, FM-based TIL scoring on PARTNER, TransNEO and TCGA ([medRxiv, doi:10.64898/2026.09.15.26363116](https://doi.org/10.64898/2026.09.15.26363116)). Neither propagates tissue-segmentation errors into TIL error, and neither covers HR+/HER2− or ILC.

**Relation to other studies in this catalogue.** `find_dupes.py` found no match and no related study (2026-11-12). `fairness-tcga-cptac` uses TCGA slides for a different question, and `stain-robust-camelyon` is breast nodal metastasis. No overlap.

**Searches run on 2026-11-12.**
- OpenAlex:
  - `cites:` for the JBHI work W4414820322 (4 citing works) and for the Zenodo v1 record W7223755055 (1 more, a JIIM artefact-QC paper).
  - Keyword search returned "Search temporarily unavailable" on two attempts, so it was **not run**.
- Semantic Scholar citations of arXiv:2510.02037: 5 citing works (above). The distillation paper is missing there but present in OpenAlex.
- Europe PMC (2023 to 2026-11-12):
  - `(DCIS) AND invasive AND segmentation AND ("deep learning" OR "foundation model") AND H&E` (389 hits; none segments the in situ/invasive boundary with an external lesion-level test);
  - `BRACS AND (segmentation OR "invasive carcinoma") AND DCIS` (21 hits);
  - `BEETLE AND breast AND segmentation` (39 hits, mostly beetle-optimiser noise; found the J Imaging benchmark);
  - `TILs AND segmentation AND (error OR robustness) AND breast AND (TIGER OR "whole slide")` (382 hits);
  - `breast AND histopathology AND segmentation AND ("error analysis" OR "failure modes" OR taxonomy) AND pathologist` (561 hits, none relevant).
- Crossref (from 2024): four queries on in situ/invasive error analysis, BRACS external segmentation, ensemble-disagreement referral and segmentation-to-TILs error. Nothing relevant.
- arXiv API (1 search): `abs:breast AND abs:segmentation AND (abs:DCIS OR abs:BEETLE OR abs:in-situ)`. Found only the source, WSI-SAM, a multi-stain network and the IHC-guided paper.
- Web search (2 queries): BEETLE plus BRACS external DCIS/invasive evaluation, and segmentation-error propagation into TIL scores. Neither found such a study.

**Novelty check status:** each gap below was checked in at least two independent sources (OpenAlex citations, Semantic Scholar citations, Europe PMC, Crossref, web search). OpenAlex keyword search was down, so rerun it before the protocol.

### Gap 1: In situ vs invasive confusion, explained by a pathologist and tested against lesion diagnoses

- **Evidence:**
  - The source's Technical Validation names invasive-to-non-invasive misclassification as the most frequent error. It claims the error affects a representative subset without grade bias and is "unlikely to substantially impact" biomarker quantification. The claim is asserted, not measured.
  - Non-invasive epithelium is the class that degrades most externally (0.83 to 0.65 Dice, Fig. 3B).
  - There is no confusion-matrix breakdown, no taxonomy and no test against pathologists' lesion-level diagnoses.
- **Novelty check:** none of the searches found a study that codes segmentation errors at the DCIS/invasive boundary by morphological cause, or tests a BEETLE-type model against BRACS diagnoses. The PLoS One IHC-guided study shows that the problem is real and unsolved, on TMAs only.
- **Open data:** `beetle` and `tiger` (out-of-fold predictions with the released fold checkpoints), `bracs` (790 DCIS, 649 IC, 507 ADH, 756 FEA, 517 UDH, 836 PB and 484 normal ROIs; consensus of three pathologists; Aperio AT2, Naples).
- **Design sketch:**
  - *Hypotheses:* (a) Most in situ/invasive confusions fall into a few recurring morphological causes that a pathologist can name. (b) On BRACS, the predicted invasive-epithelium fraction separates IC from DCIS ROIs well (AUC ≥ 0.85), but false invasive calls are concentrated in specific mimics: sclerosing adenosis or radial scar within PB, ADH, cancerisation of lobules, and tangentially cut DCIS.
  - *Methods:*
    - Out-of-fold inference (each slide by its held-out fold model). Extract connected components where the reference and prediction disagree between invasive and non-invasive epithelium.
    - Sample about 300 such regions, stratified by centre, specimen type and histological type.
    - Atul codes each one blind to the model output direction. Draft codes: solid or cribriform DCIS core; DCIS with cancerisation of lobules; tangential cut or crush at a biopsy edge; isolated fragment without context; invasive cribriform or tubular mimicking glands; ILC single cells lost into "other"; sclerosing adenosis or radial scar; apocrine or other metaplasia; myoepithelial layer visible but ignored; reference label wrong.
    - A second pathologist re-codes 20% for Cohen's κ (or Atul re-codes after 4 weeks if no second reader is available).
    - BRACS: run the 5-model ensemble on each ROI at 0.5 µm/px, both ROI-only and ROI-in-WSI context. The outcome is the invasive fraction of predicted epithelium.
  - *Metrics:*
    - Pooled out-of-fold confusion matrix; share of disagreement area per cause, with bootstrap CIs by patient.
    - BRACS: AUC of IC vs DCIS, IC vs all non-invasive, and the false-invasive rate per BRACS subtype at a threshold fixed on BEETLE out-of-fold data.
    - Effect of context (ROI-only vs WSI context).
    - Leaderboard Dice as a reproduction anchor.
  - *Baselines:* the BEETLE nnU-Net (primary). Optional: an open-licence FM with a light decoder (e.g. H-optimus-0, Apache-2.0) trained on the same folds, to ask whether FMs make the same mistakes.
  - *Reporting guideline:* CLAIM 2024, with TRIPOD+AI external-validation items for BRACS.
- **Rating:** feasibility 4, novelty 4, RunPod (inference only), about 8 weeks including expert coding time.

### Gap 2: Do segmentation errors change the biomarker? Tumour area and TILs region sensitivity

- **Evidence:** BEETLE's stated purpose is biomarker quantification (Background), but the paper never measures how segmentation error shifts a biomarker. Stroma is folded into "other", so stromal TILs cannot be scored from BEETLE classes alone. The paper notes this when explaining why only TIGER invasive-tumour Dice could be computed.
- **Novelty check:** the TIGER results paper and TRIGS evaluate full TIL pipelines, not error propagation from the tissue mask. The web search and the Crossref and Europe PMC TIL queries found no sensitivity analysis of TIL scores to segmentation errors.
- **Open data:** `tiger`. The 82 `wsitils` slides have pathologist TIL scores and do not overlap BEETLE (checked by slide id). `beetle` out-of-fold masks.
- **Design sketch:**
  - Compute tumour-bulk and peritumoral stromal regions from (a) the BEETLE model and (b) the same model with the in situ/invasive confusions corrected or perturbed.
  - Count lymphocytes with an open TIGER pipeline (licence **verify** per algorithm).
  - Correlate with the 82 pathologist scores.
  - Report how much TIL score and category (0–10%, 11–40%, > 40%) change per unit of segmentation error.
- **Rating:** feasibility 3 (needs a lymphocyte detector and a stroma definition), novelty 4, RunPod, about 6 weeks. A good second paper.

### Gap 3: Ensemble disagreement as a referral signal

- **Evidence:** the source ships five fold models but reports only the ensemble. Per-pixel disagreement between them is free uncertainty that the paper does not use.
- **Novelty check:** the Crossref query on ensemble-disagreement referral in breast histopathology segmentation and the Europe PMC searches found nothing specific to this task.
- **Open data:** `beetle` (out-of-fold, though each region has only one held-out model, so the disagreement must come from the other four, which saw the region during training; flag this). Cleaner: BRACS, where all five are external.
- **Design sketch:** compute the variance of the softmax across the five models per region. Measure the error-detection AUC and coverage/risk curves for "refer to pathologist" at fixed review budgets. Check whether high-uncertainty regions map onto Gap 1's error causes.
- **Rating:** feasibility 4, novelty 3, RunPod, +1–2 weeks on top of Gap 1. Fold it into Gap 1 as a secondary aim.

### Gap 4: Foundation-model segmenters and low-compute variants (not recommended)

- **Evidence:** the source uses a CNN nnU-Net only.
- **Novelty check:** already done. Virchow2 teachers distilled to small students on BEETLE (arXiv 2609.03947), TiSAM (bioRxiv 2026), and ten FMs under leave-centre/scanner-out CV on BEETLE (J Imaging 2026). The leaderboard top is already at 0.927.
- **Rating:** feasibility 4, novelty 2. Skip, except as the optional comparator in Gap 1.

### Gap 5: Indian and LMIC scanners and staining (deferred)

- **Evidence:** all BEETLE centres are in Europe and the USA. No Indian or low-cost-scanner slides are included.
- **Open data:** no open Indian breast segmentation set with pixel labels was found. BRACS (Italy, Aperio AT2) adds a new centre but not an LMIC one. Stain and blur augmentation, or simulated low-cost capture, could stand in, but these are weak surrogates.
- **Rating:** feasibility 2, novelty 3. Keep as a discussion point. Revisit if an open Indian breast WSI cohort appears.

## Recommended extension

**Gap 1, with Gap 3 as a secondary aim:** "Where do breast cancer segmentation models confuse in situ with invasive carcinoma? A pathologist error taxonomy on out-of-fold BEETLE predictions and an external lesion-level test on BRACS."

Why this one:
- It tests the source's own unmeasured claim (that in situ/invasive errors do not matter) on the class that degrades most externally.
- No training is needed. The released per-fold checkpoints give honest out-of-fold predictions, so compute is about 10–20 GPU-h and the work is mostly expert review.
- It is squarely a pathologist's contribution. The error taxonomy (cancerisation of lobules, sclerosing adenosis, tangential cuts, ILC single cells) cannot be produced by ML groups alone, and the field has moved past Dice tuning (222 leaderboard entries; FM segmenters already published).
- BRACS supplies an independent centre and scanner with consensus diagnoses across the exact differential that matters (UDH, ADH, DCIS, IC), so the external test is clinically framed rather than pixel-framed.
- Data access is light: BEETLE and TIGER need no account; BRACS needs free registration.

Expected time: about 8 weeks to a medRxiv or arXiv (eess.IV) preprint. Zero-APC journals: Laboratory Investigation and Modern Pathology (subscription route, no author fee), and J Imaging Informatics in Medicine. IEEE JBHI, the source's venue, is free only for papers of 8 pages or fewer, so it fits only a short version.
