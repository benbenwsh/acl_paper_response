Thank you for the detailed review. We address the points here and in the general response.

**W1. Side effects and scalability**

We agree that side effects such as unintended hedging are an open question. We do not claim TCS is free of them, and Sec. 9 lists this as a limitation. We do measure the main side effect, answer interference, explicitly. We believe that TCS is only a means to an end, and that refinements, such as adaptive steering, could further limit its side effects.

On scalability, we have results of a much bigger Qwen2.5-32B-Instruct model on a new NQ-Open dataset (general response's Sec. 2). It shows the same localisation at proportionally similar depths.

**W2. The `<empty>` token in Figure 2**

This is CC+1, the token after the confidence colon, a retrieval site (Sec. 5.1.2). Your interpretation is similar to ours. Its attention reads the confidence direction from last_A and PANL. The direction then persists in the residual stream for later layers and positions to use. The causal effect fades in the late layers because confidence-converter components progressively turn the direction into token logits (Sec. 6.3). The direction is also likely carried to later confidence tokens, but this is weaker because the first confidence token usually decides VC. We will make this explicit in the Figure 2 caption.

**W3. Practical use of TCS**
The practical application scenarios of TCS is an effective post-hoc calibration method. Our new results show TCS reduces ECE by up to 56.7% (general response's Sec. 1), and we believe it could be further improved with more research.

TCS does change the model's internal computation: it shifts the confidence representation the model itself reads out. Being a post-hoc method, it is very cheap and requires no retraining. The most prominent post-hoc calibrations is Platt scaling, which parses a generated number and rewrites it externally. Compared to these other post-hoc methods, it also has several advantages:

- _No parsing:_ because TCS works across all generated token positions with a relatively small answer interference, it does not depend on a specific output format or token position, making it more suitable for open-ended generations.
- _Consistency:_ the adjusted confidence lives in the residual stream, so later tokens, or downstream components attend back to it and read the same adjusted value. This is akin to updating the model's internal beliefs instead of only what they externally say.

**W4. Use of interpretability methods**
We actually adopt many more interpretability methods than three: mean ablation, activation steering, linear probing, logit lens, direction-magnitude analysis, attention-pattern analysis, attribution patching and DLA (total: 8). They are further applied at different granularities (residual stream, sublayer, head).

Each gives a different perspective and thus reinforces each other's findings. We mentioned the findings from each method, but some might be brief in the main body and shifted to the appendix for space. Here is a brief overview:

- _Mean ablation_ locates and confirms context-processing components (Sec. 6.1), and shows that disrupting context processing collapses VC to a common value (Sec. 5.2).
- _Linear probing_ shows that every post-answer token carries a linearly decodable confidence representation, and none exists before last_A (Sec. 5.1.1, Figure C.1). This independently supports the cache locations found by steering.
- _Activation steering_ localises the cache and retrieval sites and the confidence-direction components.
- _Logit lens, direction-magnitude analysis, attention-pattern analysis, attribution patching and DLA_ support the caching account and identify and characterise the converters (Secs. 5.1 and 6.3).

**Figures**

We will annotate the key cache and retrieval sites on the heatmaps and expand captions to state each figure's main finding.
