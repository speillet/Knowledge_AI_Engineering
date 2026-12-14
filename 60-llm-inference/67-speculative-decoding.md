# Speculative decoding — Flashcards
Tags: #flashcards #ai-engineering #inference #speculative-decoding #llm
Verified on: 12 November 2026 — mechanisms and limits against cited articles and documentation; performance to be measured on the target.
<!-- summary: draft and one-pass verification, why verification is cheap when decode is memory-bound, lossless acceptance rule and residual correction, acceptance as one minus total variation, expected tokens per pass, Leviathan speedup with draft cost, choice of k, acceptance rate versus mean acceptance length, draft families (small model, prompt lookup, suffix trees, lookahead, self-speculation, Medusa, EAGLE-1/2/3, MTP), tree verification, MoE and long-context effects, adaptive speculation, structured outputs, draft distillation, vLLM configuration, streaming and deployment validation. -->


## Mechanism and guarantee

What is the principle of speculative decoding? <!--anki:735b235457367c524b6a-->
?
A cheap **draft** proposes several tokens; the **target** model scores all these positions in one forward pass. An acceptance rule then keeps the longest valid prefix and adds one token of the target's own: a **correction** at the first rejection, or a **bonus** token if every proposal passed.

Below, `a` and `b` are accepted, `c` is rejected and replaced by the correction `x`, and `d` is discarded. Each verification therefore emits at least one token, unless generation stops. The draft only proposes: the target and the acceptance rule determine the output quality.

![Keep a and b, reject c, discard d, then emit correction x.](../assets/diagrams/ai-engineering-speculative-decoding.png)

[Diagram reference](https://arxiv.org/abs/2211.17192).

---

Why does checking k tokens cost almost as much as generating one? <!--anki:643b3476537b31506257-->
?
At small batch, decode is **memory-bound**: each step streams all the weights from GPU memory to do very little arithmetic. Scoring k + 1 positions in the same pass reuses **one weight read** for several tokens, and the extra arithmetic stays cheap while the GPU waits on memory ([[69-roofline-prefill-decode|roofline]]).

Verification is not free: attention over the extra positions, KV writes, the draft itself and synchronization add work. Once a large batch makes the GPU compute-bound, these positions compete with other requests and can lower throughput. Measure draft time, verification time, tokens emitted per pass and goodput at the target concurrency.

---

Why can the target model check several speculative positions without knowing the real future tokens? <!--anki:3232636563643463316334383431643862396565303838373464393862383235-->
?
It receives an explicit **proposed continuation** and computes conditional distributions under the causal mask, exactly as it does for a known prompt:
```text
position 1: p(· | prefix)
position 2: p(· | prefix, a)
position 3: p(· | prefix, a, b)
```
These rows come out of one pass; the layers still run in order. While `a` and `b` are accepted, the conditioning at position 3 is the real one. If `b` is rejected, the distribution computed after `a, b` describes a sequence that will never exist, so every later proposal is discarded. "Parallel" means scoring known hypotheses, not predicting the future independently.

---

How does speculative decoding decide whether to accept a proposed token? <!--anki:4457756f687577352a63-->
?
In **greedy** decoding, a proposal is accepted if it equals the target's argmax on the same validated prefix. In exact **speculative sampling**, a token `x` drawn from the draft distribution `q` is accepted with probability `min(1, p(x)/q(x))`, where `p` is the target distribution:
```text
u ~ Uniform(0, 1); accept x if u ≤ p(x) / q(x)
first rejection → sample a correction from normalize(max(p − q, 0)); discard the rest
all accepted    → sample one bonus token from p at the extended prefix
```
`p` and `q` must be the distributions actually sampled from, after temperature, top-p and grammar masks. Using raw scores on one side and filtered probabilities on the other breaks the guarantee.

---

Does speculative decoding degrade quality? <!--anki:47393e6c375564426d2e-->
?
**Not in the exact scheme.** Rejection sampling with the residual correction provably reproduces the target distribution, and greedy verification reproduces the target's greedy choices. The draft changes speed, never which outputs are possible or how likely they are.

The guarantee does not extend to every method called "speculative": relaxed acceptance rules, such as Medusa's typical acceptance, trade exactness for speed, and a quantized target is itself a different model. Batched kernels and floating-point rounding can also change individual outputs, so the same seed may not give the same text. Check the algorithm, then measure quality and numerical deviations on your traffic.

---

Calculation: in speculative sampling with p=(0.6; 0.3; 0.1) and q=(0.2; 0.3; 0.5) on A, B, C, what are the acceptance probabilities? <!--anki:3633616434326637336366643463653661653836346235383533653432363865-->
?
Apply `min(1, p/q)` to each proposal:
```text
A: min(1, 0.6 / 0.2) = 1
B: min(1, 0.3 / 0.3) = 1
C: min(1, 0.1 / 0.5) = 0.2
```
The draft proposes `C` half the time, but only one in five of these proposals survives. The total accepted mass is `0.2 × 1 + 0.3 × 1 + 0.5 × 0.2 = 0.6`, so a rejection happens with probability 0.4. Both distributions are taken at the same prefix, after the same sampling settings. An acceptance probability of 1 does not mean that the token is often proposed or emitted.

---

Calculation: in speculative sampling with p=(0.6; 0.3; 0.1) and q=(0.2; 0.3; 0.5) on A, B, C, what is sampled after a rejection? <!--anki:6263393163343864323865343465396261386237326263623763613564313561-->
?
The **positive residual** is:
```text
max(p − q, 0) = (0.4; 0; 0)
normalized:  r = (1; 0; 0)
```
The correction is therefore always `A`. Accepted proposals contribute `(0.2; 0.3; 0.1)` and the rejection mass of 0.4 all goes to `A`, which restores exactly `(0.6; 0.3; 0.1)`.

Sampling the correction from `p` instead would over-represent B and C, whose mass the accepted proposals already supplied. If `p = q`, no rejection occurs and the residual never needs normalizing.

---

Why does the residual correction preserve the target distribution in the exact speculative sampling? <!--anki:3266636462356239346462303434383539643535633831363834343436363938-->
?
A token `x` can be emitted in two ways. Through an accepted proposal, with probability `q(x) × min(1, p(x)/q(x)) = min(p(x), q(x))`. Through the correction, which redistributes the total rejection mass in proportion to `max(p(x) − q(x), 0)`:
```text
P(emit x) = min(p(x), q(x)) + max(p(x) − q(x), 0) = p(x)
```
The total rejection probability equals the sum of these positive gaps, which is why normalizing the residual works. Applying the argument position by position on validated prefixes gives the guarantee for the whole block. Approximate or rounded implementations need a separate check: the proof assumes the distributions actually used.

---

Why does the acceptance probability of one speculative token equal one minus the total variation distance between target and draft? <!--anki:3736383239643961643831663432353738346439353563633464313866313638-->
?
Summing the accepted mass over all tokens gives:
```text
β = Σ_x q(x) · min(1, p(x)/q(x)) = Σ_x min(p(x), q(x)) = 1 − TV(p, q)
TV(p, q) = ½ Σ_x |p(x) − q(x)|
```
With `p = (0.6; 0.3; 0.1)` and `q = (0.2; 0.3; 0.5)`: `β = 0.2 + 0.3 + 0.1 = 0.6` and `TV = ½ × (0.4 + 0 + 0.4) = 0.4`.

A draft is therefore good when its whole distribution **overlaps** the target's, not merely when its top token sometimes matches. This is why drafts are distilled to imitate the target, and why acceptance often falls when temperature flattens both distributions differently. The α of speed models is the average of β over real prefixes.

---

Do not confuse: speculative decoding and serving a smaller distilled model? <!--anki:3463346438383539663534643463646461656563303165613165633930383930-->
?
- **Speculative decoding**: the small model only **proposes**; the target decides every emitted token. Quality stays the target's, and the memory cost is the target plus a draft.
- **Distilled replacement**: the small model **answers alone**. It is cheaper in memory and compute at every load, but its quality is its own and must be evaluated as a new model.

Speculation buys latency without changing quality; replacement buys cost and throughput at a quality risk. They can coexist: a distilled model serves some routes while speculation accelerates the target on others ([[53-synthetic-data-distillation|distillation]]).

---

## Gain, metrics and tuning

What is the speed gain of speculative decoding? <!--anki:657749397926736d7a6f-->
?
In a simplified model, each of the k proposals is accepted with constant conditional probability α, and every pass emits one extra target token. The expected number of tokens per verification pass is:
```text
E = 1 + α + α² + … + α^k = (1 − α^(k+1)) / (1 − α)
α = 0.8, k = 4 → E = 3.3616 tokens per pass   (limit k + 1 when α = 1)
speedup ≈ E × t_decode / (t_draft + t_verify + t_overhead)
```
A high acceptance rate is not enough if the draft is slow: the denominator decides. Real acceptance varies with position and content, and EOS or output limits truncate blocks. Measure the gain under the production load.

---

Calculation: a speculative draft proposes 3 tokens, each accepted with constant conditional probability 0.8; the procedure also emits one target token after a rejection or full acceptance. What average number of tokens is emitted per cycle? <!--anki:3836646662373061396236313466613138613031353765616331366635666330-->
?
The expectation is **1 + 0.8 + 0.8² + 0.8³ = 2.952 tokens** per cycle. The 1 is the target token that every cycle emits, correction or bonus. Then 0.8 is the probability that the first proposal is accepted, 0.8² that the first two are, and 0.8³ that all three are.

This assumes no EOS and no output limit inside the block. The speedup is not 2.952×: divide by the cost of drafting, verification and cache management, then compare with the reference decode.

---

Calculation: Leviathan et al. model the walltime speedup as (1 − α^(γ+1)) / ((1 − α)(γc + 1)), where c is the draft step time divided by the target step time. With α = 0.8, compare γ = 2, 4 and 8 for c = 0.05 and c = 0.2. <!--anki:6339383637373438666434613437316562373961346565633463663137316431-->
?
```text
                γ = 2    γ = 4    γ = 8
tokens / pass   2.440    3.362    4.329
c = 0.05        2.22×    2.80×    3.09×
c = 0.20        1.74×    1.87×    1.67×
```
With a very cheap draft, long proposals still pay: the optimum is near γ = 8. With a draft costing a fifth of a target step, γ = 4 is close to optimal and γ = 8 does worse than γ = 2.

The model assumes independent acceptance with constant α, a verification pass costing one normal step and no other overhead. It explains why cheap heads such as EAGLE or MTP use longer proposals than separate draft models, but the real optimum must be measured under load.

---

How to choose the number of tokens proposed (k) in speculative decoding? <!--anki:46282560713f4b67613d-->
?
Raising **k** adds chances of long accepted runs, but also draft time, verified positions and temporary KV. Because one early rejection wastes every later proposal, the value of position i falls roughly like `α^i`.

Sweep several values at production traffic and compare useful tokens per second and latency percentiles, not the acceptance rate. The best k falls when the draft is expensive or acceptance is low, and rises with cheap drafts on predictable text. Adaptive policies, per request or per load level, help when the engine supports them. Keep a no-speculation baseline and the ability to switch speculation off.

---

Why should speculation length adapt to load and to each request? <!--anki:6663633834353964356532393435623939343664613966323762373261386137-->
?
The best k depends on **acceptance**, which varies by request, and on **spare compute**, which varies with batch size. A fixed k tuned on a quiet benchmark wastes compute at peak and leaves gains unused off-peak.

Adaptive policies include lowering k or disabling speculation above a batch-size threshold, using each request's acceptance history, stopping a draft when its confidence falls (dynamic trees do this per branch), or routing only latency-sensitive traffic to speculative replicas. Each policy needs a measured threshold, monitoring of its switches and a comparison with the best fixed setting.

---

What metrics should you track for speculative decoding? <!--anki:732143772f26244d7852-->
?
Separate the **draft acceptance rate** (accepted ÷ proposed), the **mean acceptance length** (tokens emitted per verification pass), latency and overall capacity. A correction or bonus token counts as emitted output, but not as an accepted proposal.

In the standard linear scheme, without early stop:
```text
mean emitted per pass = 1 + accepted proposals / verification passes
```
Also track acceptance by position, draft and verification time, memory and goodput, segmented by route or task. Counter names and definitions vary across engines and versions: check whether a denominator includes positions never reached after a rejection. EOS, variable-length proposals and output constraints require explicit counting.

---

Calculation: over 400 verification passes with k = 3, an engine reports 1,200 proposed tokens and 840 accepted. Assuming one target token per pass and no early stop, what are the acceptance rate and the mean acceptance length? <!--anki:3131386364636463613134343462346139613466363866633432306161383863-->
?
```text
acceptance rate        = 840 / 1,200 = 0.70
accepted per pass      = 840 / 400   = 2.1
mean acceptance length = 1 + 2.1     = 3.1 tokens per pass
```
The two numbers answer different questions. The rate describes draft quality per proposal; the length measures what each costly verification pass actually produces, and it drives the speedup. Their relation depends on k: with k = 2, the same 0.70 rate would give at most `1 + 2 × 0.70 = 2.4` tokens per pass.

Some engines report the length without the bonus token, or count proposals never reached after a rejection. Check the definitions before comparing engines or papers.

---

Why does an 80% speculative acceptance rate not mean a fivefold speedup? <!--anki:6365323832323936386137623438313638353933613235623561313735613838-->
?
The **acceptance rate** says nothing about the time spent drafting and verifying. Even when most proposals pass, producing them can be expensive.

With constant conditional acceptance `α = 0.8` and four proposals, the expected output per pass is `1 + 0.8 + 0.8² + 0.8³ + 0.8⁴ = 3.3616` tokens. If one speculative iteration costs twice a normal decode step, the ideal gain is only `3.3616 / 2 ≈ 1.68×`. This model ignores EOS and dependence between positions. Do not derive `α` from a counter whose denominator includes proposals never reached after a rejection.

---

Calculation: a speculative draft costs 2 ms per block, its verification 10 ms, and each block yields on average three useful tokens. What ideal gain compared with 6 ms per token without speculation? <!--anki:3234653339366662386438313464663039353764653432633838636563643462-->
?
The block costs `2 + 10 = 12 ms`. If "three useful tokens" means **three tokens emitted in total**, correction or bonus included:
```text
time = 12 / 3 = 4 ms per token; speedup = 6 / 4 = 1.5×
```
If it means three accepted proposals **plus** the bonus token, four tokens are emitted: `12 / 4 = 3 ms` per token, or `2×`. The definition of the counter changes the conclusion.

Both results assume constant costs, no early stop and identical conditions. For a deployment decision, add draft memory, synchronization and the real load: a gain per sequence does not guarantee more useful requests per second.

---

When does speculative decoding help, and when does it hurt? <!--anki:515b7d72714b55672d64-->
?
- **Helps**: small batches and latency-sensitive services where decode waits on memory; predictable text (code, JSON, copying from context); low temperature; long outputs where decode dominates.
- **Hurts**: large batches where the GPU is already compute-bound, so verification steals compute from other requests; high temperature or creative text, where acceptance falls; very short outputs dominated by prefill.

Long contexts are an exception: when KV reads dominate, speculation can help even at larger batch. Compare with normal decoding at the same concurrency: a better TPOT for one request can coexist with lower total throughput and longer queues.

---

Which inference metrics does speculative decoding improve? <!--anki:503836423d712d492f3d-->
?
It mainly targets **TPOT/ITL** and therefore the duration of long answers. It does not shorten the prompt prefill, and draft setup or scheduling can even add to the TTFT.

With a TTFT of 400 ms and 20 ms between tokens, an answer of `N` tokens lasts `400 + (N − 1) × 20` ms. Halving the interval gives **780 → 590 ms for 20 tokens** and **10.38 → 5.39 s for 500 tokens**: the longer the answer, the larger the benefit. This assumes a constant cadence and an unchanged TTFT. In streaming, also measure pauses between token groups and throughput under load.

---

Why can speculative decoding gain less on an MoE target than on a dense target? <!--anki:6231666430643662613839613438343061636632333534663733343663393561-->
?
At batch 1, a dense target reads all its weights every step, so verifying k + 1 positions adds little memory traffic. An **MoE** step reads only the experts routed for that token; verifying several positions routes each one independently and can **activate many more experts**:
```text
1 token  × top-2 of 64 experts → 2 experts read
5 tokens × top-2 of 64 experts → up to 10 experts read
```
The verification pass then costs more than one decode step, which shrinks the speedup that acceptance alone predicts. The effect fades at large batch, where most experts are already active ([[136-mixture-of-experts|MoE]]). Measure verification time on the MoE itself rather than reusing dense estimates.

---

Why can speculative decoding raise throughput at large batch for long contexts? <!--anki:3835303037333564646566303463613561363737656438623264356365626533-->
?
At large batch with **short** contexts, decode becomes compute-bound and speculation competes for compute. With **long** contexts, each step must also read every request's **KV cache**; this traffic grows with batch size and length, so decode stays memory-bound even at large batch.

Verifying several positions per KV read then amortizes that traffic, as it amortizes weight reads at small batch. MagicDec exploits this with drafts that read a **sparse or windowed KV cache**, keeping the draft cheap while the target verifies with full attention. The rule "disable speculation at high load" therefore depends on context length: measure at the real length distribution.

---

## Draft methods

What are the ways to produce the draft in speculative decoding? <!--anki:507674457b374c6c452c-->
?
A draft can come from a separate model, from text already seen, or from extra modules on the target:
- **Separate small model**: autoregressive proposals with its own weights and KV cache; it needs a compatible tokenizer.
- **Lookup without a network**: prompt n-grams, suffix trees over past outputs, or Jacobi-style lookahead.
- **Modules on the target**: Medusa heads, EAGLE draft layers or MTP modules that reuse the target's hidden states.
- **Self-speculation**: an early exit of the target itself drafts, and the full model verifies.

The draft need not be competent, only cheap and often right. Exactness depends on the acceptance rule, not on the type of draft.

---

When is prompt lookup (n-gram) speculation effective? <!--anki:75357b292e2173597c45-->
?
**Prompt lookup** matches the last generated tokens against the prompt and proposes what followed them there. It pays off when the output copies large parts of the input: code editing, document rewriting, extraction with quotations, or chats that repeat earlier answers.

If the context contains `return total / len(items)` and the output reaches `return total /`, the engine proposes `len(items)`. There is no second network to load, but matching and buffers still cost a little, and free-form answers rarely match. The target still verifies every proposal. Measure the share of passes where a match exists and the tokens accepted per match.

---

Why does SuffixDecoding suit agentic workloads? <!--anki:3764343161626461356433353466666562373539363034316530646639643139-->
?
Agents often regenerate text that already exists: the same tool-call skeletons, file contents and plans rewritten across turns. **SuffixDecoding** indexes prompts and **previous outputs** in suffix trees, then proposes the continuation that most often followed the current suffix.

It is model-free: drafting costs CPU lookups rather than GPU steps. It also adapts the number of speculated tokens to the strength of the match, with long runs on repetitive outputs and almost none on novel text. The gain depends on repetition in your traffic. An index shared between tenants raises the same isolation questions as a shared [[66-prefix-caching-radix-attention|prefix cache]]. Measure acceptance per route.

---

What is lookahead decoding? <!--anki:3039616434353031333431653430356261336665303837376264353662353964-->
?
**Lookahead decoding** needs no draft model. It runs **Jacobi iterations**: the model updates guesses for several future positions in parallel, and the trajectories of these guesses yield candidate **n-grams** kept in a pool.

In the same forward pass, a verification branch checks pool n-grams that start with the current last token and accepts the longest prefix the target would have produced, so the output stays exact. Guessing and verifying spend extra compute every step, which suits GPUs underused at small batch. Gains are usually smaller than with well-trained draft heads, but there is nothing to train and no extra weights.

---

What is self-speculative decoding? <!--anki:3964656232643330333864653433346462356438633537386236373833336332-->
?
The **target drafts for itself**: a shallow path through the same network, such as the first layers followed by the output head (early exit) or a pass that skips some layers, proposes tokens; the full model verifies them.

There are no extra draft weights to store, and verification can reuse the early layers' computation and KV. LayerSkip trains the model with layer dropout and an early-exit loss so that shallow exits predict well; without such training, early exits of a standard model are often poor drafts. Exactness still comes from verification by the full model.

---

How do Medusa heads produce speculative tokens? <!--anki:3739343931333861386461353465386562643731313130373263306162356163-->
?
**Medusa** adds several small **decoding heads** on the target's last hidden state. Head i predicts the token i + 1 positions ahead, all from the same hidden state, so there is no separate draft model and no second KV cache.

The top candidates of each head are combined into a **tree** verified in one pass with tree attention. **Medusa-1** trains the heads on a frozen backbone, which leaves the target unchanged. **Medusa-2** fine-tunes heads and backbone together for higher acceptance, which changes the model and requires care to keep its quality. Heads trained on one checkpoint must be retrained when the target changes.

---

Why is Medusa's typical acceptance not lossless? <!--anki:3263343337333330623136393433663462646334376365353366326135633734-->
?
**Typical acceptance** keeps a candidate when the target gives it enough probability, with a threshold that loosens when the target distribution is uncertain:
```text
accept x if p(x) > min(ε, δ · exp(−H(p)))      H = entropy of p
```
There is no rejection-sampling correction, so emitted tokens no longer follow `p` exactly: plausible but less likely continuations are accepted more often. The aim is to keep acceptance high at non-zero temperature, where strict rejection sampling rejects many proposals.

Treat it as a quality-speed trade-off to evaluate, not as an exact method. At temperature 0, verification against the target's argmax remains exact.

---

How does EAGLE draft tokens at the feature level? <!--anki:3730383666363561333961323432386139656266616364393066376162323530-->
?
**EAGLE** trains a lightweight draft network, about one decoder layer, that predicts the target's **next hidden feature** (the state just before the output head) rather than the next token. The target's own output head turns each predicted feature into token probabilities.

The draft also receives the **token sampled at the previous step**, shifted by one position, which removes the ambiguity of predicting a feature without knowing which token was chosen. Because it reuses the target's features, the draft is cheap and well aligned. Verification uses the target with standard rejection sampling, so the output distribution is preserved.

---

What did EAGLE-2 and EAGLE-3 change in feature-level drafting? <!--anki:6664643639336139363431373462393462613532613535613239306132613831-->
?
- **EAGLE-2** replaces the fixed draft tree with a **dynamic tree**: the draft's confidence scores approximate acceptance probability, so the engine expands the most promising branches for each context.
- **EAGLE-3** drops feature prediction and predicts **tokens directly**, fusing low-, mid- and high-level features of the target. Its **training-time test** feeds the draft's own predictions back during training, as happens at inference.

With these changes, acceptance keeps improving as training data grows, which the feature-prediction objective limited. Verification remains lossless; the gain still depends on batch size and domain.

---

Do not confuse: Medusa heads and an EAGLE draft head? <!--anki:6165663039373934656338353436623038363436386538393662653135376365-->
?
- **Medusa**: parallel heads read the **same** last hidden state; head i guesses position i + 1 ahead without seeing what earlier heads chose, so later proposals in a block agree less with each other.
- **EAGLE**: one draft layer runs **autoregressively**, conditioning each proposal on the previously drafted features and tokens. It costs a few small sequential steps but reaches longer accepted runs.

Both are trained against one target checkpoint and add little memory compared with a separate draft model. Compare them on mean acceptance length and end-to-end latency at your batch size.

![Medusa heads guess t+1 to t+3 independently; EAGLE drafts them in sequence.](../assets/diagrams/ai-engineering-medusa-eagle.png)

[Diagram references](https://arxiv.org/abs/2401.10774) · [EAGLE](https://arxiv.org/abs/2401.15077).

---

How can multi-token prediction (MTP) modules serve as a speculative draft? <!--anki:6663373133353263396161383433333139396362333532613762666535373563-->
?
Some models are pretrained with **MTP modules** that predict additional future tokens sequentially, each with a small transformer block, to densify the training signal; DeepSeek-V3 is the reference example. At inference the modules can be dropped, or reused as a **built-in draft** whose proposals the main model verifies.
```text
reported acceptance of the second token: 85–90%
expected tokens per step ≈ 1 + 0.85…0.90 = 1.85…1.90
reported decode speedup ≈ 1.8× tokens per second
```
The draft is trained with the model, so no separate alignment is needed. The gain still depends on engine support, batch size and the acceptance measured on your own traffic.

---

How can you improve a draft model's acceptance without touching the target? <!--anki:6365356430643439636465363463333761656337633266613830643066313061-->
?
Make the draft **imitate the target**, not the ground truth:
1. **Distill** it on outputs generated by the target on representative prompts, with the same chat template and sampling settings.
2. **Cover the domain**: languages, code, tool calls and formats seen in production.
3. **Align tokenization**: same tokenizer and special tokens, or an explicit cross-tokenizer mapping.
4. **Retrain after target changes**: a new checkpoint, fine-tune or quantization shifts `p`.

Measure the result as mean acceptance length per segment and end-to-end latency. Distillation spends training effort to raise overlap with the target; it never changes the target's outputs.

---

What is tree verification in speculative decoding? <!--anki:7548316562267e3a7176-->
?
A **draft tree** keeps several candidate continuations instead of a single chain. The target scores all nodes in one pass with a **tree attention mask**: each node attends to the prefix and to its own ancestors, never to sibling branches.

The engine then keeps the longest accepted path. More branches raise the chance that one path survives, but add verified positions, KV slots and bookkeeping, which hurt at large batch. In sampling, exactness requires a multi-branch acceptance rule such as recursive rejection sampling; greedy trees simply follow the target's argmax. Static and dynamic trees exist: measure the cost per accepted token.

---

## Serving in production

How do you enable speculative decoding in an inference server? <!--anki:676979656b57647b6226-->
?
vLLM, SGLang, TensorRT-LLM and llama.cpp support it. In vLLM, an n-gram configuration looks like this:
```bash
vllm serve <target-model> --speculative-config '{
  "method": "ngram", "num_speculative_tokens": 4,
  "prompt_lookup_min": 2, "prompt_lookup_max": 5 }'
```
Other `method` values include `draft_model`, `eagle`, `eagle3`, `mtp` and `suffix`; methods with trained weights also take a `model` path for the draft.

Adapt the command to the installed version, and check which methods support the model, parallelism and hardware. Then compare acceptance, latency and throughput with the same server without speculation: a draft that is often rejected slows the service.

---

What costs and constraints does speculative decoding impose? <!--anki:4d413c2a2c4a61556e39-->
?
Count **draft compute**, verification of extra positions, synchronization, temporary KV and, for a separate draft, its weights and its own KV cache. Lookup methods need indexes and buffers but no second network.

The standard scheme assumes that draft and target share a **tokenizer**; cross-tokenizer methods exist but need an explicit token mapping. Trained heads (Medusa, EAGLE, MTP) belong to one target checkpoint and must be retrained or re-measured when it changes. Check compatibility with tensor parallelism, quantization, structured outputs and sampling settings. A draft that consumes KV memory lowers the concurrency available to the target.

---

How does speculative decoding interact with constrained (structured) generation? <!--anki:3230343363316237393636313433656139323631376362653434326234626565-->
?
Draft and target must respect the **same grammar**. The target distribution `p` used for acceptance is the masked one; otherwise the engine may accept tokens the grammar forbids, or compute a wrong residual.

The grammar state machine must advance only on **accepted** tokens and roll back with the KV cache after a rejection. Masking the draft's proposals too raises acceptance, but the `q` used in the acceptance rule must then be the masked distribution. Test [[63-guided-generation|JSON outputs]] with rejections inside strings and numbers, and check that your engine version supports this combination.

---

Why must rejected speculative proposals be removed from the KV cache? <!--anki:3163353664666432396164393461306339663265663264346664366335323739-->
?
The K/V entries computed for proposals belong to a **hypothetical prefix**. After the first divergence, they no longer describe the tokens actually emitted.

If `a, b` are accepted but `c` is replaced by `x`, the entries for `c` and `d` must not remain as if they described `x` and its continuation: later tokens would attend to text that never existed. The engine rolls back sequence lengths and block tables, writes the correction, and resynchronizes the draft's own state (its KV cache or hidden features) before the next proposals. Test this rollback explicitly: errors silently corrupt later outputs.

---

Why can speculative tokens arrive in small groups in a stream? <!--anki:3662343236653065666364663462323138326463363730306564393633346230-->
?
Validation happens **once per iteration**: several tokens become publishable together after the same verification. The client receives a burst, then waits for the next iteration.

A better average time per token therefore does not guarantee a regular cadence. Measure reception intervals, burst sizes and visible pauses, separating engine grouping from network buffering. For voice or live display, a long pause between two bursts can remain noticeable despite a good average. Rejected tokens must never be displayed as confirmed text.

---

Why should a server not publish a whole speculative block before validation? <!--anki:6231396365323963363534383463616139306266633165623535313165363136-->
?
Draft tokens may be **rejected** or come **after an accepted EOS**. Sending them would show text that the final generation does not contain.

Publish only the validated prefix, apply stop conditions (EOS, stop strings, output limit) to that prefix, and discard rejected states. Test rejection at the first token, EOS in the middle of a block, a stop string spanning two blocks and a nearly exhausted output budget. The stream must follow the validated target sequence even though the computation works in blocks.

---

What to check before claiming that a variant of speculative decoding is lossless? <!--anki:3766663732336130383630323437373838633361666266373635386232306638-->
?
Identify **the exact verification algorithm**, its parameters and its reference target. Some methods deliberately relax verification to gain speed; the word "speculative" does not guarantee that the distribution is preserved.

Compare against the same target, tokenizer, filters and constraints, then test greedy and sampling with a defined protocol. The current vLLM documentation, for example, separates standard rejection sampling from approximate variants such as FLy. An unchanged business evaluation is not a mathematical proof of identical distributions; conversely, different texts for the same seed do not refute the theoretical guarantee. Measure quality, relevant distributions and numerical deviations.

---

How do you validate a deployment with speculative decoding? <!--anki:6c70435e57353c775b6d-->
?
1. **Fix the reference**: target, tokenizer, sampling, constraints and hardware; check whether the variant claims exact verification.
2. **Check outputs**: compare greedy runs with numerical gap analysis; in sampling, compare relevant distributions and quality with uncertainty.
3. **Test several loads**: draft, verification, TTFT, stream pauses, goodput and memory on the same lengths.
4. **Check stops**: EOS, output limit and rejection at the first token, with the cache correctly rolled back.
5. **Decide against the SLO** and keep a switch back to normal decoding.

A stable evaluation complements the algorithmic argument; it does not by itself prove that two distributions are identical.

---

## Scenarios

Scenario: you enable speculative decoding on your assistant. In a single-user test, generation is twice as fast; in production at peak hours, total throughput decreases. Why? <!--anki:72653f2439376372473a-->
?
1. **Compare at equal traffic**: same lengths, quality and concurrency; measure useful throughput, not only tokens per second.
2. **Profile the phases**: at peak, draft and verification consume compute that other requests needed.
3. **Examine memory**: draft weights and KV can reduce the concurrency available to the target.
4. **Test several values of k and activation policies**, if the engine allows, including queues and visible pauses.
5. **Choose against the joint SLO**: latency, throughput and cost.

**Trap**: assuming that every low load is memory-bound or that every high load must disable speculation; long contexts can reverse the second rule.

---

Scenario: your speculative acceptance rate plateaus at 45% with a small draft model, and the gain is disappointing. What are your options? <!--anki:4e214843397e5f573d46-->
?
1. **Check the metric**: proposals counted, positions reached, corrections and early stops.
2. **Segment the results** by input, output length, language and sampling settings, without assuming any category guarantees a high rate.
3. **Measure the draft's cost** and the mean acceptance length actually confirmed.
4. **Improve or replace the draft**: distill it on the target's outputs, or try an EAGLE head, MTP modules or lookup when outputs repeat.
5. **Tune k or disable by route** based on measured time and quality.

**Trap**: increasing the number of proposals to compensate for early rejections; the rejected tail adds work without useful output.

---

Scenario: a quality manager worries that speculative decoding changes the model's answers. How do you answer, with supporting evidence? <!--anki:6f23684542583862703a-->
?
1. **Identify the variant and reference**: exact rejection sampling and relaxed verification do not offer the same guarantee.
2. **Explain the residual correction**, which restores exactly the missing probability mass in the exact scheme.
3. **Test greedy and sampling** with the same target and parameters, separating numerical deviations, bugs and normal variance.
4. **Cover edge cases**: EOS, constrained JSON, rejections, cache rollback and output limits.
5. **Monitor quality and performance** by segment after deployment.

**Trap**: claiming the guarantee for every technique called speculative, or presenting a few identical answers as general proof that the distribution is preserved.

---

Scenario: after you quantize the target to FP8, the EAGLE-3 draft's mean acceptance length falls from 3.4 to 2.2 tokens and the latency gain almost disappears. Quality evaluations of the FP8 target are fine. What do you do? <!--anki:3161663338653231653237363434316162393339306232386266326465373465-->
?
1. **Confirm the measurement**: same traffic, k, tree settings and counter definitions before and after.
2. **Explain the cause**: the head was trained on BF16 features and distributions; quantization shifts both and reduces overlap.
3. **Retrain or fine-tune the draft** on the features and outputs of the FP8 target, on representative prompts.
4. **Sweep k and tree size again**, since the optimum moved with acceptance.
5. **Gate future target changes** on a speculative benchmark, not only on quality ([[68-quantization|quantization]]).

**Trap**: blaming the lossless guarantee or the FP8 quality. The outputs are still those of the FP8 target; only speed was lost.

---

Scenario: one GPU pool serves a code-editing assistant, whose outputs largely copy the input file, and an open-ended chat assistant on the same target. Which speculation methods do you test for each, and how do you decide? <!--anki:3264623538356563333733623435336562333461386232323534366262373264-->
?
1. **Profile both routes**: output length, share copied from context, temperature and batch size.
2. **Code editing**: test prompt lookup or suffix-based drafting first; they are cheap and match long copied spans.
3. **Chat**: test a trained head (EAGLE, or the model's MTP modules) or a distilled draft; lookup rarely matches free text.
4. **Measure per route**: mean acceptance length, ITL percentiles and goodput at peak, against no speculation.
5. **Configure per route** if the engine allows it, with a switch-off threshold at high load.

**Trap**: choosing one method from an aggregate benchmark that averages two very different workloads.

---

## Sources

- [vLLM — Speculative Decoding and Digital Reproducibility Limits](https://docs.vllm.ai/en/latest/features/speculative_decoding/index.html)

- [Leviathan et al. — Fast Inference from Transformers via Speculative Decoding](https://proceedings.mlr.press/v202/leviathan23a.html) — targeted review of 12 November 2026: acceptance, residual correction and length expectancy.

- [Chen et al. — Accelerating Large Language Model Decoding with Speculative Sampling](https://arxiv.org/abs/2302.01318) — Targeted Review of 12 November 2026: Distribution Retention and Digital Limits.

- [vLLM — Speculative decoding configuration and guarantees](https://docs.vllm.ai/en/latest/features/speculative_decoding/) — targeted review of 12 November 2026: exact diagram, approximate variants and n-gram command.

- [vLLM — metric of acceptance per request](https://docs.vllm.ai/en/latest/features/speculative_decoding/acceptance_metrics/) — targeted review of 12 November 2026: accepted proposals, tokens bonus and length issued.

- Supplement of 14 November 2026 — Expectancy of tokens validated by cycle: [Leviathan et al — Speculative Decoding](https://arxiv.org/abs/2211.17192).

- Supplement of 14 December 2026 — draft families, acceptance as total variation, walltime model with draft cost, MoE and long-context effects. Mechanisms checked against the authors' papers; speedups quoted only where the card names the source:
  - [Leviathan et al. — walltime improvement and acceptance as 1 − total variation](https://arxiv.org/abs/2211.17192)
  - [Cai et al. — Medusa: heads, tree attention and typical acceptance](https://arxiv.org/abs/2401.10774)
  - [Li et al. — EAGLE: feature-level drafting](https://arxiv.org/abs/2401.15077)
  - [Li et al. — EAGLE-2: dynamic draft trees](https://arxiv.org/abs/2406.16858)
  - [Li et al. — EAGLE-3: direct token prediction and training-time test](https://arxiv.org/abs/2503.01840)
  - [DeepSeek-AI — DeepSeek-V3 technical report: MTP modules reused for speculation](https://arxiv.org/abs/2412.19437)
  - [Fu et al. — Lookahead decoding with Jacobi iterations](https://arxiv.org/abs/2402.02057)
  - [Elhoushi et al. — LayerSkip: early exit and self-speculative decoding](https://arxiv.org/abs/2404.16710)
  - [Oliaro et al. — SuffixDecoding for agentic workloads](https://arxiv.org/abs/2411.04975)
  - [Sadhukhan et al. — MagicDec: speculation at large batch for long contexts](https://arxiv.org/abs/2408.11049)
  - [Zhou et al. — DistillSpec: aligning the draft with the target](https://arxiv.org/abs/2310.08461)
  - [Miao et al. — SpecInfer: tree-based verification](https://arxiv.org/abs/2305.09781)

## Connections
- [[62-inference-optimizations|Inference optimizations]] — prefill, decode and memory bandwidth
- [[65-probabilities-sampling|Probability & sampling]] — why distribution is preserved
- [[64-inference-metrics-slo|Metrics & SLO]] — effect on TPOT and TTFT
- [[11-llm-inference-servers|Inference Servers]] — vLLM, SGLang, TensorRT-LLM
- [[114-reproducibility-variance|Reproducibility & variance]] — digital deviations
- [[68-quantization|Quantization]] — the other lever to accelerate the decode, and a reason to retrain draft heads
- [[93-monitoring-inference|Monitoring of inference]] — follow the acceptance in production
- [[61-kv-cache-attention|KV cache]] — memory that limits concurrency
- [[69-roofline-prefill-decode|Roofline & Disaggregation]] — which limits each phase of the inference
- [[60-013-prefill-decode-step-by-step|Prefill & decode step by step]] — track calculated positions, cache and delays
- [[60-014-inference-parity-validation|Inference parity]] — parity tests of an inference deployment
- [[136-mixture-of-experts|Mixture of Experts]] — why verification activates more experts
- [[63-guided-generation|Guided generation]] — grammar masks during drafting and verification
- [[53-synthetic-data-distillation|Distillation]] — train a draft that imitates the target
- [[66-prefix-caching-radix-attention|Prefix caching]] — reuse and isolation of shared indexes
- [[00-moc-ai-engineering|MOC AI Engineering]]
