# AI data and benchmarks: how training corpora, annotated data, and evaluation sets are made, and how far their scores can be trusted

This answers questions about pretraining corpora, annotated and preference data, and the construction, quality, contamination, and licensing of benchmarks. Read it when the user asks “Is this dataset reliable?”, “Can I trust leaderboard scores?”, or “How should I set data mixtures and filtering?” For “more data is better” and scaling laws see `data-quantity-vs-quality.md`; for governance details on data licensing and copyright see `data-ethics-and-governance.md`.

## Core claims

1. **A pretraining corpus is not “the internet” but the output of cleaning, filtering, and deduplication pipelines.**
   The Pile documents the source composition and deduplication method of roughly 800 GB across 22 subsets (academic, code, web, dialogue, etc.) (Gao et al., 2021);
   Dolma releases a roughly 3 trillion-token English corpus, recording source by source (Common Crawl, academic, code, books, Reddit, etc.) plus the filtering and deduplication pipeline,
   with tools and data documentation (Soldaini et al., 2024); LAION-5B's 5.85 billion image–text pairs come from Common Crawl and are then filtered with CLIP
   (Schuhmann et al., 2022). Every added threshold, deduplication pass, and language or safety filter decides “what stays in the training set.” Evidence strength:
   the builders' own documented pipelines, a domain consensus; corpus composition is a design choice, not a random sample of a population.

2. **Large corpus scale does not mean representativeness: who is included and who is filtered out is a value judgment, not a neutral fact.**
   Web text is shaped by crawl rules, site structure, and platform user composition and cannot be treated as a random sample of “human language” (Bender et al., 2021); every step from
   conception to use of a dataset embeds value judgments, and the evaluation of data and benchmarks also carries representativeness, contamination, and “useful = true” circularity (Paullada et al., 2021).
   The Pile is an English-text corpus (Gao et al., 2021), and Dolma is also explicitly English-dominant (Soldaini et al., 2024) — Anglophone web and
   academic text is systematically overrepresented. Implication: before asking “is the corpus big enough?”, ask whom it covers and whom it omits. Evidence strength: critical position papers and reviews;
   that web corpora are not demographically representative is a scholarly consensus, while the size of the bias varies by corpus.

3. **The category system and image sources of annotated data freeze a way of seeing the world into the dataset.**
   ImageNet organizes classes along the WordNet hierarchy and relies on crowdsourced annotation, with images drawn from search engines and Flickr; both its category system and its sources carry selection bias
   (Deng et al., 2009); COCO centers on more than 300,000 images and 80 everyday object categories, emphasizing non-iconic scenes and multi-task annotation, and is aimed at everyday scenes rather than
   professional imagery (Lin et al., 2014). Cross-dataset experiments show that a model trained on one dataset drops significantly when moved to another, and dataset names
   carry implicit sampling and photographic bias (Torralba & Efros, 2011); “global” vision datasets severely undersample Global South countries, and model accuracy drops in those
   regions (Shankar et al., 2017). Evidence strength: empirical audits of specific datasets; bias is consensual, its size varies with dataset and labels.

4. **Crowdsourced annotation can approach expert quality at low cost, provided redundancy, quality control, and task fit.**
   Snow et al. (2008) use Mechanical Turk for non-expert annotation and find that majority voting approaches expert quality on several large-scale natural language tasks, but depends on
   reasonable redundancy and quality control; SQuAD's 100,000+ questions were written by crowd workers from Wikipedia paragraphs, with answers extracted as spans
   (Rajpurkar et al., 2016). Boundary: these tasks are mainly classification, sentiment, and extractive reading comprehension; annotation requiring professional judgment (medical, legal, geographic
   interpretation) cannot be assumed to be replaceable by crowdsourcing. Practice: multiple annotators plus agreement metrics (Cohen, 1960; Hayes & Krippendorff, 2007), and treat agreement as
   quality-control evidence, not proof of correctness. Evidence strength: empirical studies with limited task coverage.

5. **Human labels are not gold: preference data label values, and test labels are both erroneous and variable.**
   Reinforcement learning from human feedback (RLHF) preferences come from particular annotators and guidelines: InstructGPT
   first collects human demonstrations for supervised fine-tuning, then trains a reward model on preference rankings and applies proximal policy optimization (PPO); the 1.3-billion-parameter
   InstructGPT outperforms the 175-billion-parameter GPT-3 on human preference evaluation (Ouyang et al., 2022); the Helpful and Harmless preference
   annotation likewise depends on annotators and red-teaming (Bai et al., 2022). Human labels are themselves variable: the same text can have multiple reasonable annotations (Plank, 2022);
   test sets also contain a substantial share of label errors, and correcting them noticeably changes model accuracy and rankings (Northcutt et al., 2021). Agreement metrics show only that
   annotators agree with one another, not that they are correct (Cohen, 1960; Hayes & Krippendorff, 2007). Evidence strength: error rates are statistical estimates, not item-by-item verification.

6. **A benchmark is a measuring instrument: it has construct coverage, saturation, and contamination problems, and a high score does not imply strong capability.**
   MMLU uses 57 subjects and about 16,000 multiple-choice questions from exams and textbooks to measure “massive multitask understanding”; even the largest GPT-3 at the time fell far short of
   human expert level (Hendrycks et al., 2020); GLUE unifies transfer evaluation with 9 tasks plus a diagnostic set, and later saturated and went through version updates
   (Wang et al., 2018); SQuAD scores extractive reading comprehension with exact match and token overlap (Rajpurkar et al., 2016). Static benchmarks get gamed, overfit,
   and contaminated, producing an “evaluation crisis”; Dynabench argues for dynamic “human-in-the-loop” evaluation (Kiela et al., 2021); the training corpora of large language models (LLMs)
   may already contain benchmark samples, so contamination levels should be reported for every benchmark (Sainz et al., 2023). Choosing a metric is in fact operationalizing
   “capability” and involves value judgments; it should be tested for
   construct validity like any measure (Jacobs & Wallach, 2021). Evidence strength: contamination and saturation are consensus problems; how much any given benchmark is affected is still debated.

7. **Contamination and leakage come from the data pipeline, not a model defect: when training corpus and test set share a source, offline scores are inflated.**
   In data mining, “leakage” means training and evaluation use information unavailable at prediction time (Kaufman et al., 2012); a systematic review of machine-learning science
   shows that leakage patterns such as improper preprocessing, feature selection, and splitting are widespread (Kapoor & Narayanan, 2023). In the LLM era, pretraining corpora may contain
   benchmark samples (Sainz et al., 2023); The Pile also raises questions about data licensing and contamination (Gao et al., 2021). Practice: split by document, URL,
   source, and time, run n-gram overlap checks, and report the decontamination procedure. Evidence strength: leakage mechanisms are consensus; how much a given benchmark is contaminated can only be estimated with access to the training corpus.

8. **Data quality filtering and mixtures often matter more for model performance than simply adding volume; DataComp turned this into a controlled experiment.**
   DataComp fixes the compute budget and compares curation methods — filtering, deduplication, CLIP score, etc. — on 12.8B image–text pairs, finding that data quality and selection strategy strongly affect
   downstream performance (Gadre et al., 2023). Documentation, deduplication, and filtering are common practice in The Pile and Dolma (Gao et al., 2021;
   Soldaini et al., 2024); data-centric AI shifts the focus from model architecture to training data, labels, and evaluation data (Zha et al., 2023). Boundary:
   DataComp's conclusions concern image–text contrastive learning and do not automatically transfer to language models; systematic evidence on mixtures, synthetic data, and the “data wall” is thin
   in the reference list, and tuning mixture ratios on a validation set, running ablations, and reporting the mixture is practitioner practice [Experience]. See `data-quantity-vs-quality.md` for more.

9. **Data licensing and copyright are part of the dataset, not something to think about after the data arrive.**
   The boundaries of The Pile, LAION-5B, and Dolma all point to the same thing: being openly available does not mean rights are cleared item by item, and web content carries copyright and safety risks
   (Gao et al., 2021; Soldaini et al., 2024); LAION releases only URLs and does no item-by-item human review (Schuhmann et al., 2022). Value judgments across the dataset lifecycle
   enter the model and should also enter the documentation (Paullada et al., 2021; Gebru et al., 2021; Bender & Friedman, 2018).
   For legal and ethical boundaries see `data-ethics-and-governance.md` and `data-protection-by-region.md`.

## How to use this when giving advice

**The user asks “Is this pretraining / image–text dataset reliable?”**
- Read the data documentation first: source composition, subsets, filtering and deduplication, language and domain coverage, license, version and snapshot date (Gao et al., 2021; Soldaini et al.,
  2024; Schuhmann et al., 2022); if documentation fields are missing, treat them as missing [Experience].
- Do not assume “open corpora” have cleared rights: open availability is not item-by-item licensing (Gao et al., 2021; Schuhmann et al., 2022; Soldaini et al.,
  2024); for legal questions refer to `data-ethics-and-governance.md` and `data-protection-by-region.md`.
- Check whether coverage matches your target language, domain, and population; web corpora are not population samples (Bender et al., 2021; Paullada et al., 2021).
- For URL-only datasets such as LAION, check link rot, snapshots, and safety filtering (Schuhmann et al., 2022); fix a reproducible snapshot before training [Experience].

**The user asks “Can I trust leaderboard scores / which benchmark should I use?”**
- Check the construct first: does this benchmark measure knowledge recall, reasoning, or task transfer? Where do the items come from? (Hendrycks et al., 2020; Wang et al., 2018;
  Rajpurkar et al., 2016)
- Check contamination and leakage: could the training corpus contain test items, and was a contamination procedure reported? (Sainz et al., 2023; Kaufman et al., 2012;
  Kapoor & Narayanan, 2023); do not claim cleanliness just because “I didn't see it.”
- Check the labels: sample human re-verification, estimate the error rate, and report results before and after correction (Northcutt et al., 2021) and annotation disagreement (Plank, 2022).
- A single static leaderboard saturates: combine multiple benchmarks, human baselines, and dynamic/adversarial evaluation (Wang et al., 2018; Kiela et al., 2021); this is a measurement issue, not a
  ranking issue (Jacobs & Wallach, 2021).
- Confine “scores” to the benchmark distribution: a score like MMLU cannot be directly extrapolated to real task ability (Hendrycks et al., 2020).

**The user wants to build an annotated dataset / RLHF preference data**
- Write down the annotation manual, who the annotators are, and how they are trained and spot-checked; give annotators enough information and keep an “uncertain” option (Snow et al., 2008; Ouyang et al.,
  2022; Bai et al., 2022).
- Use multiple annotators and agreement metrics (Cohen, 1960; Hayes & Krippendorff, 2007), but do not treat agreement as correctness; for tasks with multiple valid answers, keep the annotation distribution
  instead of flattening it with majority vote (Plank, 2022).
- Do not replace experts with crowdsourcing for tasks requiring professional judgment: Snow et al. (2008) is limited to ordinary classification and sentiment tasks.
- Publish a data card / data statement: Gebru et al. (2021), Bender & Friedman (2018), Pushkarna et al. (2022); record sources, annotators,
  use limits, and known bias.
- Underestimating data work causes “data cascades”: upstream sampling and annotation problems amplify downstream (Sambasivan et al., 2021).

**The user asks “How should I set data mixtures, cleaning, and filtering?”**
- Fix the compute and evaluation budget first, then compare filtering, deduplication, similarity-score strategies, etc. (Gadre et al., 2023); do not compare results obtained with different budgets.
- Deduplicate first (document-level and near-duplicate), then run quality and safety filtering; record each step's thresholds and retained counts (Soldaini et al., 2024;
  Gao et al., 2021) [Experience].
- Tune mixture ratios by source against the validation set, run ablations, and write them into the data card; there is no universal recipe (Zha et al., 2023) [Experience].
- Synthetic data and the “data wall” are outside this reference list, and systematic conclusions remain preliminary; do not treat synthetic data as “free scale” [Experience].
- If the discussion is “is more better”, move to `data-quantity-vs-quality.md` (scaling laws, pruning, and data-constrained training).

## Common misconceptions

| Common claim | How the field sees it | Basis |
|---|---|---|
| Large corpus scale means it represents the real world | Coverage is determined by sources, filtering, and deduplication; web text is not a random sample of people or language | (Bender et al., 2021; Paullada et al., 2021) |
| Common Crawl is “the whole internet” | It is shaped by crawling, robots, sites, and filtering; builders also run language identification, quality, and safety filtering | (Schuhmann et al., 2022; Soldaini et al., 2024) |
| Crowdsourced annotation is always worse than experts | Majority voting approaches experts on classification, sentiment, and extraction tasks, but needs redundancy and quality control | (Snow et al., 2008; Rajpurkar et al., 2016) |
| High annotation agreement means the labels are right | kappa/alpha measure agreement, not correctness — especially for tasks with multiple valid answers | (Cohen, 1960; Hayes & Krippendorff, 2007; Plank, 2022) |
| Test-set labels are gold | Common benchmark test sets contain substantial label errors; correcting them changes rankings | (Northcutt et al., 2021) |
| High leaderboard score = strong model capability | Benchmarks have construct coverage, saturation, contamination, and label noise; bring a measurement-validity lens | (Hendrycks et al., 2020; Wang et al., 2018; Sainz et al., 2023; Jacobs & Wallach, 2021) |
| RLHF preferences are “human values” | They are a preference sample from particular annotators, guidelines, and evaluation protocols | (Ouyang et al., 2022; Bai et al., 2022; Plank, 2022) |
| The model never saw the test set, so there is no contamination | Contamination can come from pretraining corpora, near-duplicates, and indirect leakage; detect and report it | (Sainz et al., 2023; Kaufman et al., 2012; Kapoor & Narayanan, 2023) |
| More data is always better | Quality, filtering, and mixtures often matter more; DataComp compares curation methods under a fixed budget | (Gadre et al., 2023) |
| Open-source corpora have no copyright issues | Open availability is not item-by-item clearance; URL-only datasets also suffer link rot | (Gao et al., 2021; Schuhmann et al., 2022; Soldaini et al., 2024) |

## Controversies and frontiers

- **How bad is benchmark contamination**: Sainz et al. (2023) argue that contamination should be reported for every benchmark; the actual contamination rate depends on access to the training corpus, and detection methods are
  not standardized. There is no consensus on “can static benchmarks still be used?”
- **Are dynamic benchmarks the solution**: Kiela et al. (2021) argue for human-in-the-loop adversarial evaluation; the cost is continuous human effort, and models eventually adapt to adversarial examples as well. Defenders of static benchmarks emphasize reproducibility and comparability.
- **Label “error” or “variation”**: Northcutt et al. (2021) treat disagreement as correctable error, while Plank (2022) treats it as a distribution to preserve;
  the former fits factual tasks better, the latter subjective tasks, and there is no unified evaluation standard.
- **Data mixtures and synthetic data**: DataComp (Gadre et al., 2023) is a controlled experiment on image–text contrastive learning; systematic evidence on language-model mixtures, synthetic-data returns,
  and the “data wall” is missing from the reference list — this is frontier work, and conclusions can only be preliminary.
- **Universality of RLHF preferences**: preference data in Bai et al. (2022) and Ouyang et al. (2022) come from specific annotator groups; cross-cultural and cross-lingual
  stability remains an open question.

## Citation boundaries

- Gao et al. (2021): arXiv year taken as 2021 (seeds often write 2020); The Pile contains web content, with both bias and copyright controversies; the composition numbers apply only to that version.
- Schuhmann et al. (2022): LAION-5B releases only URLs, not original images, and has no item-by-item human review; link rot, safety filtering, and copyright issues cannot be masked by
  the word “open”.
- Soldaini et al. (2024): Dolma is English-dominant; filters and deduplication strategies change corpus composition; copyright and licenses were not checked item by item.
- Deng et al. (2009): ImageNet's category system and image sources (search engines, Flickr) carry the selection bias of their time; not equal to today's image distribution.
- Lin et al. (2014): COCO is mostly everyday objects and scenes, not covering professional imagery such as medical or remote sensing; split versions get updated.
- Snow et al. (2008): tasks are mainly classification and sentiment, relying on the crowdsourcing platform and task design; cannot be generalized to annotation requiring professional judgment.
- Rajpurkar et al. (2016): SQuAD is Wikipedia-based and language-limited; exact match and token overlap carry annotation and answer ambiguity.
- Wang et al. (2018): GLUE later saturated and saw a version update (SuperGLUE); construct coverage is limited; the year follows the table's 2018 (ICLR 2019 is often cited as 2019).
- Hendrycks et al. (2020): the year follows arXiv's 2020 (ICLR 2021 is often cited as 2021); items come from exams and textbooks, mixing knowledge recall and reasoning.
- Ouyang et al. (2022), Bai et al. (2022): arXiv preprints; depend on large amounts of human annotation and particular annotators; preference evaluation is subjective.
- Northcutt et al. (2021): error rates are statistical estimates, not item-by-item verification; focused on classification benchmarks, not directly extrapolated to generative models.
- Sainz et al. (2023): only about contamination, not capability; detection depends on the availability of benchmarks and training corpora.
- Kiela et al. (2021): depends on continuous human effort; adversarial data are re-adapted to by models.
- Gadre et al. (2023): conclusions concern image–text contrastive learning and do not automatically apply to language models.
- Plank (2022): a position/review paper, not providing a unified multi-annotation modeling method; Paullada et al. (2021) is a review and does not provide unified quantitative metrics.
- Bender et al. (2021): a position paper, not a rejection of all large-model uses.
- Jacobs & Wallach (2021): discusses construct validity for fairness measurement, not an operations manual for benchmark design.
