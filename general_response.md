We thank all reviewers for their constructive feedback. Below we address shared concerns and highlight overlooked contributions.

## 1. Does TCS improve calibration? (bbZK, xBTW)

Yes. We ran preliminary experiments on 500 held-out questions, spanning all confidence levels rather than only those beyond the high/low thresholds. Our calibration involves subtracting a fraction of the confidence direction from activations, using the methodology of TCS. This is because most models are overconfident. We perform TCS on the top-10 confidence-direction components. ECE and Brier are computed on samples whose answer is preserved under steering (judged by xVerify), so the confidence still refers to the original answer.

**Mistral-7B**

| α    | ECE       | Brier     |
| ---- | --------- | --------- |
| 0    | 0.323     | 0.320     |
| −0.4 | 0.222     | 0.247     |
| −0.6 | 0.178     | **0.226** |
| −0.7 | **0.175** | 0.231     |
| −0.8 | 0.186     | 0.245     |

**Gemma-3-12B**

| α    | ECE       | Brier     |
| ---- | --------- | --------- |
| 0    | 0.195     | 0.217     |
| −0.4 | 0.100     | 0.156     |
| −0.5 | **0.084** | **0.152** |
| −0.6 | 0.136     | 0.177     |

TCS reduces ECE by up to **45.8%** for Mistral (α = −0.7) and **56.7%** for Gemma (α = −0.5), and Brier score by up to **29.4%** and **29.8%** respectively.

We once again use single-layer residual steering as our baseline. Its best is α = −0.6 for both models: ECE 0.196 / Brier 0.257 (Mistral) and ECE 0.094 / Brier 0.152 (Gemma). TCS improves on it in ECE for both models and in Brier for Mistral, and matches it in Brier for Gemma.

Therefore, TCS has tremendous practical utility as it calibrates effectively, amongst other advantages (addressing xBTW).

We omitted the calibration results as we strongly believe that they could be improved further, such as by adopting techniques like adaptive steering. Therefore, we mark it as future work, which requires detailed study.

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

We use structured outputs as they let us automate the quantitative evaluation. Steering at all generated token positions across different expression formats do approximate open-ended generation well, albeit not being entirely the same. We will update the manuscript to clarify that it shows potential in open-ended generation, but not a validation of it.

## 4. Contributions that may have been overlooked

- **VC collapses to a common value when context processing is disrupted (Sec. 5.2).** This is an interesting finding from mean-ablation (addressing xBTW), and provides part of the causal link from context processing (bbZK). The new Qwen-2.5-32B-Instruct shows the same pattern. To our knowledge, this is the first mechanistic evidence complementing ADVICE (Seo et al., 2026), which shows that VC should depend on the answer. We found that without the question–answer context, the model falls back to a default confidence rather than a low one.
- **How a confidence direction is converted into output tokens (Sec. 6.3).** This stage has never been studied for VC and is under-studied beyond it. Implication to the field of mechanistic interpretability is large if converters generalise across other domains outside VC.
- **TCS transfers across expression formats (Sec. 7).** A steering vector from TriviaQA with the numeric prompt also controls VC on MATH and natural-language expressions, only slightly less well. This is new and matters in practice (xBTW): interventions on converters or confidence tokens need parsing and fixed positions, whereas TCS acts on a format-independent direction, so it is likely to extend to open-ended generation, which we leave to rigorous future work.
