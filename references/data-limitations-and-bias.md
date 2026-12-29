# Limits and bias in data: where error enters the chain of collection, measurement, processing, and institutions

Answers “what bias does this data have, why is the conclusion unreliable, how should missing data be handled, why does it stop being accurate in another region”. Read this when the user asks about sampling bias, total survey error, missing-data mechanisms, measurement error, dataset bias, annotation bias, leakage, or data cascades. For spatial and geographic questions see `geoai-data-and-china.md`; for ethics and governance see `data-ethics-and-governance.md`; for reproducibility see `research-data-reproducibility.md`.

## Core claims

1. **Total error is not just “sampling error”: coverage, sampling, nonresponse, measurement, and processing can each be larger than sampling error.** The total survey error framework of Groves & Lyberg (2010) splits error into representation (sampling, coverage, nonresponse, adjustment) and measurement (questionnaire, respondent, interviewer, processing), with the error sources trading off against one another; evaluating data should report the overall error structure, not just sampling error. This explains a common phenomenon: a non-probability web sample with a very large n has a narrow confidence interval, yet coverage and selection bias may dominate the conclusion. Evidence strength: consensus framework in survey methodology; centered on traditional sample surveys and does not directly address errors in big data and non-probability samples. Inference: a large sample does not cure bias.

2. **The missing-data mechanism determines which methods work and whether conclusions will be biased.** Rubin (1976) distinguishes missing completely at random (MCAR), missing at random (MAR), and missing not at random (MNAR): under MAR, likelihood inference that ignores the missingness mechanism can still be valid, while simple deletion or complete-case analysis may be biased; MNAR cannot be tested from the data and requires sensitivity analysis. Little & Rubin (2019) systematically organize complete-case analysis, weighting, multiple imputation, and likelihood methods, and stress that the missingness-mechanism assumption must be stated explicitly. Evidence strength: consensus in statistical theory. Inference: first ask “is missingness related to the value itself” (high earners not reporting income, sicker people dropping out → high MNAR risk); deleting rows is the most dangerous default.

3. **The sample determines whom you can speak about: the sampling frame, coverage, selection, and survivorship bias determine the boundary of generalization.** Users of social-media platforms do not represent the general population, and platform algorithms and content moderation also shape what is seen (Olteanu et al., 2019); mobile-phone data are constrained by single-carrier and user-group sampling (Blondel et al., 2015); open visual data severely undersample the Global South (Shankar et al., 2017); datasets carry photographic and sampling bias (Torralba & Efros, 2011). Survivorship bias is a special case of the same mechanism: those who enter the sample are the ones that survived, stayed, and went live successfully, so the computed distribution deviates systematically from the population [Experience]; “who is represented and who is missing” runs through the machine-learning lifecycle (Suresh & Guttag, 2021). Evidence strength: empirical + conceptual framework. Inference: if you cannot write down the sampling frame, or the response rate is unknown, do not claim to “represent the population”.

4. **Measurement error and proxies: what you measure is not the construct you think, and proxies carry structural bias.** The measurement scale determines what statistics are meaningful (Stevens, 1946); high reliability is not validity, and construct validity must be tested through a nomological network (Cronbach & Meehl, 1955); spatial data have uncertainty in position, attributes, time, and relations (Zhang & Goodchild, 2002), and input error propagates to outputs through spatial operations and models (Heuvelink, 1998). The classic case of Obermeyer et al. (2019): a health-risk algorithm used medical costs as a proxy for health needs, and because access to care differs across groups, Black patients with the same disease burden were systematically underestimated and received fewer resources. Evidence strength: measurement theory + empirical + monograph. Inference: the same field name does not mean the same construct; write down the definition, scale, and proxy relation before doing statistics.

5. **Dataset bias is a “who got photographed” problem: dropping points across datasets is often not model fragility but a difference in distribution.** Torralba & Efros (2011) show that a model trained on one dataset loses substantial performance on another; dataset names carry implicit photographic and sampling bias into the model; Shankar et al. (2017) find that poor country coverage lowers model accuracy in those regions. Mehrabi et al. (2022) divide bias into data bias (historical, representation, measurement, label), algorithmic bias, and evaluation bias, and note that fairness definitions conflict. Evidence strength: visual empirical work + review (covering up to around 2020). Inference: before saying “the model generalizes poorly”, check whether the training and deployment populations, regions, and settings share a distribution.

6. **Algorithmic and annotation bias: models amplify bias in the data, and labels themselves carry bias.** Bias does not come only from data: algorithms, evaluation, and deployment produce harms at the allocative, representational, quality, and measurement levels (Suresh & Guttag, 2021; Mehrabi et al., 2022). On the annotation side: non-expert crowdsourcing approaches experts on some tasks with redundancy and quality control (Snow et al., 2008); human label ambiguity is an inherent property of data (Plank, 2022); test-set label errors are widespread and correcting them changes rankings (Northcutt et al., 2021); agreement metrics indicate reliability, not correctness (Cohen, 1960; Hayes & Krippendorff, 2007). On proxy labels see Obermeyer et al. (2019). Evidence strength: a mix of reviews, position papers, and empirical work; mitigation methods divide into pre-processing/in-processing/post-processing, with no universal winner yet. Inference: annotation guidelines, annotator composition, and arbitration rules are part of the data and must be documented (Gebru et al., 2021).

7. **Leakage and data cascades: errors compound along the chain, and offline metrics systematically overestimate.** Kaufman et al. (2012) define leakage as information unavailable at prediction time (future information, target-related features) entering training or evaluation; Kapoor & Narayanan (2023) systematically review and find that many ML-based scientific papers preprocess or select features on the full data, split improperly, or leak temporal/spatial/individual information, and give a detection checklist. Random cross-validation fails on structured data: under temporal, spatial, hierarchical, or phylogenetic structure, training and test blocks must be separated (Roberts et al., 2017); high accuracy from random splits can drop sharply under spatially independent validation (Ploton et al., 2020). Sambasivan et al. (2021) propose data cascades: gaps in upstream collection, annotation, and local context compound and amplify downstream, rooted in systematic underestimation of data work. Evidence strength: empirical survey + methodological review + qualitative study. Inference: before reporting “high accuracy”, go through the leakage checklist and validate with temporal/spatial/individual grouping.

8. **The processing chain itself creates error: cleaning, linkage, aggregation, and changing definitions each alter the population and the definition.** Aggregated results depend on both unit size and zoning—the modifiable areal unit problem (MAUP) (Openshaw, 1984); area estimation and accuracy assessment require probability sampling weighted by stratum area—convenience samples will not do (Olofsson et al., 2014); input error propagates to outputs and is sensitive to model nonlinearity and the spatial correlation structure of errors (Heuvelink, 1998; Zhang & Goodchild, 2002). Changing definitions can make the same indicator differ greatly: Chinese urban population statistics vary with administrative divisions and with the definitions of municipal districts/resident population/hukou population, so urbanization rates from different sources differ widely (Zhou & Ma, 2005). Cleaning thresholds, deduplication rules, and record-linkage matching thresholds change the sample distribution and linkage errors; these rules must be recorded and sensitivity-tested [Experience]. Evidence strength: monographs and empirical work; the cleaning/linkage step itself lacks dedicated references in the table. Inference: fix the definition and processing rules first, then compare results.

9. **The boundaries of data are drawn by institutions and power: who is counted, under what classification, and for whom.** Data are not a neutral resource but a product shaped by platforms, institutions, and policy (Kitchin, 2014a); “raw data” is an oxymoron—collection, annotation, and presentation each involve choice and interpretation (Gitelman, 2013); who is counted, how they are classified, and whom the data serve are determined by power structures (D'Ignazio & Klein, 2020); technology transfer centered on Western data, concepts, and infrastructure ignores local context (Birhane, 2020). Evidence strength: theoretical/critical works and commentary, not empirical; provides a framework for “what to ask”. Inference: data limits are not only technical error but also “who set this category, definition, and boundary, and whom does it serve”.

## How to use this when giving advice

**The user asks “what bias does this data have / can I trust it”**
- Go through the error-source checklist: representation (sampling frame, coverage, nonresponse) → measurement (construct, scale, proxy) → processing (cleaning, linkage, aggregation) → inference (leakage, validation split) → institutions (who is recorded) (Groves & Lyberg, 2010; Suresh & Guttag, 2021; Mehrabi et al., 2022).
- Require stratification: report by region, population, and period, not just the overall average (Shankar et al., 2017; Olofsson et al., 2014).
- State “which biases underestimate and which overestimate, and in what direction and magnitude”; where it cannot be quantified, write “unknown” [Experience].

**The user is handling missing data**
- Determine the mechanism first: missingness unrelated to the outcome → MCAR; related to observed variables → MAR; related to unobserved values → MNAR (Rubin, 1976).
- Do not default to deleting rows: complete-case analysis may be biased under MAR/MNAR (Rubin, 1976; Little & Rubin, 2019); MAR allows multiple imputation or likelihood methods; MNAR needs sensitivity analysis and explicit assumptions (Little & Rubin, 2019).
- Report the missing proportion, missingness patterns (by variable, by period), and the basis for the mechanism judgment [Experience]; missingness itself can be information (“not showing up” is also an outcome).

**The user reports high accuracy / wants to build a model**
- Go through the leakage checklist: were preprocessing and feature selection done on the full data? Are features or future information used that are unavailable at prediction time? Is the split random (structured data need grouping)? (Kaufman et al., 2012; Kapoor & Narayanan, 2023; Roberts et al., 2017; Ploton et al., 2020)
- Then look upstream: annotation gaps and missing local context compound downstream (Sambasivan et al., 2021).
- Validate externally: does it still hold in another region, another period, another population (Torralba & Efros, 2011; Shankar et al., 2017).

**The user does spatial / geographic analysis**
- Spatial autocorrelation breaks random splits; use blocked or leave-one-region-out validation (Roberts et al., 2017; Ploton et al., 2020).
- Estimate area and accuracy with probability sampling, area weighting, error adjustment, and confidence intervals (Olofsson et al., 2014).
- Model and propagate uncertainty explicitly (Zhang & Goodchild, 2002; Heuvelink, 1998); test scale and zoning sensitivity before aggregation (Openshaw, 1984).
- For Chinese urban statistics, unify definitions first: municipal districts vs. whole city, resident vs. hukou population, administrative-division year (Zhou & Ma, 2005).

**The user asks about annotation bias / fairness**
- Four questions at the data layer: who is represented (Shankar et al., 2017), are labels proxies (Obermeyer et al., 2019), annotators and guidelines (Snow et al., 2008; Plank, 2022), test-label errors (Northcutt et al., 2021).
- Models amplify bias, and evaluation introduces bias too (Mehrabi et al., 2022; Suresh & Guttag, 2021); do not treat a single fairness metric as “fairness” itself—choosing a metric is a value judgment (Jacobs & Wallach, 2021).
- Mitigation divides into pre-processing/in-processing/post-processing; when definitions conflict, make the value judgment explicit (Mehrabi et al., 2022).

**The user asks “is the sample big enough”**
- Power and confidence-interval calculations address random error; coverage, selection, measurement, and leakage are systematic errors that a large n does not remove (Groves & Lyberg, 2010; Olteanu et al., 2019).
- Diagnose the error structure before talking about sample size [Experience].

## Common misconceptions

| Common claim | How the field sees it | Basis |
|---|---|---|
| A large sample averages out bias | Bias is systematic; a larger n only reduces random error | (Groves & Lyberg, 2010; Olteanu et al., 2019) |
| Just delete missing values | Complete-case analysis may be biased under MAR/MNAR | (Rubin, 1976; Little & Rubin, 2019) |
| The missingness mechanism can be tested from the data | MNAR is not testable; explicit assumptions and sensitivity analysis are needed | (Rubin, 1976; Little & Rubin, 2019) |
| Same field name, same thing measured | Reliability is not validity; establish the construct and scale first | (Cronbach & Meehl, 1955; Stevens, 1946) |
| A proxy variable is just an approximation | Proxies carry structural bias and can systematically underestimate groups | (Obermeyer et al., 2019) |
| Dropping points on another dataset means the model is bad | Look at dataset bias and distribution differences first | (Torralba & Efros, 2011; Shankar et al., 2017) |
| Random split + high accuracy = good generalization | Random splits leak under temporal/spatial/individual structure | (Roberts et al., 2017; Ploton et al., 2020) |
| Preprocessing/selecting features on all data is fine | This is leakage and makes offline evaluation badly optimistic | (Kaufman et al., 2012; Kapoor & Narayanan, 2023) |
| Annotator agreement means labels are correct | Chance-corrected agreement does not equal correctness or validity | (Cohen, 1960; Hayes & Krippendorff, 2007) |
| Annotation disagreement is noise | Human label ambiguity is an inherent property of the data | (Plank, 2022) |
| Cleaning, linkage, and aggregation are just technical chores | Definitions and aggregation units change distributions and conclusions | (Openshaw, 1984; Zhou & Ma, 2005; Sambasivan et al., 2021) |
| Data are objectively recorded | Data are shaped by platforms, institutions, and policy | (Kitchin, 2014a; Gitelman, 2013) |
| Data problems are purely technical | Who is counted, how they are classified, and for whom are institutional and power questions | (D'Ignazio & Klein, 2020; Birhane, 2020) |

## Controversies and frontiers

- **Is data-layer debiasing enough**: Mehrabi et al. (2022) review pre-processing/in-processing/post-processing and note conflicting fairness definitions; Suresh & Guttag (2021) argue for identification across the lifecycle. Whether data-layer fixes can remove structural bias is not settled.
- **Missingness mechanisms are not testable**: sensitivity analysis for MNAR has several models, and conclusions are sensitive to departure from assumptions (Little & Rubin, 2019); which model to choose is itself contested.
- **Repairing representativeness in non-probability big data**: can weighting or post-adjustment rescue non-probability samples? The Groves & Lyberg (2010) framework is centered on traditional sample surveys and does not directly address non-probability samples; an open question.
- **Quantifying data cascades**: Sambasivan et al. (2021) is an interview-based qualitative study with a limited sample and cannot quantify failure rates for a class of systems; large-scale quantification is still missing.
- **Coverage of leakage detection**: the Kapoor & Narayanan (2023) checklist is diagnostic and does not guarantee eliminating leakage; data contamination in deep-learning pretraining is outside the scope of Kaufman et al. (2012) (see contamination detection in `dataset-evaluation.md`).
- **Fairness metrics**: definitions conflict; choosing a metric is a value judgment (Mehrabi et al., 2022; Jacobs & Wallach, 2021); there is no unique answer.

## Citation boundaries

- Groves & Lyberg (2010): centered on traditional sample surveys, does not directly address big data and non-probability samples; used for conceptual assessment, not numerical correction.
- Rubin (1976): classic statistical framework, relies on correct model specification; MNAR is not testable and needs sensitivity analysis.
- Little & Rubin (2019): textbook, leans toward statistical methods, does not cover engineering details of missing-data handling in machine learning.
- Olteanu et al. (2019): mostly Western social-media platforms; no specific bias-correction formulas. Blondel et al. (2015): review of mobile phone call and location data around 2015.
- Shankar et al. (2017): visual datasets such as ImageNet and Open Images and specific labels; cannot be extrapolated directly to other modalities.
- Torralba & Efros (2011): several visual datasets around 2010; cannot directly quantify the bias of today's large-scale datasets.
- Suresh & Guttag (2021): conceptual framework, not empirical evaluation; Stevens (1946): the four scales were later criticized and cannot be applied mechanically.
- Cronbach & Meehl (1955): psychometric framework, does not address machine-learning benchmarks.
- Zhang & Goodchild (2002): 2002 monograph, leans toward classical spatial data models, does not address uncertainty in machine-learning prediction; Heuvelink (1998): 1998 monograph, focused on continuous numerical error and deterministic environmental models, does not cover classification error or deep learning.
- Obermeyer et al. (2019): one specific US health system and one commercial algorithm; illustrates the proxy-label problem, not a general conclusion about all health algorithms.
- Mehrabi et al. (2022): review covering up to around 2020; year is 2022 per the Crossref record (ACM CSUR 54(6)), not 2021.
- Snow et al. (2008): tasks are mainly classification and sentiment; cannot be generalized to annotation requiring expert judgment.
- Plank (2022): position/review paper, does not provide a unified multi-annotator modeling method.
- Northcutt et al. (2021): error rates are statistical estimates; mainly about classification benchmarks, not directly extrapolated to generative-model evaluation.
- Cohen (1960): applies only to two raters and a nominal scale, sensitive to class imbalance; a high kappa only indicates agreement. Hayes & Krippendorff (2007): high reliability only indicates agreement, not content validity.
- Gebru et al. (2021): documentation template, does not guarantee that the content filled in is true and complete.
- Kaufman et al. (2012): oriented to tabular and business data mining, does not cover pretraining data contamination in deep learning.
- Kapoor & Narayanan (2023): covers ML scientific applications after the 2010s; the checklist is diagnostic and does not guarantee eliminating leakage.
- Roberts et al. (2017): methodological review, no algorithm for automatically choosing a split scheme; Ploton et al. (2020) is based on a specific ecological remote-sensing mapping case and emphasizes validation design rather than rejecting specific models.
- Sambasivan et al. (2021): qualitative study with a limited sample, cannot quantify failure rates for a class of systems; targeted at high-stakes AI teams.
- Openshaw (1984): 1984 monograph; does not apply to individual-level data; the publication record says 1983, commonly cited as 1984.
- Olofsson et al. (2014): oriented to sample-based accuracy assessment; the quality of the reference data is a precondition; does not apply to convenience samples.
- Zhou & Ma (2005): discusses statistical definitions and data around 2000; does not cover later changes in census and resident-population systems.
- Kitchin (2014a): conceptual monograph, written in 2014; for generative-AI training data, later literature is needed; Gitelman (2013): conceptual edited volume, no quantitative methods or operational evaluation metrics.
- D'Ignazio & Klein (2020): theoretical/normative work, cases mostly from Europe and North America, no unified technical solution; Birhane (2020): commentary (SCRIPTed 2020; year 2020 per Crossref; seeds often say 2021), not empirical research.
- Jacobs & Wallach (2021): conceptual and methodological paper, does not provide a new fairness algorithm.
