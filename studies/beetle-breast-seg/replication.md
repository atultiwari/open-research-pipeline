---
enriched: true
---
## What the original study did

Lems et al. (Radboudumc, Nijmegen, with NKI, Trento, Verona, Pilsen and Seattle) built BEETLE, a breast cancer H&E segmentation dataset with four classes: invasive epithelium, non-invasive epithelium, necrosis and other. The development set is 587 biopsies and resections from 527 patients. It combines three clinical centres (RUMC, NKI, SCH) with two public sources (the TIGER training WSIs and TCGA-BRCA via BCSS), scanned on seven scanners. The authors deliberately added morphologies that earlier datasets lack: low-grade HR+/HER2− tumours, invasive lobular carcinoma with dispersed single cells, and DCIS. Annotation mixed manual polygons, a CK8-18-guided epithelium network, HoVerNet-assisted single-cell labels and iterative hard-negative mining with an nnU-Net. To validate the data, they trained a 5-fold nnU-Net-for-pathology ensemble and tested it on a sequestered external set (170 ROIs from 54 WSIs, three new centres and scanners) that now runs as an open-ended Grand Challenge benchmark.

**Publication status (checked 2026-11-12).** Peer-reviewed version: *IEEE J Biomed Health Inform* 2026, [doi:10.1109/JBHI.2026.3750456](https://doi.org/10.1109/JBHI.2026.3750456), open access under CC BY-NC-ND 4.0 (Crossref and OpenAlex). The IEEE page needs JavaScript and blocks plain HTTP clients, so the JBHI full text was **not read**. This guide is based on the preprint [arXiv 2510.02037v1](https://arxiv.org/abs/2510.02037) (October 2025, CC BY-NC-SA 4.0), the Zenodo record, the GitHub README and the challenge page. Volume, pages and any changes in numbers between versions are **verify**. The README (updated September 2026) and the challenge page repeat the preprint's headline numbers.

## Data

| Dataset | Use | Access | Size and notes |
| --- | --- | --- | --- |
| BEETLE (`datasets/beetle`), [Zenodo v2](https://zenodo.org/records/22751764) | Development WSIs, masks, model weights, evaluation ROIs | Open, CC BY-NC-SA 4.0, no account | 150.89 GB: `images.zip` 147.21 GB, `annotations.zip` 1.82 GB, `model.zip` 1.86 GB, `data_overview.csv` |
| TIGER training (`datasets/tiger`), [AWS registry](https://registry.opendata.aws/tiger/) | 191 of the 587 development WSIs exist **only** here | Open, CC BY-NC 4.0 (TCGA slides keep TCGA terms) | `wsirois/wsi-level-annotations/images/`: 196 WSIs, 79.3 GB |
| TCGA-BRCA (`datasets/tcga`) | Source of 164 development slides | Open | Already supplied as TIFF via BEETLE (17) and TIGER (147); no GDC download needed |
| BRACS (`datasets/bracs`), [site](https://www.bracs.icar.cnr.it/) | External lesion-level test for the extension | Free registration (no anonymous accounts); licence not stated on the site, paper CC BY-NC; citation required | 547 WSIs (189 patients), 4,539 ROIs (PNG) from 387 WSIs; Aperio AT2 at 0.25 µm/px; IRCCS Fondazione Pascale and ICAR-CNR, Naples ([Brancati et al. 2022](https://doi.org/10.1093/database/baac093)); ROI download size **verify** |

**Which slides come from where.** `data_overview.csv` (one row per WSI) has an empty `wsi_path` for 191 development slides: 147 TCGA-BRCA slides that overlap BCSS/TIGER, 26 RUMC and 18 Jules Bordet slides. All 191 match file names in the TIGER bucket (checked 2026-11-12). Fetch them with `aws s3 cp --no-sign-request s3://tiger-training/wsirois/wsi-level-annotations/images/<name>.tif` (us-west-2). The BEETLE masks for these slides are in `annotations.zip`.

**What the CSV tells you (2026-11-12).** Development: RUMC 237, TCGA 164, NKI 113, SCH 55, JB 18 WSIs; 436 resections, 151 biopsies; five patient-level folds of 114–120 slides. Evaluation: Biopticka, SCDC and UW Medicine, 18 WSIs each (35 biopsies, 19 resections). Annotation provenance is recorded per slide: 386 manual, 163 remapped from TIGER or BCSS, the rest assisted by the epithelium network or HoVerNet.

**Licence chain.** BEETLE data is CC BY-NC-SA 4.0 and TIGER is CC BY-NC 4.0, so both are non-commercial. Share-alike means that any masks we ever publish must carry CC BY-NC-SA. We will not publish masks: only code and aggregate metrics are committed. The evaluation ROI annotations are not public. Results on that set come only from the [leaderboard](https://beetle.grand-challenge.org/evaluation/beetle/leaderboard/).

**Storage.** About 230 GB for BEETLE plus the TIGER slides. On RunPod, use a network volume and unzip `images.zip` there. Locally, keep everything under `data/` (gitignored). For the extension you can skip whole WSIs that have no annotated invasive or non-invasive region.

## Environment

From `code/docker/requirements.txt` and the Dockerfile in [DIAGNijmegen/beetle](https://github.com/DIAGNijmegen/beetle):
- base image `pytorch/pytorch:2.0.1-cuda11.7-cudnn8-runtime` (Python 3.10 in that image, **verify**);
- `torch==2.0.1`, `numpy==1.24.3`, `Pillow==11.3.0`, `wandb==0.21.2`;
- `pathology-whole-slide-data` pinned at commit `1e4c6ca`;
- [nnUNet-for-pathology](https://github.com/DIAGNijmegen/nnUNet-for-pathology) (Apache-2.0) pinned at commit `92cf757` in the requirements. The README says training used the `nnunet_for_pathology_v2` branch at commit `ea92447` with HED augmentation 0.05/0.05/0.05. Use the requirements pin for inference.

Build the Docker image (`code/docker/build.sh`) instead of installing by hand. CUDA 11.7 wheels may not run on the newest GPUs; an A40, L4 or A100 is safe. ASAP or QuPath is needed to view masks.

## Step-by-step replication

The repo contains inference code only (no training code), plus all five fold checkpoints. Replication therefore means rerunning inference, not retraining.

1. Clone the repo outside this repository. Download Zenodo **v2** directly: the repo's `download_all.sh` still points to the v1 record (16812932). The v1 and v2 zips have identical sizes; only the CSV differs.
2. Pull the 191 TIGER slides listed with an empty `wsi_path`.
3. Check `model.zip`. It holds `fold_0` … `fold_4/checkpoint_best.pth` (about 371 MB each), `plans.json` and `dataset.json`.
4. **External set (cheap).** Run `code/docker/run_inference.sh` on the 170 evaluation ROI PNGs with the 5-model ensemble. Submit the masks to the leaderboard (free Grand Challenge account). Target: overall Dice 0.87. Note that the authors expanded each ROI's context from the WSI before inference. The released script's handling of this is **verify**, so a ROI-only run may score lower.
5. **Out-of-fold cross-validation (the basis of the extension).** For each fold *k*, run `fold_k` alone on the annotated regions of the slides whose `validation_fold` is *k*. Run it at whole-slide level with sliding windows, then crop to the annotation. Pool the confusion matrices over all annotated pixels in each fold and compute Dice per class. Report the mean ± SD over folds, as in the source.
6. Map TIGER invasive-tumour predictions as the authors did if you also want the TIGER test comparison. This needs a TIGER challenge submission and is optional.

## Compute and cost

- Leaderboard reproduction: 170 ROIs × 5 models, under 1 GPU-hour.
- Out-of-fold inference: the annotated area is 5,567 mm². At 0.5 µm/px that is roughly 85,000 patches of 512 × 512, before context padding. Each region needs only its own fold model. Rough estimate: 3–8 GPU-h on an L4/A40, dominated by WSI reading. Re-time on 10 slides.
- Download time (about 230 GB) is the main cost. The README estimates 3.5 h at 100 Mbps for the Zenodo part.
- RunPod total about US$5–15 for replication alone.

## Target numbers

From arXiv v1 (Fig. 3 and text); check them against the JBHI version:
- 5-fold CV Dice: overall 0.92; other 0.97, non-invasive epithelium 0.83, invasive epithelium 0.78, necrosis 0.75.
- External evaluation set: overall 0.87; other 0.94, invasive 0.78 (NST 0.77, ILC 0.78), non-invasive 0.65, necrosis 0.51. Necrosis by centre ranges from 0.69 (Biopticka) to 0.08 (SCDC).
- TIGER experimental and final test sets, invasive tumour only: 0.79 and 0.77 (the best TIGER entries scored 0.79 and 0.81).

Context from the live leaderboard (2026-11-12): 222 evaluated submissions. The best overall Dice is 0.927 (non-invasive 0.835, invasive 0.879, necrosis 0.785), so the baseline has been clearly surpassed.

## Known pitfalls

- **Two download sources.** Training without the 191 TIGER slides silently drops a third of the development set, including 147 of the 164 TCGA-BRCA slides.
- **Fold leakage.** Out-of-fold numbers are valid only if each slide is predicted by the model whose fold held it out. The final 5-model ensemble has seen every development slide.
- **Sparse labels.** Many development annotations are sparse. Score only labelled pixels and never treat unlabelled pixels as "other".
- **Label noise from remapping.** TIGER merges necrosis and calcification inside DCIS into "in-situ tumour". BEETLE re-annotated these only in some ROIs (RUMC, JB, BCSS necrosis), so residual inconsistencies are expected in the 163 remapped slides.
- **Class-imbalanced Dice.** Necrosis is under 2% of evaluation area, and a few false positives swing its Dice. Report the confusion matrix and area-weighted errors as well as Dice.
- **Context.** Invasive and in situ calls depend on architecture beyond a 512-pixel patch. ROI-only inference underestimates WSI-level performance.
- **Licences.** NC-SA data and NC TIGER slides: research use only, and no masks, tiles or features in the repo.
- **Version drift.** Cite Zenodo v2 (10.5281/zenodo.22751764). The preprint and README cite v1 (16812932).

## Claude Code task list

1. Create `code/beetle/` in this repo for scripts only. All data lives in `data/beetle/`, `data/tiger/` and `data/bracs/` (gitignored) or on a RunPod volume.
2. Download Zenodo v2 and verify MD5s from the Zenodo API. Parse `data_overview.csv` and list the 191 TIGER-only slides. Download them from `s3://tiger-training/wsirois/wsi-level-annotations/images/`.
3. Build the BEETLE Docker image. Run the ensemble on the 170 evaluation ROIs and submit to the leaderboard. Record the returned per-class and per-centre Dice in `results/beetle/leaderboard.csv`.
4. Write `code/beetle/oof_infer.py`: for each slide, load the checkpoint of its `validation_fold`, run sliding-window inference over the bounding box of the annotations plus a 1 mm margin, and save the softmax as compressed arrays in `data/`.
5. Write `code/beetle/oof_metrics.py`: pooled confusion matrices per fold, Dice per class, mean ± SD. Compare with 0.92/0.97/0.83/0.78/0.75. Commit only the aggregate table.
6. Stratify the out-of-fold metrics by source, scanner, specimen type and annotation provenance (all from the CSV). Commit only the aggregate tables.
7. Run `python3 scripts/validate.py` before any commit.
