Thank you for the detailed review. We address the points here and in the general response.

**W1. Side effects and scalability**

We agree that side effects such as unintended hedging are an open question. We do not claim TCS is free of them, and Sec. 9 lists this as a limitation. We do measure the main side effect, answer interference, explicitly. We believe that TCS is only a means to an end, and that refinements, such as adaptive steering, could further limit its side effects.

On scalability, we have results of a much bigger Qwen2.5-32B-Instruct model on a new NQ-Open dataset (general response's Sec. 2). It shows the same localisation at proportionally similar depths.

**W2. The `<empty>` token in Figure 2**

This is CC+1, the token after the confidence colon, a retrieval site (Sec. 5.1.2). Your interpretation is similar to ours. Its attention reads the confidence direction from last_A and PANL. The direction then persists in the residual stream for later layers and positions to use. The causal effect fades in the late layers because confidence-converter components progressively turn the direction into token logits (Sec. 6.3). The direction is also likely carried to later confidence tokens, but this is weaker because the first confidence token usually decides VC. We will make this explicit in the Figure 2 caption.

**W3. Practical use of TCS**

TCS does change the model's internal computation: it shifts the confidence representation the model itself reads out. Post-hoc methods such as Platt scaling instead parse a generated number and rewrite it:

- _No parsing:_ because the direction transfers across expression formats, including natural-language expressions (Sec. 7), TCS does not depend on a specific output format or token position.
- _Consistency:_ the adjusted confidence lives in the residual stream, so later tokens, or later turns, that attend back to it read the same adjusted value. A rewritten output leaves the model's own representation unchanged. We have not tested this multi-turn benefit directly.
- _Calibration:_ our new results show TCS reduces ECE by up to 56.7% and Brier score by up to 29.8% on 500 held-out questions (general response, Sec. 1).

We see TCS as a first step; adaptive steering should improve both calibration and answer preservation.

**W4. Use of interpretability methods**

Sec. 3 introduces only the three main methods for space, but each claim is supported by several:

- _Mean ablation_ locates and confirms context-processing components (Sec. 6.1), and shows that disrupting context processing collapses VC to a common value (Sec. 5.2).
- _Linear probing_ shows that every post-answer token carries a linearly decodable confidence representation, and none exists before last_A (Sec. 5.1.1, Figure C.1). This independently supports the cache locations found by steering.
- _Activation steering_ localises the cache and retrieval sites and the confidence-direction components.
- _Logit lens, direction-magnitude analysis, attention-pattern analysis, attribution patching and DLA_ support the caching account and identify and characterise the converters (Secs. 5.1 and 6.3).

These are applied at several granularities (residual stream, sublayer, head). We will make this mapping explicit in Sec. 3.

**Figures**

We will annotate the key cache and retrieval sites on the heatmaps and expand captions to state each figure's main finding.
