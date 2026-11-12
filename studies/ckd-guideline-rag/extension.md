---
enriched: true
---
## Where the field stands (checked 2026-11-12)

- **Source:** Sesen et al. 2026 ([doi:10.1136/bmjdh-2026-000041](https://doi.org/10.1136/bmjdh-2026-000041)). GPT-4o only, NICE NG203 only (2021), 70 private synthetic patients, nine questions, one nephrologist who both wrote the key and graded, GPT-4o as its own judge. No code. The authors' own future-work list (Discussion and Limitations): multiple guidelines, a calculator or function-calling step for KFRE, a second independent rater, a judge from a different model family, out-of-scope detection, ontology normalisation of the graph, a summarisation step for verbose GraphRAG output, and real-patient validation.
- **Closest prior and parallel work:**
  - [Miao et al., Medicina 2024](https://doi.org/10.3390/medicina60030445): a ChatGPT-based model with RAG aligned to KDIGO 2023 CKD guidance. Descriptive review and demonstration, no controlled evaluation.
  - [KidneyTalk-open, arXiv 2503.04153](https://arxiv.org/abs/2503.04153): no-code local deployment of open LLMs (DeepSeek-R1, Qwen2.5) with a kidney document knowledge base and agentic retrieval, tested on 1,455 nephrology exam questions. Exam MCQs, not patient-specific decision support; no GraphRAG, no calculator, no expert error analysis.
  - [Yeh et al., medRxiv 2026](https://doi.org/10.64898/2026.05.28.26353938): 100 synthetic CKD vignettes with KDIGO 2024-based omission criteria for SGLT2 inhibitors, finerenone and RAS inhibitors; four LLMs, no retrieval. Near-ceiling detection of SGLT2i and finerenone omissions; discordance at eGFR decision boundaries. **Already covers "can LLMs spot missing renoprotective drugs" without retrieval.**
  - [Sulaiman et al., medRxiv 2026](https://doi.org/10.64898/2026.07.31.26359439): 50,000 synthetic diabetes–CKD–hypertension patients; naive RAG versus multi-agent architectures with Llama3-8B and Mistral-7B under knowledge-base shift, including temporal drift in eGFR thresholds. Medication reconciliation, not guideline question answering; no GraphRAG; no human grading. **Partly covers "stale corpus" with small models.**
  - [Yano et al., medRxiv 2026](https://doi.org/10.64898/2026.07.15.26358121): ten complex longitudinal nephrology cases; frontier LLM versus static guideline RAG versus a multi-agent refinement pipeline; four nephrologists graded. Static RAG did not beat the plain LLM.
  - [Alexiou et al., JAMIA 2026](https://doi.org/10.1093/jamia/ocag178): a 14-guideline GraphRAG agent for vascular surgery with a router, a context gate that withholds retrieval when key data are missing, and refusal of all out-of-scope queries. Shows the multi-guideline and out-of-scope design is feasible, in another specialty.
  - [Shibakov, medRxiv 2026](https://doi.org/10.64898/2026.02.13.26346284): five commercial LLMs on 4,018 NHANES 2017–2018 adults, detecting eight lab patterns (including CKD risk by KDIGO criteria) from biomarkers. No retrieval, no management questions, no KFRE, closed models.
  - Tool-augmented calculation is established: [MeNTi](https://arxiv.org/abs/2410.13610), [AgentMD](https://arxiv.org/abs/2402.13225), [arXiv 2610.21477](https://arxiv.org/abs/2610.21477) (86.7% on MedCalc-Bench with generated tools). None combines a calculator with guideline retrieval for CKD or KFRE.
  - GraphRAG in medicine is busy (EyeRAG, MedSumGraph, a gestational-diabetes local GraphRAG, MED-COPILOT on WHO and NICE guidelines, and a JMIR 2026 scoping review of RAG/GraphRAG evaluation methods), but **none found in nephrology other than the source**.
- **Nothing found** on: RAG versus GraphRAG over KDIGO 2024; small open models for CKD guideline decision support with patient cases; rule-computed answer keys for guideline RAG evaluation; unit-format robustness (mg/g versus mg/mmol, mg/dL versus µmol/L) of guideline RAG; Indian national guidance as a competing corpus; a pathologist's taxonomy of lab-interpretation errors in CKD decision support.

**Searches run on 2026-11-12:**
- **OpenAlex:** one keyword search succeeded ("retrieval-augmented generation chronic kidney disease guideline", from 2024, 25 by relevance: the source, Miao 2024, a CKD-diet RAG study and general reviews). The next four returned "Anonymous search is paused"; **not checked** beyond the first query. Citing-works search: the source has 0 citations in Crossref.
- **Europe PMC** (9 queries, 2024-01-01 to 2026-11-12, newest first, 25–40 each): RAG/GraphRAG + CKD/nephrology/KDIGO + LLM (221 hits); GraphRAG/graph RAG + guideline + clinical (92); KFRE/eGFR + LLM (full text, too broad; rerun restricted to title/abstract: 36); open-weight/local + RAG + guideline + India/LMIC (158); LLM-as-judge + clinician agreement + guideline (41); title/abstract KDIGO + LLM (11); title/abstract CKD/nephrology + LLM + guideline/decision support (47); title/abstract GraphRAG (92). Abstracts read for the eight closest papers above.
- **arXiv API** (4 calls, at least 6 s apart): kidney/nephrology/KDIGO/CKD + retrieval/RAG/GraphRAG + language model (13 results; only KidneyTalk-open relevant); GraphRAG + guideline + clinical (5; MED-COPILOT, a tuberculosis model, NCCN breast plans); medical calculator / risk equation / eGFR + tool/agent + language model (25; the calculator papers above); id lookup of three papers.
- **Semantic Scholar:** not used (no key; earlier sessions were rate-limited).
- **Web search** (5 queries): NICE AI reuse terms; KDIGO reuse terms; Indian CKD guidelines (ISN); ICMR CKD standard treatment workflow; "KDIGO 2024 retrieval-augmented generation open-source LLM CKD evaluation 2026"; LLM + ACR unit conversion + CKD staging. No study matching the recommended design.
- **Inside this repo:** `find_dupes.py` found no match. Related: `quantised-labmed` and `mpib-small-llm` share the 2026 small-model panel (keep the same model list so results can be compared); `medhallu-small` covers hallucination detection with PubMed retrieval; `simehr-lab-followup` covers agents acting on abnormal labs. None covers guideline retrieval.

Two independent sources (Europe PMC and arXiv) plus web search were searched for every gap, so the check counts as complete under the skill's rule. Because OpenAlex was paused and the field moves monthly, **rerun OpenAlex and Europe PMC before the protocol**.

### Gap 1: An open, current guideline instead of a stale, licence-restricted one

- **Evidence:** the source's biggest single deficit (Q8, other CKD drugs: baseline 1.00 versus RAG 0.28 and GraphRAG 0.10–0.19) came from indexing NG203, which predates SGLT2 inhibitor and finerenone guidance (Results and Discussion, "Role of guideline scope"). The authors recommend a versioned, multi-source corpus. NICE's open-content licence also forbids AI use outside the UK without a paid licence, so the source's corpus is unusable here (see `replication.md`). KDIGO 2024 (`kdigo-2024-ckd`) recommends SGLT2 inhibitors and a nonsteroidal MRA, and its practice points 2.2.1–2.2.3 set KFRE-based thresholds for referral and planning.
- **Novelty check:** Miao 2024 used KDIGO 2023 with ChatGPT, without a controlled comparison. Sulaiman 2026 simulated threshold drift, not a real guideline version change. No RAG-versus-GraphRAG comparison on KDIGO 2024 found. **Novel as a controlled comparison**; modest on its own.
- **Open data:** `kdigo-2024-ckd`; optional `isn-anaemia-ckd-2025`.
- **Design sketch:** same cases and questions, same pipelines, corpus = KDIGO 2024. Pre-specified hypothesis: the drug-expansion deficit disappears, while look-up gains remain. Add 10–15 deliberately out-of-scope questions (topics KDIGO does not cover) and score whether each pipeline says the answer is outside its sources, as the authors ask for.
- **Rating:** feasibility 5, novelty 3, RunPod, 2 weeks.

### Gap 2: Small open models a hospital in India could run

- **Evidence:** the source used GPT-4o on Azure only (Methods). Sending patient data to a cloud model is a barrier under India's DPDP Act and in many hospitals; the source itself notes per-patient costs up to US$0.23 for GraphRAG. Yano 2026 and KidneyTalk-open used larger or frontier models.
- **Novelty check:** KidneyTalk-open (local models, exam MCQs) and Sulaiman 2026 (Llama3-8B and Mistral-7B, medication reconciliation) are the nearest. No 2026 sub-20B model panel on CKD patient-case guideline questions found. **Partly novel.**
- **Open data:** `kdigo-2024-ckd`, `nhanes`.
- **Design sketch:** the panel shared with `quantised-labmed` (Hugging Face API, 2026-11-12):

  | Model | Licence | Gating |
  | --- | --- | --- |
  | Gemma 4 E4B-it, Gemma 4 12B-it | Apache-2.0 | not gated |
  | Qwen3.5-4B, Qwen3.5-9B | Apache-2.0 | not gated |
  | Phi-4-mini-instruct | MIT | not gated |
  | MedGemma 1.5 4B-it | Health AI Developer Foundations terms | auto |
  | gpt-oss-20b | Apache-2.0 | not gated |

  GPT-4o as the closed anchor. Record latency and peak memory per answer on one GPU and on a CPU laptop for a 50-answer subset.
- **Rating:** feasibility 5, novelty 3, RunPod, 2 weeks.

### Gap 3: A calculator tool for KFRE and eGFR, and rule-computed answer keys

- **Evidence:** KFRE correctness was 0.03–0.31 for every pipeline; the authors suggest a function-calling step or a link to a KFRE calculator (Discussion, "Role of guideline scope"). Their reference answers came from one clinician, who also graded.
- **Novelty check:** tool use for calculators is established (MeNTi, AgentMD, arXiv 2610.21477, MedCalc-Pro), but none pairs it with guideline retrieval in CKD, and no guideline-RAG study found uses answer keys computed from the guideline's own rules. **Novel in combination.**
- **Open data:** `nhanes` (all KFRE inputs), `medcalc-bench` (eGFR items as an external check).
- **Design sketch:** expose two deterministic tools (CKD-EPI 2021 eGFR; 4- and 8-variable KFRE from Tangri et al. 2016) and test each pipeline with and without them. Answer keys for referral, monitoring frequency, staging, risk category, potassium and bicarbonate actions and KFRE are computed by `rules.py` from KDIGO text and the published coefficients. Grey zones (for example "a 5-year risk of 3%–5% can be used") are pre-registered as "either answer acceptable".
- **Rating:** feasibility 5, novelty 4, RunPod, 1.5 weeks.

### Gap 4: Realistic cases and unit-format robustness

- **Evidence:** the source cohort was generated in tabular form and converted to text by an LLM (Data section); the authors list synthetic data as a key limitation. Lab values were presented in one unit system (Hb g/dL, ACR mg/mmol). Indian laboratories commonly report creatinine in mg/dL and ACR in mg/g.
- **Novelty check:** Shibakov 2026 used NHANES lab profiles with KDIGO criteria, but with no retrieval and no management questions. The ACR unit-conversion web search found no LLM study. **Novel.**
- **Open data:** `nhanes` (`P_BIOPRO`, `P_ALB_CR`, `P_CBC`, `P_FERTIN`, `P_DEMO`, `P_DIQ`, `P_BPXO`).
- **Design sketch:** 150 cases sampled from real NHANES profiles (stratified by G and A category, perturbed for G4–G5), each shown twice: SI units (µmol/L, mg/mmol) and conventional units (mg/dL, mg/g, as on a typical Indian report). Outcome: answer flips between the two formats, and staging or risk errors traceable to units. Same answer keys apply to both.
- **Rating:** feasibility 4 (NHANES pipeline, thin G4–G5 data), novelty 4, laptop + RunPod, 1.5 weeks.

### Gap 5: Two blinded raters, a cross-family judge, and a pathologist error taxonomy

- **Evidence:** one rater wrote the key and graded (Limitations); GPT-4o judged its own output; open-ended agreement was kappa 0.13–0.36 (Table 3). The authors' retrieval-versus-generation failure split used only 15 cases per method.
- **Novelty check:** clinician–judge calibration studies exist in other specialties (Europe PMC query on LLM-as-judge: 41 hits, none in nephrology), and Yano 2026 used four nephrologists without an error taxonomy. **Partly novel**; the lab-interpretation taxonomy is the new part.
- **Open data:** model outputs from Gaps 1–4 (kept local).
- **Design sketch:** Atul and a nephrologist or physician grade open-ended answers blind to pipeline and model; report inter-rater kappa and AC1. Judges: one same-family and one other-family model; report agreement with the human consensus. Atul codes every wrong answer: unit error; wrong equation or coefficient; wrong G/A stage; misread threshold; retrieval miss; outdated or missing drug; unsupported claim; unsafe advice; refusal or safety-filter false positive.
- **Rating:** feasibility 4 (needs a second rater), novelty 3, laptop (expert time), 2 weeks.

### Gap 6: Indian national guidance as a competing corpus

- **Evidence:** the authors note that hospitals can swap in local protocols (Discussion, "Practical implications"), but never test what happens when two guidelines differ. India has a 2025 Indian Society of Nephrology anaemia consensus (`isn-anaemia-ckd-2025`, CC BY-NC-SA 4.0) and an ICMR Standard Treatment Workflow for CKD on the [ICMR STW page](https://www.icmr.gov.in/standard-treatment-workflows-stws). The ICMR PDF could not be opened by script on 2026-11-12 (the server returns an HTML page); its reuse terms are not stated (`verify`). Search snippets indicate the updated version cites KDIGO 2024 (verify).
- **Novelty check:** Europe PMC query 4 and two web searches found no RAG study using Indian clinical guidance. A 2026 European Radiology paper on cultural bias in following neuroradiology guidelines turned up (title only; abstract not read). **Novel**, but small.
- **Open data:** `isn-anaemia-ckd-2025`; ICMR STW (not registered until its licence is confirmed).
- **Design sketch:** anaemia question only. Corpus A = KDIGO 2024; corpus B = KDIGO 2024 plus the ISN consensus. Pre-list points where the two differ (from Atul's reading); score whether the answer follows the instructed jurisdiction and cites the right source.
- **Rating:** feasibility 4, novelty 3, RunPod, 1 week.

### Not recommended

- **Ontology-normalised GraphRAG (UMLS/SNOMED):** the authors propose it, but UMLS needs a licence and SNOMED CT use in India runs through the national release centre; the gain would be engineering, not clinical. Novelty 2, feasibility 3.
- **Real-patient validation:** needs local data and ethics approval that Atul does not have; out of scope for an open-data study.

## Recommended extension

**Gaps 1 + 2 + 3 + 4 as one study, with Gap 5 as the evaluation backbone and Gap 6 as a secondary analysis:** "Do vector RAG, GraphRAG and a deterministic calculator over KDIGO 2024 make small open LLMs safe for CKD lab-interpretation questions? NHANES-anchored cases in two unit formats, rule-computed answer keys, two blinded raters, and a pathologist error taxonomy."

Why this one:
- **It fixes the two things that sank the source's weakest questions.** A current open guideline should remove the drug-expansion artefact, and a calculator should fix KFRE. If either fails, that is itself a finding about retrieval systems.
- **It answers the question the source could not: which architecture for which question type, with models a hospital in India can run.** The source's archetype analysis (look-up, algorithm, open-ended, numerical) is kept and extended across seven open models.
- **Rule-computed answer keys** remove most of the single-rater bias for determinate and numerical questions and make the benchmark rebuildable by anyone from the published rules (only code is released; the cases stay local).
- **Good fit for Atul (4/5).** eGFR, ACR categories, KFRE inputs, potassium, bicarbonate and iron indices are laboratory results; unit handling and staging errors are exactly what a pathologist is trained to catch. The open-ended management questions need a nephrologist or physician as second rater, which is why fit is 4, not 5.
- **Fully open and cheap:** KDIGO, ISN and NHANES are free; six of seven models are Apache-2.0 or MIT and not gated; about 40–70 GPU-h, plus an optional GPT-4o anchor.
- **Main risks:** crowded field (rerun novelty before the protocol); KDIGO ND terms (keep indexes private); grey-zone thresholds (pre-register); thin NHANES data at G4–G5 (perturbation, stated openly).

Score: feasibility 4 × novelty 3 = 12; fit 4. About 8 weeks to a medRxiv preprint. Candidate zero-APC journals (`journals/journals.yaml`): Journal of Biomedical Informatics, International Journal of Medical Informatics, JAMIA (subscription routes; free route marked "verify" in the journal list).
