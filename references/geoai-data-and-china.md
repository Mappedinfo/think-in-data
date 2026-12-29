# Geospatial data and Chinese data standards: how to assess uncertainty in spatial data, and what rules govern geospatial data work and maps of China

This answers questions about spatial data quality and uncertainty, remote sensing / land-cover accuracy assessment, spatial cross-validation and leakage, scale and the modifiable areal unit problem (MAUP), gaps in China's OpenStreetMap (OSM), and China's standard maps, data sources and definitions, coordinate systems, and data security compliance. Read it when the user asks “Can I use this map / this spatial dataset?”, “How do I do spatial cross-validation?”, “How do I draw a map of China?”, “Where do Chinese data come from?”, or “How do I convert coordinates?” For types and definitions of urban data see `urban-data.md`; for privacy and governance see `data-ethics-and-governance.md`; for data protection rules by jurisdiction see `data-protection-by-region.md`.

## Core claims

1. **Uncertainty in spatial data is multidimensional and propagates along the analysis chain: position, attribute, time, and relations can all be wrong.**
   Zhang & Goodchild (2002) distinguish uncertainty in position, attribute, time, and relations, introduce representation and propagation methods such as probabilistic, fuzzy, and evidence approaches, and argue for
   explicitly building uncertainty into geographic information system (GIS) data models and analysis workflows. Heuvelink (1998) uses random-field error models to characterize input uncertainty and shows how error
   propagates through spatial operations and environmental models; it can be quantified with Taylor approximation or Monte Carlo simulation, and the result depends on
   model nonlinearity and the spatial correlation structure of input errors. Implication: the lines and classified polygons on a map are not certain facts but estimates with error distributions. Evidence strength:
   two classic monographs, consensus in GIScience; does not address predictive uncertainty in deep learning.

2. **Accuracy assessment of remote sensing and land cover must rest on probability sampling and area weighting; a high confusion-matrix diagonal does not mean accurate area estimates.**
   Olofsson et al. (2014) “good practices”: obtain reference data by probability sampling (stratified random recommended), use a confusion matrix to
   estimate user accuracy, producer accuracy, and overall accuracy weighted by the mapped area of each stratum, and use error adjustment to obtain unbiased area estimates with confidence intervals. Convenience
   samples or casually labeled validation points cannot be used to estimate area, because the sampling probability differs by class; the quality and spatiotemporal consistency of the reference data are prerequisites. Evidence strength: methodological
   consensus in remote-sensing accuracy assessment; sensitive to the classification scheme and reference data quality.

3. **Spatial autocorrelation defeats random cross-validation: neighboring samples are correlated, the test set has “seen” the training set, and accuracy is overestimated.**
   With data that have spatial, temporal, hierarchical, or phylogenetic structure, random splits make training and test samples correlated, leading to overly optimistic generalization estimates; use block
   or leave-one-region-out splitting strategies (Roberts et al., 2017). A comparison of large-scale ecological mapping models shows that the high accuracy under random cross-validation drops sharply under spatially independent validation
   (Ploton et al., 2020). This leakage is the same as the reproducibility problem in machine-learning science (Kapoor & Narayanan, 2023). Evidence strength:
   methodological consensus; block size and splitting scheme must be chosen according to the data's correlation structure, and there is no automatic algorithm.

4. **Scale and zoning are not neutral: change the grid, the administrative division, or the aggregation unit, and the statistics change (MAUP).**
   Openshaw (1984) proposed the modifiable areal unit problem (MAUP): statistical units are not natural units, and aggregation results depend on both unit size (scale effect) and zoning (zone effect). The same
   individual-level data can yield different correlations, different scaling exponents, and different heatmap layers under different administrative or grid aggregations; analysts should test the sensitivity of conclusions
   to the unit partition. Evidence strength: classic monograph, consensus; not applicable to individual-level data.

5. **China's OpenStreetMap (OSM) road network and points of interest (POI) are incomplete and vary widely by region: positional accuracy can be good, but “not mapped” is the main problem.**
   OSM is volunteered geographic information (VGI) contributed by volunteers. Zheng & Zheng (2014), using Baidu Maps as the reference: from 2011 to 2013, over 94% of China's area was “incomplete” with few or no features; Beijing and Shanghai were the most complete; about 71% of OSM data were sparser than
   Baidu's, and on average about 66% of the data were accurate. Zhang et al. (2015) used the road networks of 340 prefecture-level cities in May 2014
   and found road density higher in the east than the west and pronounced differences in type diversity; Han et al. (2025)'s 2014–2020 multi-scale assessment shows significant quality differences at provincial and
   municipal scales, with road-length completeness, road-name and POI-name attribute completeness, and POI update frequency all among the evaluation indicators. Implication: when using OSM for road-network or POI
   analysis in China, first check coverage and attribute completeness for the target city and feature type; do not assume “if it's in the city, it's all there.” Evidence strength: the numbers above are historical;
   current gaps must be reassessed with current data.

6. **Maps of China must represent the standard territorial map in full: Taiwan Island (Taiwan Province), the South China Sea islands, Diaoyu Island and its affiliated islands, Chiwei Yu, the Zangnan region, the Aksai Chin region, and so on must not be omitted, misdrawn, or covered; public use requires a map approval number or submission for review.**
   Taiwan is an inalienable part of China's territory, and the Zangnan region is Chinese territory; content representation on public maps follows the Specifications for Content Representation on Public Maps
   (MNR, 2023). The compilation, review, publication, exhibition, and internet map services of maps are governed by the Regulations on Map Administration, and public maps must be submitted for review and
   obtain a map approval number in accordance with the law (State Council, 2015); the basic systems for surveying and mapping activities, geodetic datums, and map administration are set out in the Surveying and Mapping Law of the People's Republic of China (NPCSC, 2017).
   Practice: use standard maps from the Ministry of Natural Resources or Tianditu as basemaps; boundaries in global datasets (Natural Earth, GADM, OSM, etc.) may not match China's official standard map —
   check against the standard map before use, and replace or correct to China's standard territorial map before public release [Experience]. Evidence strength: regulations and departmental specifications; no fabricated specific
   discrepancy cases or numbers are given here.

7. **The sources and definitions of Chinese geospatial data must be “aligned” by the analyst: official sources are clear, but administrative divisions, statistical definitions, and data completeness change.**
   Common official sources: censuses and yearbooks of the National Bureau of Statistics; the Ministry of Natural Resources (MNR), Tianditu, and the National Catalogue Service for Geographic Information; the National Earth System Science Data Center
   [Experience]. Definition issues include: changes in administrative divisions and codes (county-to-district conversions, mergers, renamings), differing definitions of urban area / municipal districts / permanent resident population (Zhou & Ma, 2005),
   Hong Kong, Macau, and Taiwan listed separately or missing in some national statistics, and incomplete data for some regions [Experience]. Practice: fix the administrative division version and indicator definitions first; for cross-year comparisons
   build code mappings and flag breaks; state missingness instead of forcing a fill [Experience]. Evidence strength: Zhou & Ma is a systematic assessment of Chinese city population definitions around 2000; specific table notes and coverage are governed by the latest official releases.

8. **The coordinate system is part of the data: CGCS2000 is the statutory geodetic coordinate system, and WGS84 and the GCJ-02/BD-09 of internet maps cannot be overlaid interchangeably.**
   The Surveying and Mapping Law provides for the national geodetic datum and coordinate systems (NPCSC, 2017); the China Geodetic Coordinate System 2000 (CGCS2000) is China's current statutory geodetic coordinate system. Three systems are common in practice: the World Geodetic System 1984 (WGS84) used by global navigation satellite systems (GNSS)/GPS; the GCJ-02 offset coordinates used by internet maps such as Amap and Tencent; and BD-09 used by Baidu Maps.
   WGS84 and CGCS2000 are close at ordinary accuracy but have different datum definitions and must not be treated as the same system without verification; GCJ-02/BD-09 and WGS84 have a nonlinear
   offset, so direct overlay misaligns them [Experience]. Practice: confirm each dataset's coordinate reference system (CRS) and axes first,
   harmonize to the target CRS before analysis; use reliable transformation parameters and keep a control-point error report; when publishing basemaps externally, comply with platform terms and map administration rules [Experience].
   Evidence strength: the statutory status of coordinate systems has a legal basis; internet coordinate offsets are industry practice, with platform and official statements governing.

9. **Data security and compliance are part of geospatial data work: the Surveying and Mapping Law, map review, classified geographic information, the Personal Information Protection Law, and the Data Security Law all apply.**
   Surveying and mapping activities, qualifications, and the management and security of geographic information results are governed by the Surveying and Mapping Law (NPCSC, 2017); review and map approval numbers for public maps follow
   the Regulations on Map Administration (State Council, 2015); geographic information involving state secrets must not be made public or provided in violation of rules. Personal location, trajectory, and user data are governed by
   the Personal Information Protection Law (PIPL, 2021), while data processing activities, classification and grading, security review, and cross-border provision are governed by the Data Security Law (DSL, 2021).
   Practice: at project start, classify data (public/internal/classified, personal information/important data); manage classified data under confidentiality rules,
   keep it off the internet and public clouds, and do not transfer it across borders in violation of rules; submit public maps for review; apply data minimization and purpose limitation to personal information; before cross-departmental or cross-border use, check
   the China section of `data-protection-by-region.md` and `data-ethics-and-governance.md`. Evidence strength: legal provisions and overview paraphrase; specific
   application is governed by the latest official texts and competent-authority interpretations.

## How to use this when giving advice

**The user wants to draw a map of China / publish a figure containing a map**
- Use the standard map service of the Ministry of Natural Resources or Tianditu standard maps as the basemap; a full map of China must completely represent Taiwan Island (Taiwan Province), the South China Sea islands, Diaoyu Island and its affiliated islands,
  Chiwei Yu, the Zangnan region, the Aksai Chin region, etc., and must not omit, misdraw, or cover them (MNR, 2023).
- Follow the standard map for boundary lines and national boundaries; do not output maps directly using boundaries from global datasets such as Natural Earth, GADM, or OSM — they may not match China's official
  standard map; check against the standard map before use [Experience].
- Before public use, submit for review in accordance with the law, obtain and mark the map approval number (State Council, 2015; NPCSC, 2017); re-check and resubmit after the map content or extent changes [Experience].
- Internet map services and public display must also comply; do not put classified or sensitive geographic information into public figures (NPCSC, 2017).
- Figures in papers and reports should be self-checked for territorial representation too: not only “is the location right” but also completeness (whether the South China Sea islands, Taiwan Island, etc. have been cropped) [Experience].

**The user wants to analyze Chinese geospatial data**
- Data sources: National Bureau of Statistics censuses/yearbooks (socioeconomic), MNR/Tianditu/National Catalogue Service for Geographic Information (base geography, remote sensing, standard
  maps), National Earth System Science Data Center (earth science) [Experience]; state the source, year, version, and license.
- Administrative divisions: fix one set of division codes and a year; for cross-year data check county-to-district conversions, mergers, and renamings first, and build mappings or segment the series [Experience].
- City population / urbanization rate: clarify urban area, municipal districts, or whole city; permanent resident or registered (hukou); do not mix definitions in calculations (Zhou & Ma, 2005).
- Hong Kong, Macau, and Taiwan listed separately or missing, and incomplete data for some regions: say so, and do not force imputation or stitch different coverages into a national panel [Experience].
- Using OSM: first assess road network/POI completeness, name-attribute completeness, and update frequency by city and feature type (Zheng & Zheng, 2014; Zhang et al., 2015;
  Han et al., 2025); validate important conclusions by sampling official or commercial maps; record the snapshot date.
- Coordinate systems: confirm the CRS of each dataset; do not mix CGCS2000, WGS84, GCJ-02, and BD-09; harmonize analysis to CGCS2000 or the project CRS, and run
  control-point checks after transformation (NPCSC, 2017) [Experience].

**The user wants to do land-cover / remote-sensing classification and accuracy assessment**
- Use probability sampling (stratified random) for reference samples, estimate user accuracy, producer accuracy, overall accuracy, and area confidence intervals weighted by mapped area; do not estimate area from convenience samples
  (Olofsson et al., 2014).
- Split cross-validation by spatial block/region and report the gap between random and spatial splits (Roberts et al., 2017; Ploton et al., 2020).
- Run scale and zoning sensitivity: rerun the same analysis with a different grid size or administrative divisions (Openshaw, 1984).
- Report the sources and propagation of uncertainty in input data (position, attribute, time, relations) (Zhang & Goodchild, 2002; Heuvelink, 1998).

**The user asks about data compliance / whether data can be shared or exported**
- Classify first: is it classified geographic information, does it contain personal information, is it important data (NPCSC, 2017; DSL, 2021).
- Public maps/basemaps go through map review; for personal information, follow the Personal Information Protection Law (PIPL, 2021) on data minimization, notice and consent, and security measures.
- Classified geographic information is not made public, not connected to the internet, and not transferred across borders in violation of rules; for cross-border and export rules see `data-protection-by-region.md` and
  `data-ethics-and-governance.md`.
- Regulations are amended; the latest official texts and competent-authority requirements govern; nothing here is legal advice.

## Common misconceptions

| Common claim | How the field sees it | Basis |
|---|---|---|
| Whether Taiwan Island and the South China Sea islands are drawn on a full map of China doesn't matter | They must be fully represented — Taiwan Island (Taiwan Province), the South China Sea islands, Diaoyu Island and its affiliated islands, Chiwei Yu, the Zangnan region, the Aksai Chin region, etc. — and must not be omitted, misdrawn, or covered | (MNR, 2023) |
| Boundaries from Natural Earth / GADM / OSM can be output directly | Boundary lines may not match China's official standard map; check against the standard map before use, and public use requires a map approval number or submission for review | (MNR, 2023; State Council, 2015) |
| Crediting “data from OSM” makes it compliant | The Surveying and Mapping Law, map review, classified information, and standard-map representation also apply; OSM itself is also incomplete in China | (NPCSC, 2017; State Council, 2015; Zheng & Zheng, 2014) |
| CGCS2000 and WGS84 are the same thing, and internet map coordinates too | CGCS2000 is statutory; WGS84 has a different datum definition; GCJ-02 (Amap/Tencent) and BD-09 (Baidu) are offset; mixing them misaligns data | (NPCSC, 2017) [Experience] |
| High random cross-validation accuracy means the model is good | Spatial autocorrelation makes random validation overestimate generalization; use spatial block validation | (Roberts et al., 2017; Ploton et al., 2020) |
| A high confusion-matrix diagonal means area is estimated accurately | Probability sampling and area weighting are needed; accuracy and area estimation are two different things | (Olofsson et al., 2014) |
| Finer grids and more natural administrative boundaries make conclusions more accurate | MAUP: both scale and zoning change results | (Openshaw, 1984) |
| Position error does not affect analytical conclusions | Error propagates; outputs are sensitive to model nonlinearity and the spatial correlation structure of input errors | (Zhang & Goodchild, 2002; Heuvelink, 1998) |
| China's OSM should be fairly complete in big cities | It is incomplete with large provincial and municipal differences; attribute completeness and POI updates also need checking | (Zheng & Zheng, 2014; Zhang et al., 2015; Han et al., 2025) |
| City population from the statistical yearbook can be used directly to compute urbanization rate | Urban area / municipal districts / whole city and permanent resident / registered definitions differ, and sources differ widely | (Zhou & Ma, 2005) |
| Hong Kong, Macau, and Taiwan data can be merged into a national city panel by default | In national statistics they are often listed separately or missing, and some regions are incomplete; check table notes and state it truthfully | [Experience] |
| Geospatial data are just coordinates and attributes, with no compliance issues | Classified geographic information, map review, the Personal Information Protection Law, and the Data Security Law all apply | (NPCSC, 2017; PIPL, 2021; DSL, 2021) |

## Controversies and frontiers

- **Representation of spatial uncertainty**: probabilistic, fuzzy, and evidence theories each have their use cases (Zhang & Goodchild, 2002); unified modeling of deep-learning predictive uncertainty, classification error,
  and position error is a future direction not covered by this reference list — frontier work.
- **Blocking schemes for spatial cross-validation**: block size, leave-one-region-out, and buffer distance have no general algorithm, and performance depends on the spatial correlation structure of the data (Roberts et al.,
  2017); how large the gap between random and spatial validation is varies by case (Ploton et al., 2020). In practice, several splits are usually reported [Experience].
- **MAUP has no general solution**: one can only run scale and zoning sensitivity analyses and report them (Openshaw, 1984); there is no “most natural” statistical unit.
- **Current state of China's OSM**: the data dates of Zheng & Zheng (2014), Zhang et al. (2015), and Han et al. (2025) are 2011–2013, 2014, and
  2014–2020 respectively; today's gaps need today's data to reassess — old numbers cannot stand for the present.
- **Differences between global dataset boundaries and China's standard map**: specific differences depend on the dataset version and feature; check against the standard map before use; no specific comparison numbers are given here.
- **Map compliance practice**: standard maps and review requirements are continually updated; the latest MNR releases and official texts govern; this is an overview, not legal advice.

## Citation boundaries

- Zhang & Goodchild (2002): a 2002 monograph, oriented to classic spatial data models; does not cover predictive uncertainty in machine learning and remote-sensing deep learning.
- Heuvelink (1998): a 1998 monograph, focused on continuous numerical error and deterministic environmental models; does not cover classification error or deep learning.
- Olofsson et al. (2014): for sample-based accuracy assessment; reference data quality and spatiotemporal consistency are prerequisites, and it does not apply to convenience samples.
- Roberts et al. (2017): a methodological review, not providing an algorithm to choose a splitting scheme automatically; performance depends on block size and the data's correlation structure.
- Ploton et al. (2020): based on a specific ecological remote-sensing mapping case; emphasizes validation design, not a rejection of specific models.
- Openshaw (1984): monograph; publication records list 1983, the conventional citation is 1984; not applicable to individual-level data.
- Zheng & Zheng (2014): data from 2011–2013, reference is Baidu Maps rather than authoritative surveying data; “94%”, “71%”, and “66%” apply only to that time point and reference.
- Zhang et al. (2015): China's OSM road network in May 2014, 340 prefecture-level cities; analyzes density and type diversity, not completeness or positional accuracy.
- Han et al. (2025): a 2014–2020 multi-scale quality index whose indicators and weights were constructed by the authors; cannot represent today.
- MNR (2023): a departmental normative document; specific clauses are governed by the official text published on the Chinese government website; this entry is an overview paraphrase.
- Regulations on Map Administration (State Council, 2015): an administrative regulation (State Council Decree No. 664, effective 2016-01-01); specific application is governed by the latest official text.
- NPCSC (2017): revised in 2017, effective 2017-07-01; provisions are governed by the official text on the NPC website.
- PIPL (2021): effective 2021-11-01; specific application is governed by the official text and supporting regulations.
- DSL (2021): effective 2021-09-01; provisions are governed by the official text on the NPC website.
- Zhou & Ma (2005): discusses city population definitions around 2000, not covering later censuses and administrative-division changes; see `urban-data.md` for details.
- That global dataset boundaries differ from China's standard map is a practitioner judgment; no specific comparison numbers or cases are fabricated here; check against the standard map before use.
