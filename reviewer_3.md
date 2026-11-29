Thank you for the review and the constructive suggestions. Several points are also covered in the general response.

**W1. Scope of models, datasets and outputs**

_Models and datasets._ We have added Qwen2.5-32B-Instruct on NQ-Open (general response, Sec. 2). This is a third model family, a larger scale and a harder dataset, and the same localisation holds.

_Structured outputs._ This is a fair point, and we discuss it in general response Sec. 3. Within structured outputs, we show that the confidence direction, and therefore TCS, transfers across expression formats, from numeric probabilities to natural-language expressions. TCS is also applied at all generated positions, so it does not rely on fixed token positions.

_Greedy decoding._ This was a deliberate choice for our causal experiments. Each question is generated many times: with and without intervention, and across intervention strengths. Greedy decoding means any change in VC or the answer comes from the intervention, not from sampling noise. Under sampling, we could not separate the two without many more samples per condition.

_Disjoint examples._ Component localisation uses a 90/10 split over questions: rankings and steering vectors come from the 90%, and confirmation uses the held-out 10%. TCS uses the steering vector and rankings from TriviaQA, so its MATH evaluation shares no examples with selection. The new calibration results use 500 held-out questions. Full details are in our response to Reviewer swEn.

**W2. Calibration**

We agree that shifting VC alone does not show it becomes more reliable. Our new results measure this directly against answer correctness: TCS reduces ECE and Brier score for both models and matches or beats single-layer residual steering (general response, Sec. 1).

The main goal of this paper is mechanistic: to identify the components behind VC. TCS shows how these insights can be turned into a controllable intervention, and the calibration results give a first look at its practical value. Making it a robust calibration method needs substantial further work. One promising direction is to train a small layer that rescales the output of the confidence-direction components and injects it back, effectively a learned, internal version of Platt scaling. We think this deserves a dedicated paper, which we hope to publish.

**Comments**

1. _Causal link from context processing to the confidence direction._ Disrupting context processing does not simply lower VC. It drives VC to a common value regardless of its original level (Sec. 5.2), which shows that confidence-direction formation depends on context processing. To make the link more direct, we will add an experiment that ablates the top context-processing components and measures the downstream confidence direction (its projection and the probe readout at last_A).
2. See W2.
3. _Answer-preservation failures on MATH._ Table C.3 uses a strong α = 1 for all settings to make interference comparable. MATH answers are long, multi-step derivations, and steering at all generated positions has more opportunity to disrupt them. SAP also counts unparseable outputs as failures. We will separate parsing failures from semantic changes, add examples of failure cases, and report the trade-off between steering strength and answer preservation across α.
