# Dataset evaluation: how to judge whether a dataset is trustworthy and what conclusions it can support

Answers questions such as “Can this dataset be used? Which quality dimensions have evidence behind them? Are benchmark scores trustworthy? What should an audit of a dataset check?” Read it when the user asks about data quality, annotation quality, representativeness, benchmark validity, evaluation contamination, data documentation, or data audit checklists. For the construction workflow see `dataset-construction.md`; for AI benchmarks and corpora see `ai-data-and-benchmarks.md`; for the causes of bias see `data-limitations-and-bias.md`.

## Core claims

1. **Quality means “fitness for use,” not “accuracy”: when evaluating a dataset, settle the use first, then the dimensions.** Wang & Strong (1996), taking the data consumer's perspective, group quality into intrinsic, contextual, representational, and accessibility categories; beyond accuracy they include completeness, consistency, timeliness, interpretability, and accessibility. The same data can be high quality for one task and unfit for another use. Batini et al. (2009), in their review, treat data quality assessment and improvement as a combination of dimensions, metrics, processes, and governance, not a single cleaning pass. Evidence strength: a consensus framework in the information systems and database fields; the weight of each dimension varies by task, so it is not an automatic scoring sheet. Implication: the first sentence of an evaluation is not “Is the data accurate?” but “What is it being used for, and for whom is it good enough?”

2. **Intrinsic and extrinsic evaluation should be done separately: what the data themselves look like, and how they perform on a task, are two kinds of evidence.** Intrinsic evaluation looks at completeness, consistency, annotation quality, provenance, and documentation; extrinsic evaluation looks at the performance of downstream models or analyses. Neither a finished product that “looks clean” nor a benchmark score alone is enough. Empirically the two can come apart: correcting label errors in test sets changes model rankings and accuracy (Northcutt et al., 2021); a model trained on one dataset drops markedly in performance when transferred to another dataset (Torralba & Efros, 2011). Evidence strength: empirical (classification and vision benchmarks); “both kinds of evidence are needed” is a methodological consensus. Practice: use sampling checks and documentation intrinsically, and cross-dataset, cross-region, and subgroup validation extrinsically.

3. **Representativeness is the first hard criterion in evaluation: the sample covers whom, and the conclusions reach only that far.** Torralba & Efros (2011) use cross-dataset bias experiments to show that capture and sampling bias travels into models along with the dataset name; Shankar et al. (2017) audit image classification datasets and find that countries in the “Global South” are severely undersampled, with model accuracy dropping in those regions; social media data do not represent the population either (Olteanu et al., 2019), and mobile phone data carry sampling bias from a single operator and from user groups (Blondel et al., 2015). Evidence strength: empirical work on vision datasets and platform data; the mechanism (uneven coverage → some groups systematically worse off) is consensus, but the conclusions cannot be extrapolated directly to other modalities. Practice: require results reported by region, group, and scenario strata rather than a single overall average.

4. **Annotation errors and human label variation change conclusions; they are not small noise that can be ignored.** Northcutt et al. (2021) use confident learning to estimate that commonly used test sets contain a substantial share of label errors, and correcting them visibly changes the ranking and accuracy of many models; Plank (2022) points out that the same text can have several reasonable annotations, and a single gold standard plus agreement metrics flatten that variation; Snow et al. (2008) show that majority voting by non-expert crowds can approach experts on several tasks, but depends on redundancy and quality control. The kappa of Cohen (1960) and the alpha of Hayes & Krippendorff (2007) subtract chance agreement, but they measure agreement only and do not show that annotations are correct or valid. Evidence strength: that label errors change rankings is empirical (classification benchmarks); how to handle variation is still a methodological debate. Practice: check who the annotators were, how many there were, how they were trained, what the disagreement and arbitration rules were, and whether there was an “other acceptable answer” option.

5. **A benchmark is a measuring instrument: ask about construct validity first, then look at the score.** Cronbach & Meehl (1955) propose that construct validity is judged by whether the measure fits in a “nomological network” with theoretical constructs and predictions; high reliability does not imply validity. Jacobs & Wallach (2021) point out that fairness metrics operationalize constructs, that choosing a metric is itself a value judgment, and that construct, convergent, and content validity should be examined. A benchmark's coverage is the construct it measures: MMLU covers multiple-choice questions across 57 subjects (Hendrycks et al., 2020); GLUE is 9 tasks plus a diagnostic set (Wang et al., 2018); a high score only means the model was right on those questions and does not indicate ability outside the construct. Evidence strength: measurement-theory consensus plus conceptual and methodological papers; the validity of a specific benchmark must be established individually, and there is no general test. Practice: before reporting a score, write down “what real-world performance does this high score imply, and what is not covered.”

6. **The evaluation crisis erodes benchmarks from three directions: saturation, contamination, and adaptation to the test set.** Saturation: GLUE later saturated and was updated in version (Wang et al., 2018). Contamination: training corpora may already contain benchmark samples; Sainz et al. (2023) argue for a reproducible contamination-detection pipeline for each benchmark and for reporting contamination levels. Adaptation: static benchmarks get repeatedly gamed and overfitted; Kiela et al. (2021) build Dynabench around human-in-the-loop dynamic collection and model adversarial comparison, making evaluation a continuous process. Evidence strength: saturation is a historical observation; contamination detection depends on the availability of the benchmark and the training corpus, and the methods are still preliminary; dynamic benchmarks depend on sustained human effort. Practice: when reading a leaderboard, also check the benchmark version, whether contamination detection is reported, and whether the test set was used for tuning.

7. **Data documentation is the entry point for evaluation: a dataset without documentation should not be trusted by default, but documentation is self-report and must be spot-checked.** Datasheets for Datasets require recording motivation, composition, collection, cleaning and annotation, uses, and distribution (Gebru et al., 2021); Data Statements for NLP record language variety and speaker and annotator characteristics (Bender & Friedman, 2018); Data Cards turn provenance, representativeness, fairness, and use boundaries into a structured template (Pushkarna et al., 2022); Croissant uses a machine-readable metadata format to describe structure, splits, licenses, and sources (Akhtar et al., 2024); the FAIR principles require data to be findable, accessible, interoperable, and reusable (Wilkinson et al., 2016). Data do not have meaning apart from the infrastructure and user community through which they are collected, annotated, packaged, and circulated (Leonelli, 2016). Evidence strength: normative proposals and principle frameworks; they do not guarantee that what is filled in is truthful or complete; FAIR is not a certification. Practice: treat the documentation as an interview guide, then spot-check 20–50 records [Experience].

8. **An audit has to look at the processing chain: splits, leakage, versions, and licenses are often invisible in the finished product.** Kaufman et al. (2012) formalize leakage as information that is unavailable at prediction time entering training or evaluation, which makes offline evaluation severely optimistic; Kapoor & Narayanan (2023) systematically review machine-learning-based science papers and find many cases of leakage from improper preprocessing, feature selection, or splitting, and provide a checklist; Sambasivan et al. (2021) document how gaps in upstream data collection and annotation compound downstream. Versions and stability need checking too: COCO's annotations and splits get updated (Lin et al., 2014); LAION-5B stores only URLs and not the original images, so links go dead (Schuhmann et al., 2022); value judgments over a dataset's whole lifecycle enter the model (Paullada et al., 2021). Evidence strength: empirical surveys + methodological checklists + qualitative research. Practice: pin down the splitting rule, at which step preprocessing happens, which snapshot of the dataset you have, and whether the license supports your use.

## How to use this when giving advice

**The user asks “Can this dataset be used / is it trustworthy?”**
- Settle the use first: quality is fitness for use (Wang & Strong, 1996); the same data faces different standards for training, evaluation, and statistical analysis.
- Go through the data audit checklist below; if documentation exists, read it first (Gebru et al., 2021; Pushkarna et al., 2022); if not, treat the dataset as undocumented and flag the risk in your conclusion.
- Spot-check rather than trust: randomly sample records to check labels, fields, splits, and duplicates; documentation that does not match the actual data is common [Experience] (documentation templates do not guarantee that the content is truthful or complete, see Gebru et al., 2021).

**Data audit checklist (for acceptance)**

| # | What to check | Specific questions and basis |
|---|---|---|
| 1 | Use and construct | What decision does it support? Does it measure the construct or a proxy? (Cronbach & Meehl, 1955; Jacobs & Wallach, 2021) |
| 2 | Provenance and motivation | Who made it, for whom, and with what funding? Motivation and composition must be locatable in the documentation (Gebru et al., 2021) |
| 3 | Population and sample | Sampling frame, coverage, nonresponse; who is left out? (Groves & Lyberg, 2010; Shankar et al., 2017) |
| 4 | Variables and measurement | Definitions, units, scales; which statistics are meaningful? (Stevens, 1946) |
| 5 | Annotation | Annotators, redundancy, agreement, arbitration, variation (Snow et al., 2008; Cohen, 1960; Plank, 2022; Northcutt et al., 2021) |
| 6 | Splits and leakage | Are splits grouped by time/space/individual? Was preprocessing done on the full data? (Kaufman et al., 2012; Kapoor & Narayanan, 2023) |
| 7 | Quality dimensions | Give evidence for accuracy, completeness, consistency, timeliness, and traceability dimension by dimension, not a single total score (Wang & Strong, 1996; Batini et al., 2009) |
| 8 | Version and reproducibility | Version number, snapshot date, persistent identifier, license (Wilkinson et al., 2016; Lin et al., 2014; Schuhmann et al., 2022) |
| 9 | Extrinsic validation | Results across datasets, regions, and subgroups (Torralba & Efros, 2011; Shankar et al., 2017) |
| 10 | Documentation boundaries | What the documentation says and does not say; use restrictions and failure scenarios (Gebru et al., 2021; Pushkarna et al., 2022) |

(When using Cohen (1960) or Hayes & Krippendorff (2007) as agreement metrics, remember that they show reliability only, not content validity.)

**The user asks “Are benchmark scores trustworthy / is this leaderboard reliable?”**
- First look at what it measures: the subject/task coverage of the items is the scope of the construct (Hendrycks et al., 2020; Wang et al., 2018); check whether score differences exceed noise.
- Then check three things: contamination-detection reports (Sainz et al., 2023), whether the benchmark has saturated or been updated (Wang et al., 2018; Kiela et al., 2021), and test label errors (Northcutt et al., 2021).
- Finally look at stratification: results by subgroup and region, not a single total score (Shankar et al., 2017; Torralba & Efros, 2011).
- There is no general test for the construct validity of an evaluation set; do not treat a leaderboard as “ability” itself (Cronbach & Meehl, 1955; Jacobs & Wallach, 2021).

**The user wants an annotation-quality evaluation**
- Sample 100–200 items for double-blind re-annotation and compute agreement (Cohen, 1960; Hayes & Krippendorff, 2007); if agreement is low, check the annotation guidelines and category definitions first, do not just add annotators [Experience].
- Even with high agreement, still ask “does it measure the construct, are there other reasonable answers?” (Plank, 2022; Cronbach & Meehl, 1955).
- Crowdsourcing can be done cheaply, but needs redundancy, worker screening, quality control, and dispute arbitration (Snow et al., 2008); test-set label errors must be estimated, not assumed clean (Northcutt et al., 2021).

**The user wants to “sign off” on a dataset**
- Write down “which evidence made it pass, which dimensions have no evidence, and who bears the residual risk” [Experience]; list failed checks and remedial actions.
- A change of use requires re-acceptance: quality is task-relative (Wang & Strong, 1996).

## Common misconceptions

| Common claim | How the field sees it | Basis |
|---|---|---|
| High accuracy means high quality | Quality is “fitness for use”; accuracy is only one intrinsic dimension | (Wang & Strong, 1996; Batini et al., 2009) |
| Annotators agree, so the labels are right | Chance-corrected agreement is reliability only, not correctness or validity | (Cohen, 1960; Hayes & Krippendorff, 2007) |
| Annotation disagreement is noise; majority vote is enough | Human label variation is an inherent property of the data | (Plank, 2022) |
| A high leaderboard score means strong model ability | A benchmark is a measuring instrument with construct-validity and contamination problems | (Cronbach & Meehl, 1955; Sainz et al., 2023) |
| A global dataset represents the globe | Coverage is uneven; the Global South is severely undersampled in vision data | (Shankar et al., 2017) |
| A dataset is credible once its paper has documentation | Documentation is self-report; templates do not guarantee that the content is truthful or complete | (Gebru et al., 2021; Pushkarna et al., 2022) |
| A clean train/test split means no leakage | Preprocessing on the full data, feature selection, and time/space/individual information also leak | (Kaufman et al., 2012; Kapoor & Narayanan, 2023) |
| A few mislabeled test items do not affect the ranking | Label errors change model rankings and accuracy | (Northcutt et al., 2021) |
| Benchmark scores only go up and get more credible | Static benchmarks saturate and get adapted to | (Wang et al., 2018; Kiela et al., 2021) |
| Crowdsourced annotation is always worse than experts | With redundancy and quality control, it can approach experts on several tasks | (Snow et al., 2008) |
| Dataset versions do not matter; a download is the same data | Annotations and splits get updated; URL-only datasets also rot | (Lin et al., 2014; Schuhmann et al., 2022) |

## Controversies and frontiers

- **Static leaderboards vs. dynamic evaluation**: one camp treats a benchmark as a fixed exam paper, easy to compare; the other argues leaderboards get overfitted and calls for dynamic collection and continuous evaluation (Kiela et al., 2021). Sainz et al. (2023) take a middle path with contamination detection: keep the exam paper, but measure contamination first. The direction is clear; the standard is not set.
- **How to handle human label variation**: flatten it into disagreement (a single gold standard + agreement) or explicitly model the annotation distribution (Plank, 2022). The latter is the frontier; there is no unified method yet.
- **Correcting label errors**: the error rate in Northcutt et al. (2021) is a statistical estimate, not item-by-item verification, and targets classification benchmarks; extending “correcting the test set” to generative evaluation is still preliminary evidence.
- **Fairness measurement**: fairness metrics conflict with one another, and choosing one is a value judgment (Mehrabi et al., 2022; Jacobs & Wallach, 2021); there is no single “fairness” measure.
- **Adoption of documentation and metadata standards**: Data Cards, Croissant, and the like have entered product workflows and tool ecosystems (Pushkarna et al., 2022; Akhtar et al., 2024), but they remain self-report, and third-party audit standards are missing.

## Citation boundaries

- Wang & Strong (1996): a questionnaire of information-system users; dimension weights vary by task; not an automated quality-measurement method.
- Batini et al. (2009): biased toward information systems and databases, stopping before 2010; does not cover label quality or benchmark evaluation for machine-learning data.
- Torralba & Efros (2011): based on several vision datasets from around 2010, so it cannot directly quantify the bias of today's large-scale datasets.
- Shankar et al. (2017): analyzes vision datasets such as ImageNet and Open Images and specific labels; cannot be extrapolated directly to other modalities.
- Olteanu et al. (2019): mostly Western social media platforms; provides no specific bias-correction formulas.
- Blondel et al. (2015): a review of mobile call and location data from around 2015.
- Groves & Lyberg (2010): focused on traditional sample surveys, does not directly handle the errors of big data and non-probability samples; used for conceptual assessment, not numerical correction.
- Northcutt et al. (2021): error rates are statistical estimates, not item-by-item manual verification; mainly targets classification benchmarks, not directly extrapolated to generative model evaluation.
- Plank (2022): a position/review paper; provides no unified method for modeling multiple annotations.
- Snow et al. (2008): tasks are mainly classification and sentiment; the conclusions depend on the crowdsourcing platform and the task design of the time, and do not generalize to annotation that requires expert judgment.
- Cohen (1960): applies only to two raters and a nominal scale, and is sensitive to class imbalance; high kappa shows agreement only.
- Hayes & Krippendorff (2007): high reliability shows consistency only, not content validity.
- Cronbach & Meehl (1955): a classic framework for psychological tests, not about machine-learning benchmarks; a conceptual basis, not an operations manual.
- Jacobs & Wallach (2021): a conceptual and methodological paper; provides no new fairness algorithm.
- Hendrycks et al. (2020): the year is 2020 per arXiv (the ICLR 2021 version is often cited as 2021); items come from exams and textbooks, so contamination and memorized knowledge are confounded.
- Wang et al. (2018): the year is 2018 per arXiv (the ICLR 2019 version is often cited as 2019); GLUE later saturated and was updated in version.
- Sainz et al. (2023): focuses on benchmark contamination, not on model ability itself; detection depends on the availability of the benchmark and the training corpus.
- Kiela et al. (2021): the platform depends on human annotation and sustained effort; adversarial data get adapted to by models again over time.
- Gebru et al. (2021), Bender & Friedman (2018), Pushkarna et al. (2022): documentation templates and process proposals; they do not guarantee that the content is truthful or complete.
- Akhtar et al. (2024): an arXiv preprint; adoption of the format and the tool ecosystem are still developing.
- Wilkinson et al. (2016): a principles framework, not a compliance standard or certification.
- Leonelli (2016): cases center on biology and model-organism databases; does not cover commercial data.
- Kaufman et al. (2012): aimed at tabular and business data mining; does not cover pretraining-data contamination in deep learning.
- Kapoor & Narayanan (2023): covers ML applications in science since the 2010s; the checklist is diagnostic and does not guarantee eliminating leakage.
- Sambasivan et al. (2021): qualitative research with a limited sample; cannot quantify the failure rate of any system type.
- Paullada et al. (2021): the review focuses on computer vision and NLP; provides no unified quantitative evaluation metrics.
- Lin et al. (2014): the categories are mainly everyday objects and scenes, not medical, remote-sensing, or other specialized imagery; annotation and split versions get updated.
- Schuhmann et al. (2022): contains URLs only, not the original images; suffers from dead links, safety filtering, and copyright issues, and was not manually reviewed item by item.
- Mehrabi et al. (2022): the review covers literature up to around 2020; the year is 2022 per the Crossref registration record (not 2021).
- Stevens (1946): the four-scale taxonomy has since been criticized and cannot be applied mechanically.
