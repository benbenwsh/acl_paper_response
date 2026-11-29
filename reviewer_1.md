Thank you for the detailed review and the concrete suggestions. We address each point below.

**W1. Answer preservation**

We agree that "minimal impact" in the abstract and Sec. 7 overstates this, especially on MATH, and will revise it to "largely preserves" and state the trade-off.

Table C.3 uses α = 1 for every setting on purpose: a fixed, strong intervention makes interference visible and comparable across settings. It is not the operating point for practical use. For calibration (general response), the best α is around −0.6, a much weaker intervention than α = 1.

SAP counts unparseable outputs as 0, so it is a lower bound on preservation. We will report parsing failures and genuine semantic changes separately. To compare methods at matched confidence shifts, we will add SAP against VC change across α for both TCS and residual steering.

**W2. Same-confidence ablation**

You are right that mean replacement does not preserve each example's projection onto the confidence direction. Our evidence that context-processing components do not act mainly through the direction is that steering them along it has little effect on VC (Sec. 7), unlike confidence-direction components. Still, we will narrow the claim to: these components are necessary for VC and do not primarily act through the confidence direction. We will also add a projection-preserving ablation, which restores each example's projection after mean replacement.

**W3. Splits and selection**

We agree B.4 is too brief and will list the split for every stage.

- _Component localisation (all three families):_ 90/10 split over questions. The 90% is used to compute steering vectors and rank components, and the held-out 10% to confirm them against random baselines. Random baselines involve no selection.
- _TCS:_ the steering vector and component ranking come from the 90% TriviaQA split. On MATH, selection and evaluation share no examples and come from a different domain. The linguistic-prompt setting also uses a different expression format. TCS has the highest average S in both. The intervention also differs from the selection step: components are ranked by steering one sublayer at specific positions, while TCS steers several at once at all generated positions. For TriviaQA with the numeric prompt, evaluation overlaps with the selection data, so we will also report it on the held-out 10%.
- _k and l:_ neither is tuned on evaluation data. Both are fixed in advance at two values (k ∈ {10, 15}, l ∈ {1, 5}). Here l = 1 is the only in-distribution residual setting and l = 5 matches the component count of k = 10. We report all of them. The k sensitivity you note on Mistral/MATH reflects that a larger k at fixed α is a stronger intervention, which costs more SAP on MATH's long multi-step answers.
- _Calibration:_ the new calibration results use 500 held-out questions.

We will add bootstrap confidence intervals for the main comparisons.

**Comments**

1. We agree and will revise the wording in Sec. 7 (see general response, Sec. 3). Steering at all generated positions removes the need to know where the answer and confidence are, but it does not validate open-ended generation.
2. We will add a norm-matched comparison across positions to separate the effects of direction and magnitude.
3. We will state the excluded late-layer range and the exact hook points, and add examples of xVerify judgements, including failure cases.
