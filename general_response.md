We thank all reviewers. We have conducted additional calibration experiments and tested Qwen2.5-32B-Instruct on NQ-Open. We clarify our scope below and will update our manuscript accordingly.

## 1. Does TCS improve calibration? (bbZK, xBTW)

Yes. We ran preliminary experiments on 500 held-out questions, spanning all confidence levels. As these models are overconfident, we apply TCS to the top-10 confidence-direction components with negative α, subtracting a fraction of the confidence direction. ECE and Brier are computed on samples whose answer is preserved under steering (judged by xVerify), so the confidence still refers to the original answer.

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

We once again use single-layer residual steering as baseline. It performs as well as TCS, with neither consistently better: it is weaker on Mistral (best ECE 0.193, Brier 0.237) but stronger on Gemma (best ECE 0.071, Brier 0.147). This is expected, as both methods steer along the same confidence direction. What distinguishes TCS is that it has smaller answer interference.

These results show that TCS has tremendous practical utility, as it also improves calibration substantially. We omitted the calibration results before as we believe that it can be improved with further refinement, e.g. adaptive steering. So, we mark it as future work, which requires detailed study.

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

We use structured outputs as they let us automate the quantitative evaluation. Steering at all generated token positions across different expression formats do approximate open-ended generation well, albeit not entirely the same. Our results therefore show potential for open-ended generation rather than a full validation of it, and we will make this scope explicit in the manuscript.

## 4. Contributions that may have been overlooked

- **VC collapses to a common value when context processing is disrupted (Sec. 5.2).** This is an interesting finding from mean-ablation (addressing xBTW), and provides part of the causal link from context processing (bbZK). To our knowledge, this is the first mechanistic evidence complementing ADVICE (Seo et al., 2026), which shows that VC should depend on the answer. We found that without the question–answer context, the model falls back to a default confidence rather than a low one.
- **How a confidence direction is converted into output tokens (Sec. 6.3).** This stage has never been studied for VC and is under-studied beyond it. If similar converters exist beyond VC, the implications for mechanistic interpretability could be huge.
- **TCS transfers across expression formats (Sec. 7).** A steering vector from TriviaQA with the numeric prompt also controls VC on natural-language expressions. To our knowledge, this has not been shown before and matters in practice (xBTW). Interventions on converters or confidence tokens need parsing and fixed positions, whereas TCS acts on a format-independent direction, so it is likely to extend to open-ended generation, which we leave to rigorous future work.
