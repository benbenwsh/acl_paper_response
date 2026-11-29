Final responses

# General Response

We thank all reviewers for their constructive feedback. Below we address shared concerns and highlight overlooked contributions.

## 1. Does TCS improve calibration? (bbZK, xBTW)

bbZK asks about calibration and xBTW about practical utility. We ran preliminary experiments on 1,000 questions: TCS on the top-10 confidence-direction components, at all generated positions, with negative α to lower the VC of these overconfident models. ECE and Brier are computed on samples whose answer is preserved under steering (judged by xVerify), so the confidence still refers to the original answer.

**Mistral-7B**

| α    | ECE ↓     | Brier ↓   |
| ---- | --------- | --------- |
| 0    | 0.323     | 0.320     |
| −0.4 | 0.222     | 0.247     |
| −0.6 | 0.178     | **0.226** |
| −0.7 | **0.175** | 0.231     |
| −0.8 | 0.186     | 0.245     |

**Gemma-3-12B**

| α    | ECE ↓     | Brier ↓   |
| ---- | --------- | --------- |
| 0    | 0.195     | 0.217     |
| −0.4 | 0.100     | 0.156     |
| −0.5 | **0.084** | **0.152** |
| −0.6 | 0.136     | 0.177     |

TCS reduces ECE by up to **45.8%** for Mistral (α = −0.7) and **56.7%** for Gemma (α = −0.5), and Brier score by up to **29.4%** and **29.8%** respectively. Larger |α| over-corrects.

No prior method is a like-for-like baseline: existing activation-based methods (App. A.3) need a confidence template or single readout position, a separate confidence stage, or target hesitation rather than explicit VC, and none measures answer preservation. We therefore compare with single-layer residual steering (our Table 1 baseline), tuning α. Its best is α = −0.6 for both models: ECE 0.196 / Brier 0.257 (Mistral) and ECE 0.094 / Brier 0.152 (Gemma). TCS improves on it in ECE for both models and in Brier for Mistral, and matches it in Brier for Gemma.

On utility (xBTW): TCS leaves the model's knowledge unchanged but makes stated confidence a more reliable signal of whether to trust an answer. Unlike post-hoc calibration of parsed outputs, it needs no parsing or known positions.

We omitted these as they warrant a dedicated study (e.g. adaptive steering, or injecting Platt-scaled confidence into component outputs) and we did not want to overclaim. We will add them to the appendix.

## 2. Scalability to larger models and datasets (xBTW, bbZK)

We ran the key experiments on **Qwen2.5-32B-Instruct** with **NQ-Open** (harder than TriviaQA, suiting a larger model), adding a third model family, scale and dataset. We applied activation steering and mean ablation per layer at last_A, as in our heatmaps (values are VC):

| Layer | Steering (low → high) | Mean ablation (low → high) |
| ----- | --------------------- | -------------------------- |
| None  | 0.101                 | 0.101                      |
| 0     | 0.101                 | **0.623**                  |
| 10    | 0.174                 | 0.591                      |
| 20    | 0.163                 | 0.524                      |
| 30    | 0.166                 | 0.493                      |
| 40    | 0.373                 | 0.543                      |
| 43    | **0.433**             | –                          |
| 50    | 0.101                 | 0.098                      |
| 63    | 0.101                 | 0.101                      |

The same pattern appears: ablating the earliest layers disrupts VC most (context processing), and steering peaks at layer 43 of 64 (mid-to-late, proportionally slightly later than Mistral and Gemma), where the confidence direction forms. This suggests TCS should transfer to larger models.

## 3. Structured vs. open-ended outputs (swEn, bbZK)

We will revise the confusing wording in Sec. 7. Structured outputs let us quantify VC and answer preservation precisely and approximate real use well. Our claim is narrower: TCS needs no knowledge of where the answer or confidence appears. This is a step towards open-ended generation, not a validation of it (Sec. 9).

## 4. Contributions that may have been overlooked

- **VC collapses to a common value when context processing is disrupted (Sec. 5.2).** This answers xBTW (mean ablation findings) and bbZK (causal link from context processing). Ablating early layers at last_A, or the answer embeddings, does not simply lower VC: it drives VC to the same value whatever its original level (consistent with Qwen, where layer-0 ablation lifts low VC from 0.101 to 0.623). This first such evidence adds a mechanistic perspective to ADVICE (Seo et al., 2026), which shows VC should depend on the answer: without the question–answer context, the model falls back to a default rather than low confidence.
- **How a confidence direction becomes output tokens (Sec. 6.3).** swEn and bbZK highlight the converter analysis. This stage has never been studied for VC and is under-studied beyond it. Converters are mostly MLPs, convert gradually (words → English numbers → digits), and include hedging converters.
- **TCS transfers across expression formats (Sec. 7).** A steering vector from TriviaQA with the numeric prompt also controls VC on MATH and natural-language expressions, only slightly less well. This is new and matters in practice (xBTW): interventions on converters or confidence tokens need parsing and fixed positions, whereas TCS acts on a format-independent direction, so it is likely to extend to open-ended generation, which we leave to rigorous future work.
