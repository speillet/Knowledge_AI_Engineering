# Evaluation metrics, speculative decoding and agentic engineering — 14 December 2026

This review deepens three areas: evaluation metrics, speculative decoding, and recent AI and agentic engineering techniques. Gaps existed in several places. Speculative decoding named EAGLE, Medusa and MTP without explaining them. Evaluation topics lacked pairwise rating models, small-sample intervals, clustered errors and long-form factuality metrics. Agent topics did not cover deferred tool loading, code orchestration of tools, tool-result clearing or multi-session harnesses.

## Coverage and changes

| Topic | Before | After | Scope |
| --- | ---: | ---: | --- |
| [Speculative decoding](../../60-llm-inference/67-speculative-decoding.md) | 29 | 49 | Every existing answer was rewritten in clearer English, and mistranslated questions were fixed. New cards cover acceptance as one minus total variation, the Leviathan walltime model with draft cost, acceptance rate versus mean acceptance length, adaptive speculation, Medusa heads and typical acceptance, EAGLE-1/2/3, MTP modules, lookahead decoding, self-speculation, SuffixDecoding, draft distillation, MoE and long-context effects, structured outputs, and two scenarios. The topic gains sections and a Medusa/EAGLE diagram |
| [LLM-as-a-judge](../../90-observability-evals/95-llm-as-judge.md) | 24 | 29 | G-Eval probability-weighted scores, Bradley–Terry and Elo ratings, length-controlled win rate, a kappa calculation, tie conventions; "pairwise" and "rubric" now used throughout |
| [Statistics for AI decisions](../../90-observability-evals/99-statistics-experimental-decisions.md) | 17 | 24 | Standard deviation versus standard error, Wilson interval, design effect, McNemar, CUPED, Holm and Benjamini–Hochberg, resampling several answers per question |
| [Evaluation of responses](../../90-observability-evals/90-010-llm-response-evaluation.md) | 20 | 25 | FActScore, F1@K, IFEval levels, SQuAD exact match and token F1, chrF and COMET |
| [RAG & agent evals](../../90-observability-evals/96-evals-rag-agents.md) | 35 | 40 | AST versus executable tool-call scoring, METR 50% time horizon and its extrapolation, progress rate, one scenario |
| [Calibration & abstention](../../170-classical-ml/173-calibration-uncertainty-abstention.md) | 21 | 23 | Semantic entropy, ECE calculation |
| [Reproducibility & variance](../../110-mlops-cicd/114-reproducibility-variance.md) | 24 | 25 | pass@k versus maj@k |
| [Probabilities & sampling](../../60-llm-inference/65-probabilities-sampling.md) | 21 | 22 | Bits per byte across tokenizers |
| [LLM security](../../100-security-guardrails/101-llm-security-guardrails.md) | 18 | 20 | Attack success rate with over-refusal, ASR at k attempts |
| [Tool calling](../../30-agents/32-tool-calling.md) | 19 | 22 | Tool search with deferred loading, programmatic tool calling, definition-token calculation |
| [MCP](../../30-agents/33-mcp.md) | 14 | 15 | Servers exposed as code APIs |
| [Context engineering](../../30-agents/35-context-engineering.md) | 17 | 21 | Clearing versus compaction, clearing calculation, todo-list recitation, tool masking |
| [Code agents](../../40-automation/49-coding-agents.md) | 16 | 17 | Initializer and coding sessions for long projects |
| [Post-training & RL alignment](../../50-fine-tuning/52-post-training-alignment.md) | 35 | 38 | DAPO, Dr. GRPO, GSPO |
| [KV cache](../../60-llm-inference/61-kv-cache-attention.md) | 16 | 18 | Multi-head latent attention and its KV size |
| [Long context](../../130-llm-fundamentals/137-long-context.md) | 14 | 16 | DeepSeek Sparse Attention, hybrid linear-attention and state-space layers |
| [Reasoning models](../../130-llm-fundamentals/138-reasoning-models.md) | 15 | 17 | Budget forcing, overthinking |

The update adds **66 cards** and retires none. The vault now holds **155 topics and 2,936 active cards**, including **385 scenarios** and **221 do-not-confuse cards**. Existing note identifiers, the Anki model identifier and the deck identifiers are unchanged. In the speculative decoding topic, reworded questions keep their identifiers because their meaning is unchanged. New reciprocal connections link speculative decoding to MoE, guided generation, distillation and prefix caching.

## Corrections and assumptions

- The Leviathan walltime model assumes independent acceptance and a verification pass that costs one target step. The card's table uses that model to show why the best proposal length shrinks as the draft gets more expensive.
- Medusa's typical acceptance is labelled as not lossless. EAGLE, MTP, lookahead and self-speculation stay exact only with standard verification.
- MLA sizes are computed per token from the attention layout. The DeepSeek-V2 paper's 93.3% reduction compares against an older model and includes deployment choices, so the card does not reuse it.
- DeepSeek Sparse Attention cuts the number of query-key pairs in core attention, but its indexer still scans the whole context, so total cost is not linear.
- The METR time horizon is a 50% success threshold on one task suite. Neither it nor its extrapolation measures how long an agent can safely work without supervision.
- Vendor token savings (tool search, programmatic tool calling, code execution with MCP, context editing) are cited as reported examples, not as expected results.
- All worked examples use synthetic inputs. No training run, benchmark or serving experiment was performed.

## Sources and review limits

Each topic's Sources section lists the primary references, under a supplement dated 14 December 2026. Twenty-five mechanism and figure claims were checked against the authors' papers or official engineering posts: Leviathan et al., Medusa, EAGLE-1/2/3, DeepSeek-V2, V3 and V3.2-Exp, lookahead decoding, LayerSkip, SuffixDecoding, MagicDec, METR, AlpacaEval LC, Chatbot Arena, G-Eval, FActScore, SAFE, semantic entropy, DAPO, Dr. GRPO, GSPO, s1, IFEval and Anthropic's agent engineering posts.

Overall verification dates are unchanged: these additions are targeted reviews, not a refresh of every earlier claim in the topics.

## Validation

- Flashcard structure, links, reciprocal connections and generated catalogs: no errors or warnings.
- Python lint, type checking, 75 unit tests and both executable workshops pass.
- Numerical examples were recalculated independently, and every existing active card identifier is retained.
- The Anki export contains 2,936 active cards and 71 suspended retired cards, plus 11 local images.
- The new diagram was rendered from its editable SVG at twice the resolution and checked visually. The Hugo site was not built for this review.

[Review reports](README.md) · [Learning guide](../guides/learning-with-flashcards.md)
