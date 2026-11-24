# Retrieval and decoding methods in few-shot code generation: a synthesis of five reported studies

## Abstract

We examine the impact of retrieval methods on code generation tasks in few-shot settings by reading five reported studies side by side. We run no new experiment. Two methods are in scope: Thoradram retrieval, a retrieval method, and Ragrer decoding, a decoding method. Four studies report Thoradram retrieval: the Totin 2025 study (zero-shot, Nodrana-70B), the Mopel 2025 study (few-shot, Thipom-7B), the Grugofel 2025 study (few-shot, Thipom-7B) and the Higos 2026 study (zero-shot, Nimel-13B). Two studies report Ragrer decoding: the Laradrum 2022 study (zero-shot, Thipom-7B) and the Mopel 2025 study. Together they cover three models and three benchmarks. We report inverse-variance pooled accuracy effects and their heterogeneity values. For Thoradram retrieval the pooled estimate is 0.3% (95% CI -0.4 to 0.9, four studies, I² 0.0%). For Ragrer decoding it is 7.5% (95% CI 6.5 to 8.5, two studies, I² 0.0%). None of the four Thoradram reports finds a gain from the method, and the Higos 2026 study, in its zero-shot setting, reports no gain from Thoradram retrieval. On this evidence, Thoradram retrieval fails to provide consistent gains in few-shot code generation, with mixed results across model sizes. Because only two few-shot reports exist, both on Thipom-7B, the conclusion concerns these five reports, these models and these benchmarks.

## I Introduction

A team that needs a code model to write working code from only a few examples faces a practical decision. It can add a retrieval step that places related material into the prompt, or it can leave the prompt unchanged and alter how the model selects output tokens during decoding. The two routes touch different parts of the pipeline, so they differ in what a team must build, test and maintain. For a few-shot code task, which route is worth the effort is a decision with real consequences, not a detail of tuning.

The evidence that could guide this choice is spread across separate reports. Reports of retrieval-based prompting and of decoding-side changes appear with their own models, benchmarks and settings, and some use zero-shot prompting while others use few-shot prompting. Read one at a time, each report gives an outcome for one configuration. Read together, they do not share a common estimate. Because each combines its own model, benchmark and setting, it is hard to tell whether differences between them come from the method or from the setup.

We therefore read the reported studies side by side instead of running a new experiment. Five studies are in scope, covering three models, three benchmarks and both zero-shot and few-shot settings. Four report on Thoradram retrieval, a retrieval method, and two report on Ragrer decoding, a decoding method. One study, the Mopel 2025 study, reports both. For each method we give the inverse-variance pooled value and its heterogeneity value. We keep the model, benchmark, setting and run design of every study visible, so that a reader can judge comparability before reading any pooled value.

The central pattern concerns Thoradram retrieval. None of the four studies that report it finds a gain from the method over its baseline on the benchmark it used. The pooled estimate is small and its interval includes zero. A small pooled value does not by itself show that the method has no effect in every setting, and the sections below explain how we read it. Ragrer decoding serves as a point of contrast. Its two studies are pooled separately, and the comparison with Thoradram retrieval is kept descriptive, because only one study, the Mopel 2025 study, reports both methods on the same model and benchmark.

The scope of this evidence is narrow. The few-shot part of the Thoradram evidence rests on two studies, both on Thipom-7B, and the pooled Thoradram estimate also includes two zero-shot studies on other models. Of the three benchmarks, only the Donar-Code benchmark has a name that suggests code. The names of the Mupadem-QA and Vofal-Math benchmarks do not show what kind of task they test, and we do not treat either as a code benchmark on the strength of its name. The conclusions therefore concern these five reports, three models and three benchmarks. They do not establish general effects of retrieval on code generation.

This paper offers a side-by-side reading of the reported evidence on one question: the impact of retrieval methods on code generation tasks in few-shot settings. It keeps that reading within the scope set out above and does not extend it beyond the reported studies. The sections that follow describe each method by its family, set out the design of each study, report the accuracy effects with their intervals, and state the conclusion together with its limits.

## The case of Thoradram retrieval

This section describes Thoradram retrieval and the four studies that report it. The method belongs to the retrieval family, whose members add material to the prompt of a code model before the model writes code. We use the family label and do not add procedural detail. This paper does not describe the retrieval corpus, the retrieval procedure or the way few-shot prompts are built. Readers who need those details should consult the original reports. Runs per setting, test set sizes and maximum contexts are set out in Table 1 and Table 2.

### Retrieval-based augmentation of code prompts

Retrieval-based augmentation adds retrieved material to the prompt before the model writes code, so that relevant material is available at the moment the model writes. Each report in this family is run on its own model, benchmark and setting, and each is read on its own terms. Reports that differ in outcome and size therefore do not share a common estimate. A reader also cannot judge how precise one result is relative to another without its interval. Thoradram retrieval belongs to this family. We take the four reported studies of it, state the design of each, and pool their reported values by inverse-variance weighting, with the heterogeneity value reported alongside.

### Decoding-side changes for code generation

A second family changes how the model selects output tokens during generation and leaves the prompt as it is. Ragrer decoding belongs to this family. In the set we read, both of its studies use Thipom-7B, so any pooled value rests on one model. It cannot be carried over to other models on the strength of these reports alone. We include Ragrer decoding as a contrast to retrieval rather than as a general account of decoding, and we make no claim about decoding beyond the two studies.

### Settings reported separately

A third thread concerns the setting. Several of the reports run a method under zero-shot or few-shot prompting and report each setting with its own benchmark. When models, benchmarks and settings differ between reports, a reader cannot tell whether a difference in results comes from the method or from the setup. The concern is sharpest in few-shot settings. Results there may depend on which examples are used, and a study with few runs per setting gives a value that rests on a small number of repeated measurements. For this reason we state the model, benchmark and setting of every study in the text, and we give its runs per setting, test set size and maximum context in Table 1 and Table 2, so that comparability can be judged before any pooled value is read.

### Thoradram retrieval across the four reports

Thoradram retrieval is a method of the retrieval family, and four studies report it. The Totin 2025 study reports it for Nodrana-70B on the Donar-Code benchmark in a zero-shot setting. The Mopel 2025 study reports it for Thipom-7B on the Mupadem-QA benchmark in a few-shot setting. The Grugofel 2025 study reports it for Thipom-7B on the Donar-Code benchmark in a few-shot setting. The Higos 2026 study reports it for Nimel-13B on the Vofal-Math benchmark in a zero-shot setting. Each report is a different combination of model, benchmark and setting, and the pooled value given later combines all four. Only two of the four are few-shot, and both are on Thipom-7B.

Runs per setting are the first thing we check when comparing reports, because a value from a setting with few runs rests on fewer repeated measurements. Table 1 shows the counts as each study reports them. The Totin 2025 study and the Grugofel 2025 study report five runs per setting, and the Mopel 2025 study, the Higos 2026 study and the Laradrum 2022 study report three.

Table 1: Number of runs per setting reported by each study

| Study | Runs per setting (n) |
|---|---|
| Totin 2025 study | 5 |
| Laradrum 2022 study | 3 |
| Mopel 2025 study | 3 |
| Grugofel 2025 study | 5 |
| Higos 2026 study | 3 |

The Laradrum 2022 study appears in Table 1 because it reports Ragrer decoding, and that method is described in the next section. This synthesis does not separate item-level sampling from run-to-run variation, and it does not re-derive the interval construction of any study. The run counts are carried forward so that the reader can see which estimates rest on three runs per setting and which on five.

## Ragrer decoding in the studies

### Ragrer decoding as a method family

Ragrer decoding is a method of the decoding family. It changes how the model selects its output tokens during generation, and it is reported in two studies. The Laradrum 2022 study reports it for Thipom-7B on the Donar-Code benchmark in a zero-shot setting. The Mopel 2025 study reports it for Thipom-7B on the Mupadem-QA benchmark in a few-shot setting. Both studies use the same model, so the pooled value does not show how the method behaves on models of other sizes. The value rests on a single model.

The findings of these two studies are stated where they belong in the paper: the Laradrum 2022 study in the section on study setups and reported effects, and the Mopel 2025 study in the conclusion.

### The Mopel 2025 study and Thoradram retrieval

The Mopel 2025 study runs in a few-shot setting on Thipom-7B with the Mupadem-QA benchmark and reports both methods. It reports no gain from Thoradram retrieval over its baseline, meaning that the method shows no clear difference from the baseline score on that benchmark. It is one of the two few-shot reports of Thoradram retrieval, and it is the only study that appears in both method sets.

Because the same study reports both methods on the same model and benchmark, it is the one place where a within-study comparison is available. Its Thoradram difference is 0.5% (95% CI -0.8 to 1.7), and its Ragrer difference is 7.9% (95% CI 6.7 to 9.2). The two intervals do not overlap. This comparison comes from one study, on one model and one benchmark. It supports a statement about these two methods in this single setting, and it does not support a general ranking of the two families. We therefore keep the Ragrer result for the conclusion, where it is stated first, and draw no broader contrast here.

## Where the studies part

### Study setups

Table 2 gives the test set size and the maximum context that each study reports alongside its results. We do not add setup detail beyond what the studies report.

Table 2: Test set size and maximum context reported by each study

| Study | Test set size (n) | Maximum context (tokens) |
|---|---|---|
| Totin 2025 study | 5150 | 8192 |
| Laradrum 2022 study | 5200 | 16384 |
| Mopel 2025 study | 7000 | 4096 |
| Grugofel 2025 study | 8800 | 16384 |
| Higos 2026 study | 2100 | 2048 |

The five studies differ in how much material the model can read and in how many items it is tested on. The Mopel 2025 study reports a maximum context of 4096 tokens and the Higos 2026 study reports 2048 tokens. The Laradrum 2022 study and the Grugofel 2025 study each report 16384 tokens. These differences matter for a retrieval method in particular, because retrieved material must fit inside the window the model can read. A study with a shorter window leaves less room for retrieved material. This paper does not measure that effect. It records each window so that a reader can check whether two setups are comparable before comparing their results. For that reason, a reader should not compare the reported effects as if the setups were identical.

### Reported accuracy effects and pooled values

Table 3 gives, for each study and method, the baseline accuracy, the accuracy with the method and the accuracy difference, with 95% confidence interval bounds where they are reported. The pooled rows give the inverse-variance estimate and the heterogeneity value for each method. Blank cells mean that no interval is reported for that row.

Table 3: Accuracy for each study and method, with the pooled estimates and their 95% confidence interval bounds. Blank cells mean no interval is reported for that row.

| Study and method (or pooled set) | Measure | Value (%) | 95% CI lower bound (%) | 95% CI upper bound (%) |
|---|---|---|---|---|
| Totin 2025 study, Thoradram retrieval | Baseline accuracy | 38.4 | | |
| Totin 2025 study, Thoradram retrieval | Accuracy with the method | 38.4 | | |
| Totin 2025 study, Thoradram retrieval | Accuracy difference | 0.0 | -1.6 | 1.6 |
| Laradrum 2022 study, Ragrer decoding | Baseline accuracy | 74.1 | | |
| Laradrum 2022 study, Ragrer decoding | Accuracy with the method | 81.0 | | |
| Laradrum 2022 study, Ragrer decoding | Accuracy difference | 6.9 | 5.3 | 8.5 |
| Mopel 2025 study, Thoradram retrieval | Baseline accuracy | 71.4 | | |
| Mopel 2025 study, Thoradram retrieval | Accuracy with the method | 71.9 | | |
| Mopel 2025 study, Thoradram retrieval | Accuracy difference | 0.5 | -0.8 | 1.7 |
| Mopel 2025 study, Ragrer decoding | Baseline accuracy | 72.4 | | |
| Mopel 2025 study, Ragrer decoding | Accuracy with the method | 80.3 | | |
| Mopel 2025 study, Ragrer decoding | Accuracy difference | 7.9 | 6.7 | 9.2 |
| Grugofel 2025 study, Thoradram retrieval | Baseline accuracy | 41.3 | | |
| Grugofel 2025 study, Thoradram retrieval | Accuracy with the method | 41.6 | | |
| Grugofel 2025 study, Thoradram retrieval | Accuracy difference | 0.3 | -0.6 | 1.2 |
| Higos 2026 study, Thoradram retrieval | Baseline accuracy | 37.5 | | |
| Higos 2026 study, Thoradram retrieval | Accuracy with the method | 37.6 | | |
| Higos 2026 study, Thoradram retrieval | Accuracy difference | 0.1 | -2.8 | 2.9 |
| Thoradram retrieval, pooled (four studies) | Mean gain (inverse-variance estimate) | 0.3 | -0.4 | 0.9 |
| Thoradram retrieval, pooled (four studies) | Heterogeneity (I²) | 0.0 | | |
| Ragrer decoding, pooled (two studies) | Mean gain (inverse-variance estimate) | 7.5 | 6.5 | 8.5 |
| Ragrer decoding, pooled (two studies) | Heterogeneity (I²) | 0.0 | | |

The Totin 2025 study reports no gain from Thoradram retrieval in its zero-shot setting on Nodrana-70B with the Donar-Code benchmark. Its baseline accuracy is 38.4% and its accuracy with the method is also 38.4%, a difference of 0.0% (95% CI -1.6 to 1.6). This null result stands in contrast to the Ragrer decoding gain reported in the next paragraph, which is the main contrast in this set.

The Laradrum 2022 study reports a gain from Ragrer decoding in a zero-shot setting on Thipom-7B with the Donar-Code benchmark. Accuracy rises from a baseline of 74.1% to 81.0% with the method, a difference of 6.9% (95% CI 5.3 to 8.5).

Among the Thoradram reports, the Higos 2026 study, which runs in a zero-shot setting on Nimel-13B with the Vofal-Math benchmark, reports no gain from Thoradram retrieval, with accuracy moving from 37.5% to 37.6% (difference 0.1%, 95% CI -2.8 to 2.9). The name of its benchmark does not show whether the task is code. This result therefore describes what the study shows on the benchmark it used, and it does not assume a code task.

The inverse-variance pooled estimate for Thoradram retrieval is 0.3% (95% CI -0.4 to 0.9, four studies), with heterogeneity I² 0.0%. Its interval includes zero. The pooled estimate for Ragrer decoding is 7.5% (95% CI 6.5 to 8.5, two studies), with heterogeneity I² 0.0%, and its interval does not include zero. We use these pooled values as given and do not re-estimate them under other assumptions.

### Reading the pooled values

A pooled value is a weighted summary of the reported effects. An inverse-variance pool of this kind treats the studies as if they estimate one common effect. The four Thoradram reports differ in model, benchmark and setting, so that assumption is hard to defend. The pooled value should therefore be read as a summary of these reports, and not as the effect of Thoradram retrieval in any particular setting. The Thoradram estimate combines zero-shot and few-shot reports and three model sizes as named in the reports. It is not a few-shot-only estimate, and it has no single target population.

The heterogeneity value of 0.0% is reported for completeness. With only four studies, a heterogeneity statistic has little power to detect differences between them. A value of 0.0% therefore does not show that the four settings share a common effect.

The Thoradram interval also supports a bounded reading rather than a reading of absence. Its lower limit is -0.4% and its upper limit is 0.9%. Within these reports, the upper limit is the largest common benefit that the interval admits. The statement that Thoradram retrieval gives no consistent benefit should therefore be read as a bounded statement: for the models and benchmarks examined, any common benefit is small and sits in a narrow range around zero.

The Ragrer interval does not include zero, but it rests on two reports from one model, Thipom-7B. Its pooled value cannot be carried over to other models on the strength of these reports.

## V Conclusion

The Mopel 2025 study reports a gain from Ragrer decoding in a few-shot setting on Thipom-7B with the Mupadem-QA benchmark. Accuracy rises from a baseline of 72.4% to 80.3% with the method, a difference of 7.9% (95% CI 6.7 to 9.2).

This result stands in contrast to the Grugofel 2025 study, which runs the same model, Thipom-7B, in the same few-shot setting, but on the Donar-Code benchmark. That study reports no gain from Thoradram retrieval. Its baseline accuracy is 41.3%, its accuracy with the method is 41.6%, and the difference is 0.3% (95% CI -0.6 to 1.2). The two studies test different methods on different benchmarks, so this contrast is descriptive. It does not show that one family outperforms the other.

Taken together, the reported evidence supports the following conclusion: Thoradram retrieval fails to provide consistent gains in few-shot code generation, with mixed results across model sizes. Each part of this sentence needs its limits. The claim of no consistent gain rests on four reports, none of which finds a gain, and on two few-shot reports. Only one of those two, the Grugofel 2025 study, uses the Donar-Code benchmark. The few-shot evidence comes from one 7B model, so it cannot show variation across model sizes by itself. The reference to mixed results across model sizes therefore describes all four Thoradram reports together, which span three model sizes across zero-shot and few-shot settings. Across these reports the direction of the reported effects does not change. The mixture lies in the settings and model sizes, not in the sign of the effect.

These conclusions rest on reported results only, and we run no new experiment. The few-shot part of the Thoradram evidence rests on two studies, the Mopel 2025 study and the Grugofel 2025 study, both on Thipom-7B. The pooled Thoradram value also includes two zero-shot reports, on Nodrana-70B and Nimel-13B. The Ragrer pooled value rests on two reports from one model, Thipom-7B, so it cannot be carried over to other models on the strength of these reports.

This synthesis also has design limits. It does not include a search protocol, inclusion criteria or a risk-of-bias assessment, and it makes no publication-bias assessment. The five studies are the reports read here. The pattern of null Thoradram results could be shaped by which reports were read, and the conclusions should be weighed with that in mind.

Settling the question would require more few-shot reports that run Thoradram retrieval across the model sizes named here, on benchmarks whose tasks are clearly code. Until such reports exist, the evidence supports the narrow reading set out above: no reported few-shot gain from Thoradram retrieval on the models and benchmarks examined.
