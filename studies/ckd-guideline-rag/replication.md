---
enriched: true
---
## What the original study did

Sesen, Yeung and Asgari (King's College London and Guy's and St Thomas', BMJ Digital Health & AI 2026, [doi:10.1136/bmjdh-2026-000041](https://doi.org/10.1136/bmjdh-2026-000041), CC BY-NC 4.0) compared three ways of answering chronic kidney disease (CKD) questions about 70 synthetic patients: GPT-4o alone, GPT-4o with vector retrieval (RAG) over the NICE CKD guideline (NG203, last updated 2021), and GPT-4o with Microsoft GraphRAG over the same guideline. Each patient had 17 features (demographics, blood pressure, diabetes, GFR and stage, urine ACR, haemoglobin, ferritin, iron, calcium, phosphate, PTH, potassium, bicarbonate), and each pipeline answered the same nine questions per patient. One consultant nephrologist wrote the reference answers and graded every answer as correct or incorrect. GPT-4o also judged correctness, patient specificity and clarity.

Main findings (full text read via Europe PMC, [PMC13735396](https://pmc.ncbi.nlm.nih.gov/articles/PMC13735396/)):
- Clinician-rated correctness was 70.8% for GPT-4o alone, 76.6% for RAG and 75.6% for GraphRAG (RAG vs baseline McNemar p=0.045; GraphRAG vs baseline p=0.057; RAG vs GraphRAG p=0.897).
- Retrieval helped most on look-up questions: monitoring frequency rose from 0.44 to 1.00 with either retrieval method.
- Retrieval hurt badly on "what other CKD drugs should I consider" (baseline 1.00, RAG 0.28, GraphRAG 0.10 in the text; 0.19 in Table 2), because NG203 predates the NICE appraisals of SGLT2 inhibitors and finerenone. The authors call this a scope artefact.
- All pipelines failed the 5-year Kidney Failure Risk Equation (KFRE) question (0.03 to 0.31), partly because the equation sits in the guideline as an image.
- GraphRAG gave the most patient-specific but the longest and least clear answers. Length explained the trade-off (partial correlation of specificity and clarity, controlling for length, about 0).
- Clinician and GPT-4o-judge agreement: kappa 0.63 overall, 0.70 to 0.97 on determinate questions, 0.13 to 0.36 on open-ended ones. The judge ranked the plain LLM first, the opposite of the clinician.
- The knowledge graph was sparse (208 nodes, 280 edges), fragmented by duplicates such as "CKD" versus "Chronic Kidney Disease".

**Replicability verdict: not directly replicable.** Three things block an exact replication:
1. **The cohort and answer key are private.** The data statement says only "available upon reasonable request". The supplement does publish the feature list (Table 1), the nine questions (Table 2), one example patient (Table 3), all prompt templates, the judge prompt and the clinician rubric (Table 8). No code is released.
2. **The corpus cannot be used outside the UK for AI.** NICE's [UK Open Content Licence](https://www.nice.org.uk/reusing-our-content/nice-uk-open-content-licence) (checked 2026-11-12) is UK-only and expressly excludes using AI on NICE content in any system or service. Individuals may use AI tools on NICE content only for personal research, education and study, and not in any publication or service. NICE's [terms and conditions](https://www.nice.org.uk/terms-and-conditions) say AI use needs an approval process, a licence and, for international use, a fee. Atul works in India, and the project rules forbid paid data, so **NG203 is not used**.
3. **The model is closed.** GPT-4o (2024-08-06) on Azure; the retired snapshot may not stay available.

**Closest open surrogate:** the KDIGO 2024 CKD guideline (`kdigo-2024-ckd`, CC BY-NC-ND 4.0), which is current, international, and covers the content NG203 lacked (SGLT2 inhibitors, finerenone, KFRE-based referral thresholds). Patients are rebuilt from the published feature list, with lab values anchored to NHANES. The nine questions are public and can be reused verbatim.

## Data

| Item (`datasets/` id) | What it gives | Licence as stated | How to get it |
| --- | --- | --- | --- |
| KDIGO 2024 CKD guideline (`kdigo-2024-ckd`) | Retrieval corpus, about 144,000 words, 199 pages | CC BY-NC-ND 4.0 (PDF and Crossref) | Free PDF from the [KDIGO guideline page](https://kdigo.org/guidelines/ckd-evaluation-and-management/); no login |
| NHANES 2017–Mar 2020 (`nhanes`) | Real joint distributions of creatinine, urine ACR, potassium, bicarbonate, calcium, phosphate, albumin, haemoglobin, ferritin and iron | US public-use data under the NCHS data use agreement | XPT files: `P_DEMO`, `P_BIOPRO`, [`P_ALB_CR`](https://wwwn.cdc.gov/Nchs/Data/Nhanes/Public/2017/DataFiles/P_ALB_CR.htm), `P_CBC`, `P_FERTIN`, `P_BPXO`, `P_DIQ` |
| ISN anaemia of CKD consensus 2025 (`isn-anaemia-ckd-2025`) | Indian-context second corpus for the anaemia question | CC BY-NC-SA 4.0 | Free PDF from Indian Journal of Nephrology |
| MedCalc-Bench Verified (`medcalc-bench`) | External check of eGFR calculators (CKD-EPI, MDRD, Cockcroft-Gault items) | CC-BY-SA-4.0 | Hugging Face, not gated |

Notes:
- NHANES `P_BIOPRO` has creatinine (`LBXSCR`), potassium (`LBXSKSI`), bicarbonate (`LBXSC3SI`), calcium (`LBXSCA`), phosphorus (`LBXSPH`) and albumin (`LBXSAL`); `P_ALB_CR` has the urine ACR in mg/g (`URDACT`). Together with age and sex, these cover every input of the 4- and 8-variable KFRE. NHANES has **no PTH** in recent cycles, so the bone-disease question needs a simulated PTH drawn from published CKD-stage ranges (state this).
- Few NHANES adults have eGFR below 30 (count: verify). Generate advanced-stage cases by perturbing real profiles, and say so.
- Everything stays in `data/` (gitignored). Never commit guideline text, chunk indexes, embeddings, knowledge graphs, NHANES rows or generated cases. Commit code and aggregate results only.

## Environment

- Python 3.11 or 3.12.
- Retrieval: `llama-index` (MIT, as in the source) for vector RAG; [`microsoft/graphrag`](https://github.com/microsoft/graphrag) (MIT) for GraphRAG. The source used the [Azure GraphRAG accelerator](https://github.com/Azure-Samples/graphrag-accelerator), which is now archived (GitHub API, 2026-11-12); run the library directly with a local OpenAI-compatible endpoint. Optional second graph method: [LightRAG](https://github.com/HKUDS/LightRAG) (MIT).
- Embeddings: `text-embedding-3-small` to mirror the source (API), plus an open embedder (`BAAI/bge-m3`, MIT; or `Qwen/Qwen3-Embedding-0.6B`, Apache-2.0).
- Inference: vLLM or llama.cpp `llama-server` (OpenAI-compatible). Pin versions.
- PDF parsing: `pdfplumber` or `docling` for tables; check the heat map and KFRE tables by hand.
- Analysis: `pandas`, `scipy`, `statsmodels` (McNemar, Wilcoxon with Pratt ties, mixed-effects logistic), `scikit-learn` (Cohen's kappa); Gwet's AC1 via `irrCAC`.

## Step-by-step replication

There is no code, so this is a reimplementation from the paper and supplement.

1. **Cases.** Write `make_cases.py`:
   - load NHANES 2017–Mar 2020 adults; compute eGFR with CKD-EPI 2021 (race-free);
   - keep people with eGFR below 60 or ACR at least 30 mg/g;
   - sample 70 profiles stratified by GFR stage to match the source split (18 early: G2–G3a; 52 late: G3b–G5), perturbing where NHANES is too thin;
   - keep the source's 17 features. Add ferritin and iron from `P_FERTIN`/`P_BIOPRO`, and simulate PTH;
   - render each case with the source's structured template (supplement, "patient parameters template"). Convert units to those the source used (Hb g/dL, ACR mg/mmol, calcium and phosphate mmol/L).
2. **Reference answers.** For determinate and numerical questions (Q1 referral, Q2 monitoring frequency, Q6 potassium, Q7 bicarbonate, Q9 KFRE), compute the answer from rules taken from KDIGO 2024 and the published KFRE coefficients ([Tangri et al., JAMA 2016](https://doi.org/10.1001/jama.2015.18202)). For open-ended questions (Q3 blood pressure, Q4 anaemia, Q5 bone, Q8 other drugs), the clinician raters write the key before seeing any model output.
3. **Corpus.** Parse the KDIGO 2024 PDF; drop references and third-party figures; check that the heat map, monitoring table and KFRE thresholds survive as text.
4. **Pipelines (mirror the source):**
   - *Baseline:* one prompt per patient with all nine questions and two few-shot examples, temperature 0.1 (source asymmetry kept for the replication arm);
   - *Vector RAG:* 512-token chunks, 50-token overlap, top 5 by cosine similarity, one prompt per question, temperature 0.1;
   - *GraphRAG:* default `graphrag index` on the same corpus, local search, `community_level=2`, temperature 0.0.
5. **Models:** GPT-4o (2024-08-06 if still served; otherwise the closest snapshot, recorded) as the anchor; then the open panel in `extension.md`.
6. **Scoring:** clinician binary correctness with the source rubric (supplement Table 8); LLM-judge correctness with the published judge prompt; patient specificity (count of the 17 features used); clarity (1–10). Also run a judge from a different model family.
7. **Statistics:** McNemar (exact) for binary outcomes; Wilcoxon with Pratt ties for clarity and specificity; Cohen's kappa and Gwet's AC1 for clinician–judge agreement, overall and per question; Spearman and partial Spearman for length effects.

## Compute and cost

- 70 cases × 9 questions × 3 pipelines = 1,890 answers per model, plus the same number of judge calls.
- GPT-4o anchor: the source reports about US$0.006 (baseline), US$0.064 (RAG) and US$0.231 (GraphRAG) per patient, so a 70-patient run costs a few dollars plus judging. GraphRAG indexing of KDIGO (about 6× the size of NG203) with GPT-4o: roughly US$5–20 (verify with a dry run).
- Open models: about 2–4 GPU-h per model for all three pipelines on an L40S; local GraphRAG indexing with a 9–20B model: about 2–5 GPU-h.
- Laptop: case generation, rule engine, analysis.

## Target numbers

The corpus differs, so match **patterns**, not exact values:
- RAG and GraphRAG beat the baseline on look-up questions (source: monitoring frequency 0.44 → 1.00, Table 2).
- The drug-expansion deficit should **shrink or vanish** on KDIGO 2024, because it covers SGLT2 inhibitors and finerenone. If it does, that confirms the authors' scope explanation; if it does not, the deficit is not only a corpus problem.
- KFRE should stay poor without a calculator (source 0.03–0.31) and improve with one.
- Specificity rises and clarity falls from baseline to RAG to GraphRAG (source Table 4: clarity 9.01, 8.53, 7.80; specificity 2.35, 3.77, 6.59), largely through length.
- Clinician–judge kappa high on determinate and low on open-ended questions (source Table 3).

## Known pitfalls

- **Corpus licences.** NICE NG203 is out (see verdict). KDIGO is NC-ND: keep indexes and graphs private. The ISN guideline is NC-SA.
- **Image-only content.** The source's KFRE failure came partly from an equation embedded as an image. KDIGO also carries key content in figures and tables (the heat map). Check parsing before blaming the model.
- **Prompt asymmetries in the source.** Baseline used few-shot examples and one batched prompt; retrieval arms did not. Temperatures differed (0.1 vs 0.0). Replicate them once for comparability, then remove them in the main experiment.
- **Same-model judging.** GPT-4o judged its own outputs. Use a judge from another family and report both.
- **One rater who also wrote the key.** Use two blinded raters, keys written before outputs are seen.
- **Safety-filter false positives.** The source had to reword the bicarbonate question after a self-harm filter fired. Log refusals as a separate outcome.
- **Units.** NG203 and the source use ACR in mg/mmol; KDIGO gives both mg/g and mg/mmol; NHANES and most Indian labs report mg/g and creatinine in mg/dL. Unit mix-ups are a likely error source and should be measured, not hidden.
- **Archived accelerator.** The Azure GraphRAG accelerator is archived; library defaults have changed since 2025. Pin the `graphrag` version and record the indexing configuration.
- **Text discrepancy in the source.** GraphRAG's Q8 score is 0.10 in the text and 0.19 in Table 2; cite both.

## Claude Code task list

1. In a separate analysis repo (not this catalogue), add `data/`, `indexes/`, `runs/` and `*.parquet` to `.gitignore`.
2. Download NHANES XPT files and the KDIGO PDF into `data/`; record file checksums in `runs/meta.json`.
3. Write `make_cases.py` (step 1) and `rules.py` (step 2: KDIGO staging, heat-map risk and monitoring frequency, referral rules, CKD-EPI 2021, 4- and 8-variable KFRE). Unit-test `rules.py` against worked examples from the KDIGO text and MedCalc-Bench eGFR items.
4. Write `build_corpus.py` (step 3) with a manual check list for tables.
5. Write `pipelines/{baseline,rag,graphrag}.py` mirroring the source settings, served through one OpenAI-compatible client.
6. Run the GPT-4o anchor (if available) and one open model end to end on 10 cases; fix parsing.
7. Run all 70 cases; write `score.py` (rule-based scoring, LLM judges, specificity, clarity) and `stats.py` (step 7).
8. Prepare blinded grading sheets (pipeline and model hidden, order randomised) for the two raters.
9. Save aggregate tables to `results/replication.md` and `results/*.csv` only.
