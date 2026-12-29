# Is more data always better: when adding data helps and when to stop and improve quality

Answers “should I collect or buy more data, is there enough data, is big data automatically better, should I add data or improve quality, what about data mixing and synthetic data”. Read this when the user asks about data scale, scaling laws, data-constrained settings, data pruning, data-centric AI, or the data wall. For dataset evaluation see `dataset-evaluation.md`; for corpus and benchmark details see `ai-data-and-benchmarks.md`; for bias sources see `data-limitations-and-bias.md`.

## Core claims

1. **“More data is better” comes from a real empirical regularity, but it has preconditions and is not a law.** Halevy et al. (2009) rebut “complex models or the semantic web solve everything” and argue that simple models with massive amounts of data are often more effective; Kaplan et al. (2020) fit test loss on language models as a smooth power-law decline with parameter count, data size, and compute, and the three need to scale together. But this is an empirical fit on web-text models around 2020 and is not guaranteed to hold for instruction tuning or multimodality. The N=all, “accept messiness”, and “correlation replaces causation” of Mayer-Schönberger & Cukier (2013) are an argumentative book later criticized by a large statistical and social-science literature and cannot serve as a methodological basis. Borgman (2015), starting from scientific practice, points out that the value of data depends on sustainable data management and community practice, not on scale itself. Evidence strength: returns to scale are empirical (with limited scope); “more data is better” as an unconditional claim does not hold.

2. **Returns diminish and can mismatch the model and compute: adding data is not turning a single knob.** The power law of Kaplan et al. (2020) means that each doubling of data yields a smaller loss decrease; Hoffmann et al. (2022) refit compute-optimal training and argue that parameters and training tokens should scale roughly in proportion (about 20 tokens per parameter); mainstream large models at the time were generally undertrained, and at equal compute Chinchilla outperformed larger models. Muennighoff et al. (2023) study data-constrained settings: when available data fall short of what compute-optimal training needs, repeated training still helps but with diminishing returns; excessive repetition (beyond about 4 epochs) is almost useless, a small increase in parameter count can compensate, and quality and deduplication should be prioritized. Evidence strength: all are empirical fits and experiments, dependent on fitting formulas, corpora, and training recipes; mixing conclusions are not a fixed prescription. Inference: before asking “should we add more data”, ask whether the model and compute are matched and how many times the data have already been repeated.

3. **Scale does not solve coverage: more of the same data only amplifies existing bias.** Platform and web data do not represent the population (Olteanu et al., 2019), mobile-phone data have carrier and user-group sampling bias (Blondel et al., 2015), visual datasets have photographic and sampling bias (Torralba & Efros, 2011), and open image data severely undersample the Global South (Shankar et al., 2017). Bender et al. (2021) point out that the scale of web text does not guarantee diversity or representativeness, and models may entrench and amplify social bias; Birhane (2020) criticizes algorithm transfer centered on Western data, concepts, and infrastructure for ignoring local context. Evidence strength: empirical + position literature, consistent in direction. Inference: the data to add should fill “the missing block” (region, language, population, period, setting), not re-crawl the same source.

4. **Not all samples are equally valuable: data pruning and the “data diet” show that selection can change the scaling.** Sorscher et al. (2022) keep informative or hard examples and prune redundancy; at equal data size, test loss can fall below the power-law extrapolation, or even improve the scaling exponent; Paul et al. (2021) identify important samples early in training by their contribution to the loss, and pruning many easy-to-learn samples still preserves accuracy. On the other hand, Feldman (2020) proves theoretically that under a long-tailed distribution, reaching high accuracy requires the model to “memorize” rare-class samples—memorization is a necessary condition for generalization, and memorizing samples cannot simply be treated as overfitting. Evidence strength: pruning is empirical, depends on the reference model and confidence estimates, and its effect varies with task and model; Feldman is theoretical with idealized assumptions. Inference: hard examples and rare classes are the data most worth keeping; “delete hard examples to make training smoother” may point the wrong way.

5. **Under a fixed compute budget, data-filtering strategy can have a larger effect on performance than scale.** The DataComp of Gadre et al. (2023) uses “downstream performance under a fixed compute budget” as the criterion, comparing filtering, deduplication, CLIP-score, and other curation methods on about 12.8 billion (12.8B) image–text pairs, showing that data quality and filtering strategy have a huge effect on model performance; the conclusion is for image–text contrastive learning and does not automatically apply to language models. The data-centric AI review of Zha et al. (2023) shifts the focus from model architecture to the development, evaluation, and maintenance of training data, labels, and evaluation data, but has broad coverage and lacks a unified experimental benchmark. Evidence strength: controlled benchmark (limited modality) + review. Inference: get deduplication, filtering, mixing, and annotation quality right first, then talk about adding volume.

6. **Corpus scale is “made” by filtering and deduplication: token counts cannot be compared directly.** The Pile is about 800GB with 22 subsets, records each source's composition and deduplication method, and also raises data-licensing and contamination discussions (Gao et al., 2021); LAION-5B is crawled from Common Crawl and filtered with CLIP, contains only URLs, and has not been manually audited item by item (Schuhmann et al., 2022); Dolma is about 3 trillion tokens, records the source, filtering, and deduplication pipeline in detail, and releases tools and documentation for reproducibility and auditing (Soldaini et al., 2024). Paullada et al. (2021) point out that value judgments at collection, annotation, and documentation all enter the model across the data lifecycle. Evidence strength: the corpus papers' own description of their pipeline; copyright and licenses were not checked one by one. Inference: when looking at a corpus, look first at source composition, filtering rules, and what remains after deduplication, not just the headline token count.

7. **The “data wall” and synthetic data are the current frontier, but the evidence in the table supports only limited judgments.** What is established: when public high-quality data cannot grow as fast as compute expands, returns to repeated training diminish quickly and the priority of deduplication and quality improvement rises (Muennighoff et al., 2023); scale itself does not guarantee diversity or representativeness (Bender et al., 2021). Whether model-generated training data can replace real data and whether they amplify bias and contamination has no direct empirical evidence in the reference table; it is an open question. When using them, at least accept them on the same terms as real data (source, deduplication, contamination, license) [Experience]. Evidence strength: the first two points have support; the net effect of synthetic data is preliminary/undetermined, and one should not draw conclusions on behalf of the literature.

8. **Whether to add data or improve quality depends on the error structure, not on “how many GB short we are”.** In statistical-learning terms, adding data mainly reduces variance; systematic bias (definition, coverage, leakage) does not disappear as n grows (Groves & Lyberg, 2010). If errors concentrate systematically by subgroup, region, or long-tail class, that is a bias or coverage problem, and adding i.i.d. data is ineffective (Torralba & Efros, 2011; Shankar et al., 2017); if all classes have errors and rare classes are worse, first add rare classes and hard examples, and deduplicate (Sorscher et al., 2022; Paul et al., 2021; Feldman, 2020); if annotation noise dominates, fix annotation and do quality control (Northcutt et al., 2021); if downstream error has plateaued, stop adding [Experience]. Evidence strength: the mechanism judgments come from the cited literature; specific thresholds must be measured on your own task with learning curves. Inference: draw learning curves and per-group error tables first, then decide.

## How to use this when giving advice

**The user asks “is more data always better”**
- Give a conditional answer first: with in-distribution data that are affordable and legally usable, scale brings power-law gains but diminishing returns (Kaplan et al., 2020; Hoffmann et al., 2022); under data constraints, returns to repetition vanish quickly (Muennighoff et al., 2023); with the wrong distribution, adding volume amplifies bias (Torralba & Efros, 2011; Shankar et al., 2017; Bender et al., 2021).
- Three counter-questions: do data and model scale match? How many times have the data been repeated? Is the error mainly bias or variance? [Experience]

**The user has to decide “should we add more data”**
1. Measure marginal returns: draw the learning curve (data size vs. validation error) and see how much the latest 50% increase bought; if it has plateaued, do not add yet [Experience].
2. Diagnose the error structure: look at errors by region, population, long-tail class, and time; systematic concentration → bias or coverage problem, and adding same-type data is ineffective (Torralba & Efros, 2011; Shankar et al., 2017).
3. Long tail and hard examples first: keep hard examples, add rare classes, do not delete; prune easy-to-learn redundancy (Sorscher et al., 2022; Paul et al., 2021; Feldman, 2020).
4. Check redundancy and repetition: deduplicate, count epochs; excessive repetition does not help under data constraints (Muennighoff et al., 2023).
5. Check annotation: label-error rate, disagreement, ambiguity; fixing annotation may be cheaper than adding data (Northcutt et al., 2021; Plank, 2022).
6. Compare data strategies at fixed model and compute (the DataComp idea): compare filtering, deduplication, mixing, and quality scoring, not just total volume (Gadre et al., 2023; Zha et al., 2023).
7. Write documentation: version, source composition, filtering and deduplication, license (Gebru et al., 2021; Soldaini et al., 2024).

**The user asks about the “data wall / synthetic data”**
- State clearly what is settled and what is not: returns to repetition diminish, so prioritize deduplication and quality (Muennighoff et al., 2023); scale does not guarantee diversity (Bender et al., 2021); whether synthetic data can replace real data has no direct evidence in the table and is an open question.
- If using synthetic data: report real and synthetic proportions separately, deduplicate, check contamination, and accept by subgroup [Experience]; do not treat “more synthetic data” as “more world”.

**The user asks about “long tail / memorization”**
- Long-tail rare classes need memorization to generalize (Feldman, 2020); do not delete entire rare classes in the name of “overfitting”.
- Evaluate per class, not just overall accuracy (Shankar et al., 2017; Torralba & Efros, 2011) [Experience].

**The user is an engineer doing data-centric AI**
- Fix the model and evaluation first, then iterate on data: cleaning, deduplication, mixing, weighting, annotation consistency (Zha et al., 2023; Gadre et al., 2023).
- Write source proportions, filtering rules, and deduplication methods into documentation (Soldaini et al., 2024; Gebru et al., 2021).
- Include cost and compliance: web corpora carry licensing and copyright disputes (Gao et al., 2021; Schuhmann et al., 2022; Bender et al., 2021).

## Common misconceptions

| Common claim | How the field sees it | Basis |
|---|---|---|
| More data is always better | Power-law returns diminish, and scale must match model/compute | (Kaplan et al., 2020; Hoffmann et al., 2022) |
| If data are large enough to be N=all, the sampling problem is gone | N=all is an illusion; platform and web data have coverage and sampling bias | (Mayer-Schönberger & Cukier, 2013; Olteanu et al., 2019) |
| Data bias doesn't matter; volume dilutes it | More of the same data amplifies existing bias | (Torralba & Efros, 2011; Shankar et al., 2017; Bender et al., 2021) |
| If data are limited, just repeat a few more times | Excessive repetition (roughly >4 epochs) is almost useless | (Muennighoff et al., 2023) |
| Every sample is valuable and cannot be deleted | Many easy-to-learn samples can be pruned; hard examples and rare classes are more valuable | (Sorscher et al., 2022; Paul et al., 2021) |
| A model memorizing training samples is overfitting | Long-tail rare classes need memorization to generalize | (Feldman, 2020) |
| Same token count means equally large data | Different filtering and deduplication strategies change corpus composition | (Gao et al., 2021; Soldaini et al., 2024) |
| Data quality is a later concern for the model team | Under fixed compute, data-filtering strategy has a huge effect | (Gadre et al., 2023) |
| More training epochs always learn more | Repeated training has diminishing returns under data constraints | (Muennighoff et al., 2023) |
| Synthetic data can keep the pipeline going forever | No direct evidence in the table; an open question—cannot conclude on behalf of the literature | (Muennighoff et al., 2023; Bender et al., 2021) |

## Controversies and frontiers

- **Are scaling ratios a transferable prescription**: Kaplan et al. (2020) give power laws and coordinated scaling; Hoffmann et al. (2022) refit and argue that parameters and tokens should scale roughly in proportion and that mainstream large models at the time were undertrained; both rely on fits and experimental setups, are sensitive to architecture, data quality, and training method, and cannot be treated as a fixed prescription.
- **Does data pruning generalize to large models**: the pruning of Sorscher et al. (2022) and Paul et al. (2021) relies on a reference model and confidence estimates; whether it works equally well on LLM pretraining corpora is still preliminary evidence, with no unified conclusion.
- **The data wall and synthetic data**: the gap between the growth of public high-quality data and the demand for compute is a real constraint (Muennighoff et al., 2023), but the net effect of synthetic data (benefit vs. bias, contamination, collapse) has no direct empirical evidence in the table and is an open question.
- **“Data-centric” lacks a unified benchmark**: Zha et al. (2023) note broad coverage but no unified experimental benchmark; DataComp provides a controlled benchmark in image–text contrastive learning (Gadre et al., 2023), and whether it transfers to language models remains to be tested.
- **Is quality vs. quantity a false dichotomy**: Halevy et al. (2009) and Bender et al. (2021) represent the two ends; the middle ground is “select data under a budget constraint” (Gadre et al., 2023; Sorscher et al., 2022), but the boundary of the trade-off is not settled.

## Citation boundaries

- Halevy et al. (2009): opinion piece, does not discuss data bias, privacy, or annotation quality.
- Groves & Lyberg (2010): centered on traditional sample surveys, does not directly address big data and non-probability samples; used for conceptual assessment, not numerical correction.
- Mayer-Schönberger & Cukier (2013): argumentative book for business and the public; N=all and “correlation is enough” have since been widely criticized and cannot serve as a methodological basis.
- Borgman (2015): based on scientific data practice in the mid-2010s, leans toward information studies and the sociology of science, does not address generative-model training data.
- Kaplan et al. (2020): based on models trained on web text around 2020, not guaranteed for instruction tuning or multimodal models.
- Hoffmann et al. (2022): depends on its fitting formulas and experimental setup, sensitive to data quality, architecture, and training method; “about 20 tokens” holds only in its setting.
- Muennighoff et al. (2023): based on a specific corpus and training recipe; returns to repeated training vary with data and model scale; “about 4 epochs” is its experimental conclusion.
- Sorscher et al. (2022): depends on the reference model and confidence estimates; pruning effects vary with task and model.
- Paul et al. (2021): the metric and pruning ratio depend on model and dataset; no universal optimal strategy is given.
- Feldman (2020): theoretical paper (STOC 2020); model and data-distribution assumptions are idealized; no direct engineering recipe.
- Gadre et al. (2023): conclusions target image–text contrastive learning and do not automatically apply to language-model data.
- Zha et al. (2023): broad coverage but no unified experimental benchmark; the performance numbers it cites cannot be compared directly.
- Bender et al. (2021): position paper (FAccT 2021), not a rejection of all large-model uses, and gives no evidence on the effects of alternatives.
- Gao et al. (2021): year 2021 per arXiv (seeds often say 2020); the corpus contains large amounts of web content and has bias and copyright disputes.
- Schuhmann et al. (2022): data contain only URLs, not the images; link rot, safety filtering, and copyright issues exist, and there is no item-by-item manual review.
- Soldaini et al. (2024): mainly English; filters and deduplication strategies change corpus composition; copyright and licenses were not checked one by one.
- Paullada et al. (2021): review mainly of computer vision and NLP, no unified quantitative evaluation metric.
- Torralba & Efros (2011): based on several visual datasets around 2010, cannot directly quantify bias in today's large-scale datasets.
- Shankar et al. (2017): targets visual datasets such as ImageNet and Open Images and specific labels; cannot be extrapolated directly to other modalities.
- Olteanu et al. (2019): mostly Western social-media platforms; no specific bias-correction formulas.
- Blondel et al. (2015): review of mobile phone call and location data around 2015.
- Birhane (2020): commentary (SCRIPTed 2020; year 2020 per Crossref; seeds often say 2021), not empirical research.
- Gebru et al. (2021): documentation template and process proposal, does not guarantee that the content filled in is true and complete.
- Northcutt et al. (2021): error rates are statistical estimates; mainly about classification benchmarks, not directly extrapolated to generative-model evaluation.
- Plank (2022): position/review paper, does not provide a unified multi-annotator modeling method.
