Thank you for the detailed review. We have conducted additional experiments on a larger model (Qwen2.5-32B-Instruct), a new dataset (NQ-Open) and calibration, and the results confirm that our findings generalise and demonstrate that TCS improves calibration. We clarify our design choices (structured outputs, greedy decoding, data splits) below, and will update our manuscript accordingly.

**W1. Scope of models, datasets and outputs**

_Models and datasets._ We have added the much larger Qwen2.5-32B-Instruct and a harder NQ-Open dataset (general response's Sec. 2). We now have 3 model families of varying sizes, slightly different architecture (e.g. norm placements) and different model family. The three datasets also are of different question types, difficulties, and elicit varying length of responses. Still, the same localisation holds.

_Structured outputs._ We discuss it in general response's Sec. 3. The use of structured output instead of open-ended generation is because of automation and quantitative evaluation. The setting of TCS, where it transfers across expression formats and is applied at all generated positions, is a good enough approximation of the open-ended generation, albeit not entirely the same.

_Greedy decoding._ This was a deliberate choice. Each question is generated many times: with and without intervention, and across intervention strengths. Greedy decoding means any change in VC or the answer comes from the intervention, not from sampling noise.

_Disjoint examples._ Component localisation uses a 90/10 split over questions: rankings and steering vectors come from the 90%, and confirmation uses the held-out 10%. TCS uses the steering vector and rankings from TriviaQA, so its MATH evaluation shares no examples with selection. The new calibration results use 500 held-out questions. Full details are in our response to Reviewer swEn.

**W2. Calibration**
TCS does improve calibration: our new results show that reduces both ECE and Brier score effectively (general response's Sec. 1). Alongside our disjoint specificity score evaluations, it shows that TCS is an effective calibration method.

Nonetheless, the main goal of this paper is mechanistic: to identify the components behind VC. TCS shows how these insights can be turned into a controllable intervention, and the new calibration results demonstrates its practical value preliminarily. Future work is required to refine it further. One promising direction is to train a small layer that rescales the output of the confidence-direction components and injects it back, effectively a learned, internal version of Platt scaling. We think this deserves a dedicated paper, which we hope to publish.

**Comments**

1. _Causal link from context processing to the confidence direction._ Disrupting context processing does not simply lower VC. It drives VC to a common value regardless of its original level (Sec. 5.2), which shows that confidence-direction formation depends on context processing. To make the link more direct, we will add an experiment that ablates the top context-processing components and measures the downstream confidence direction (its projection and the probe readout at last_A).
2. See W2.
3. _Answer-preservation failures on MATH._ Table C.3 uses a strong α = 1 for all settings to make interference comparable. MATH answers are long, multi-step derivations, and steering at all generated positions has more opportunity to disrupt them. SAP also counts unparseable outputs as failures. We will separate parsing failures from semantic changes, add examples of failure cases, and report the trade-off between steering strength and answer preservation across α.
