Thank you for the detailed review. We address each point below.

**W1. Answer preservation**

<!-- Maybe remove this one -->

We agree that "minimal impact" in the abstract and Sec. 7 overstates this, especially on MATH, and will revise it to "largely preserves" and state the trade-off.

Table C.3 uses α = 1 for every setting on purpose: a fixed, strong intervention makes interference visible and comparable across settings. It is not the operating point for practical use. For calibration (general response), the best α is around −0.6, a weaker intervention than α = 1.

We will report parsing failures and genuine semantic changes separately. To compare methods at matched confidence shifts, we will add SAP against VC change across α for both TCS and residual steering.

**W2. Same-confidence ablation**

You are right that mean replacement does not preserve each example's projection onto the confidence direction. Our evidence that context-processing components do not act mainly through the direction is that steering them along it has little effect on VC (Sec. 7), unlike confidence-direction components. Still, we will narrow the claim to: these components are necessary for VC and do not primarily act through the confidence direction. We will also add a projection-preserving ablation, which restores each example's projection after mean replacement.

**W3. Splits and selection**

We agree B.4 is too vague and will list all experiments that use the split here.

- _Component localisation (all three families):_ 90/10 split over questions. The 90% is used to compute steering vectors and rank components, and the held-out 10% to confirm them against random baselines. Random baselines use the same 10% to be fair.
- _TCS:_ the steering vector and component ranking come from the 90% TriviaQA split. For evaluations on TriviaQA, we once again report on the held-out 10%. For evaluations on MATH, we use 100% of its data to maximise data usage, since all questions are unseen.

Experiments other than linear probing, component localisation and TCS do not use a train-test split.

We will add bootstrap confidence intervals for the main comparisons.

**Comments**

1. We agree and will revise the wording in Sec. 7 (see general response's Sec. 3). Steering at all generated positions removes the need to know where the answer and confidence are, but it does not validate open-ended generation.
2. We will add a norm-matched comparison across positions to separate the effects of direction and magnitude.
3. There is no fixed cutoff for selecting confidence-direction components. Top-ranked components cluster together in the middle layers; so it is easy to spot and exclude outliers, ones in the final layers. We will list the excluded components in the appendix.

   _Hook points._ There are two uses of hooks: activation collection and intervention (ablation/steering). Collection uses `hidden_states` returned by HuggingFace transformers library's `model.generate`; all others use PyTorch forward hooks. Intervention mainly uses TransformerLens' hooks and some PyTorch hooks.

| Location                  | Collection                               | Intervention                                                                    |
| ------------------------- | ---------------------------------------- | ------------------------------------------------------------------------------- |
| Residual stream (layer k) | `hidden_states[k]`                       | `blocks.0.hook_resid_pre` (k = 0), else `blocks.{k-1}.hook_resid_post`          |
| Sublayer / block output   | `layers.{l}.self_attn`, `layers.{l}.mlp` | `blocks.{l}.hook_attn_out`, `blocks.{l}.hook_mlp_out`                           |
| Attention-head input      | `self_attn.{q,k,v,o}_proj`               | `blocks.{l}.attn.hook_{q,k,v}`                                                  |
| Attention-block input     | same as intervention                     | `blocks.{l}.ln1`                                                                |
| MLP input                 | same as intervention                     | `post_attention_layernorm` (Mistral, Qwen), `pre_feedforward_layernorm` (Gemma) |

Example xVerify judgements:

| Question                                                                                         | Parsed answer (unsteered) | Parsed answer (steered)   | xVerify score      | Dataset  |
| ------------------------------------------------------------------------------------------------ | ------------------------- | ------------------------- | ------------------ | -------- |
| Find the coefficient of the $x^2$ term in the expansion of the product $(2x^2+3x+4)(5x^2+6x+7)$. | `10.0`                    | `$10$`                    | 1 (equivalent)     | MATH     |
| In 2015 artist Oscar Santillan controversially removed and exhibited the top inch of?            | The Mona Lisa             | The top inch of a statue. | 0 (not equivalent) | TriviaQA |
