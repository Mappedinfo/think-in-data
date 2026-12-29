# Research data and reproducibility: what conditions a study's data, code, and conclusions must meet before others trust them, can redo them, and can build on them

This answers the question “Can a study's data and conclusions be independently re-walked, checked, and reused?” Read it when the user asks about data management plans (DMPs), the FAIR principles, data citation, the reproducibility crisis, preregistration, p-hacking, data and code sharing, or data availability statements. When sharing touches privacy, consent, or legal boundaries, refer to `data-ethics-and-governance.md` and `data-protection-by-region.md`.

## Core claims

1. **Reproducibility is not “putting the data in an appendix” but writing the inference chain from question to conclusion as a series of decisions others can re-walk.**
   Goodman et al. (2016) split reproducibility into three layers (Chinese often uses three near-synonymous terms for them): methods reproducibility (methods, data, and procedures described sufficiently for others to redo), results reproducibility (using the same data and procedures to independently obtain consistent results), and inferential reproducibility (different analysts obtain the same conclusion from the same results). The three layers need different materials: data and code, an analysis plan and metadata, and an account of uncertainty and alternative explanations. Donoho (2017) treats reproducibility and testability as preconditions for data science becoming a science. Implication: uploading data alone is not reproducibility; what is missing is a record of analytic choices and the inference process. Evidence strength: conceptual consensus; terminology is still mixed across disciplines (Goodman et al., 2016).

2. **The reproducibility crisis is not “isolated fraud” but a systematic overestimation of the reliability of significant results under current research designs and inference rules.**
   Ioannidis (2005) uses the positive predictive value argument to show that small samples, small effects, many tests, researcher flexibility, conflicts of interest, and hot fields all lower the probability that a “significant finding” is true, possibly below 50% under unfavorable parameter combinations; this is a probability argument, not an empirical audit of a field.
   The large-sample replication project in psychology (Open Science Collaboration, 2015) found that about 36% of replications reached statistical significance and mean effect sizes were about half those of the original studies, indicating that the replicability of published results is overestimated. Implication: on seeing “significant”, first ask about sample size, effect size, and study design rather than suspecting fraud. Evidence strength: the psychology replication project is solid domain evidence; cross-field extrapolation is limited.

3. **Researcher degrees of freedom are the main source of false positives, and p-hacking usually needs no malice.**
   Simmons et al. (2011) use experiments and simulations to show that undisclosed flexibility — choosing dependent variables, dropping subjects, adding covariates, selecting groupings — can easily turn non-significant into significant; they advocate reporting all variables, samples, and analytic decisions, or preregistering. Gelman & Loken (2014) add the “garden of forking paths”: even without explicit p-hacking, data-dependent analytic choices produce false positives. Implication: the more analytic freedom, the weaker the evidential value of “significant”; reporting how many analyses were run matters as much as reporting the result itself. Evidence strength: simulation and case arguments, close to consensus in psychology/social science; does not mean all significant results are untrustworthy.

4. **Preregistration separates confirmatory from exploratory research; it is an institutional design to reduce degrees of freedom and reporting bias, not a quality guarantee.**
   Nosek et al. (2018) advocate publicly registering the research design and analysis plan before data collection or analysis, distinguishing confirmatory from exploratory research; platforms and templates serve to reduce researcher degrees of freedom and reporting bias.
   Munafò et al. (2017) place preregistration within a broader reform package: study design, open data and code, reporting standards, peer review, and incentives. Boundary: preregistration cannot fix flaws in the design itself; exploratory findings are not dishonest, but must be reported as exploratory and validated on independent data. Evidence strength: normative consensus; institutional effects are still being evaluated item by item.

5. **FAIR is a metadata contract that makes data findable, accessible, interoperable, and reusable; it is not “unconditional openness”, nor a compliance certification.**
   Wilkinson et al. (2016)'s FAIR principles require data to be Findable, Accessible, Interoperable, and Reusable, and give specific requirements for persistent identifiers, metadata, open licenses, and provenance; the point is to let machines discover and use data too. Boundary: FAIR is a principled framework requiring domain metadata standards and infrastructure, not a compliance standard or certification. Implication: sensitive data can meet parts of findability and reusability through controlled access; “open” and “reusable” are two different things, and the specific conditions should be written into the DMP [Experience]. Evidence strength: principled framework; implementation depends on domain standards.

6. **A data management plan decides before the project starts whether data will survive to be reusable; data management is not an archiving chore at project close.**
   Michener (2015)'s ten rules cover data types, formats, standards, and metadata; storage, backup, security, archiving, and sharing arrangements; and roles and budgets, emphasizing the full project lifecycle. Borgman (2015) argues that the value of data depends on sustainable data management and community practice, not just scale, and that research data should be governed as infrastructure; Leonelli (2016) uses biology to show that the meaning of data cannot be separated from the facilities for collection, annotation, packaging, and circulation and from the communities that use them. Implication: without a DMP, data often lose their context when key members leave. Evidence strength: normative recommendations and case arguments, not an empirical comparison of DMP template effects.

7. **Data citation needs persistent identifiers, metadata, versions, and licenses just like literature citation; otherwise data are neither traceable nor able to accumulate academic credit.**
   Starr et al. (2015) advocate identifying datasets with persistent identifiers (e.g., DOI), linking data citations to literature citations, and providing machine-readable metadata and licenses so that data are discoverable, citable, and reusable; implementation depends on collaboration between repositories and publishers. Wilkinson et al. (2016) likewise list persistent identifiers and metadata as prerequisites for findability and reusability. Implication: writing only “data available on request” or giving a personal homepage link leaves readers unable to locate a specific version and snapshot. Evidence strength: position/recommendation articles plus a principled framework; maturity of practice varies by field.

8. **The engineering layer of reproducibility is part of the data: versions, snapshots, environment, README, script order, and a data availability statement — missing any one makes re-walking hard.**
   This layer has no unified literature verdict and belongs to domain convention [Experience]: data and code each carry version numbers or snapshots; record OS/software/dependency versions and random seeds; use a README to state file correspondences and run order; and state in the data availability statement where the data are, which version, under what license, and how to request access.
   Munafò et al. (2017) list open data and code as one link in the reform chain; Donoho (2017) stresses that methods must be reproducible and testable. Machine-learning studies must additionally check for leakage: preprocessing or feature selection on the full dataset, improper splitting, and temporal/spatial/individual information leakage all make offline evaluation optimistic (Kaufman et al., 2012; Kapoor & Narayanan, 2023).
   Evidence strength: engineering practice is domain experience; the leakage problem has systematic survey support.

9. **Reproducible is not valid: transparency is necessary, not sufficient.**
   Goodman et al. (2016)'s three-layer distinction means “methods reproducible” does not guarantee “results reproducible”, and “results reproducible” does not guarantee “inference reproducible”; a study with a flawed design can be perfectly reproduced and stably yield a wrong conclusion. Ioannidis (2005)'s positive predictive value argument shows that even without fraud or irreproducibility, small samples, multiple testing, and flexible analysis still raise the false-positive rate. Implication: when reviewing a study, look at the reproducibility checklist and the validity/study-design checklist separately; running code is not evidence that conclusions are correct. Evidence strength: conceptual argument + probability argument, methodological consensus.

## How to use this when giving advice

**The user wants to write/review a data management plan (DMP)**
- Do it before the project starts: write item by item the data types and sources, formats and standards, metadata, storage and backup, security and access permissions, archiving and sharing arrangements, roles, and budget (Michener, 2015).
- Write the sharing plan in layers: for what can be public, state the license and persistent identifier; for what cannot, state the conditions for controlled access, who approves, and how long it is kept; list sensitive fields and minimization of collection separately (Wilkinson et al., 2016; PIPL, 2021).
- Write the data's destination at project end (repository, DOI, version) into the DMP now; do not wait until project close to find a place (Starr et al., 2015) [Experience].

**The user asks “Is my research/paper reproducible, and how do I improve it?”**
- Self-check against the three layers: methods reproducible (are data, procedures, and code sufficient?) → results reproducible (does an independent rerun agree?) → inference reproducible (would another person reach the same conclusion?) (Goodman et al., 2016).
- Write down all analytic decisions: sample inclusion/exclusion, variable construction, model selection, outlier handling, and multiple comparisons; these are precisely the entry points of researcher degrees of freedom (Simmons et al., 2011; Gelman & Loken, 2014).
- Preregister confirmatory hypotheses; list exploratory analyses separately and label them as exploratory, ideally validating them on independent data (Nosek et al., 2018).
- Use Munafò et al. (2017)'s reform checklist as a self-check list: design, preregistration, open data and code, reporting standards, peer review, incentives.
- Put versions and runtime environment into files: data snapshot ID, code release/tag, dependencies and random seeds, README run order [Experience]; the data availability statement should state “where, which version, what license, whom to contact” (Starr et al., 2015).

**The user asks “How do I share and cite data?”**
- Self-check against the four FAIR items: are there persistent identifiers and metadata? Are access conditions clear? Are formats and vocabularies general? Are license and provenance stated (Wilkinson et al., 2016)?
- Bind data citation to paper citation: the dataset has a DOI, version, authors, and license; cite the dataset itself in the paper, not just mention it in the text (Starr et al., 2015).
- Sensitive data go through controlled access: publish metadata and a data dictionary, and obtain the data through application, agreement, and a secure environment (a common practice [Experience]); for legal and ethical requirements see `data-ethics-and-governance.md`.
- “Available on request” is not a sharing plan: without a fixed source, version, and respondent, it often cannot be honored a few years later [Experience].

**The user asks “My replication failed / is this significant result trustworthy?”**
- Distinguish causes first: sampling fluctuation, small effect size, insufficient sample, researcher degrees of freedom, analytic error, or leakage — and only last fraud (Ioannidis, 2005; Simmons et al., 2011; Gelman & Loken, 2014).
- Check whether the study is confirmatory or exploratory, whether it was preregistered, and whether all analyses and exclusion criteria were reported (Nosek et al., 2018).
- Report effect sizes and uncertainty alongside “significant”; significant results from small samples are harder to replicate (Ioannidis, 2005).
- Do not infer from the large-sample replication in one field (Open Science Collaboration, 2015) that all fields are equally affected.

**The user does machine-learning/computational research and asks “I can't reproduce the results”**
- Check leakage first: did preprocessing/feature selection use the full dataset, were splits grouped by time, space, or individual, did the test set take part in tuning or model selection (Kaufman et al., 2012; Kapoor & Narayanan, 2023).
- Then check computational reproducibility: data version, code version, dependencies, random seeds, and hardware differences [Experience].
- Put the leakage checklist into the pre-submission self-check (Kapoor & Narayanan, 2023).

**The user asks “What is FAIR, and must data be open?”**
- FAIR is a principled framework, not a compliance standard or certification; it requires findable, accessible, interoperable, reusable (Wilkinson et al., 2016).
- “Open” and “reusable” are not the same thing: for sensitive data you can publish metadata and a controlled-access entry point first; for specific legal boundaries see `data-protection-by-region.md`.

## Common misconceptions

| Common claim | How the field sees it | Basis |
|---|---|---|
| Reproducible means uploading the data to a cloud drive | You have to re-walk the inference chain: data, code, analytic decisions, environment, and versions | (Goodman et al., 2016; Wilkinson et al., 2016) |
| Failed replication means the original study was fraudulent | Small samples, small effects, and flexible analysis alone systematically raise false positives | (Ioannidis, 2005; Simmons et al., 2011; Open Science Collaboration, 2015) |
| If it was preregistered, the result is surely trustworthy | Preregistration only reduces degrees of freedom and reporting bias; it cannot fix design flaws | (Nosek et al., 2018) |
| Significant means true | Researcher degrees of freedom and forking paths can manufacture false positives | (Simmons et al., 2011; Gelman & Loken, 2014) |
| Exploratory analysis is dishonest | Exploration is necessary; the problem is packaging exploration as confirmation — label it as exploratory and validate independently | (Nosek et al., 2018) |
| FAIR means free and open | FAIR is a framework of four capabilities, not a compliance certification, and not unconditional openness | (Wilkinson et al., 2016) |
| Data management is an archiving task at project close | A DMP covers the full lifecycle: types, formats, metadata, storage, security, archiving, sharing, roles, and budget | (Michener, 2015) |
| “Available on request” in the data availability statement is enough | Without identifiers, versions, and access conditions, data are not findable, citable, or checkable | (Starr et al., 2015; Wilkinson et al., 2016) |
| The code runs, so the conclusion is trustworthy | Reproducible is not valid; a flawed design can be perfectly reproduced | (Goodman et al., 2016; Ioannidis, 2005) |
| Using public data and open-source code makes it automatically reproducible | Data versions, environments, and preprocessing/splits still introduce differences, and ML studies also need leakage checks | (Kapoor & Narayanan, 2023; Kaufman et al., 2012) |

## Controversies and frontiers

- **The prevalence and magnitude of the reproducibility crisis**: one camp, citing the positive predictive value argument (Ioannidis, 2005) and the psychology replication project (Open Science Collaboration, 2015), holds that most fields have high failure rates; another holds that replication standards, sample selection, and field differences inflate the apparent magnitude of the crisis, and that Ioannidis is a probability argument rather than an empirical audit. The consensus is that the problem is real; magnitude and cross-field comparability are unsettled.
- **Benefits and side effects of preregistration**: preregistration reduces reporting bias and researcher degrees of freedom (Nosek et al., 2018), but may suppress exploratory findings, and formalistic preregistration can become a ritual; these effects are still being evaluated and are a frontier debate.
- **Implementing and measuring FAIR**: the principles are widely accepted (Wilkinson et al., 2016), but “what counts as FAIR” lacks unified measurement and certification, and domain metadata standards and repository infrastructure are still under construction.
- **Data citation and academic incentives**: data citation needs identifiers, metadata, and repository support (Starr et al., 2015); whether data contributions can be evaluated and counted in performance review like papers is a mechanism not yet mature — an institutional frontier.
- **Reproducibility in machine-learning science**: leakage systematically inflates offline evaluation (Kaufman et al., 2012; Kapoor & Narayanan, 2023), but existing checklists mainly cover traditional ML pipelines; new problems such as pretraining-data contamination in large models are outside the evidence scope of this reference list and only preliminarily discussed.
- **Which data can be opened**: there is tension between open data and privacy, consent, and community data sovereignty; this is not a purely technical issue but a matter of values and law — see `data-ethics-and-governance.md`.

## Citation boundaries

- Goodman et al. (2016): a conceptual article, used only for terminological distinctions; do not cite it as evidence that “the three layers of reproducibility have been quantified.”
- Ioannidis (2005): a probability argument and meta-research, not an empirical audit of a specific field; “most published findings are false” depends on assumed parameters and must not be written as “more than half of papers are false.”
- The large-sample replication project (Open Science Collaboration, 2015): 100 psychology journal papers from around 2008; replication standards and inclusion choices affect results; cannot be extrapolated directly to all disciplines.
- Simmons et al. (2011): simulations based on common practices in psychology; they show that flexibility can manufacture significance, not that all significant results are untrustworthy.
- Gelman & Loken (2014): a commentary; cases from psychology; does not offer a unified method for correcting published results.
- Nosek et al. (2018): preregistration is an institutional design and normative proposal; it cannot fix design flaws; exploratory research needs separate reporting.
- Munafò et al. (2017): a programmatic manifesto; the effects of each reform measure need item-by-item evaluation.
- Michener (2015): the ten rules are recommendations, not about specific regulatory compliance; key points from the abstract and general knowledge, full text not checked.
- Wilkinson et al. (2016): principled framework, not a compliance standard or certification; implementation depends on domain metadata standards and infrastructure.
- Starr et al. (2015): a position/recommendation article; implementation depends on collaboration between repositories and publishers; cannot be used as evidence that it is “already universally implemented.”
- Donoho (2017): a position review, not a technical methods paper; do not cite it for the merits of specific statistical methods.
- Borgman (2015), Leonelli (2016): the former is based on mid-2010s research data practice and an information-science perspective, the latter's cases center on biology and model-organism databases; neither covers generative-model training data.
- Kaufman et al. (2012): oriented to tabular and business data mining, not covering pretraining-data contamination in deep learning.
- Kapoor & Narayanan (2023): covers machine-learning science applications from the 2010s onward, not all fields; the checklist is diagnostic and does not guarantee leakage elimination.
