Thank you for the review. New held-out calibration experiments (general response) show TCS has an even smaller answer interference than Table C.3 suggests. We clarify splits, component selection and hook points below.

**W1. Answer preservation**

TCS achieves the highest average specificity score in every setting (Table C.3), though it varies across settings. We will integrate this nuance by describing TCS as "largely preserving" the answer and reporting the trade-off.

Table C.3 uses α = 1 for every setting on purpose. A fixed, strong intervention makes interference visible and comparable across settings. In practice, intervention is weaker as it uses a smaller α (new calibration experiments in general response suggests α=-0.6).

We will report parsing failures and genuine semantic changes separately. To compare methods at matched confidence shifts, we will add SAP against VC change across α.

**W2. Same-confidence ablation**

Mean ablation does not entirely preserve each example's projection onto the confidence direction. However, the fact that activation steering context-processing components has little effect on VC (Fig. 2a) and that linear probing at those early layers do not show much decrease in loss (Fig. C.1) reinforce the results of mean ablation, confirming that they do not act through a confidence direction. Following your suggestion, we will reword and narrow the scope of ablation. We will also add projection-preserving ablation.

**W3. Splits and selection**

We clarify the split used at each stage below, and will add these details to B.4.

- _Component localisation (all three families):_ 90/10 split over questions. The 90% is used to compute steering vectors and rank components, and the held-out 10% to confirm them against random baselines. Random baselines use the same 10% to be fair.
- _TCS:_ the steering vector and component ranking come from the 90% TriviaQA split. For evaluations on TriviaQA, we once again report on the held-out 10%. For evaluations on MATH, we use 100% of its data to maximise data usage, since all questions are unseen.

Other experiments do not use the split.

We will add bootstrap confidence intervals for the main comparisons.

**Comments**

1. We clarify this in general response's Sec. 3, and will align the wording in Sec. 7 with Sec. 9. Steering at all generated positions approximates open-ended generation, but does not entirely validate it.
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
