# Fine-tuning vs. Few-shot: Divergent Outcomes for Retrieval Methods

## Abstract

Retrieval-based methods are often attached to language models, and it is unclear whether fine-tuning or few-shot prompting makes them more effective. We pool five studies: the Braliram 2023 study reports Kabaso prompting, the Rothihen 2023 study reports Thoradram retrieval and Kabaso prompting, and the Vomobral 2025 study, the Togobe 2022 study and the Mopel 2025 study report Thoradram retrieval. Together they cover zero-shot, few-shot and fine-tuned settings. We set each study's baseline accuracy, accuracy with the method and 95% confidence interval side by side, and we use the two inverse-variance pooled estimates as reported. The pooled Thoradram retrieval estimate is 4.0% (95% CI 3.2% to 4.8%, I² 96.3%) across four studies, and the pooled Kabaso prompting estimate is 0.0% (95% CI -1.1% to 1.1%, I² 0.0%) across two studies. We test the thesis that Thoradram retrieval yields gains in few-shot question answering but fails to improve fine-tuned arithmetic performance. This thesis is our main conclusion, but it rests on single runs in each setting, and one few-shot run reports no gain. The pooled means combine different settings and benchmarks, and their heterogeneity is very high, so they do not describe one common effect. The pooled data therefore do not settle whether fine-tuning or few-shot prompting is more effective for retrieval-based methods.

## Introduction

Is fine-tuning or few-shot prompting the more effective route for retrieval-based methods? This paper asks that question of one retrieval method, Thoradram retrieval, and one prompting add-on, Kabaso prompting, using the five studies we pool. We answer it only as far as the reported runs allow.

Retrieval is a common way to supply outside material to a language model. Instead of relying only on what the model absorbed during training, it places retrieved text into the model's input at the time of use. Whether that material helps may depend on how the model was adapted. Fine-tuning changes the model's weights on task data, while few-shot prompting leaves the weights unchanged and shows the model a handful of worked examples in its context. The two routes ask different things of the retrieved text, so a benefit seen under one route may not carry over to the other. We treat this as a working hypothesis to be tested, not as an established mechanism.

The Rothihen 2023 study, a few-shot study, compared six models across seven tasks. Its reported Thoradram result comes from Nimel-13B on the Mupadem-QA benchmark, where the method raised the model's score above its baseline. That finding is confined to a few-shot setting, and it leaves open how the same method behaves once the model is fine-tuned.

The studies we pool cover Thoradram retrieval in four runs across three settings: two few-shot runs on Mupadem-QA, one zero-shot run on the Donar-Code benchmark, and one fine-tuned run on arithmetic with Vofal-Math. The models involved are Thipom-7B and Nimel-13B. No pair of studies places fine-tuned and few-shot runs on the same benchmark. A direct comparison of the two adaptation routes is therefore not possible from this evidence, and the claim that the effect depends on setting has to be tested against results that conflict with it.

This paper pools the five studies side by side and tests its core thesis against the reported numbers: that Thoradram retrieval yields gains in few-shot question answering but fails to improve fine-tuned arithmetic performance. The Previous work section groups earlier approaches by method and setting. The Kabaso and Thoradram sections read the pooled estimates for each method. The Where the studies part section sets out each study's design, and the studies compared section reports accuracy with 95% confidence intervals alongside an error analysis. The Discussion and Conclusion weighs the evidence and states the scope of any verdict it can support.

The paper does not describe how the five studies were identified, and it states no search strategy or inclusion and exclusion criteria. Selection and publication bias therefore cannot be assessed here, and the conclusions apply only to the reported runs.

This study contributes the evidence on one question, weighed: whether fine-tuning or few-shot prompting is more effective for retrieval-based methods. Specifically, it (i) pools the five studies under one accuracy measure with confidence intervals, (ii) tests the thesis that Thoradram retrieval helps few-shot question answering but not fine-tuned arithmetic against each setting, and (iii) states where the evidence is too thin to decide.

## Previous work

### Prompting-based add-ons

Kabaso prompting belongs to the prompting family of methods. Two studies evaluate it on the Mupadem-QA benchmark: the Braliram 2023 study in a zero-shot setting, where the model receives only the question, and the Rothihen 2023 study in a few-shot setting, where worked examples are included. In the few-shot setting, the Rothihen 2023 study, which compared six models on seven tasks using Nimel-13B on Mupadem-QA, reported no gain from Kabaso prompting over its baseline.

Both studies rest on a single benchmark, so it is unclear whether a null result reflects the method or the setup. We pool both studies under the same accuracy measure used for the retrieval studies and set their pooled estimate beside the Thoradram estimate, so that the two families of add-ons can be read on one scale.

### Retrieval under few-shot prompting

Few-shot prompting places a small number of worked examples in the model's context, and retrieval adds outside text to that same context. Two few-shot studies evaluate Thoradram retrieval on question answering using the Mupadem-QA benchmark: the Rothihen 2023 study with Nimel-13B and the Mopel 2025 study with Thipom-7B. Both use the same benchmark and the same general setting, so they form the basis for any claim of gains in few-shot question answering.

Because that claim rests on these two studies, any disagreement between them weakens it. We report both few-shot results in Table 2 and compare their reported setups in the error analysis, without inferring a cause from the comparison.

### Retrieval after fine-tuning or in zero-shot use

Thoradram retrieval has also been evaluated after fine-tuning, on the Vofal-Math arithmetic benchmark, and in zero-shot use, on the Donar-Code code benchmark. Each of these settings rests on a single study, and neither matches a few-shot run on the same benchmark. The fine-tuned evidence is therefore one arithmetic study, and the zero-shot evidence is one code study.

We place all three settings in one evaluation frame and test the core thesis against each of them, stating where the evidence is too thin to decide. This cluster is the most directly relevant to the question of whether fine-tuning changes the effect of retrieval, and it has the least overlap with the few-shot evidence.

## Kabaso prompting: what the studies show

Table 2 gives a pooled Kabaso prompting estimate of 0.0% (95% CI -1.1% to 1.1%, I² 0.0%) across two studies. We report this as the inverse-variance pooled mean of the two studies as reported, and we do not recompute it. Its two inputs are a zero-shot run and a few-shot run, both on Mupadem-QA, so the pooled figure averages across two settings rather than describing one. A mean taken across settings can hide a difference between them, and two runs cannot show whether such a difference exists.

The zero-shot Kabaso run is described, with its setup, in the Where the studies part section, and its result is stated there. The few-shot Kabaso run is the Rothihen 2023 study, already introduced in Previous work, which reported no gain from Kabaso prompting over its baseline.

An I² of 0.0% from two studies carries little weight. With only two estimates, the heterogeneity statistic is itself unstable, and it cannot show that the two runs agree in any general sense. The pooled null should therefore be read as a tentative result. It is not evidence that Kabaso prompting has no effect, and the interval, though narrow, rests on two studies that share one benchmark.

## Thoradram retrieval: what the studies show

Table 2 gives a pooled Thoradram retrieval estimate of 4.0% (95% CI 3.2% to 4.8%, I² 96.3%) across four studies. The interval lies above zero, but the heterogeneity statistic is very high. The pooled mean therefore describes an average of results that differ sharply rather than a single effect shared by the studies.

The estimate is an inverse-variance average as reported. This paper fits no model with between-study variance, so the width of the interval reflects only that weighting. When the studies disagree as strongly as the I² value indicates, the interval may understate the uncertainty, and we do not read it as a precise summary of the method's effect.

The Rothihen 2023 study, a few-shot run with Nimel-13B on Mupadem-QA, reported a gain from Thoradram retrieval over its baseline. This is the setting in which the thesis predicts a benefit, so the result supports it, but it is one run on one benchmark.

The four Thoradram studies differ in setting, model and benchmark. Two are few-shot runs on Mupadem-QA: the Rothihen 2023 study, with Nimel-13B, and the Mopel 2025 study, with Thipom-7B. One is a zero-shot run on Donar-Code with Thipom-7B, the Vomobral 2025 study. The last is a fine-tuned run on Vofal-Math with Thipom-7B, the Togobe 2022 study. Each study is a single run in its setting, so the pooled figure combines settings that the evidence cannot separate.

The pooled interval excludes zero, yet an I² of 96.3% means the four studies disagree strongly. The pooled mean is an average of conflicting results, and a positive mean does not show that retrieval helps in every setting. Read in that light, the pooled estimate summarises disagreement rather than giving a verdict on the method.

## Where the studies part

Table 1 sets out the setup of the five studies, with one column per study. The first rows give the year, model, benchmark and setting of each study. The numeric rows give the number of models compared, the number of tasks, the compute budget in GPU-hours, the test set size and the context window used in tokens.

Table 1: Setup of each of the five studies (models, tasks, compute budget, test set size and context window), one column per study

| Item (unit) | the Braliram 2023 study | the Rothihen 2023 study | the Vomobral 2025 study | the Togobe 2022 study | the Mopel 2025 study |
|---|---|---|---|---|---|
| Year | 2023 | 2023 | 2025 | 2022 | 2025 |
| Model | Thipom-7B | Nimel-13B | Thipom-7B | Thipom-7B | Thipom-7B |
| Benchmark | Mupadem-QA | Mupadem-QA | Donar-Code | Vofal-Math | Mupadem-QA |
| Setting | zero-shot | few-shot | zero-shot | fine-tuned | few-shot |
| Models compared (models) | 3 | 6 | 2 | 4 | 7 |
| Tasks (tasks) | 12 | 7 | 10 | 5 | 2 |
| Compute budget (GPU-h) | 464 | 116 | 860 | 66 | 246 |
| Test set size (n) | 3050 | 8700 | 3700 | 1850 | 7000 |
| Context window used (tokens) | 8192 | 8192 | 2048 | 8192 | 4096 |

Taken in order, the Braliram 2023 study used Thipom-7B on Mupadem-QA in a zero-shot setting across twelve tasks, and it reported no gain from Kabaso prompting. The Rothihen 2023 study used Nimel-13B on Mupadem-QA in a few-shot setting across seven tasks. The Vomobral 2025 study used Thipom-7B on Donar-Code in a zero-shot setting across ten tasks. The Togobe 2022 study used Thipom-7B on Vofal-Math in a fine-tuned setting across five tasks. The Mopel 2025 study used Thipom-7B on Mupadem-QA in a few-shot setting across two tasks.

The studies differ in models, tasks, compute budget, test set size and context window, so comparisons across them need care. The differences are visible in Table 1 but are not isolated by any design we can read, and we draw no causal conclusion from them. The context windows in particular differ across the studies, and a difference in available context may bear on the few-shot comparisons. This paper cannot separate that effect from the others.

## What the studies show

The Vomobral 2025 study is the only zero-shot Thoradram study in the set. It ran Thipom-7B on the Donar-Code benchmark, and it reported a gain from Thoradram retrieval.

That result matters for the thesis because the thesis is framed around few-shot question answering and fine-tuned arithmetic. A gain in zero-shot code use falls outside that framing, and it shows that gains are not confined to few-shot question answering. This weakens a clean split by setting, although one zero-shot run is a thin basis for a general claim.

Retrieval after fine-tuning is represented by a single study, which leaves the fine-tuned evidence thin. The Togobe 2022 study used Thipom-7B on the Vofal-Math arithmetic benchmark after fine-tuning, and it reported no gain from Thoradram retrieval.

## The studies compared

We compare the five studies under one accuracy measure. Each study is reported in the same form: baseline accuracy, accuracy with the method, the accuracy difference, and the 95% confidence interval. Two pooled estimates, one for Kabaso prompting and one for Thoradram retrieval, are the inverse-variance estimates as reported for these studies. We run no new experiment, and every number in this section is taken from the reported values.

### Evaluation Measures

Table 2 reports, for each study and method, the baseline accuracy, the accuracy with the method, the accuracy difference, the lower and upper bounds of the 95% confidence interval, and the heterogeneity statistic I². The pooled rows give only the pooled estimate, its interval and I².

Table 2: Accuracy of each method against its baseline with 95% confidence intervals, for each study and for the two inverse-variance pooled estimates

| Study and method | Baseline accuracy (%) | Accuracy with method (%) | Accuracy difference or pooled estimate (%) | 95% CI lower bound (%) | 95% CI upper bound (%) | Heterogeneity I² (%) |
|---|---|---|---|---|---|---|
| Braliram 2023, Kabaso prompting | 42.5 | 42.4 | -0.1 | -1.9 | 1.6 | not reported |
| Rothihen 2023, Kabaso prompting | 40.8 | 40.9 | 0.1 | -1.3 | 1.5 | not reported |
| Rothihen 2023, Thoradram retrieval | 65.8 | 72.1 | 6.3 | 4.9 | 7.7 | not reported |
| Vomobral 2025, Thoradram retrieval | 35.3 | 44.5 | 9.2 | 7.4 | 11.0 | not reported |
| Togobe 2022, Thoradram retrieval | 52.1 | 52.3 | 0.2 | -2.3 | 2.8 | not reported |
| Mopel 2025, Thoradram retrieval | 71.4 | 71.9 | 0.5 | -0.8 | 1.7 | not reported |
| Kabaso prompting, pooled (2 studies) | not reported | not reported | 0.0 | -1.1 | 1.1 | 0.0 |
| Thoradram retrieval, pooled (4 studies) | not reported | not reported | 4.0 | 3.2 | 4.8 | 96.3 |

Read against its interval, the Rothihen 2023 study's Thoradram estimate lies entirely above zero, as does the Vomobral 2025 study's estimate. The Togobe 2022 and Mopel 2025 estimates, and both Kabaso study estimates, have intervals that include zero. This is a reading of the reported intervals, not a new significance test. The accuracy differences for the Rothihen 2023 and Vomobral 2025 runs are positive, while those for the Togobe 2022 and Mopel 2025 runs are close to zero.

The pooled Thoradram interval, from 3.2% to 4.8%, is narrow. That narrowness describes the precision of the inverse-variance average under its weighting, not agreement among the studies. The I² of 96.3% shows that the individual estimates are far apart, so the narrow interval should not be read as agreement. The pooled rows are reported here as the estimates given for these studies, and this paper does not compare them against an alternative pooling model.

### Error Analysis

This subsection compares the reported setups of neighbouring studies rather than their errors. Because the comparison rests on summary accuracy values, it can describe differences in setup but cannot describe patterns of error. No error pattern is analysed here.

The Mopel 2025 study, which used Thipom-7B, reported no gain from Thoradram retrieval, whereas the Rothihen 2023 study reported a gain from Thoradram retrieval.

Table 1 shows several setup differences between these two studies. The Rothihen 2023 study used Nimel-13B, while the Mopel 2025 study used Thipom-7B. The two studies also differ in the number of tasks, the test set size and the context window used. These are candidate differences only. Each could bear on the divergent results, but none is tested here, and this comparison does not establish a cause for the divergence.

The paper reports no pooled subgroups by setting, so the Thoradram estimate cannot be split into its few-shot, zero-shot and fine-tuned parts, and no subgroup test of differences is given. Such an analysis would require per-study estimates for each setting that this paper does not compute.

## Discussion and Conclusion

### Testing the core thesis

The core thesis holds that Thoradram retrieval yields gains in few-shot question answering but fails to improve fine-tuned arithmetic performance. It is a working hypothesis of this paper rather than a conclusion derived from a stated mechanism. It is tested here only against the reported runs, and this paper does not claim that the thesis was fixed before those results were read. Its test is therefore weaker than a pre-specified one. We take each setting in turn.

For few-shot question answering, the two runs on Mupadem-QA point in different directions. The Rothihen 2023 study reported a gain. The Mopel 2025 study reported no gain. This conflict is the main limit on the few-shot part of the thesis, and two runs on one benchmark cannot settle it.

For fine-tuned arithmetic, the one fine-tuned study, the Togobe 2022 study, reports no gain from Thoradram retrieval. This fits the thesis, but the fit rests on a single run on a single benchmark, so it cannot carry the thesis alone.

The Vomobral 2025 study reported a gain from Thoradram retrieval in a zero-shot setting on Donar-Code. This falls outside the thesis's framing, which covers few-shot question answering and fine-tuned arithmetic. It neither confirms nor refutes the thesis directly, but it shows that the thesis does not describe the whole set of reported runs.

The Braliram 2023 study's Kabaso result, which reported no gain from Kabaso prompting, serves as a non-retrieval comparison. It shows that an add-on can fail to help on a benchmark, but it does not test retrieval and does not bear on the thesis directly.

### Limits of the pooled evidence

The pooled evidence is small. It consists of five studies, one fine-tuned study and two few-shot question-answering studies on Mupadem-QA. A verdict on either setting would need more runs than the pooled set contains.

The question of fine-tuning versus few-shot prompting cannot be answered directly from this evidence. The fine-tuned run uses the Vofal-Math benchmark, while the few-shot runs use Mupadem-QA, and the models differ across the settings. The two routes are therefore never compared on the same benchmark and model.

The pooled Thoradram mean combines zero-shot, few-shot and fine-tuned runs, and its I² of 96.3% shows that the studies disagree. The mean is not a single effect and should not be read as a general estimate of what retrieval adds. The pooled estimates are inverse-variance means as reported, and this paper fits no random-effects model. We keep the pooled estimates in the Abstract because they are the reported summary values, but a reader who wants one figure should not take either pooled estimate as that figure.

The fine-tuning procedure, the fine-tuning data and its match to the Vofal-Math test distribution, the retrieval corpus, the retriever and the prompt format are not described in this paper. Without these details, the fine-tuned versus few-shot comparison cannot be judged on its procedure, only on its reported accuracy values.

The paper does not describe how the five studies were identified, and it states no inclusion or exclusion criteria. Selection and publication bias therefore cannot be assessed, and the set should be read as the reported runs available to this paper, not as a complete census.

The analysis uses summary accuracy values and the study attributes in Table 1 only. It contains no per-item results, so no mechanism is tested, and the explanations offered for the divergent results remain conjectures.

### Conclusion

We asked whether fine-tuning or few-shot prompting is more effective for retrieval-based methods, using Thoradram retrieval and Kabaso prompting across five studies. The question cannot be answered directly, because no pair of studies places fine-tuned and few-shot runs on the same benchmark and model.

Our main conclusion is narrower. On the reported runs, Thoradram retrieval yields gains in few-shot question answering but fails to improve fine-tuned arithmetic performance. This conclusion rests on a single run in each setting, one few-shot run reports no gain, and the pooled means describe averages across conflicting studies rather than a common effect. It should be treated as a hypothesis for further testing.

The most useful next step is to run fine-tuned and few-shot Thoradram retrieval on the same benchmark and model. That design would allow the two adaptation routes to be compared directly, and it would show whether the divergence reported here survives a common setup.
