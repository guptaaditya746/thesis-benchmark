# Decoding strategies in zero-shot code generation: Ragrer vs. Baseline

## Abstract

This position paper asks how effective Ragrer decoding is in zero-shot code generation tasks. We answer the question by pooling the reported evidence from five studies rather than by running a new experiment: the Netras 2020 study, the Femem 2023 study, the Laradrum 2022 study, the Putrus 2022 study and the Mopel 2025 study. Four studies test Ragrer decoding and two test Gofabran decoding, across the Donar-Code, Vofal-Math and Mupadem-QA benchmarks. Pooled over four studies with inverse-variance estimates, Ragrer decoding gives a mean gain of 7.7% (95% CI 6.8 to 8.6, I² 13.9%). This pool mixes zero-shot and few-shot settings and three benchmarks, so it summarises the Ragrer evidence as a whole and is not a zero-shot Donar-Code estimate. Pooled over two studies, Gofabran decoding gives 0.2% (95% CI -1.0 to 1.5, I² 0.0%), which we report as a separate contrast. The Netras 2020 study reported a gain from Ragrer decoding, from 75.2% to 84.5% accuracy. Each of the three zero-shot Donar-Code studies reports a gain whose 95% confidence interval excludes zero. On that basis we argue that Ragrer decoding provides a significant gain in zero-shot code generation on Donar-Code, where significant means that the interval excludes zero and not that a formal test was applied. We do not extend the claim beyond that scope.

## Introduction

Two zero-shot evaluations of Ragrer decoding on the Donar-Code benchmark agree in direction but not in size. The 2023 study that used Thipom-7B, the Femem 2023 study, and the 2020 study that used Nimel-13B, the Netras 2020 study, both report that Ragrer decoding improves zero-shot code generation over a baseline. Their reported gains are not the same size, and that difference is what motivates a closer reading of this benchmark. The disagreement is one of magnitude rather than direction, and magnitude is what determines how much a practitioner should expect from changing the decoding procedure. Each study rests on its own model, random seeds and test set, so the size of the effect has to be read study by study before any pooled statement is made.

The Netras 2020 study reported a gain from Ragrer decoding in zero-shot code generation on Donar-Code, measured against its baseline. The Femem 2023 study's gain is the smaller of the two, and the two reported intervals overlap substantially. The difference in size is therefore better read as uncertainty about a single effect than as a conflict between two findings. The gap between the two reports is a reason for a closer look at the zero-shot evidence on this benchmark, not a reason to rely on either single study. A third zero-shot study on the same benchmark is treated in the same way in the analysis below.

This paper draws on five studies that test two decoding methods on three benchmarks: Donar-Code, Vofal-Math and Mupadem-QA. Four of the studies evaluate Ragrer decoding and two evaluate Gofabran decoding. Four of the studies are zero-shot evaluations and one is a few-shot evaluation. Three of the five studies use Donar-Code, so the evidence is concentrated on the benchmark most directly tied to code generation. The evidence is not uniform in model, benchmark or evaluation setting, and we treat that scope as a limit on what can be claimed rather than as a reason to widen the claim.

This paper asks how effective Ragrer decoding is in zero-shot code generation tasks. We answer the question by pooling the existing evidence rather than by running a new experiment. Pooling is useful here because each zero-shot Donar-Code study reports a difference and an interval on its own test set, and a combined view shows how those differences sit relative to their uncertainty. The strength of any answer depends on the studies it draws on, so each study remains visible in the tables and the text rather than being absorbed into a single number.

The pooled Ragrer estimate favours the method, and the pooled Gofabran estimate sits close to zero. We report both, but they describe different methods, so the Gofabran estimate is a contrast and not a check on the Ragrer result. The pool for Ragrer decoding is not restricted to zero-shot Donar-Code evidence, because it includes one few-shot study on a different benchmark. We keep that study in the pooled estimate as reported, present the per-study values so that the zero-shot studies can be read separately, and limit the claim to zero-shot code generation on Donar-Code.

This paper makes two contributions. First, it gives an answer to the question of how effective Ragrer decoding is in zero-shot code generation tasks, read across the studies rather than from any single one, together with a statement of where that answer does and does not apply. Second, it states the position that Ragrer decoding provides a significant gain in zero-shot code generation on Donar-Code, a result that has been consistently replicated across the zero-shot studies on that benchmark. The position is argued from interval evidence and from the boundaries of its scope. It is not argued from a mechanism, which this paper does not examine.

## Related Work

### 2.1 Zero-shot trials of Ragrer decoding on Donar-Code

The closest prior work consists of single-benchmark zero-shot trials of Ragrer decoding on the Donar-Code benchmark. Three such trials compare the method against a baseline on their own test sets and under their own random-seed schedules. They are the Netras 2020 study, with Nimel-13B, and the Femem 2023 and Laradrum 2022 studies, both with Thipom-7B. Each trial is a self-contained report, so its gain can be read on its own terms. The trials do not share one set of seeds, test sets or models, and the sizes of the gains they report differ. Combining them without a pooled view would either average away that difference or hide it. We therefore place the three trials side by side, use their reported differences and interval estimates, and keep the size differences visible. Treating them as separate estimates also means that we do not count their agreement as a replication of one experiment.

### 2.2 Trials of Gofabran decoding as an alternative

The Femem 2023 study reported no gain from Gofabran decoding over its baseline on Donar-Code. A second trial of the same kind, the Putrus 2022 study on the Vofal-Math benchmark with Thipom-7B, likewise found no clear difference from the baseline score for this method. Evidence for this alternative decoding method is thin and rests on these two studies, so a null result for one method cannot be read as a result for decoding in general. We use this cluster for a narrow purpose. It shows what an alternative decoding method looks like when it is evaluated against a baseline under zero-shot conditions. It does not calibrate the Ragrer gain. A null for a different method, on a different benchmark, carries no information about how reliable a gain for Ragrer decoding is, and we do not use it to judge that reliability.

### 2.3 Few-shot evaluation of Ragrer decoding on a non-code benchmark

The third cluster is a few-shot evaluation of Ragrer decoding on the Mupadem-QA benchmark with Thipom-7B, carried out in the Mopel 2025 study. That study reported a gain from the method. Its setting and benchmark differ from the zero-shot code tasks that motivate this paper, so its gain cannot be assumed to transfer to code generation. The study is useful mainly as a boundary case. We keep it in the pooled Ragrer estimate as reported, flag that the pool is not restricted to zero-shot Donar-Code evidence, and report the zero-shot studies separately so that the claim can be judged on the evidence that matches its scope.

## Experimental Setup

### Datasets

Three of the five studies evaluate on the Donar-Code benchmark: the Netras 2020 study, the Femem 2023 study and the Laradrum 2022 study. The Putrus 2022 study uses the Vofal-Math benchmark, and the Mopel 2025 study uses the Mupadem-QA benchmark. We use the benchmark names as the studies give them. The benchmarks are identified by name only in this paper. We do not describe the content of the tasks inside them beyond the number of tasks and the test set size that each study reports, which appear in Table 2.

The Mopel 2025 study reported a gain from Ragrer decoding on Mupadem-QA in a few-shot setting, which places it outside the zero-shot Donar-Code scope of the main claim.

### Baselines

In each study, the baseline is the accuracy that the study reports without the decoding method. Every accuracy difference used in this paper is the difference between the accuracy with the method and this baseline, as the study reports it. Because the baseline is taken from each comparison, two comparisons within one study can have different baselines, as happens in the Femem 2023 study. Each comparison is therefore read against its own baseline.

Two decoding methods are considered, and both belong to the decoding family. Ragrer decoding was tested in four studies: the Netras 2020, Femem 2023, Laradrum 2022 and Mopel 2025 studies. Gofabran decoding was tested in two studies: the Femem 2023 and Putrus 2022 studies. No other baseline, tuning procedure or comparison is added to these studies in this paper.

### Evaluation Metrics

The metric is accuracy in percent. For each study and method, we report the baseline accuracy, the accuracy with the method, the difference between the two, and the 95% confidence interval of that difference. Heterogeneity is reported as I². Pooled values are inverse-variance estimates that the evidence already provides. This paper copies them and does not recompute them. Each interval is used as the study reports it, and this paper does not reconstruct how the intervals were built. The intervals describe the uncertainty in each reported difference, and they are the basis of the zero-shot claim in the Conclusions.

Inverse-variance pooling gives more weight to estimates with narrower intervals. It also assumes that the pooled studies estimate a common quantity. That assumption is strained when models, benchmarks and settings differ, so we read the pooled figures as summaries of the evidence and not as the basis of the zero-shot claim.

The Femem 2023 study reported a gain from Ragrer decoding on Donar-Code under zero-shot evaluation.

The Laradrum 2022 study reported a gain from Ragrer decoding on Donar-Code under zero-shot evaluation.

Table 1 lists the context window and the number of random seeds of each study, and Table 2 lists the number of tasks and the test set size. Each study occupies one row in both tables. The context window is reported as part of each study's setup, and it is not varied in any analysis in this paper.

Table 1: The studies at a glance, with context window and random seeds per study

| Study | Context window (tokens) | Random seeds (n) |
|---|---|---|
| Netras 2020 study | 8192 | 5 |
| Femem 2023 study | 16384 | 5 |
| Putrus 2022 study | 4096 | 5 |
| Laradrum 2022 study | 16384 | 3 |
| Mopel 2025 study | 4096 | 3 |

Table 2: Setup of each study, with number of tasks and test set size

| Study | Number of tasks (tasks) | Test set size (n) |
|---|---|---|
| Netras 2020 study | 2 | 3550 |
| Femem 2023 study | 6 | 750 |
| Putrus 2022 study | 3 | 5050 |
| Laradrum 2022 study | 5 | 5200 |
| Mopel 2025 study | 2 | 7000 |

Tables 1 and 2 show that the studies differ in seed counts, context windows, task counts and test set sizes. Those differences are the reason the zero-shot claim is stated per study and not only as a pooled value.

### Setting

Four of the five studies are zero-shot evaluations: the Netras 2020, Femem 2023, Laradrum 2022 and Putrus 2022 studies. The Mopel 2025 study is a few-shot evaluation. Nimel-13B is the model in the Netras 2020 study. Thipom-7B is the model in the Femem 2023, Laradrum 2022, Putrus 2022 and Mopel 2025 studies.

This paper runs no new experiment. It pools only the evidence that these studies report, and the seed counts and context windows of each study are those given in Table 1. Because the models, context windows, seed counts and test sets differ, the studies do not form a single controlled series. The zero-shot claim therefore rests on agreement in direction across three studies and on intervals that exclude zero, not on a shared protocol.

## Results

### Ragrer decoding

Pooled over four studies with inverse-variance estimates, the mean gain for Ragrer decoding is 7.7% (95% CI 6.8 to 8.6), with heterogeneity I² of 13.9%. The pool contains three zero-shot Donar-Code studies and one few-shot Mupadem-QA study, so it summarises the Ragrer evidence as a whole rather than the zero-shot claim. Per-study gains for Ragrer decoding lie between 6.3% and 9.3%, and all four confidence intervals exclude zero, as Table 3 shows.

With four estimates, an I² of 13.9% is itself an imprecise guide to the spread among the studies, and a low value does not show that the studies agree on size. The per-study differences in Table 3 are the more direct evidence of how much the gains vary. The per-study baseline accuracies, method accuracies and intervals for each Ragrer study are given in Table 3 in the Case Studies section.

The pooled estimate includes the few-shot Mopel 2025 study, so it is not a zero-shot Donar-Code estimate. This paper does not report a pooled estimate restricted to the three zero-shot Donar-Code studies. The zero-shot claim in the Conclusions is therefore made from the per-study values, and each of the three intervals can be checked directly in Table 3.

### Gofabran decoding

Pooled over two studies with inverse-variance estimates, the mean gain for Gofabran decoding is 0.2% (95% CI -1.0 to 1.5), with heterogeneity I² of 0.0%. The pooled confidence interval includes zero, so the pooled Gofabran effect is not distinguishable from no effect in these two studies.

The Femem 2023 study found no gain from Gofabran decoding over its baseline, and its per-study interval in Table 3 also includes zero. Within that study the Gofabran comparison has its own baseline, which differs from the baseline of the Ragrer comparison. The two comparisons are read separately against their own baselines and are not placed on one scale. The Putrus 2022 study's per-study values are also given in Table 3.

## Case Studies

Table 3 reports, for each study and method, the baseline accuracy, the accuracy with the method, the accuracy difference and the bounds of its 95% confidence interval. The two pooled rows at the foot give the inverse-variance estimates.

Table 3: Reported accuracy by study and method, with per-study differences, 95% confidence intervals, and pooled inverse-variance estimates

| Study and method | Baseline accuracy (%) | Accuracy with method (%) | Accuracy difference (%) | 95% CI lower bound (%) | 95% CI upper bound (%) | Heterogeneity I² (%) |
|---|---|---|---|---|---|---|
| Netras 2020 study, Ragrer decoding | 75.2 | 84.5 | 9.3 | 7.0 | 11.6 | not reported |
| Femem 2023 study, Ragrer decoding | 55.9 | 62.2 | 6.3 | 2.7 | 10.0 | not reported |
| Femem 2023 study, Gofabran decoding | 77.4 | 78.0 | 0.6 | -3.0 | 4.2 | not reported |
| Putrus 2022 study, Gofabran decoding | 39.0 | 39.2 | 0.2 | -1.1 | 1.6 | not reported |
| Laradrum 2022 study, Ragrer decoding | 74.1 | 81.0 | 6.9 | 5.3 | 8.5 | not reported |
| Mopel 2025 study, Ragrer decoding | 72.4 | 80.3 | 7.9 | 6.7 | 9.2 | not reported |
| Pooled Ragrer decoding, 4 studies (inverse-variance) | not reported | not reported | 7.7 | 6.8 | 8.6 | 13.9 |
| Pooled Gofabran decoding, 2 studies (inverse-variance) | not reported | not reported | 0.2 | -1.0 | 1.5 | 0.0 |

The Putrus 2022 study reported no gain from Gofabran decoding on Vofal-Math, with accuracy moving from 39.0% to 39.2%. This result contrasts with the Ragrer gains. The same decoding family, evaluated in a zero-shot setting, produced an accuracy difference whose interval sits around zero rather than above it.

The Putrus 2022 study is a zero-shot Vofal-Math trial and does not test Donar-Code. It therefore bounds the comparison rather than replicating the Donar-Code result. Its role here is to show that a decoding method in this family can leave accuracy essentially unchanged under zero-shot conditions on a different benchmark. That is a reason to keep the Ragrer claim tied to its benchmark. It is not a finding about why the Ragrer gains occur.

Reading an interval that excludes zero as evidence of a gain says that the reported difference is distinguishable from zero at the level the study uses. It does not say how large a practical benefit is. The case studies in Table 3 cannot establish the conditions under which a decoding gain holds, and the evidence reviewed here does not identify those conditions beyond the zero-shot Donar-Code setting. This is the main boundary of the position.

This paper also does not estimate the decoding overhead of Ragrer decoding or its latency relative to the baseline. An accuracy gain of this size is therefore a statement about accuracy alone. Any judgment of practical worth needs cost figures that this paper does not provide.

## Conclusions and Future Work

Ragrer decoding provides a significant gain in zero-shot code generation on Donar-Code, and this is the position of the paper. Three studies support it: the Netras 2020, Femem 2023 and Laradrum 2022 studies, each with a 95% confidence interval above zero. The scope of the claim is these three zero-shot Donar-Code studies and nothing wider.

"Significant" is used here in a narrow sense. It means that each interval excludes zero. No formal test is applied in this paper, and it does not assess publication bias or study quality. The position should therefore be read as a judgment from interval evidence and not as the output of a hypothesis test.

The phrase "consistently replicated" is also used in a narrow sense. The three zero-shot Donar-Code studies each report a gain in the same direction. Each study has its own test set and random-seed schedule, and they differ in model, so their agreement is not a re-run of one study's setup. The consistency lies in the direction of the gains and in the intervals excluding zero, while the sizes of the gains differ.

The pooled evidence has limits that bound the claim. Seed counts range from three to five across studies, test set sizes differ widely, and the pooled Ragrer estimate includes one few-shot study on Mupadem-QA, a different benchmark. The pooled Gofabran estimate rests on two studies on different benchmarks, so it is a contrast rather than a general account of decoding.

Future work could pool only the zero-shot Donar-Code studies once their pooled values are available, and could add zero-shot evaluations of Ragrer decoding on further models. Future studies could also report decoding overhead alongside accuracy, so that the practical weight of a gain can be judged directly. None of these steps is taken in this paper, and the position stated above rests on the evidence reviewed here.
