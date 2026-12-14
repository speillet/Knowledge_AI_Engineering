# Statistics for AI decisions — Flashcards
Tags: #flashcards #ai-engineering #evals #statistics #experimentation
<!-- summary: Useful effect and significance, p-value, confidence interval, matched comparison, independent unit, zero failure, multiple tests, power, causality, selection bias and sample mismatch ratio, opportunistic stop and sequential tests, Simpson's paradox, observation dependency, standard deviation versus standard error, Wilson interval, design effect and clustered errors, McNemar test, CUPED, Holm and Benjamini–Hochberg corrections. -->


Do not confuse: Statistical significance and practical importance? <!--anki:6261623137333138643566323438393961653766356166626633366465653635-->
?
**Significance** indicates incompatibility of observations with a null hypothesis, depending on the test and its assumptions.**Practical importance** depends on the magnitude of the gain, its cost and acceptable risk.

A tiny gain can become significant with a lot of data while not justifying a migration. Set a useful minimal effect before the experiment, and then report estimate and confidence interval. An uncertain result requires a decision explaining this uncertainty, not a binary read "p less than 0.05 so deploy".

---

What does a p-value of 0.03 mean in a model comparison? <!--anki:6561656235626662376234663463343561326563666435336662613531643437-->
?
Under the **Hypothesis null** and the assumptions of the test, a p-value of 0.03 is the probability of a statistic at least as extreme as that observed. It's not 97% Chances are that the model will be better.

Example: testing twenty independent metrics under twenty null assumptions true at the threshold of 5% gives about **64% probability of at least one significant result**: `1 − 0,95^20`.

Pre-specified metric, pairing, stopping and correcting multiple comparisons. Reporting effect, interval and business cost; significance does not mean great effect or automatically favorable decision.

---

How to interpret a frequentist confidence interval at 95%? <!--anki:6330313635323635663539613431626362643534653664386333346364326337-->
?
A valid **procedure** would produce intervals containing the actual parameter in 95% of the sampling plane repeats. After observation, this is not a probability of 95% assigned to the fixed parameter within this particular interval.

The interval reflects the uncertainty due to sampling according to the assumptions chosen. It does not automatically cover collection bias, false labels or new population. A very narrow interval can therefore accurately describe a measurement that does not answer the right question.

---

Why compare two models on the same cases with a paired bootstrap? <!--anki:3561393263656665373738353430323562613063313138353064373863623366-->
?
The **Pairing** exploits the fact that the same question can be difficult for both models. Resample the same indices for their two results and recalculate the difference retains this dependency.

By resampling each model separately, we lose the common information. Choose the relevant independent unit: document, user or client, rather than each token. The bootstrap estimates the uncertainty for the represented protocol; it does not repair a contaminated test or an easy case sample. For the time, preserve dependencies with a suitable method.

---

Why 10,000 messages from 100 Users are not 10,000 Independent observations? <!--anki:3839666662323831373966353433353962363863303232623731316562663464-->
?
A user's messages share preferences, context, and sometimes memory. Treating them as independent can **underestimate uncertainty**, especially if the experience assigns a variant per user.

Choose a metric and analysis that is compatible with the assignment unit: aggregation by user, group-based method or resampling of users. Also specify the weighting: the average user and the average message do not represent the same target. A very active user should not dominate the result by accident.

In a bootstrap per user, pull users and then keep their messages together: resampling messages in isolation would break this dependency.

---

Calculation: Does zero failure on 300 trials allow to announce a lower risk than 0.1%? <!--anki:3137303038393761333632613462623439663963373835316539313636323331-->
?
**No.** For independent, representative and constant risk Bernoulli tests, a one-sided upper bound to 95% after zero failure is:
```text
p_max = 1 − 0,05^(1/n)
For n = 300: p_max ≈ 0.00994 ≈ 1%
Approximation: 3/n; aiming for 0.1% requires about 3,000 safe testing.
```
This calculation does not guarantee anything about a scenario that is absent from the tests; almost identical variants of the same question do not necessarily provide as much information as independent cases.

The protocol must be fixed before the tests: multiplying the observations to obtain a favorable limit changes the inference. For grouped tasks or variable risks, prefer an analysis compatible with these dependencies and this follow-up.

---

What risk does the search for the best result create among 20 tests? <!--anki:3937313162656165326133633434623638303530316139656434323565313036-->
?
Under 20 true null assumptions, with independent tests each at the threshold of 5%, the probability of at least one false positive is **1 − 0.95²⁰ ≈ 64%**.

Define the family of comparisons and the objective before the analysis. For example, Bonferroni uses a threshold of 0.05 / 20 = 0.0025 to control the family risk, without requiring independence. It can be conservative; an exploratory analysis must be distinguished from a confirmation on new data.

---

Do not confuse: no significant difference and equivalence? <!--anki:6232346235343439363038313462316238303165366164336238303435666634-->
?
A non-significant test may simply lack **power**. It does not demonstrate that the systems are equivalent. An equivalence or non-inferiority approach defines an acceptable margin in advance and uses a suitable procedure.

To replace one model with another cheaper, fix the tolerable quality loss and examine the relevant boundary of the difference interval. With an interval from −8 to +3 points, a cost gain does not make it possible to assert that the quality is kept to within one point.

---

How to choose the randomization unit of an AI experiment? <!--anki:6561363937623036623037383435316462343638333131303438633135646137-->
?
Choose the smallest unit limiting the **contamination between variants**: user if history persists, team if responses are shared, sometimes request for a task with no lasting effect. The analysis must respect this grouping.

A stable assignment avoids changing a user's variant during conversation. Interactions between units can still violate assumptions, for example if teams share generated documents. Randomization by user is a common choice, not a sufficient rule in all products.

---

What is a sample mismatch ratio in an A/B test? <!--anki:3461313736393834306564303434356361333635356164373663373737616163-->
?
A **SRM** is a statistically suspect discrepancy between the observed numbers by variant and the expected assignment ratio. A test designed at 50/50 should not be naively interpreted if the collection removes more users from an arm.

Examine randomization, eligibility, exposure, telemetry and filters before comparing business results. A minuscule gross deviation is normal; evaluate it by workforce. Correcting volumes by weighting without understanding their origin may leave a selection bias intact.

Example: If B-arm errors prevent telemetry from being sent, its remaining users appear to be artificially more satisfied.

---

Why does a before/after improvement not prove the causal effect of a new model? <!--anki:6434306138326366303238313434343462316566613436383833616232343231-->
?
Between periods often change **population, season, interface or business procedure**. An increase in the resolution rate may come from simpler requests rather than the deployed model.

A randomized contemporary control group helps to isolate the effect, if the assignment and no-interference assumptions are plausible. Otherwise, documenting competing factors and assumptions of a quasi-experimental method. A correlation between an offline score and the product result provides an index, not evidence that any increase in this score will create value.

---

Why does checking a p-value every day and then stopping as soon as it switches to 0.05 change the risk of error? <!--anki:6564643966326165313463643432613939356636376339393536623230623232-->
?
The **Repeated tests with opportunistic shutdown** There are many opportunities to see a positive result. The threshold of a test intended for a fixed workforce does not automatically control the risk of this sequential protocol.

Set the strength and stop rule before the test, or use a suitable sequential method with guarantees that match the expected follow-up. Report duration, intermediate readings and monitored metrics. Continue until meaningfulness and then show only the last p-value masks the selection process. A product constraint may stop the experiment, but the inference must take this into account.

---

How can a global average reverse the comparison between two better models per segment? <!--anki:6531363461623337326537333466316662313266636335623763336263323165-->
?
If the models are evaluated on **different proportions of easy and difficult cases**, the aggregation can reverse the ranking: this is the Simpson paradox.

Compare to a common population, publish the results by segment and apply a weighting corresponding to the target use. An overall increase may come from a change of mix rather than from the model. Do not choose the segments after the fact only to justify the preferred result.

---

Why aren't a thousand answers from ten documents necessarily worth a thousand independent observations? <!--anki:3365646130306535643339613462363738383366346532393665303539333235-->
?
Errors can be **correlated within each document**: same format, vocabulary, or parsing problem. Treat all responses as independent then underestimate uncertainty.

Separate training and testing by document or source when appropriate, and use an estimate that respects these groups. Increasing the number of questions per document does not provide the same information as increasing the number of independent documents.

---

Do not confuse: standard deviation and standard error of an eval score? <!--anki:6531623539616336356230643439326661343731356230373438613935613637-->
?
- **Standard deviation**: spread of individual item scores; it does not shrink when you add items.
- **Standard error**: uncertainty of the **mean** score; for independent items, `SE = SD / √n`.

For a pass rate p on n items, `SE = √(p(1 − p) / n)`: 80% on 400 items gives `SE = 0.02`, roughly ±4 points at 95%. Halving the uncertainty requires four times more items. Report a standard error or interval with every eval score; stochastic outputs add the variance of resampling each answer, and grouped items need clustered errors.

---

Calculation: an agent passes 18 of 20 tasks. What 95% interval does the normal approximation give, what does the Wilson interval give, and which should you report? <!--anki:3065383764393633363234303433616139623233663934363634306465663335-->
?
```text
Wald:    0.90 ± 1.96 × √(0.90 × 0.10 / 20) = [0.769; 1.031]   → above 1
Wilson:  center = (p̂ + z²/2n) / (1 + z²/n)
         interval ≈ [0.699; 0.972]
```
Report **Wilson**. With few tasks or a rate near 0 or 1, the normal approximation produces impossible bounds and understates uncertainty; Wilson stays within [0, 1] and covers better. The honest summary is "probably between 70% and 97%", far less precise than "90%". It still assumes independent tasks drawn from the target population; repeated or grouped tasks need a clustered method.

---

Calculation: an eval scores 10 messages in each of 100 conversations, and the intra-conversation correlation of scores is 0.2. What is the effective sample size? <!--anki:3135363339366531353738333433323062376531316332313662346534316435-->
?
The **design effect** for clusters of size m with intra-cluster correlation ρ is:
```text
DEFF  = 1 + (m − 1) × ρ = 1 + 9 × 0.2 = 2.8
n_eff = 1,000 / 2.8 ≈ 357 messages
SE inflation = √2.8 ≈ 1.67
```
Treating the 1,000 messages as independent makes the interval about 40% too narrow. Report **clustered standard errors**, or aggregate by conversation, and enlarge the next eval with more conversations rather than more messages per conversation. Questions generated from one document or several samples of one prompt form clusters too.

---

Calculation: on the same 300 cases, model A is right and B wrong on 30 cases, and B is right and A wrong on 15. How does a McNemar test compare them? <!--anki:6132373363653661663465313464353761303863326263643232396430393063-->
?
Only **discordant pairs** carry information about the difference:
```text
χ² = (b − c)² / (b + c) = (30 − 15)² / 45 = 5.0 → p ≈ 0.025 (1 df)
exact binomial, 15 or fewer of 45 for B → two-sided p ≈ 0.036
```
The 255 cases where both models agree, right or wrong, cancel out. Comparing two overall rates without pairing would add the noise of easy and hard cases. With few discordant pairs, prefer the exact version. Significance does not size the effect: A wins 15 more cases out of 300, i.e. 5 points; decide whether that matters.

---

What does CUPED do in an A/B test, and when does it help? <!--anki:6230363534626439346236323435663938653935383661353466353438353936-->
?
**CUPED** reduces variance by adjusting each unit's metric with a covariate measured **before** the experiment, such as the same user's satisfaction in the previous month:
```text
Y_adj = Y − θ × (X − mean(X)),   θ = cov(X, Y) / var(X)
var(Y_adj) = var(Y) × (1 − ρ²)
ρ = 0.6 → variance × 0.64 → about 36% fewer users for the same power
```
The estimate stays unbiased because the treatment cannot affect a pre-period covariate. It helps when the metric is persistent per user and brings nothing for new users without history. Never adjust with a covariate measured after exposure.

---

Calculation: five eval metrics give p-values 0.001, 0.012, 0.03, 0.04 and 0.2. At α = 0.05, which survive Bonferroni, Holm and Benjamini–Hochberg? <!--anki:3130383931373238333965333462313861623463646263613564346639353839-->
?
```text
Bonferroni: p ≤ 0.05 / 5 = 0.01                          → 0.001 only
Holm:  0.001 ≤ 0.0100 ✓; 0.012 ≤ 0.0125 ✓; 0.03 > 0.0167 ✗ → 2 metrics
BH:    thresholds i/5 × 0.05 = 0.01, 0.02, 0.03, 0.04, 0.05
       largest i with p(i) ≤ threshold: i = 4 (0.04 ≤ 0.04)  → 4 metrics
```
Bonferroni and Holm control the **family-wise error rate**, the risk of any false positive; Holm is never less powerful. Benjamini–Hochberg controls the **false discovery rate**, the expected share of false positives among discoveries, which suits exploratory screening. Choose the error to control before seeing the results.

---

Calculation: an eval has 200 questions. The variance of the true per-question success probabilities is 0.10, and the average within-question variance p(1 − p) is 0.12. What is the standard error of the mean score with 1 and with 4 samples per question? <!--anki:3533663535613635323062393433373061386635626132386333316133396434-->
?
```text
SE = √[(Var(p_i) + E[p_i(1 − p_i)] / K) / n]
K = 1: √[(0.10 + 0.12) / 200] = √0.00110 ≈ 0.033
K = 4: √[(0.10 + 0.03) / 200] = √0.00065 ≈ 0.025
K → ∞: √(0.10 / 200)                     ≈ 0.022
```
Extra samples per question shrink only the within-question term; the between-question term needs more questions. Here four samples cut the standard error by about a quarter, and no number of samples goes below 0.022. Resampling is worthwhile when generation is cheaper than writing new questions, but new questions also improve coverage.

---

## Scenarios

Scenario: the variant wins over the messages, but the experiment has been randomized by user. How do you check the result? <!--anki:3163653465626537633336373431626138343030376636393234326235336439-->
?
1. **Identify target unit**: average message or average user.
2. **Check staffing and assignment**, before calculating the gain.
3. **Analyse the dependency** between messages from the same user.
4. **Recalculate uncertainty** at the group level, with explicit weighting.
5. **Report gain, interval, and guardrails**, without selecting the most favorable method.

**Trap**: artificially increase the sample size by counting each message as independent.

---

Scenario: a team announces a reliable agent to 99.9% after 300 tasks without error. What do you answer? <!--anki:6636363934386436346566633437323362363333373236373030636335616566-->
?
1. **Definite failure**: business result, permissions, external effects, and abandoned cases.
2. **Check for representativeness and independence** of the tasks tested.
3. **Calculate the risk limit**: approximately 1% to 95% under binomial assumption.
4. **Dimension the sequence** according to the intended risk, without changing the protocol after each result.
5. **Add targeted scenarios** for rare risks, and then plan for monitoring and retreat.

**Trap**: Turn an observed absence of incident into a universal reliability guarantee.

---

Scenario: among 40 prompts, only one progresses by two points on the historical test. Can it be deployed? <!--anki:3366393030326464393061373466323039333663636239303535653537303661-->
?
1. **Consider this game as selected**: it was used to choose the winner.
2. **Review paired errors** and changes by segment.
3. **Document all tests**, as well as the cost and metrics sought.
4. **Confirm on an independent game** sized for useful gain, or a suitable confirmatory protocol.
5. **Decide according to value and uncertainty**, and then apply the usual deployment controls.

**Pip**: Present the maximum score of a search as an independent measure of generalization.

---

## Sources
- [NIST — interpretation of confidence intervals](https://www.itl.nist.gov/div898/handbook/eda/section3/eda352.htm)
- [NIST — intervals for a proportion](https://www.itl.nist.gov/div898/handbook/prc/section2/prc241.htm)
- [NIST — multiple comparisons and Bonferroni](https://www.itl.nist.gov/div898/handbook/prc/section4/prc473.htm)
- [SciPy — bootstrap and pairing](https://docs.scipy.org/doc/scipy/reference/generated/scipy.stats.bootstrap.html)
- [Microsoft Research — mismatch sample ratio diagnosis](https://www.microsoft.com/en-us/research/articles/diagnosing-sample-ratio-mismatch-in-a-b-testing/)
- [Microsoft Research — inference after selection in A/B testing](https://www.microsoft.com/en-us/research/uploads/prod/2021/06/PostSelectionKDD2021.pdf)

- [ASA — p-value interpretation principles](https://www.amstat.org/asa/files/pdfs/p-valuestatement.pdf)
- [Microsoft Research — protocol, metrics and interference](https://www.microsoft.com/en-us/research/articles/patterns-of-trustworthy-experimentation-pre-experiment-stage/)
- [Microsoft Research — independent unit and A/B test analysis](https://www.microsoft.com/en-us/research/publication/trustworthy-analysis-of-online-a-b-tests-pitfalls-challenges-and-solutions/)
- [Microsoft Research — Experimentation and Causality](https://www.microsoft.com/en-us/research/publication/online-experimentation-at-microsoft/)
- Supplement of 14 December 2026 — standard errors, clustered evals, paired tests and multiple comparisons:
  - [Miller — Adding error bars to evals](https://arxiv.org/abs/2411.00640)
  - [NIST — McNemar test for paired binary observations](https://www.itl.nist.gov/div898/software/dataplot/refman1/auxillar/mcnemar.htm)
  - [Deng et al. — CUPED: improving sensitivity with pre-experiment data](https://doi.org/10.1145/2433396.2433413)
  - [Benjamini & Hochberg — controlling the false discovery rate](https://doi.org/10.1111/j.2517-6161.1995.tb02031.x)

## Connections
- [[94-evals-methodology|Evaluation methodology]] — moving from a score to a justified decision
- [[97-evals-online-ab-testing|A/B testing]] — check the validity of the online protocol
- [[172-ml-validation-metrics|Validation ML]] — compare models without selection bias
- [[178-causal-inference-decisions|Causal Inference & Product Decisions]] — distinguish accurate estimate and valid conclusion
- [[60-010-inference-load-benchmarks|LLM Load Benchmarks]] — measure capacity without hiding files and failures
- [[90-012-langfuse-prompts-experiments|Langfuse — Prompts, datasets & experiences]] — decide from experiences
- [[117-continuous-training-pipelines|Training pipelines]] — compare a challenger to the champion
- [[90-014-agent-skill-evaluation|Evaluating Agent Skills]] — decide on a skill eval in few cases
- [[00-moc-ai-engineering|MOC AI Engineering]]
