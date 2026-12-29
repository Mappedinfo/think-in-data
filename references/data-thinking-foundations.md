# Theoretical foundations of data thinking: what data are, and how to move from data to conclusions

This topic answers “the underlying logic of data thinking”: where data come from, why they are not objective facts, how to turn a vague question into measurable data, and how to reason back from data to conclusions. Read it when the user asks “Can data speak for themselves?”, “What is this variable actually measuring?”, “Do we still need sampling with big data?”, or “What is the difference between data science and statistics?”; return here when conceptual disputes arise in other topic files. For operational details on construction, evaluation, and bias, see the respective topic files.

## Core claims

1. **There is no “raw data”: from collection and curation to annotation and presentation, every step makes choices.** Gitelman (2013) calls
   “raw data” an oxymoron, noting that data are made within particular institutions, technologies, and conventions, and one must ask where they come from and for whom they were made.
   Drucker (2011) uses capta to show that charts are not faithful mirrors of data either but interpretive re-presentations — design choices of proportion, layering, and temporality
   construct the reader's understanding of the data. Kitchin (2014a) treats big data, open data, and data infrastructures as products shaped by platforms, institutions, and policy;
   Borgman (2015) further notes that the value of data depends on sustainable management and community practice, not on scale itself.
   Evidence strength: a shared position of conceptual literature and history-of-science cases (not an empirical law), but the common sense it overturns is concrete — there is no
   two-stage sequence of “objective data first, interpretation later.”

2. **Data do not automatically become information and knowledge: meaning comes from context, annotation, and user communities.** The DIKW hierarchy popular in industry (data–information–
   knowledge–wisdom) draws data as the base of a knowledge pyramid, implying that meaning emerges naturally upward; Gitelman (2013) and Leonelli (2016)
   reject this picture: using biological databases as an example, Leonelli (2016) argues that the meaning of data cannot be detached from the infrastructure of collection, annotation, packaging, and circulation
   and from the communities that use it. Drucker (2011)'s critique of visualization is analogous — a chart is not “letting the data speak” but reorganizing data under particular
   questions and conventions. Practical implication: do not treat “the data speak for themselves” as an argument; first write down the question, definitions, and interpretive frame.
   Evidence strength: philosophical and sociology-of-science arguments; DIKW is an industry framework, not an empirical theory.

3. **Measurement precedes data: define the construct first, then discuss validity.** Stevens (1946) divides measurement into nominal, ordinal, interval, and ratio
   scales, noting that the scale determines which operations and statistics are meaningful — ask about scale first, then judge whether taking means, computing ratios, or running regressions is admissible.
   Cronbach & Meehl (1955) propose construct validity: whether a measure is valid depends on whether it agrees with theoretical constructs and their predicted relations in a
   “nomological network”; high reliability does not equal validity, and the same variable name does not mean the same thing is measured. Jacobs & Wallach
   (2021) carry this logic into fairness research: fairness metrics are operationalizations of the construct “fairness”, and choosing a metric is itself a value judgment.
   Evidence strength: scholarly consensus in measurement theory; Stevens's four-scale division has since been disputed (see “Controversies and frontiers”).

4. **Observation is theory-laden; “let the data speak for themselves” is an illusion.** What counts as “this construct”, which cases belong to
   this category, and which outliers to remove all depend on theoretical presuppositions and analyst judgment (Cronbach & Meehl, 1955; Gitelman, 2013).
   Even without fraud, analytic degrees of freedom suffice to change conclusions: choices of dependent variable, sample exclusions, covariates, and groupings can turn non-significant into significant
   (Simmons et al., 2011), and data-dependent forking paths likewise manufacture false positives (Gelman &
   Loken, 2014). So data-driven does not mean theory-free: exploration is necessary, but before treating it as a confirmatory conclusion, report it separately and specify the
   analysis in advance (Nosek et al., 2018). Evidence strength: methodological consensus (researcher degrees of freedom); the philosophical formulation of “theory-laden” is an epistemological position,
   not an empirical finding.

5. **Data have a lifecycle (data journey): the value of data is determined along the whole chain of collection—processing—sharing—reuse—archiving.** Borgman (2015) argues for
   governing research data as infrastructure — big data, small data, and “no data” are different facets of the same knowledge infrastructure; Leonelli (2016)
   stresses that data are reusable objects whose semantics change with packaging, circulation, and user community. A data management plan should therefore cover data types, formats,
   metadata, storage, backup, security, archiving, and sharing (Michener, 2015), and make data findable, accessible, interoperable, reusable
   (Wilkinson et al., 2016). Kitchin (2014a) reminds us that power is distributed behind data infrastructure: who can collect, who can access,
   who is recorded. Evidence strength: consensus in information science and data management; specific management clauses vary by discipline and institution.

6. **Data science needs a methodology; tools are not science.** Donoho (2017) traces data science to the combination of statistics, computing, and data analysis,
   distinguishes several “schools” of big-data science from the rigorous inference of traditional statistics, and argues that for data science to become a science, the workflow from data
   acquisition to evaluation and communication must be brought into a reproducible, testable methodology, not just tools. Tukey (1962) had earlier
   argued that “data analysis” should be a science of its own, concerned with the whole process of drawing conclusions from data — exploration, plotting, testing, and iteration — not
   just formal probabilistic inference. Practical implication: writing code and calling packages is not the same as
   making data judgments; the insider question is “what justifies this conclusion, and can someone else reproduce it?” Evidence strength: position reviews and outlooks, not
   evaluations of specific methods.

7. **“N=all, correlation is enough” is business rhetoric, not a methodological basis.** Mayer-Schönberger & Cukier (2013) summarize big data as
   three shifts: from samples to all data (N=all), from exactitude to embracing messiness, and from seeking causes to seeking correlations, which fueled discussions of datafication.
   The statistical response: total survey error comes from sampling, coverage, nonresponse, measurement,
   and processing, and no link vanishes with scale (Groves & Lyberg, 2010); the missingness mechanism determines which inferences are valid (Rubin, 1976);
   sampling and naming biases built into a dataset enter the model with the dataset (Torralba & Efros, 2011), and so-called “global” datasets severely undersample the Global South
   (Shankar et al., 2017). So big data is not all data, and bias does not vanish because n is large. Evidence strength: big-data
   books are opinion texts later widely criticized in statistics and the social sciences; the critiques themselves are scholarly consensus.

8. **The logic of data thinking is a chain: question → construct → data → inference, and every hop can distort.** First turn the research question into measurable
   constructs and variables (Cronbach & Meehl, 1955), then choose statistics by scale (Stevens, 1946); next define the population and sampling frame
   (Groves & Lyberg, 2010) and handle the missingness mechanism (Rubin, 1976); then clean, link, and aggregate — error propagates through spatial operations and models
   (Heuvelink, 1998), the scale and zoning of spatial aggregation change conclusions (Openshaw, 1984), and missing upstream data and local context
   compound downstream into “data cascades” (Sambasivan et al., 2021); only then infer, and check for leakage (Kaufman et al., 2012;
   Kapoor & Narayanan, 2023). Use: any claim that “the data show...” can be interrogated along this chain to find the weakest hop.
   Evidence strength: an analytic framework; each link rests on its own empirical/methodological literature.

9. **Data are power and institutions: who is recorded, who is excluded, and for whom are part of the data question.** Data feminism points out that counting, classification, and
   algorithms are embedded in power structures (D'Ignazio & Klein, 2020); surveillance capitalism turns human experience into predictable behavioral data (Zuboff,
   2019); the uniqueness of trajectory data defeats anonymization (de Montjoye et al., 2013). The institutional response is to write data governance into rules: at the organizational
   level, clear decision rights and accountability (Khatri & Brown, 2010); at the jurisdictional level, statutory duties for personal information and data security
   (PIPL, 2021; DSL, 2021). Implication: when discussing “can these data be used?”, ethics and compliance are part of data quality,
   not an appendix. Evidence strength: theoretical critique and institutional texts; for specific rules by jurisdiction see data-protection-by-region.md.

## How to use this when giving advice

**The user asks “What can this data show / how should I use this data?”**
- Draw the chain first: what is the question, how is the construct defined, how is the variable measured, who is the population and sample, and what do you want to infer in the end. If any link cannot be stated
  clearly, conclusions can only stop at “describing this dataset”, not “about the population or mechanism” [Experience].
- Break “the data speak” into three questions: by whom, why, and under what rules were the data made (Gitelman, 2013; Kitchin, 2014a)?
  What are the variable definitions and scales (Stevens, 1946)? Which interpretive choices does the conclusion depend on (Drucker, 2011)?
- Saying “correlation” is fine; claiming “causality” requires an identification strategy; do not use the “correlation is enough” of big-data books as a basis (Mayer-Schönberger &
  Cukier, 2013) [Experience].

**The user asks “Is this variable measuring what I think?”**
- Write the construct definition first, then list observable indicators, then test relations: does it move in the same direction as theoretically related constructs (convergent), is it unrelated
  to constructs it should not correlate with (discriminant), and can it distinguish groups known to differ (Cronbach & Meehl, 1955) [Experience: this is a simplification of common validity checks].
- After reporting reliability (test–retest, internal consistency, inter-rater), add a sentence: high reliability cannot substitute for validity (Cronbach & Meehl, 1955).
- When the metric is an index or score, state which normative concept it operationalizes and which value judgments enter the weights (Jacobs & Wallach, 2021).

**The user asks “Can I look at the data first and then form hypotheses / is something wrong with my analysis pipeline?”**
- Exploratory and confirmatory analysis are both legitimate, but keep them separate: looking at data and revising hypotheses during exploration is fine (Tukey, 1962); when writing conclusions, report them as confirmatory,
  ideally with a preregistered design and analysis plan (Nosek et al., 2018).
- Make a researcher-degrees-of-freedom checklist: sample exclusion, variable selection, covariates, grouping, model, and which results to report (Simmons et al., 2011;
  Gelman & Loken, 2014); note item by item whether it was specified in advance [Experience].
- Do not use “statistically significant” as proof of reliability; statistics is the measurement and communication of uncertainty (Hand, 2008).

**The user asks “How do I get started with data management and sharing?”**
- Write a data management plan (Michener, 2015), self-check persistent identifiers, metadata, licenses, and provenance against FAIR (Wilkinson et al., 2016);
  cite data with persistent identifiers (Starr et al., 2015).
- Govern data as an object with a lifecycle: who is responsible for collection, quality, access, and archiving (Khatri & Brown, 2010; Borgman, 2015)
  [Experience: write governance roles into the plan].
- Run ethics and compliance in parallel: personal data are constrained by the Personal Information Protection Law (PIPL, 2021) and the Data Security Law (DSL, 2021);
  for cross-border rules see the topic file for the relevant jurisdiction.

## Common misconceptions

| Common claim | How the field sees it | Basis |
|---|---|---|
| Data are objective; look at the data and you know the facts | Data pass through collection, annotation, cleaning, and presentation, and every step is a choice | (Gitelman, 2013; Drucker, 2011; Kitchin, 2014a) |
| Data speak; let the data tell us | Meaning comes from definitions, context, and user communities; charts are interpretations too | (Drucker, 2011; Leonelli, 2016) |
| High reliability means it measures correctly | High reliability ≠ valid; construct validity looks at the nomological network | (Cronbach & Meehl, 1955) |
| Same variable name means the same construct | Variables with the same name may measure different things; check definition and operationalization | (Cronbach & Meehl, 1955) |
| Nominal variables can also be averaged and regressed | The scale determines admissible operations and statistics | (Stevens, 1946) |
| Big data is all data; no sampling or error needed | Coverage, nonresponse, and measurement error do not vanish as n grows; N=all does not hold | (Groves & Lyberg, 2010) |
| With enough data, bias cancels out | Sampling and naming bias enter the model; representativeness comes from design, not volume | (Torralba & Efros, 2011; Shankar et al., 2017) |
| Looking at data before forming hypotheses is no big deal | Analytic degrees of freedom and forking paths manufacture false positives | (Simmons et al., 2011; Gelman & Loken, 2014) |
| Data science is knowing how to use tools and models | To be a science it needs reproducible, testable methodology | (Donoho, 2017; Tukey, 1962) |
| Data work is technical, unrelated to power and ethics | Who is counted, how categories are made, and whom they serve are all embedded in power structures | (D'Ignazio & Klein, 2020; Zuboff, 2019) |

## Controversies and frontiers

- **Must measurement scales be fourfold?** Stevens (1946)'s nominal/ordinal/interval/ratio division made it into textbooks, but later psychophysics and statistics-education literature criticizes it as too mechanical: the scale of the same variable depends on the measurement model and purpose, not on intrinsic properties. In practice, treat it as a reminder to “ask about scale before choosing statistics”, not a prohibition [Experience].
- **The “big data” paradigm debate.** One camp holds that scale and correlation suffice for decisions (Mayer-Schönberger & Cukier, 2013); another uses total survey error and missingness mechanisms to argue that representation, measurement, and inference problems do not disappear (Groves & Lyberg, 2010; Rubin, 1976). Mainstream statistics and social science side with the latter, but the former did change industry data practice.
- **Data-driven or theory-driven.** The machine-learning community leans toward letting models find structure themselves; measurement theory stresses constructs and theory-ladenness (Cronbach &
  Meehl, 1955; Donoho, 2017). A compromise direction is bringing “construct validity” into machine-learning evaluation (Jacobs & Wallach, 2021), still a frontier.
- **The disciplinary identity of data science.** Donoho (2017) reads 50 years of statistics and computing history as data science's genealogy; Tukey (1962) argued earlier that data analysis should be an independent discipline. This is a dispute over positions, with no settled answer.
- **The DIKW hierarchy.** An industry framework lacking empirical testing and a unified source; fine for communication, not for argument [Experience].

## Citation boundaries

- Gitelman (2013) is a conceptual collection in the history of science, information, and archives; it provides no quantitative methods or evaluation metrics — it cannot be used to support a specific
  quality score.
- Mayer-Schönberger & Cukier (2013) is a business argument book for the public; N=all and “correlation is enough” have been widely criticized and cannot serve as a
  methodological basis.
- Stevens (1946)'s four-scale division is disputed and cannot be applied mechanically; a short paper, not addressing modern measurement models.
- Cronbach & Meehl (1955) addresses psychological testing, not machine-learning benchmarks; a conceptual basis, not an operations manual.
- Donoho (2017) is a position review and does not evaluate the merits of specific statistical methods.
- Drucker (2011)'s key points are from the abstract and general knowledge, full text not checked; when citing it, use only the capta point and “visualization is interpretive re-presentation.”
- Leonelli (2016)'s cases center on biology and model-organism databases; Borgman (2015) is based on mid-2010s research practice and does not
  cover generative-model training data; Kitchin (2014a) was written in 2014, and generative-AI data need later literature.
- D'Ignazio & Klein (2020)'s cases are mostly Euro-American and offer no unified technical solution; Zuboff (2019) is a theoretical work, not an empirical
  evaluation.
- PIPL (2021) and DSL (2021) are overview paraphrases; specific application is governed by the official texts on the NPC website and supporting regulations.
- Tukey (1962) is a forward-looking methodological paper and offers no operational data-quality assessment framework; Hand (2008) is an introductory textbook and gives no technical
  details.
