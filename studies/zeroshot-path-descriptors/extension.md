---
enriched: true
---
## Where the field stands (checked 2026-11-12)

- **Source:** Sambath et al., *BSPC* 2027, [doi:10.1016/j.bspc.2026.111769](https://doi.org/10.1016/j.bspc.2026.111769). It is paywalled with no abstract reachable. From its reference list, it most likely uses LLM- or ontology-generated class descriptions for zero-shot classification with CLIP-family pathology models, plus calibration and conformal sets (see `replication.md`; verify against the PDF).
- **Description-enriched zero-shot pathology:** MR-PHE adds synonyms and clinical features to class prompts and weights multi-resolution patches (Rahaman et al., *IEEE JBHI* 2025, [doi:10.1109/jbhi.2025.3584802](https://doi.org/10.1109/jbhi.2025.3584802)). CPLIP aligns images with many phrases per concept (CVPR 2024, [doi:10.1109/cvpr52733.2024.01088](https://doi.org/10.1109/cvpr52733.2024.01088)). Noman et al. test cosine calibration, "diverse clinical prompts" and adaptive tuning on CRC-100K across CLIP, CONCH, PLIP and two QuiltNets (*Mach Learn Sci Technol* 2025, [doi:10.1088/2632-2153/ae0557](https://doi.org/10.1088/2632-2153/ae0557)). In their results, prompt enrichment helped PLIP and QuiltNet a lot and CONCH little.
- **Prompt and language sensitivity:** PathLang has six pathologists validate clinically equivalent paraphrases (terminology, specificity, reporting style) and tests nine VLMs on five public datasets. It finds large paraphrase sensitivity (arXiv [2610.11329](https://arxiv.org/abs/2610.11329), October 2026). A digestive-pathology study varies prompt detail and role framing for CONCH, QuiltNet and Quilt-LLaVA (arXiv [2505.00134](https://arxiv.org/abs/2505.00134); LNCS 2025, [doi:10.1007/978-3-032-04339-9_17](https://doi.org/10.1007/978-3-032-04339-9_17)).
- **Knowledge-enhanced pretraining:** KEEP builds a disease knowledge graph into pretraining (*Cancer Cell* 2026, [doi:10.1016/j.ccell.2026.01.019](https://doi.org/10.1016/j.ccell.2026.01.019)).
- **Generative "reasoning" in pathology:** PathCoT adds expert-knowledge chain-of-thought for MLLMs on PathMMU (arXiv [2507.01029](https://arxiv.org/abs/2507.01029)). PathVLM-Eval benchmarks more than 60 open VLMs on PathMMU (*J Pathol Inform* 2025, [doi:10.1016/j.jpi.2025.100455](https://doi.org/10.1016/j.jpi.2025.100455)).
- **Outside pathology:** "Lexical Overfitting in Zero-Shot Retinal Diagnosis" (SSRN 2026, [doi:10.2139/ssrn.7471136](https://doi.org/10.2139/ssrn.7471136); abstract not available, title only) suggests the same "is it the words?" question is being asked in ophthalmology. WaffleCLIP showed that, for natural images, random words recover most of the descriptor gain (Roth et al., ICCV 2023, [doi:10.1109/iccv51070.2023.01443](https://doi.org/10.1109/iccv51070.2023.01443)).

**Relation to `pathkgen-faithfulness`:** that study audits one slide-level *generative* report model (PathKGen) and asks whether its knowledge-graph "explanation" is a class template and whether primary-site metadata drives it. This study works at patch level with *contrastive* zero-shot classifiers. It asks whether descriptive text adds real morphological signal or acts as padding, across nine models and three organs. They share a theme: does "knowledge" text carry slide-specific information? But the models, data, tasks and outcomes differ. If Gap 3 below is pursued, reuse PathKGen's claim-level rubric so the two audits can be compared.

**Searches run on 2026-11-12:**
- OpenAlex (works from 2024-01-01): "LLM-generated descriptors zero-shot histopathology classification"; "descriptor prompts random words zero-shot pathology CLIP"; "pathologist-written prompts zero-shot CONCH PLIP"; "ontology prompts zero-shot histopathology vision-language"; "calibration zero-shot pathology vision-language model conformal"; "prompt sensitivity zero-shot pathology foundation model CONCH"; "expert-curated text prompts zero-shot histopathology evaluation".
- arXiv API (3 calls, ≥6 s apart, sorted by date): `descriptor AND zero-shot AND (histopathology OR pathology)`; `zero-shot AND histopathology AND prompt AND (CONCH OR PLIP OR QuiltNet)`; `pathologist AND hallucination AND vision-language AND histopathology`.
- Europe PMC (2024-01-01 to 2026-11-12): zero-shot + (histopathology OR pathology) + descriptor(s) + (CLIP OR vision-language), 93 hits; zero-shot + histopathology + (CONCH OR PLIP OR QuiltNet) + prompt + calibration, 21 hits; vision-language + histopathology + pathologist + (hallucination OR "error taxonomy") + zero-shot, 11 hits.
- Crossref: three bibliographic queries (descriptor random-word control; pathologist-authored descriptions; India / low-resource zero-shot pathology).
- Web search for the source title and authors; OpenAlex citing works: none yet (the source was published 2026-11-07).
- Semantic Scholar: used only for the source record (no abstract or TLDR); its citation search was not run.

No study found that tests, in histopathology, whether descriptor gains survive random-word or class-swapped controls, or that compares pathologist-written with LLM-written descriptors. No zero-shot pathology VLM study was found that has a pathologist classify the confident errors.

### Gap 1: Is the gain from morphology or from extra words?

- **Evidence:** the source cites WaffleCLIP (random-word control) alongside the descriptor papers. Whether it ran that control on pathology data is unknown (verify in the PDF). Noman et al. 2025 found prompt enrichment helped weaker models (PLIP, QuiltNet-B-32) a lot and CONCH little, with no noise control. MR-PHE's enriched prompts were not compared with matched-length noise.
- **Novelty check:** all searches above. WaffleCLIP-style controls exist for natural images; a retinal "lexical overfitting" preprint exists (title only). For pathology, none were found. PathLang varies how the *diagnosis* is phrased. It does not add or swap morphological descriptors, and it has no noise controls (its arXiv abstract page, read 2026-11-12).
- **Open data:** `nct-crc-he-100k` (development 100K sample; test 7K), `breakhis` (external organ, patient-level splits), `sicapv2` (prostate grading, a hard fine-grained task).
- **Design sketch:**
  - *Hypothesis:* for pathology-pretrained models, much of the descriptor gain is reproduced by random words or by another class's descriptors. Pathologist-written descriptors beat LLM-written ones only on fine-grained tasks (Gleason, breast subtypes).
  - *Conditions:* class name; template ensemble; LLM descriptors; NCIt-definition descriptors; pathologist-written descriptors (Atul, about 2 h, written blind to model outputs); random words and characters matched for length; shuffled word order; **class-swapped descriptors** (class A gets class B's descriptors, which tests whether the content is used at all); descriptor-only (no class name).
  - *Models:* CLIP ViT-B/16, BiomedCLIP, PLIP, QuiltNet-B-16 and B-32, CONCH, KEEP, MUSK, PathGen-CLIP-L.
  - *Metrics:* balanced accuracy and macro-F1 with patient-level bootstrap CIs; paired differences between conditions (permutation tests, Holm correction); gain explained by noise = (random − name) / (descriptor − name).
  - *Reporting guideline:* TRIPOD+AI, with TRIPOD-LLM / MI-CLEAR-LLM items for the LLM-generated descriptors.
- **Rating:** feasibility 5, novelty 3–4, Colab, 3 weeks.

### Gap 2: Calibration and abstention under organ and stain shift

- **Evidence:** the source cites temperature scaling and conformal prediction (references by Guo, Minderer and Angelopoulos), so it probably reports calibration (verify). Most zero-shot pathology papers report accuracy only (MR-PHE, Noman et al.). The NCT-CRC 100K set is Macenko-normalised and a non-normalised copy exists on the same Zenodo record, which gives a free stain-shift test.
- **Novelty check:** calibration-aware prompt learning (arXiv [2509.15226](https://arxiv.org/abs/2509.15226)) and full conformal adaptation of medical VLMs (2025, [doi:10.1007/978-3-031-96625-5_19](https://doi.org/10.1007/978-3-031-96625-5_19)) exist. Both adapt the model; neither asks whether descriptor type changes calibration in zero-shot pathology. Another study in this repo, `plism-scanner`, covers embedding drift and calibration across scanners. This gap is about prompts, not devices.
- **Open data:** `nct-crc-he-100k` (normalised vs non-normalised), `breakhis`, `sicapv2`.
- **Design sketch:** temperature fitted on CRC-100K development only; ECE, Brier, reliability diagrams per condition; split conformal coverage and set size on each test set; selective accuracy at 80/90% coverage. Tests whether descriptors that raise accuracy also worsen overconfidence. TRIPOD+AI.
- **Rating:** feasibility 5, novelty 3, Colab, +1 week on top of Gap 1.

### Gap 3: "Reasoning" from generative VLMs: is the morphology they describe really there?

- **Evidence:** the source title promises "medical reasoning" and cites LLaVA-Med and PathChat, plus hallucination references (Ji et al.; Bender et al.). Whether it evaluated generated rationales is unknown (verify). PathCoT and PathVLM-Eval score answers on PathMMU, not whether the features named in a rationale are visible.
- **Novelty check:** Europe PMC and arXiv searches for pathologist + hallucination + histopathology VLM found retrieval-guided captioning (arXiv 2605.00893) and report-generation papers, but no patch-level rationale audit of open generative VLMs on these datasets. This is close in spirit to `pathkgen-faithfulness` Gap 1 (which is slide level and single model). Novelty is moderate.
- **Open data:** 300–500 patches sampled from the Gap 1 test sets.
- **Design sketch:** Qwen3-VL-8B and 4B (Apache-2.0), MedGemma 1.5 4B (HAI-DEF terms) and Quilt-LLaVA 7B (CC-BY-NC-3.0) answer the same multiple-choice task directly, and with "describe the morphology, then decide". Split each rationale into atomic feature claims. The pathologist marks each claim visible / not visible / contradicted, blinded to model and correctness. Metrics: claim precision, hallucinated-feature rate, and whether correct answers come with wrong rationales. TRIPOD-LLM.
- **Rating:** feasibility 4, novelty 3, RunPod ~US$5–10, +2 weeks.

### Gap 4: What kind of mistakes? A pathologist error taxonomy

- **Evidence:** zero-shot pathology papers report confusion matrices at most. None of the works above classified errors by cause. The source cites shortcut work (surgical skin markings) and domain shift, which suggests interest in this, but whether it did an expert error review is unknown.
- **Novelty check:** no zero-shot VLM paper with a pathologist error taxonomy was found (searches above). `gleason-ordinal-extval` in this repo plans a taxonomy for supervised Gleason models; reuse its categories where they fit.
- **Open data:** confident errors (top-decile softmax) from Gap 1 on all three test sets.
- **Design sketch:** sample about 300 confident errors stratified by model and condition. Atul assigns one primary cause: label noise or ambiguous patch; morphologically reasonable mimic (e.g. stroma vs smooth muscle, adenosis vs ductal carcinoma); artefact (fold, blur, stain); non-diagnostic patch; clear model error. A second pathologist re-rates 30% blind (Cohen's kappa). Report which causes descriptors fix and which they create. TRIPOD+AI.
- **Rating:** feasibility 5, novelty 4, laptop, +1.5 weeks (about 6–8 h of review).

### Gap 5: Low-cost local deployment and Indian relevance

- **Evidence:** contrastive zero-shot needs no training, and ViT-B models run on a CPU. That matters for labs without GPUs. The source authors are in Chennai, but whether they used Indian data is unknown.
- **Novelty check:** Crossref "zero-shot pathology vision-language India low-resource" found nothing relevant. No open Indian histopathology patch dataset with a confirmed licence was found in this repo's registry. **An Indian case-mix arm is therefore not supported now.**
- **Design sketch:** report CPU latency and memory per model inside Gap 1, and note which models are MIT/Apache-licensed (BiomedCLIP, QuiltNet, KEEP, CLIP, Qwen3-VL) versus NC/ND-restricted. If an open Indian patch dataset appears later, add it as a fourth test set.
- **Rating:** feasibility 5, novelty 2, laptop, +0.5 week.

## Recommended extension

**Gap 1 + Gap 4, with Gap 2's calibration metrics as secondary outcomes.** This is a controlled test of whether morphology descriptors (pathologist-, LLM- or NCIt-written) beat random-word and class-swapped controls across nine open VLMs on colorectal, breast and prostate patches, followed by a pathologist taxonomy of the confident errors.

Why:
- **Feasibility × novelty:** 5 × 3–4. All data is open, inference fits on Colab, and there are no credentialing waits.
- **It tests the field's central assumption.** Richer class text is said to mean better reasoning. Either result is publishable: if descriptors carry real morphology, that is independent evidence with the right controls; if not, it exposes a common flaw.
- **Pathologist fit:** pathologist-written descriptors and the error taxonomy need an expert, and they set this apart from PathLang and from automated benchmarks.
- **Speed and venue:** about 5 weeks to a preprint. *BSPC* (the source's own journal), JIIM and CMIG are zero-APC fits.

Before gate 1, Atul should read the source PDF. If it already ran swapped-descriptor or random-word controls on pathology data, Gap 1's novelty drops to 2. The study should then lead with Gap 4 plus Gap 3.
