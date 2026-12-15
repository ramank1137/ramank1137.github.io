---
layout: page
title: "Multi-Resolution Satellite Data Processing for Contextually Relevant Land Use–Land Cover Mapping"
description: "Accepted at AAAI-27 (AI for Social Impact track). Distinguishing scrublands, farms, and plantations across India with high-resolution, computer-vision-derived training labels."
date: 2026-12-15 10:00:00 +0530
categories: [research]
tags: [lulc, scrubland, agriculture, plantations, remote-sensing]
permalink: /scrubland-paper/
---

**Accepted at AAAI-27, AI for Social Impact track**

**Authors:**  
Raman Kumar<sup>1</sup>, Aatif Nisar Dar<sup>2</sup>, Aaditeshwar Seth<sup>1</sup>  
*<sup>1</sup>Indian Institute of Technology Delhi, <sup>2</sup>Virginia Tech*

**[Extended version (arXiv)](https://arxiv.org/abs/2612.21756)** · **[EarthArXiv](https://doi.org/10.31223/X5VV62)** · **[Code](https://github.com/ramank1137/Scrubland-Field-Delineation)** · **[Dataset (Zenodo)](https://doi.org/10.5281/zenodo.25161825)** · **[Explore the maps](https://raman-461708.projects.earthengine.app/view/pan-india-lulc-indiasat-v4)** · **[Report an issue](https://github.com/ramank1137/Scrubland-Field-Delineation/issues/new?template=lulc_refinement_request.yml)**

We produced annual pan-India 10 m LULC maps (IndiaSAT v4) for 2017–2025. They are openly available on Zenodo, can be explored in our Earth Engine application, and are used by [CoRE Stack](https://core-stack.org/) and other organizations for drought monitoring and farm-stress estimation.
><div style="background:white; padding:10px; display:block; text-align:center;"> <img src="/assets/img/Google-app.png" alt="Earth Engine application showing the pan-India LULC maps" style="max-width:100%; height:auto;"> </div>
>Our Earth Engine application for exploring the maps.

# Abstract

Scrub-shrub areas and rain-fed farmlands form a major share of India's semi-arid and dryland landscapes but are difficult to distinguish reliably in global land-use products derived from satellite data, such as Google's Dynamic World, because these classes have highly similar spectral signatures. The absence of large, geographically distributed, high-quality training datasets prevents current state-of-the-art global land-cover models from accurately capturing the differences and restricts their usefulness for restoration planning, agroforestry, and ecological monitoring. To address this challenge, we present a scalable pipeline that automatically identifies a diverse sample of high-resolution (1.19 m) RGB satellite map tiles from across India, applies computer-vision methods to these tiles to accurately delineate the two classes, and then uses the delineated areas to automatically create training datasets that can be used on medium-resolution (10 m) spectral satellite data to produce wall-to-wall maps. The sampling is done using a greedy information-theoretic algorithm that can be applied on a less accurate land-use product, to eventually build improved classifiers that can transform it into a more accurate end product. This strategy keeps monetary and compute costs low by acquiring and processing high-resolution imagery for only 3% of the geographic area. The methodology is fairly generic and can be adapted to improving the classification of other land-use classes too. In addition to successfully improving the accuracy of scrub-shrub and farm classes, we also show that a new class of agro-horticultural plantations can be introduced in a similar manner. Finally, we use this method to produce annual pan-India land-use maps from 2017 to 2025, used by CoRE Stack and other organizations for drought monitoring and farm-stress estimation.

# Introduction

## Background and Motivation

Scrublands are an important component of India’s semi-arid and dryland landscapes, supporting biodiversity, groundwater recharge, pastoral livelihoods, and rural commons that provide fodder, fuelwood, and grazing resources (Madhusudan and Vanak 2023; McGahey et al. 2014). Yet, these open natural ecosystems have historically been classified as “wastelands” within administrative frameworks, contributing to their neglect in restoration and land-management programs and increasing their vulnerability to agricultural conversion, infrastructure development, urban expansion, and tree plantations (Jodha 2000; Gadgil and Guha 2013; Lahiri, Roy, and Fleischman 2023; Lahiri and Reddy 2025; Arasumani et al. 2018).

Accurately distinguishing scrublands from agricultural land remains challenging in existing Land Use Land Cover (LULC) products (Xu et al. 2024; MacDougall et al. 2026; Madhusudan and Vanak 2023; Christopher F. Brown et al. 2022; Karra et al. 2021; Zanaga et al. 2022). This distinction is particularly difficult in India’s semi-arid landscapes, where scrublands and rain-fed farms can exhibit similar spectral and seasonal vegetation characteristics. As a result, broad land-cover models may fail to capture the regional differences needed to reliably separate these two land-use classes.

A key limitation is the lack of large, geographically representative training datasets that capture the diversity of India’s agro-ecological zones (AEZs). Building such datasets through field surveys or exhaustive manual interpretation of very-high-resolution imagery is costly and difficult to scale nationally. The challenge is therefore not only to design better classifiers, but to generate sufficient high-quality training labels from a limited amount of high-resolution imagery.

## Present Study and Contributions

We address this challenge through a multi-resolution framework that selectively uses very-high-resolution imagery to generate high-confidence training labels for scalable land-use classification at 10 m resolution. Representative regions are first selected across India’s AEZs, after which computer-vision models and geometric and textural filtering are used to derive reliable labels for the target classes. These labels are then used to train region-specific classifiers for national-scale mapping. We evaluate the framework primarily on the challenging scrubland–farmland distinction and further demonstrate its extensibility by introducing agro-horticultural plantations as an additional land-use class.

The main contributions of this work are:

1.  **Representative sampling of high-resolution imagery:** We propose an information-theoretic sampling strategy to identify a small subset of locations that captures the landscape diversity within each AEZ, reducing the amount of high-resolution imagery required for label generation.

2.  **Automated generation of high-confidence training labels:** We combine high-resolution computer-vision models with geometric and textural filtering to derive reliable training samples for farms, scrublands, and plantations with limited manual annotation.

3.  **Regionally contextualized 10 m land-use classification:** We use the generated labels to train AEZ-specific classifiers and produce annual pan-India LULC maps from 2017–2025 with improved separation of scrublands and farms and an explicit agro-horticultural plantation class. The maps and code are publicly released, and the maps are used by CoRE Stack (CoRE Stack 2026; Mehta et al. 2025, 2024) and other organizations for drought monitoring and farm-stress estimation.

# Related Work

**Global and specialized land-cover products.** Recent global LULC products such as Dynamic World, Esri Global Land Cover, and ESA WorldCover provide wall-to-wall land-cover maps at 10 m resolution from Sentinel imagery using globally distributed training datasets (Christopher F. Brown et al. 2022; Karra et al. 2021; Zanaga et al. 2022). These products provide valuable globally consistent baselines, but do not always resolve regionally important land-use distinctions reliably. In particular, distinguishing scrublands from rain-fed agricultural land remains challenging, while agro-horticultural plantations are generally not represented as a distinct land-use class. Comparative assessments have similarly reported lower accuracies for shrubland and related heterogeneous vegetation classes (Xu et al. 2024; Madhusudan and Vanak 2023). More specialized products, such as WRI Global Pasture Watch, improve the representation of grasslands and pastures using globally distributed reference samples and multi-temporal satellite features (Parente et al. 2024), but operate at coarser spatial resolution and target broader grassland categories rather than the land-use distinctions considered here.

**India-specific land-cover products.** India’s official AWiFS-based LULC maps are annual at 56 m (up to 2022–23), and the LULC-50K series is at about 24 m (latest cycle 2015–16) (National Remote Sensing Centre 2024, 2016); the research maps of Roy et al. (2015) and Moulds, Buytaert, and Mijic (2018) are at 100 m and end before 2011. None provides annual 10 m coverage for 2017–2025, so we compare against global 10 m products.

**High-resolution imagery for land-parcel delineation.** A complementary body of work uses very-high-resolution imagery and computer vision to recover object-level land-cover structure. Encoder–decoder architectures such as FracTAL-ResUNet have been used to delineate smallholder agricultural fields, while object-detection and instance-segmentation methods have been applied to structures such as tree crowns, plantations, and built-up features (Waldner et al. 2021; Wang, Waldner, and Lobell 2022b; Zheng et al. 2019). More recently, foundation segmentation models such as Segment Anything have also been adapted to remote-sensing imagery (Kirillov et al. 2023; Osco et al. 2023). These approaches demonstrate the value of high-resolution imagery for extracting precise spatial boundaries, but are generally applied directly to produce local or regional mapping outputs.

**Positioning of this work.** Our work connects high-resolution object delineation with scalable medium-resolution land-use classification. Rather than treating very-high-resolution imagery as the final mapping substrate, we use it selectively to generate high-confidence training labels from representative locations across India’s AEZs. These labels are then transferred to 10 m satellite representations to train region-specific classifiers for national-scale mapping. This allows high-resolution imagery to provide detailed structural supervision while limiting the geographic area that must be processed at high resolution. High-resolution imagery is needed for the labels because smallholder field boundaries and plantation structure are not resolved at 10 m; delineating Indian fields requires imagery finer than about 2 m (Wang, Waldner, and Lobell 2022b).

# Methodology

Our framework combines very-high-resolution (1.19 m) imagery with medium-resolution (10 m) satellite representations to generate land-use maps at national scale. The central design principle is to restrict the computationally expensive high-resolution processing to a small set of representative locations, use these locations to derive high-confidence training labels, and subsequently transfer this supervision to 10 m imagery that can be processed wall-to-wall. To account for India’s substantial ecological and agricultural heterogeneity, the framework operates independently across the country’s 19 AEZs.

As illustrated in Figure 1, the pipeline consists of four stages. First, representative regions are selected within each AEZ using an information-theoretic sampling strategy. Second, computer-vision models are applied to high-resolution imagery from these regions to generate candidate farm, non-agricultural, and plantation segments, which are filtered to retain high-confidence training labels. Third, these labels are used to train AEZ-specific classifiers on 10 m satellite representations. Finally, predictions from all AEZs are combined and integrated with the existing IndiaSAT V3 LULC framework (Bansal et al. 2026) to produce annual pan-India maps.

><div style="background:white; padding:10px; display:block; text-align:center;"> <img src="/assets/img/scrubland-pipeline-aaai27.png" alt="Figure 1. Overview of the proposed pipeline. (1) Representative grid selection. " style="max-width:100%; height:auto;"> </div>
>**Figure 1.** Overview of the proposed pipeline. (1) Representative grid selection. (2) High-resolution boundary delineation and high-confidence filtering. (3) AEZ-specific training. (4) Integration with IndiaSAT V3 LULC.

## Representative Grid Selection

Processing very-high-resolution imagery uniformly across India is computationally expensive. We therefore select a small but representative subset of locations independently within each of India’s 19 AEZs. Each AEZ is partitioned into a set of grids, 

$$
G = \{g_1, g_2, \ldots, g_N\}
$$

 where each grid covers approximately $$9 \times 9$$ km and consists of $$32 \times 32$$ image tiles at zoom level 17. This grid size is large enough to capture heterogeneous mosaics of farms, scrublands, and plantations while remaining computationally tractable for subsequent high-resolution processing. Our objective is to select a subset $$S \subset G$$, with $$|S| = p$$ and $$p \ll N$$, that preserves the landscape variability of the complete AEZ.

**Grid representation.** To characterize landscape variability, we use Google’s 64-dimensional AlphaEarth satellite embeddings (Christopher F. Brown et al. 2025), which encode spectral, temporal, and structural information at 10 m resolution. Urban, water, and barren pixels are excluded using the existing IndiaSAT V3 LULC layer, so that the analysis focuses on landscapes relevant to the target classes.

For each candidate grid, approximately 100 valid embedding vectors are randomly sampled. The samples from all grids within an AEZ are pooled and partitioned into 32 clusters using AEZ-specific $$k$$-means clustering. We chose $$k=32$$ from a sensitivity study over $$k \in \{8, 16, 32, 48, 64\}$$ across all 19 AEZs and three random seeds: it is more granular than 8 or 16 clusters while avoiding the fragmentation and instability observed at 48 and 64 (extended version, Tables S5–S6). Each grid $$g_i$$ is subsequently represented by a normalized cluster-frequency distribution, 

$$
P_i = (p_{i1}, p_{i2}, \ldots, p_{ik}),
$$

 where $$p_{ij}$$ denotes the proportion of valid pixels in grid $$g_i$$ assigned to cluster $$j$$.

The AEZ-wide distribution is defined as 

$$
P_{\mathrm{AEZ}}=\frac{1}{N}\sum_{g_i \in G} P_i,
$$

 while the aggregate distribution of a selected subset $$S$$ is 

$$
P_S = \frac{1}{|S|} \sum_{g_i \in S} P_i.
$$

 We seek a subset whose aggregate distribution closely matches $$P_{\mathrm{AEZ}}$$, such that the selected locations preserve the mixture of landscape patterns observed across the complete AEZ.

**Greedy representative selection.** Finding the optimal subset by evaluating all combinations of $$p$$ grids is computationally infeasible. We therefore construct $$S$$ greedily using Jensen–Shannon (JS) divergence as the measure of distributional similarity. At each iteration, we select the candidate grid whose inclusion minimizes the divergence between the resulting subset distribution and the AEZ-wide distribution: 

$$
g^* = \underset{g_i \in G \setminus S}{\arg\min}\;
D_{\mathrm{JS}}\left(P_{\mathrm{AEZ}} \parallel P_{S \cup \{g_i\}}\right).
$$

 The JS divergence is defined as 

$$
D_{\mathrm{JS}}(P \parallel Q) =
\frac{1}{2}D_{\mathrm{KL}}(P \parallel M)
+
\frac{1}{2}D_{\mathrm{KL}}(Q \parallel M),
$$

 where 

$$
M = \frac{1}{2}(P + Q),
$$

 and $$D_{\mathrm{KL}}$$ denotes the Kullback–Leibler divergence (Kullback and Leibler 1951; Lin 1991).

The procedure is repeated until the desired sampling budget $$p$$ is reached. We evaluate sampling budgets corresponding to 1%, 2%, 3%, 4% and 5% of the grids within each AEZ and use 3% for the subsequent pipeline. This operating point provides a balance between preserving the landscape distribution of the complete AEZ and limiting the amount of high-resolution imagery that must be acquired and processed. The Representative Sampling Evaluation subsection of Evaluation and Results evaluates this choice by comparing the proposed greedy JS-divergence strategy against random selection and examining the sensitivity of representativeness to the sampling budget.

Each selected $$32 \times 32$$ grid is subsequently divided into four $$16 \times 16$$ processing blocks for high-resolution image acquisition and boundary delineation. Figure 2 illustrates the selection procedure and the spatial distribution of the selected regions across India.

><div style="background:white; padding:10px; display:block; text-align:center;"> <img src="/assets/img/scrubland-representative-grids-aaai27.jpg" alt="Figure 2. Representative grid selection across India. (a) India divided into AEZ" style="max-width:100%; height:auto;"> </div>
>**Figure 2.** Representative grid selection across India. (a) India divided into AEZs. (b) For AEZ 7, the candidate grids, their clusters, and the selected grids (orange). (c) Representative grids selected across India.

## High-Resolution Label Generation

For each selected processing block, we acquire RGB imagery at 1.19 m spatial resolution and use computer-vision models to generate candidate land-use segments. Farm and non-agricultural candidates are obtained from a pretrained field-boundary segmentation model, while agro-horticultural plantations are detected using a separately trained instance-segmentation model.

The model outputs are treated as candidates, not labels: the goal of this stage is a reliable set of training examples, not a complete map at 1.19 m.

### Farm and Non-Agricultural Segment Generation

We use the pretrained FracTAL-ResUNet field-boundary model of Wang, Waldner, and Lobell (2022b), trained on more than 10,000 annotated agricultural field boundaries from India. The model operates on $$256 \times 256$$ high-resolution image patches and predicts field-extent and boundary-probability maps. Predictions from all patches within a processing block are mosaicked and converted into contiguous segments using hierarchical watershed segmentation following the original implementation.

><div style="background:white; padding:10px; display:block; text-align:center;"> <img src="/assets/img/Fractal Res-Unet.png" alt="FracTAL-ResUNet applied to 1.19 m imagery in a mixed landscape of farmlands and " style="max-width:100%; height:auto;"> </div>
>FracTAL-ResUNet applied to 1.19 m imagery in a mixed landscape of farmlands and scrublands. Only the highest-confidence farm and scrubland boundaries are kept in the filtering step.

Although the model was developed specifically for agricultural-field delineation, its outputs exhibit systematically different spatial characteristics over cultivated and non-agricultural landscapes. Agricultural regions typically produce compact, field-like segments with relatively regular geometry and mostly smooth texture, whereas scrublands and other non-agricultural regions tend to produce larger, irregular segments with greater internal heterogeneity. We exploit these differences rather than treating every predicted segment as an agricultural field.

><div style="background:white; padding:10px; display:block; text-align:center;"> <img src="/assets/img/Segments.png" alt="Example segments. A) Farms have low entropy (smooth texture), high rectangularit" style="width:60%; height:auto;"> </div>
>Example segments. A) Farms have low entropy (smooth texture), high rectangularity, and small area. B) Scrublands have high entropy (rugged, heterogeneous texture), irregular boundaries with low rectangularity, and generally very large patches. C) Plantations may look rectangular, but their gridded planting pattern gives higher entropy, so they are filtered out here and captured instead by the plantation detector.

### Plantation Segment Generation

Unlike agricultural fields, no suitable pretrained model was available for delineating agro-horticultural plantations in our setting. We therefore trained a dedicated YOLOv11 (Khanam and Hussain 2024) instance-segmentation model using 1.19 m RGB imagery from plantation-rich regions in Karnataka and Maharashtra. The initial dataset contained 657 training images and 72 test images with 1,215 manually annotated plantation polygons.

Initial inference revealed false detections over natural tree clusters and other vegetation patterns with plantation-like spatial structure. To improve robustness, we introduced hard-negative samples from regions where such errors were frequent and applied CutMix-based augmentation (Yun et al. 2019) using annotated plantation instances. This increased the training set to 857 images and 1,415 polygon annotations. The final model was applied to the same $$256 \times 256$$ high-resolution image patches used in the farm segmentation stage, and predictions with confidence scores above 0.5 were retained as plantation candidates.

As with the farm and non-agricultural segments, these detections are treated as candidate regions rather than final training labels. Additional geometric filtering is applied in the subsequent refinement stage to remove implausibly small detections and large forest-like regions. Further details on dataset construction, augmentation, and model performance are provided in the extended version.

><div style="background:white; padding:10px; display:block; text-align:center;"> <img src="/assets/img/plantations_ARCH.jpg" alt="Training and inference workflow of the plantation detector. CutMix-based augment" style="max-width:100%; height:auto;"> </div>
>Training and inference workflow of the plantation detector. CutMix-based augmentation grafts plantation patches onto tiles that lack plantations or contain plantation-like gridded patterns, reducing false positives.

### High-Confidence Segment Filtering

The candidate segments generated by the computer-vision models contain both reliable land-use objects and ambiguous or erroneous detections. Since these segments are used to generate training labels for the downstream 10 m classifier, we prioritize label precision over spatial coverage. We therefore retain only segments that satisfy class-specific geometric, textural, spatial, and contextual criteria, summarized in Table 1.

| Class | Area (m²) | Additional criteria |
|---|---|---|
| Farm | 500–2,000 | Entropy &lt; 1.0; rectangularity &gt; 0.67; at least three neighboring candidates. |
| Non-agricultural | 60,000–5,000,000 | &gt; 50% non-agricultural pixels in IndiaSAT. |
| Plantation | 1,000–20,000 | Model confidence &gt; 0.5. |

*Table 1: Criteria for retaining high-confidence candidate segments.*

**Farm candidates.** Agricultural fields tend to exhibit relatively homogeneous interiors and regular parcel geometries, whereas naturally occurring non-agricultural regions are generally more heterogeneous and irregular. We characterize these differences using segment entropy, rectangularity, area, and spatial proximity to other farm candidates.

For each segment, local Shannon entropy is computed from image intensities (Shannon 1948) as 

$$
H = -\sum_{i=1}^{L} p_i \log_2(p_i),
$$

 where $$p_i$$ is the normalized frequency of intensity level $$i$$ within the local neighborhood and $$L$$ is the number of intensity levels. A segment-level entropy statistic is then computed over its interior to reduce the influence of high-contrast parcel boundaries. Lower values indicate greater internal homogeneity and are therefore more characteristic of cultivated fields.

Geometric regularity is measured using rectangularity, 

$$
R = \frac{A_{\mathrm{segment}}}{A_{\mathrm{MBR}}},
$$

 where $$A_{\mathrm{segment}}$$ is the area of the segment and $$A_{\mathrm{MBR}}$$ is the area of its minimum-area bounding rectangle. Values approaching one correspond to increasingly rectangular shapes.

We retain farm candidates with segment entropy below 1.0, rectangularity greater than 0.67, and area between 500 and 2,000 m². We additionally remove isolated detections by grouping neighboring farm candidates whose boundaries lie within 10 m of one another and retaining only groups containing at least three candidate segments. This spatial-consistency criterion suppresses isolated farm-like artifacts occurring within non-agricultural landscapes.

**Non-agricultural candidates.** The FracTAL-ResUNet model typically produces substantially larger contiguous segments over scrub and other non-agricultural landscapes than over individual agricultural fields. We therefore retain candidate non-agricultural segments with areas between 60,000 and 5,000,000 m². The upper bound prevents excessively large segments from creating computational difficulties during subsequent processing.

Large burnt or recently ploughed agricultural regions can occasionally produce similarly irregular segments. To reduce such false positives, candidate segments are cross-checked against the existing IndiaSAT LULC layer and retained only when more than 50% of their pixels are classified as non-agricultural. This layer is used only as a contextual filtering criterion at this stage; the retained regions subsequently provide labels for the independently trained 10 m classifier.

**Plantation candidates.** Plantation detections are filtered primarily by segment area to remove small isolated tree patches and implausibly large forest-like detections. We retain plantation segments between 1,000 and 20,000 m², in addition to the model confidence threshold described in the previous section.

Segments satisfying these criteria constitute the high-confidence label set used for downstream sample generation and AEZ-specific classification.

**Threshold selection and validation.** The final thresholds were set by visually inspecting whole candidate polygons on the 1.19 m imagery across geographically diverse regions. We used 2,743 Geo-Wiki points that fall inside processed blocks to test the filters quantitatively across 810 threshold configurations (extended version, Tables S10–S12). Tightening the scrub/tree size threshold raises point precision from 0.70 to 0.99, and the most precision-oriented farm configuration reaches 1.00, at the expected cost of recall (0.21 and 0.10, respectively). This low coverage is by design: ambiguous segments, which are common in fragmented landscapes, are discarded rather than mislabeled, so difficult regions contribute fewer training samples rather than noisier ones. These diagnostic configurations informed, but were not adopted directly as, the production thresholds in Table 1.

><div style="background:white; padding:10px; display:block; text-align:center;"> <img src="/assets/img/Seperating Boundaries.png" alt="Selecting high-confidence farm, scrubland, and plantation boundaries from all de" style="width:50%; height:auto;"> </div>
>Selecting high-confidence farm, scrubland, and plantation boundaries from all detected segments. Only a few high-confidence boundaries are needed per tile; the remaining segments fall in the grey region.

## Training-Sample Generation and AEZ-Specific Classification

The high-confidence segments retained in the previous stage are converted into training samples for classification at 10 m resolution. From each selected $$16 \times 16$$ processing block, approximately 150 spatially distributed samples are generated per class wherever sufficient labeled area is available. Samples from the target year and the preceding two years are treated independently, with each training instance represented by its corresponding 64-dimensional AlphaEarth embedding.

The 4,436 processed blocks yield 1,461,450 labeled training vectors, whereas about 400,000 vectors already reach Google Earth Engine’s training-data limit of roughly 100 MB (Gorelick et al. 2017). Training a single pan-India model would therefore require aggressive subsampling of the available labels, limiting the representation of geographically diverse landscapes. We instead partition the training data by AEZ and train a separate Random Forest classifier for each zone (Breiman 2001). This allows a larger fraction of the locally generated training samples to be retained while also enabling each classifier to learn decision boundaries specific to the ecological and agricultural conditions of its region, consistent with evidence that localized models outperform global ones (Hermosilla et al. 2022; Kerner et al. 2024).

Each AEZ-specific classifier predicts three classes—farm, non-agricultural land, and plantation—and is applied wall-to-wall within its corresponding zone at 10 m resolution. Predictions from all 19 AEZs are subsequently mosaicked to obtain national coverage.

><div style="background:white; padding:10px; display:block; text-align:center;"> <img src="/assets/img/Sample.png" alt="Pan-India sample locations for farms, scrublands, and plantations (black dots)." style="max-width:100%; height:auto;"> </div>
>Pan-India sample locations for farms, scrublands, and plantations (black dots).

## Integration into the Final LULC Framework

The AEZ-specific predictions are integrated with the existing hierarchical IndiaSAT framework to produce the final annual LULC maps. Built-up, water, and barren classes are first retained from the existing IndiaSAT layers. The remaining vegetated pixels are assigned the farm, non-agricultural, or plantation labels predicted by the AEZ-specific classifiers.

Farm pixels are then split into cropping-intensity classes with the IndiaSAT crop-intensity method, non-agricultural pixels are split into tree/forest and scrubland with the IndiaSAT tree-cover classifier, and plantation predictions are kept as a distinct class. The results are mosaicked into annual 10 m pan-India LULC maps for 2017–2025.

# Evaluation and Results

We evaluate the proposed framework along three dimensions. First, we examine whether the greedy representative-sampling strategy preserves the landscape distribution of each AEZ more effectively than random selection and determine an appropriate sampling budget. Second, we assess the resulting maps against four public reference datasets containing both agricultural and scrub-like land-cover samples. Third, we conduct an additional class-specific evaluation using public farmland and natural-vegetation reference datasets. Detailed per-AEZ results, sensitivity analyses, and additional evaluations are provided in the extended version.

## Representative Sampling Evaluation

We evaluated the representative-grid-selection strategy across the 19 AEZs included in the experiment. For each AEZ, the sampled embedding vectors were clustered independently, and each candidate grid was represented by its normalized cluster-frequency distribution. The complete AEZ distribution was defined as the unweighted average of the normalized distributions of all candidate grids. All experiments in this section use $$k=32$$ clusters; sensitivity to the number of clusters is reported in the extended version.

The proposed greedy strategy iteratively selected the grid that minimized the JS divergence between the aggregate distribution of the selected subset and the complete AEZ distribution. We compared this strategy with random sampling without replacement using the same number of grids. For each AEZ and sampling budget, the random baseline was repeated 100 times. Sampling budgets ranging from 1% to 5% of the candidate grids were evaluated. Lower JS divergence indicates that the selected subset more closely preserves the landscape distribution of the complete AEZ.

| Budget (%) | Selected grids | Greedy mean JS | Random mean JS | Greedy better than random |
|:---:|:---:|:---:|:---:|:---:|
| 1 | 377 | 0.003299 | 0.049311 | 19/19 |
| 2 | 743 | 0.000947 | 0.025371 | 19/19 |
| 3 | 1,109 | 0.000399 | 0.016674 | 19/19 |
| 4 | 1,474 | 0.000239 | 0.012423 | 19/19 |
| 5 | 1,841 | 0.000183 | 0.009867 | 19/19 |

*Table 2: Greedy and random representative-grid selection across 19 AEZs. Random values are averaged over 100 trials per AEZ and budget. JS values are unweighted means across AEZs.*

As shown in Table 2, the greedy strategy produces substantially lower JS divergence than random selection at every tested budget. At the 3% budget, the mean JS divergence decreases from 0.016674 under random selection to 0.000399 under greedy selection, corresponding to a 97.61% reduction based on the aggregate means. Greedy selection also outperforms the mean random result in every evaluated AEZ at every sampling budget; at 3%, the greedy subset is more representative than even the best of the 100 random trials in every AEZ (extended version, Table S4).

Increasing the budget improves representativeness with diminishing returns: relative to the total reduction in mean greedy JS divergence between the 1% and 5% budgets, the 2%, 3%, and 4% budgets capture 75.49%, 93.06%, and 98.20% of the improvement, respectively. Moving from 3% to 5% would increase the number of selected grids by 66.0% (from 1,109 to 1,841) while reducing mean JS divergence by only a further 0.000216. We therefore adopt 3% as the operating budget for the downstream high-resolution pipeline.

## Evaluation Against Public Farm–Scrub Reference Data

We next evaluate the ability of the resulting LULC maps to distinguish agricultural land from scrub-dominated non-agricultural landscapes. Four public reference datasets, restricted to India, are used: Dynamic World Test Tiles 2019 (Christopher F. Brown et al. 2021), SRS Validation 2020 (Liu, Zhao, and Zhang 2023), Geo-Wiki 2015 (Lesiv et al. 2025), and GLV 2015 (Liu et al. 2019). To our knowledge, these are the only public reference sets with both farm and scrub labels over India; their class support is given in Table 3.

The evaluation is formulated as a binary classification problem between *farm* and *scrub–tree*. The scrub and tree classes are combined because the proposed LULC framework identifies individual and sparse tree-covered pixels within scrub-dominated landscapes. The same harmonization is applied consistently to all evaluated products. Pixels belonging to classes outside the two evaluation categories are excluded from the binary comparison.

We compare the proposed maps with ESA WorldCover (Zanaga et al. 2022) and Google Dynamic World (Christopher F. Brown et al. 2022). Esri Global Land Cover (Karra et al. 2021) is not included in this binary comparison because its rangeland category does not provide a directly comparable scrub class. We report overall accuracy (OA), class precision, and class recall.

| Dataset (farm / scrub–tree support) | Product | OA | Farm precision | Farm recall | Scrub–tree precision | Scrub–tree recall |
|---|---|:---:|:---:|:---:|:---:|:---:|
| **Dynamic World Test Tiles 2019** (1,910,469 / 107,419 pixels) | Ours | **69.86** | 98.56 | **71.66** | **16.79** | 37.96 |
| | WorldCover | 67.28 | **99.16** | 69.00 | 10.10 | 36.68 |
| | Dynamic World | 50.54 | 98.33 | 50.05 | 12.11 | **59.21** |
| **SRS Validation 2020** (1,114 / 125 points) | Ours | **74.01** | 97.76 | **74.33** | **35.04** | 71.20 |
| | WorldCover | 70.14 | 98.52 | 71.90 | 26.67 | 54.40 |
| | Dynamic World | 68.04 | **98.94** | 67.15 | 27.62 | **76.00** |
| **Geo-Wiki 2015** (106,371 / 34,484 points) | Ours | **75.42** | 92.09 | 77.96 | **58.21** | **67.58** |
| | WorldCover | 72.85 | **93.23** | **79.08** | 57.25 | 53.64 |
| | Dynamic World | 41.93 | 91.78 | 39.52 | 39.00 | 49.37 |
| **GLV 2015** (154 / 70 points) | Ours | **82.61** | **98.25** | **81.75** | **77.63** | **84.29** |
| | WorldCover | 68.60 | 98.15 | 77.37 | 67.92 | 51.43 |
| | Dynamic World | 78.26 | 97.20 | 75.91 | 67.44 | 82.86 |

*Table 3: Farm versus scrub–tree evaluation using four public reference datasets restricted to India. Values are percentages; the best result for each metric and dataset is in bold.*

As shown in Table 3, the proposed LULC achieves the highest OA on all four reference datasets. Relative to the next-best product, the improvement in OA ranges from 2.57 percentage points on Geo-Wiki 2015 to 4.35 percentage points on GLV 2015.

All products obtain high farm precision, indicating that pixels predicted as agricultural land are generally reliable. The proposed map obtains the highest farm recall on three of the four datasets and the highest scrub–tree precision on all four datasets.

Dynamic World obtains higher scrub–tree recall on Dynamic World Test Tiles 2019 and SRS Validation 2020, but this is accompanied by lower scrub–tree precision and lower OA. This pattern suggests a comparatively broader assignment of pixels to non-agricultural vegetation, recovering more reference scrub–tree samples while introducing more false-positive predictions. The proposed map provides a more balanced distinction between the two classes, particularly on Geo-Wiki 2015 and GLV 2015.

## Additional Class-Specific Evaluation

We further evaluate class-specific agreement using three public reference datasets. Global Pasture Watch reference samples (Parente et al. 2024) represent natural open landscapes, while 10,000 Crop Field Boundaries (Wang, Waldner, and Lobell 2022a) and AgriFieldNet (Radiant Earth Foundation and IDinsight 2022) provide agricultural-field samples. Because each dataset evaluates a single reference category, the reported value is the proportion of reference samples assigned to the corresponding harmonized target class and is therefore equivalent to target-class recall.

For the Global Pasture Watch evaluation, we define a broad *open-land* target by merging product-specific classes corresponding to grassland or rangeland, scrubland, tree cover, and bare or sparsely vegetated land. This harmonization is applied consistently to the proposed map, ESA WorldCover (WC) (Zanaga et al. 2022), Dynamic World (DW) (Christopher F. Brown et al. 2022), and Esri Global Land Cover (Karra et al. 2021). The resulting metric should therefore be interpreted as agreement with a broad open-land category rather than with scrubland or grassland alone.

| Dataset | Target | Ours | WC | DW | Esri |
|---|---|:---:|:---:|:---:|:---:|
| Global Pasture Watch | Open land | **95.67** | 82.00 | 90.00 | 84.00 |
| 10K Fields | Farm | **90.82** | 89.96 | 79.53 | 85.37 |
| AgriFieldNet | Farm | **95.29** | 84.72 | 72.70 | 83.50 |

*Table 4: Additional class-specific evaluation. Values are target-class recall in percent.*

As shown in Table 4, the proposed map achieves the highest target-class recall on all three datasets. Taken together, the reference-based evaluations indicate that the proposed framework provides more consistent agreement with agricultural and open-land reference classes.

# Discussion, Limitations, and Future Work

The results show that a small, representative subset of very-high-resolution imagery can provide effective supervision for national-scale land-use mapping. Our maps are trained only on automatically generated labels, yet they outperform global products trained on manually annotated data for this distinction, which suggests that regionally relevant labels from representative sites can reduce the need for extensive manual annotation.

**Limitations.** First, we did not test whether lower JS divergence translates into higher final map accuracy: doing so would require rerunning the full high-resolution acquisition, labeling, and training pipeline for every selection strategy and budget, at substantial imagery and compute cost. Second, the automatically generated labels are not equivalent to manually verified ground truth and may exclude irregular agricultural parcels or retain some erroneous segments. Third, we have not evaluated the framework outside India. Within India it runs independently in 19 AEZs spanning arid, semi-arid, sub-humid, humid tropical, temperate, and alpine conditions, each with its own sampling, labels, and classifier, and the same settings ($$k=32$$, about 100 samples per grid) worked in all of them. This provides a diverse internal test bed but does not replace cross-country validation.

**Future work.** Cross-country validation is a priority; transfer would likely need a regionally appropriate segmentation model and recalibrated filter thresholds. Future work should directly examine the relationship between sampling representativeness, generated-label quality, and final map accuracy using manually interpreted reference data focused on scrubland–farmland transitions. Uncertainty-aware sampling, temporal-consistency constraints, and adaptive zone-specific sampling budgets could further improve the framework. The same approach may also support other contextually important distinctions, such as natural forests versus plantations, grasslands versus shrublands, orchards, and agroforestry systems. Further classes can be added as we did for plantations, with a suitable segmentation model, class-specific filters, and classifier retraining.

# Ethical Statement

Land-use maps inform restoration, agricultural, and land-allocation decisions, so their errors can have unforeseen consequences. Scrublands in India have historically been labeled “wastelands,” which made them targets for conversion; misclassifying scrub as farm, or farm as scrub, could reinforce such decisions or misdirect programs that rely on farm masks, such as drought relief. Our automatically generated labels are biased toward clear-cut cases: the precision-first filters favor regular, homogeneous fields and large contiguous scrub, so small, irregular, or mixed parcels are under-represented in training and may be mapped less accurately. Accuracy also varies across AEZs (extended version), and some reference datasets are small. The current maps do not provide per-pixel uncertainty. We therefore recommend using them as decision support alongside local knowledge and field verification, not as the sole basis for decisions on land rights, land allocation, or eligibility for benefits, and we plan to publish per-pixel uncertainty with future releases.

# Acknowledgments

We thank Tower Research Capital and R Systems for research and travel grants that supported this work.

# Data and Code

- **Maps:** annual pan-India 10 m LULC maps for 2017–2025 on [Zenodo](https://doi.org/10.5281/zenodo.25161825), under CC BY 4.0.  
- **Classes:** 1 Built-up · 2 Water (Kharif) · 3 Water (Kharif + Rabi) · 4 Water (Kharif + Rabi + Zaid) · 5 Croplands · 6 Tree/Forest · 7 Barren Land · 8 Single Kharif · 9 Single Non-Kharif · 10 Double · 11 Triple · 12 Shrub/Scrub · 13 Orchard Plantation  
- **Code:** [github.com/ramank1137/Scrubland-Field-Delineation](https://github.com/ramank1137/Scrubland-Field-Delineation)  
- **Extended version** (with the supplementary material): [arxiv.org/abs/2612.21756](https://arxiv.org/abs/2612.21756); also on EarthArXiv: [doi.org/10.31223/X5VV62](https://doi.org/10.31223/X5VV62)

# Citation

```bibtex
@inproceedings{kumar2027multiresolution,
  title     = {Multi-Resolution Satellite Data Processing for Contextually Relevant Land Use--Land Cover Mapping},
  author    = {Kumar, Raman and Dar, Aatif Nisar and Seth, Aaditeshwar},
  booktitle = {Proceedings of the AAAI Conference on Artificial Intelligence (AAAI-27), AI for Social Impact Track},
  year      = {2027},
  note      = {Extended version: https://arxiv.org/abs/2612.21756}
}
```

# References

Arasumani, M, Danish Khan, Arundhati Das, Ian Lockwood, Robert Stewart, Ravi A Kiran, M Muthukumar, Milind Bunyan, and VV Robin. 2018. “Not Seeing the Grass for the Trees: Timber Plantations and Agriculture Shrink Tropical Montane Grassland by Two-Thirds over Four Decades in the Palani Hills, a Western Ghats Sky Island.” *PLoS ONE* 13 (1): e0190003.

Bansal, Chahat, Ananjan Nandi, Balakumaran Ramachandran, Craig Dsouza, Divyansh Mittal, Eashan Bajaj, Raman Kumar, et al. 2026. “Beyond Flat Classifiers: Practical Methodologies for Regionally Accurate and Relevant Land Use and Land Cover Classification Using Landsat and Sentinel Data.” *ACM Journal on Computing and Sustainable Societies* 4 (2). <https://doi.org/10.1145/3806393>.

Breiman, Leo. 2001. “Random Forests.” *Machine Learning* 45 (1): 5–32. <https://doi.org/10.1023/A:1010933404324>.

Brown, Christopher F., Steven P. Brumby, Brookie Guzder-Williams, Tanya Birch, Samantha Brooks Hyde, Joseph Mazzariello, Wanda Czerwinski, et al. 2021. “Dynamic World Test Tiles (Version V2).” Zenodo. <https://doi.org/10.5281/zenodo.4766508>.

Brown, Christopher F, Steven P Brumby, Brookie Guzder-Williams, Tanya Birch, Samantha Brooks Hyde, Joseph Mazzariello, Wanda Czerwinski, et al. 2022. “Dynamic World, Near Real-Time Global 10 m Land Use Land Cover Mapping.” *Scientific Data* 9 (1): 251.

Brown, Christopher F, Michal R Kazmierski, Valerie J Pasquarella, William J Rucklidge, Masha Samsikova, Chenhui Zhang, Evan Shelhamer, et al. 2025. “AlphaEarth Foundations: An Embedding Field Model for Accurate and Efficient Global Mapping from Sparse Label Data.” <https://arxiv.org/abs/2507.22291>.

CoRE Stack. 2026. “CoRE Stack: Commoning for Resilience and Equality.” <https://core-stack.org/>.

Gadgil, Madhav, and Ramachandra Guha. 2013. *Ecology and Equity: The Use and Abuse of Nature in Contemporary India*. Routledge.

Gorelick, Noel, Matt Hancher, Mike Dixon, Simon Ilyushchenko, David Thau, and Rebecca Moore. 2017. “Google Earth Engine: Planetary-Scale Geospatial Analysis for Everyone.” *Remote Sensing of Environment* 202: 18–27. <https://doi.org/10.1016/j.rse.2017.06.031>.

Hermosilla, Txomin, Michael A. Wulder, Joanne C. White, and Nicholas C. Coops. 2022. “Land Cover Classification in an Era of Big and Open Data: Optimizing Localized Implementation and Training Data Selection to Improve Mapping Outcomes.” *Remote Sensing of Environment* 268.

Jodha, Narpat S. 2000. “Waste Lands Management in India: Myths, Motives and Mechanisms.” *Economic and Political Weekly*, 466–73.

Karra, Krishna, Caitlin Kontgis, Zoe Statman-Weil, Joseph C Mazzariello, Mark Mathis, and Steven P Brumby. 2021. “Global Land Use/Land Cover with Sentinel 2 and Deep Learning.” In *IEEE International Geoscience and Remote Sensing Symposium (IGARSS)*, 4704–7. IEEE.

Kerner, Hannah, Catherine Nakalembe, Adam Yang, Ivan Zvonkov, Ryan McWeeny, Gabriel Tseng, and Inbal Becker-Reshef. 2024. “How Accurate Are Existing Land Cover Maps for Agriculture in Sub-Saharan Africa?” *Scientific Data* 11: 486. <https://doi.org/10.1038/s41597-024-03306-z>.

Khanam, Rahima, and Muhammad Hussain. 2024. “YOLOv11: An Overview of the Key Architectural Enhancements.” <https://arxiv.org/abs/2410.17725>.

Kirillov, Alexander, Eric Mintun, Nikhila Ravi, Hanzi Mao, Chloe Rolland, Laura Gustafson, Tete Xiao, et al. 2023. “Segment Anything.” In *Proceedings of the IEEE/CVF International Conference on Computer Vision (ICCV)*, 4015–26.

Kullback, Solomon, and Richard A. Leibler. 1951. “On Information and Sufficiency.” *The Annals of Mathematical Statistics* 22 (1): 79–86. <https://doi.org/10.1214/aoms/1177729694>.

Lahiri, Sutirtha, and Sushma Reddy. 2025. “India’s Grasslands Are Not ‘Wastelands’.” *Science* 387 (6735): 726–27.

Lahiri, Sutirtha, Anirban Roy, and Forrest Fleischman. 2023. “Grassland Conservation and Restoration in India: A Governance Crisis.” *Restoration Ecology* 31 (4): e13858.

Lesiv, Myroslava, Steffen Fritz, Martina Dürauer, Ivelina Georgieva, Marcel Buchhorn, Luc Bertels, Nandika Tsendbazar, et al. 2025. “A Global Reference Data Set for Land Cover Mapping at 10 m Resolution.” *Earth System Science Data* 17 (11): 6149–55. <https://doi.org/10.5194/essd-17-6149-2025>.

Lin, Jianhua. 1991. “Divergence Measures Based on the Shannon Entropy.” *IEEE Transactions on Information Theory* 37 (1): 145–51. <https://doi.org/10.1109/18.61115>.

Liu, Liangyun, Yuan Gao, Xiao Zhang, Xidong Chen, and Shuai Xie. 2019. “A Dataset of Global Land Cover Validation Samples.” Zenodo. <https://doi.org/10.5281/zenodo.3551995>.

Liu, Liangyun, Tingting Zhao, and Xiao Zhang. 2023. “A Novel Stratified Random Sampling Global Validation Dataset in 2020—SRS_val Dataset.” Zenodo. <https://doi.org/10.5281/zenodo.7846090>.

MacDougall, AS, B Vanzant, J Sulik, S Bagchi, D Naidu, TO Muraina, EW Seabloom, et al. 2026. “The Global Extent of the Grassland Biome and Implications for the Terrestrial Carbon Sink.” *Nature Ecology & Evolution* 10 (2): 246–57. <https://doi.org/10.1038/s41559-025-02955-6>.

Madhusudan, MD, and Abi Tamim Vanak. 2023. “Mapping the Distribution and Extent of India’s Semi-Arid Open Natural Ecosystems.” *Journal of Biogeography* 50 (8): 1377–87.

McGahey, Daniel, Jonathan Davies, Nikolas Hagelberg, and Razingrim Ouedraogo. 2014. “Pastoralism and the Green Economy – a Natural Nexus?” Nairobi: IUCN; UNEP.

Mehta, Shivani A., Aila Dutt, Ajay Tannirkulam, Akshay Pratap Singh, Aman Verma, Anamitra Singha, Ananda Sreenidhi, et al. 2024. “Initial Observations from Field Testing of a Digital Participatory Tool to Improve Water Security in Rural India.” In *Proceedings of the 13th International Conference on Information and Communication Technologies and Development (ICTD)*, 337–64. ACM. <https://doi.org/10.1145/3700794.3700816>.

Mehta, Shivani A., Aaditya Sinha, Aatif Nisar Dar, Aila Dutt, Akshay P. Sarashetti, Akshay Pratap Singh, Aman Gupta, et al. 2025. “CoRE Stack: Commoning for Resilience and Equality – Geospatial Data Layers.” Technical Manual, Version 2. Indian Institute of Technology Delhi.

Moulds, Simon, Wouter Buytaert, and Ana Mijic. 2018. “A Spatio-Temporal Land Use and Land Cover Reconstruction for India from 1960–2010.” *Scientific Data* 5: 180159. <https://doi.org/10.1038/sdata.2018.159>.

National Remote Sensing Centre. 2016. “Land Use Land Cover at 1:50,000 Scale (LULC-50K): 2005–06, 2011–12 and 2015–16 Cycles.” NRSC, ISRO, Hyderabad. <https://www.nrsc.gov.in/readmore_LULC_50000>.

———. 2024. “Annual Land Use and Land Cover Atlas of India.” NRSC, ISRO, Hyderabad. <https://www.nrsc.gov.in/Atlas_LULC>.

Osco, Lucas Prado, Qiusheng Wu, Eduardo Lopes De Lemos, Wesley Nunes Gonçalves, Ana Paula Marques Ramos, Jonathan Li, and José Marcato Junior. 2023. “The Segment Anything Model (SAM) for Remote Sensing Applications: From Zero to One Shot.” *International Journal of Applied Earth Observation and Geoinformation* 124: 103540.

Parente, Leandro, Lindsey Sloat, Vinicius Mesquita, Davide Consoli, Radost Stanimirova, Tomislav Hengl, Carmelo Bonannella, et al. 2024. “Annual 30-m Maps of Global Grassland Class and Extent (2000–2022) Based on Spatiotemporal Machine Learning.” *Scientific Data* 11 (1): 1303.

Radiant Earth Foundation, and IDinsight. 2022. “AgriFieldNet Competition Dataset (Version 1.0).” Radiant MLHub. <https://doi.org/10.34911/rdnt.wu92p1>.

Roy, Parth S., Arijit Roy, Pawan K. Joshi, Manish P. Kale, Vijay K. Srivastava, Sushil K. Srivastava, Ravi S. Dwevidi, et al. 2015. “Development of Decadal (1985–1995–2005) Land Use and Land Cover Database for India.” *Remote Sensing* 7 (3): 2401–30.

Shannon, Claude E. 1948. “A Mathematical Theory of Communication.” *Bell System Technical Journal* 27 (3): 379–423. <https://doi.org/10.1002/j.1538-7305.1948.tb01338.x>.

Waldner, François, Foivos I Diakogiannis, Kathryn Batchelor, Michael Ciccotosto-Camp, Elizabeth Cooper-Williams, Chris Herrmann, Gonzalo Mata, and Andrew Toovey. 2021. “Detect, Consolidate, Delineate: Scalable Mapping of Field Boundaries Using Satellite Images.” *Remote Sensing* 13 (11): 2197.

Wang, Sherrie, Francois Waldner, and David B. Lobell. 2022a. “10,000 Crop Field Boundaries Across India.” Zenodo. <https://doi.org/10.5281/zenodo.7315090>.

Wang, Sherrie, François Waldner, and David B Lobell. 2022b. “Unlocking Large-Scale Crop Field Delineation in Smallholder Farming Systems with Transfer Learning and Weak Supervision.” *Remote Sensing* 14 (22): 5738.

Xu, Panpan, Nandin-Erdene Tsendbazar, Martin Herold, Sytze De Bruin, Myke Koopmans, Tanya Birch, Sarah Carter, et al. 2024. “Comparative Validation of Recent 10 m-Resolution Global Land Cover Maps.” *Remote Sensing of Environment* 311: 114316.

Yun, Sangdoo, Dongyoon Han, Seong Joon Oh, Sanghyuk Chun, Junsuk Choe, and Youngjoon Yoo. 2019. “CutMix: Regularization Strategy to Train Strong Classifiers with Localizable Features.” In *Proceedings of the IEEE/CVF International Conference on Computer Vision (ICCV)*, 6023–32.

Zanaga, Daniele, Ruben Van De Kerchove, Dirk Daems, Wanda De Keersmaecker, Carsten Brockmann, Grit Kirches, Jan Wevers, et al. 2022. “ESA WorldCover 10 m 2021 V200.” Zenodo. <https://doi.org/10.5281/zenodo.7254221>.

Zheng, Juepeng, Weijia Li, Maocai Xia, Runmin Dong, Haohuan Fu, and Shuai Yuan. 2019. “Large-Scale Oil Palm Tree Detection from High-Resolution Remote Sensing Images Using Faster R-CNN.” In *IEEE International Geoscience and Remote Sensing Symposium (IGARSS)*, 1422–25. IEEE.
