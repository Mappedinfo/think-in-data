# Complex systems and network data: how nodes and edges are made, how sampling and missingness change network statistics, and which conclusions you can and cannot draw

Answers “when using network data to study complex systems, what is a property of the system and what is a product of data construction and the observation process”. Read this when the user asks about network data sources, the definition of nodes and edges/boundaries, power laws and scale-free networks, network sampling, missing edges and network reconstruction, homophily and contagion, network statistical tests, or simulated vs. empirical data. For bias and ethics of platform data see also `data-limitations-and-bias.md` and `data-ethics-and-governance.md`.

## Core claims

1. **The first layer of choice in network data happens before analysis: who the nodes are, what counts as an edge, its direction and weight, and where the boundary is drawn determine the meaning of every later metric.** Newman (2010) puts the collection of network data, graph representation, measures, random graphs and configuration models, communities, and diffusion into a single framework; for the same set of recorded relations, changing the node (individual/organization/city/country), the edge (transaction/citation/communication/co-occurrence), the time window, or the threshold yields a different network. Inference: there is no “natural network”, only a “network constructed by some rule”; when reporting network data, the node–edge–boundary rules must be written alongside the results. Evidence strength: textbook and methodological consensus, not an empirical conclusion.

2. **A power law/scale-free claim is a statistical assertion, not a line that looks straight on a log–log plot; after rigorous testing most real networks do not fit a power law.** Barabási & Albert (1999) give a generative mechanism for power-law degree distributions using growth and preferential attachment; but whether a real network follows a power law needs a statistical test and cannot be judged from a log–log plot (Clauset et al., 2009). The method of Clauset et al. (2009) estimates the exponent by maximum likelihood, tests with the KS distance, and compares likelihoods with alternative distributions such as log-normal and exponential. Broido & Clauset (2019) retest nearly 1,000 real networks and find that only a small minority (about 4%) of degree distributions fit a power law, and most only in a limited tail. Inference: “hubs exist” and “the degree distribution is a power law” are two different things; do not use “scale-free” as the default label for complex networks. Evidence strength: the testing methods are mature; the empirical proportion behind “scale-free is rare” is still disputed.

3. **Sampling rewrites the basic statistics of networks: a subnetwork is usually not a miniature of the full network.** Stumpf et al. (2005) prove that when a scale-free network is sampled by vertices or edges at a finite rate, the subnetwork usually is no longer scale-free: sampling truncates the tail, and under small samples the degree distribution is approximately exponential; one must distinguish “the network itself is scale-free” from “an artefact of sampling”. Leskovec & Faloutsos (2006) compare sampling methods for large graphs and find that random-walk and forest-fire sampling preserve structural properties such as the degree distribution and paths reasonably well, but the effect depends on the graph type and the target statistic. Inference: report the sampling method and run sampling-sensitivity checks on key structural quantities; explaining away with “I only sampled part of it, so the conclusion still holds” does not stand. Evidence strength: mainly theoretical analysis and comparisons on specific large networks; conclusions differ by sampling mechanism.

4. **The observed network is almost always incomplete, missing edges are not random noise, and reconstructing them is a statistical inference problem with assumptions.** Clauset et al. (2008) fit networks with hierarchical random graphs (HRGs) and predict unobserved connections, based on the hierarchical modular structure often seen in protein and social networks; but the model assumes the network has hierarchical modularity, and it works less well on networks without that structure. Cimini et al. (2019) review the statistical physics of real networks: from maximum entropy and exponential random graph models (ERGMs) to configuration models and null models, stressing that network structure must be compared with a null model rather than described by descriptive metrics alone. Inference: the missingness mechanism may be related to the network formation mechanism; treating unobserved edges as absent systematically underestimates some structures. Evidence strength: methodological literature and reviews; reconstruction performance depends on model assumptions and validation.

5. **Homophily and contagion are generally indistinguishable in cross-sectional network data; a network–behavior correlation cannot be read as “influence”.** Shalizi & Thomas (2011) argue that in observational social-network research, “similar people connect” (homophily) and “connected people influence each other” (contagion) both produce the same network–behavior correlation, so causal influence is generally unidentifiable from cross-sectional data; longitudinal data, instrumental variables, or experiments are needed. Boundary: the paper does not deny that influence exists but points out identification conditions; cross-sectional correlation can only be descriptive evidence. Inference: before saying “your friends are fat so you are fat” or “information contagion in the network causes behavior change”, ask whether the design can rule out homophily. Evidence strength: theoretical argument, consensus in network causal inference; actual identification remains difficult.

6. **Null models are the control group of network analysis: without comparison to an appropriate random graph/configuration model, communities, rich clubs, and degree correlations are not findings.** Cimini et al. (2019) stress that structure such as degree correlations, communities, and rich clubs must be compared with null models; the random graphs and configuration models of Newman (2010) provide the baseline. Nodes and edges in network data are not independent, so the i.i.d. assumptions of ordinary statistics (means, proportions, regression) do not hold; permutation tests, network-sampling inference, and similar tools are needed (Kolaczyk & Csárdi, 2014). Inference: computing modularity, assortativity, or centrality and drawing conclusions is the same as having no control; state what the null model preserves and what it destroys. Evidence strength: methodological consensus; the specific choice of null model is contested.

7. **Network data sources are not neutral “collection”: platforms, carriers, and bibliographic databases each have coverage bias and institutional boundaries.** Olteanu et al. (2019) systematically sort the biases of social-media data across generation, selection, filtering, and interpretation: platform users do not represent the population, recommendation algorithms and content moderation change visible relations and content, and research-ethics boundaries are involved. Blondel et al. (2015) review the analysis of mobile phone data: it can study population mobility, social networks, and public services, but has limitations in coverage rate, single-carrier coverage, user-group sampling bias, privacy, and data access. Inference: when constructing a network from a platform API or mobile-phone data, first ask “who is not in the data and which edges are invisible because of platform rules”—this determines the boundary of generalization. Evidence strength: reviews and surveys, covering Western platforms and mobile-phone data around 2015.

8. **Simulation can test whether a hypothesized mechanism produces such a structure; it cannot prove that the real system uses that mechanism.** The preferential-attachment model of Barabási & Albert (1999) is an idealized generative mechanism: it shows that growth and preferential attachment can produce power laws, not that all real networks' power laws come from it. Several different mechanisms can fit similar degree distributions, and empirical data need appropriate tests and comparison with alternative distributions (Clauset et al., 2009); rigorous retesting further shows that power laws are not widespread in real networks (Broido & Clauset, 2019). Simulation is also often used to reproduce a set of “stylized facts”: reproducing several empirical regularities at once only shows that the model is compatible with the facts, not that the mechanism is true. Inference: simulation can serve as a possibility proof and a parameter-calibration tool, not as empirical validation; report simulated and empirical data separately and clearly. Evidence strength: methodological consensus + field experience.

## How to use this when giving advice

**The user wants to build/evaluate a network dataset**
- Write the network specification first: nodes, edges, direction, weights, time window, boundary, threshold, source, collection date, and missingness rules (Newman, 2010) [Experience].
- Ask about source bias first: do platform users represent the population, are visible relations changed by recommendation/moderation (Olteanu et al., 2019); for mobile/carrier data watch for single-carrier coverage and coverage rate (Blondel et al., 2015).
- Do construction sensitivity: after changing the threshold, time window, or boundary, do the key metrics and conclusions flip; conclusions that hold at only one threshold must be flagged [Experience].
- Keep the raw edge list and snapshots, and record cleaning and deduplication steps; network data must be reproducible too (Kolaczyk & Csárdi, 2014) [Experience].

**The user asks “is my network scale-free/a power law”**
- Do not judge by histogram or log–log plot: maximum-likelihood exponent + KS test + likelihood-ratio comparison with alternatives such as log-normal and exponential (Clauset et al., 2009).
- Report sample size, the fitted tail range, and uncertainty; “fits a power law” is sensitive to sample size and tail choice (Clauset et al., 2009).
- Do not write “many hubs” as “scale-free”; under rigorous testing the share of real networks fitting a power law is low (Broido & Clauset, 2019).
- If there is sampling or truncation, state its effect on the degree distribution first (Stumpf et al., 2005).

**The user sampled part of a network and asks whether it can be extrapolated back**
- There is no universally optimal sampling method: random walk and forest fire are better at preserving the degree distribution and paths, but it depends on graph type and target statistic (Leskovec & Faloutsos, 2006).
- Report the sampling mechanism and target statistic together, and check metric stability at different sampling fractions (Stumpf et al., 2005; Leskovec & Faloutsos, 2006).
- For quantities sensitive to sampling such as degree distribution, path length, and centrality, avoid treating subnetwork numbers as full-network numbers (Stumpf et al., 2005).

**The user asks about missing edges / whether the whole network can be completed / inferring unobserved connections**
- Treat “missing” as a statistical problem: state the observation mechanism first (which edges are easily recorded, which are not), then choose a model (Clauset et al., 2008; Cimini et al., 2019).
- When using methods such as hierarchical random graphs (HRGs) for link prediction, test the hierarchical-modularity assumption and hold out edges for validation (Clauset et al., 2008).
- Compare with null-model/maximum-entropy baselines and report assumptions and uncertainty (Cimini et al., 2019).
- Do not treat completed edges as observed facts; a completed network is an inference, and the original network must be kept [Experience].

**The user asks “friends in the network are similar—is that mutual influence/contagion”**
- In cross-sectional data homophily and contagion are generally indistinguishable (Shalizi & Thomas, 2011); without longitudinal, instrumental-variable, or experimental design, write correlation/description only, not influence.
- For causal claims, prefer longitudinal panels, exogenous shocks, instrumental variables, or randomized experiments (Shalizi & Thomas, 2011).
- Explicitly discuss “homophily vs. contagion” as alternative explanations in the paper [Experience].

**The user asks “are communities/centrality/rich clubs/degree correlations reliable”**
- Pair each structural metric with a null model that preserves the degree sequence or other features, and see whether the observed value deviates significantly from it (Cimini et al., 2019).
- Network data do not satisfy i.i.d.; ordinary standard errors and significance tests do not apply; use permutation, resampling, or network statistical methods (Kolaczyk & Csárdi, 2014).
- Report algorithm parameters and randomness alongside structural conclusions (e.g., do not rest a community-detection conclusion on a single partition) [Experience].

**The user runs complex-system simulations and asks “is the model right”**
- Simulation is a possibility proof for a mechanism, not empirical validation; write “the model can produce this structure” separately from “the real system uses this mechanism” (Barabási & Albert, 1999; Clauset et al., 2009).
- Several mechanisms can fit the same statistic; compare across several empirical networks, several statistics, and alternative models (Broido & Clauset, 2019) [Experience].
- Release simulation code, parameters, and random seeds; report simulated and empirical data in separate tables [Experience].

## Common misconceptions

| Common claim | How the field sees it | Basis |
|---|---|---|
| The log–log plot looks straight, so it is a power law | Fit by maximum likelihood, run a KS test, and compare likelihoods with alternative distributions | (Clauset et al., 2009) |
| Most networks are scale-free | Under rigorous testing only a minority fit a power law; hubs are common, but that does not equal a power law | (Broido & Clauset, 2019) |
| A sampled subnetwork represents the original network | Sampling truncates the tail and changes the degree distribution; the sampling method also affects paths and other structure | (Stumpf et al., 2005; Leskovec & Faloutsos, 2006) |
| Edges not observed in the network do not exist | Missing edges are common and mechanism-dependent; reconstruction is inference with assumptions that must be validated | (Clauset et al., 2008; Cimini et al., 2019) |
| Similar friends show mutual influence | In cross-sectional data homophily and contagion are generally indistinguishable | (Shalizi & Thomas, 2011) |
| Computed communities/rich clubs are objective structure | Without comparison to a null model it is not a finding | (Cimini et al., 2019) |
| Nodes are independent, so ordinary statistical tests apply | Network data have dependency structure; the i.i.d. assumption does not hold | (Kolaczyk & Csárdi, 2014) |
| Reproducing the degree distribution in simulation proves the mechanism | Several mechanisms can produce similar structure; simulation is not empirical validation | (Barabási & Albert, 1999; Clauset et al., 2009; Broido & Clauset, 2019) |
| A platform social network is a social network | Platform users do not represent the population, and visible relations are shaped by recommendation and moderation | (Olteanu et al., 2019; Blondel et al., 2015) |
| A node's degree is a natural attribute | Nodes, edges, and boundaries are defined first; metrics acquire meaning afterwards | (Newman, 2010) |

## Controversies and frontiers

- **Are scale-free networks universal**: rigorous statistical tests suggest only a minority of networks fit a power law (Broido & Clauset, 2019); another camp stresses that heavy tails and hubs are widespread in real networks. The debate depends on the definition of “scale-free”, dataset choice, and test standards; the consensus is that degree heterogeneity and hubs exist, while whether the power law is widespread and whether the label is still useful is contested.
- **Can network sampling bias be corrected**: theory shows that sampling changes the degree distribution (Stumpf et al., 2005), and there are sampling methods that preserve structure better (Leskovec & Faloutsos, 2006), but how to infer full-network statistics from an observed subnetwork still has no reliable general solution for arbitrary real networks; a frontier.
- **Reconstructing missing edges**: hierarchical random graphs (Clauset et al., 2008) and statistical-physics/maximum-entropy methods (Cimini et al., 2019) can both predict missing edges, but the true missing edges are unobservable and evaluation mostly relies on held-out edges; which model is better depends on the network mechanism and is undecided.
- **Causal identification of homophily and contagion**: longitudinal data, instrumental variables, and experimental designs can identify influence (Shalizi & Thomas, 2011), but such data are rare, and many published network studies remain cross-sectional; causal claims must be checked design by design.
- **Simulation vs. empirical**: generative models can explain a degree distribution without being the true mechanism (Barabási & Albert, 1999); calibrating empirical data with simulation is still a methodological frontier with no unified standard.
- **New developments not covered by the reference table**: dynamic/temporal networks, multilayer networks, and graph neural networks are outside the coverage of the above textbooks and reviews (Newman, 2010; Kolaczyk & Csárdi, 2014); related judgments are preliminary only.

## Citation boundaries

- Barabási & Albert (1999): idealized generative mechanism; whether real networks fit a power law needs testing, not just a log–log plot, and it cannot be used to assert “all networks are scale-free”.
- Broido & Clauset (2019): conclusions depend on dataset choice and test standards; “about 4%” applies only to that set of networks and that set of standards, and does not deny degree heterogeneity or the existence of hubs.
- Clauset et al. (2009): the method depends on sample size and tail choice; cannot prove a generative mechanism.
- Stumpf et al. (2005): theoretical/simulation analysis, for random vertex sampling; other mechanisms such as edge sampling give different conclusions.
- Leskovec & Faloutsos (2006): comparison based on specific large real networks; sampling performance depends on graph type and target statistic.
- Clauset et al. (2008): the model assumes the network has hierarchical modularity; performance is limited on networks without hierarchical structure.
- Cimini et al. (2019): statistical-physics review, leaning toward network structure and null models, does not cover deep learning.
- Newman (2010): textbook (2010 edition), does not cover later graph neural networks and large models.
- Shalizi & Thomas (2011): theoretical paper, does not deny that influence exists, only points out identification conditions.
- Kolaczyk & Csárdi (2014): R textbook, focused on static networks; does not cover temporal/spatial networks or graph neural networks.
- Olteanu et al. (2019): review mostly Western social-media platforms; no specific bias-correction formulas.
- Blondel et al. (2015): review of mobile phone call and location data around 2015; does not cover later changes in positioning accuracy and platform data.
