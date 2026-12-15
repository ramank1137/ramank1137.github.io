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

**[Extended version (EarthArXiv)](https://doi.org/10.31223/X5VV62)** · **[Code](https://github.com/ramank1137/Scrubland-Field-Delineation)** · **[Dataset (Zenodo)](https://doi.org/10.5281/zenodo.25161825)** · **[Explore the maps](https://raman-461708.projects.earthengine.app/view/pan-india-lulc-indiasat-v4)** · **[Report an issue](https://github.com/ramank1137/Scrubland-Field-Delineation/issues/new?template=lulc_refinement_request.yml)**

We produced annual pan-India 10 m LULC maps (IndiaSAT v4) for 2017–2025. They are openly available on Zenodo, can be explored in our Earth Engine application, and are used by [CoRE Stack](https://core-stack.org/) and other organizations for drought monitoring and farm-stress estimation.
><div style="background:white; padding:10px; display:block; text-align:center;"> <img src="/assets/img/Google-app.png" alt="Earth Engine application showing the pan-India LULC maps" style="max-width:100%; height:auto;"> </div>
>Our Earth Engine application for exploring the maps.

# Abstract
Scrub-shrub areas and rain-fed farmlands form a major share of India's semi-arid and dryland landscapes but are difficult to distinguish reliably in global land-use products derived from satellite data, such as Google's Dynamic World, because these classes have highly similar spectral signatures. The absence of large, geographically distributed, high-quality training datasets prevents current state-of-the-art global land-cover models from accurately capturing the differences and restricts their usefulness for restoration planning, agroforestry, and ecological monitoring. To address this challenge, we present a scalable pipeline that automatically identifies a diverse sample of high-resolution (1.19 m) RGB satellite map tiles from across India, applies computer-vision methods to these tiles to accurately delineate the two classes, and then uses the delineated areas to automatically create training datasets that can be used on medium-resolution (10 m) spectral satellite data to produce wall-to-wall maps. The sampling is done using a greedy information-theoretic algorithm that can be applied on a less accurate land-use product, to eventually build improved classifiers that can transform it into a more accurate end product. This strategy keeps monetary and compute costs low by acquiring and processing high-resolution imagery for only 3% of the geographic area. The methodology is fairly generic and can be adapted to improving the classification of other land-use classes too. In addition to successfully improving the accuracy of scrub-shrub and farm classes, we also show that a new class of agro-horticultural plantations can be introduced in a similar manner. Finally, we use this method to produce annual pan-India land-use maps from 2017 to 2025, used by CoRE Stack and other organizations for drought monitoring and farm-stress estimation.

# Introduction
Scrublands are ecologically and socially important landscapes in India, supporting biodiversity, groundwater recharge, and pastoral livelihoods. Yet they are often misclassified as wastelands, causing them to be overlooked in restoration and land-management programs. A major challenge is that scrublands and rain-fed agricultural fields exhibit **very similar spectral and seasonal patterns**, making them difficult to distinguish in existing global LULC datasets.

Similarly, plantations pose an additional difficulty because most global and national datasets merge them into generic tree or agricultural classes. This affects assessments related to deforestation, afforestation drives, and cropping-intensity measurements.

These problems exist largely due to the **lack of high-quality, India-specific labeled datasets** for scrublands, farms, and plantations. Models trained on a few global datasets using medium-resolution imagery struggle to capture India's fragmented agricultural and non-agricultural (scrublands, plantations, etc.) landscapes.

To address this, our paper develops a generalized **computer-vision-based methodology** that uses **high-resolution (1.19 m) imagery** to automatically generate large-scale, high-quality training samples. We used this approach to generate samples for farms, scrublands, and plantations. These samples are then used to train improved classifiers at 10 m using Google's AlphaEarth satellite embeddings, enabling more accurate differentiation and creating India's first nationwide plantation layer.  
*[Read the extended version on EarthArXiv](https://doi.org/10.31223/X5VV62)*

# Methodology Overview

The workflow has **four stages**, summarized below.

><div style="background:white; padding:10px; display:block; text-align:center;"> <img src="/assets/img/scrubland-pipeline-aaai27.png" alt="Overview of the four-stage pipeline" style="max-width:100%; height:auto;"> </div>
> Overview of the proposed pipeline. (1) Representative grid selection: select representative grids in each AEZ by minimizing Jensen–Shannon divergence. (2) High-resolution boundary delineation and high-confidence filtering: extract farm, non-agricultural, and plantation segments with computer-vision models on 1.19 m imagery, and keep only high-confidence segments using entropy, rectangularity, and size rules. (3) AEZ-specific training: generate samples and train a Random Forest classifier for each AEZ on 64-dimensional satellite embeddings. (4) Integration with IndiaSAT V3: combine the AEZ predictions with IndiaSAT modules to produce the final classes.

# 1. Representative Grid Selection

Each agro-ecological zone (AEZ) is divided into grids:

$$
G = \{ g_1, g_2, \dots, g_N \}
$$

For each grid $g_i$, a normalized feature distribution $P_i$ is derived from k-means clusters ($k = 32$) of Google's 64-dimensional AlphaEarth satellite embeddings.

The task is to select a subset:

$$
S \subset G, \quad |S| = p
$$

such that its aggregated distribution:

$$
P_S = \frac{1}{|S|} \sum_{g_i \in S} P_i
$$

approximates the AEZ-level distribution:

$$
P_{\text{AEZ}} = \frac{1}{N} \sum_{g_i \in G} P_i
$$

Selection minimizes the **Jensen–Shannon (JS) divergence**:

$$
D_{JS}(P \parallel Q)
= \frac{1}{2} D_{KL}(P \parallel M)
+ \frac{1}{2} D_{KL}(Q \parallel M),
\quad
M = \frac{1}{2}(P + Q)
$$

At each iteration:

$$
g^* =
\arg\min_{g_i \in G \setminus S}
D_{JS} \Bigl( P_{\text{AEZ}} \parallel P_{S \cup \{ g_i \}} \Bigr)
$$

Approximately **3% of grids per AEZ** are selected and subdivided into 16×16 sub-grids. Across the 19 AEZs this selects 1,109 grids, and in every AEZ the selected subset is more representative than the best of 100 random selections of the same size.

><div style="background:white; padding:10px; display:block; text-align:center;"> <img src="/assets/img/scrubland-representative-grids-aaai27.jpg" alt="Representative grid selection across India" style="max-width:100%; height:auto;"> </div>
> Representative grid selection across India. (a) India's agro-ecological zones (AEZs). (b) For AEZ 7, the candidate grids, their clusters (k-means on the satellite embeddings, k = 32), and the selected grids (orange), chosen by minimizing Jensen–Shannon divergence. (c) Representative grids selected across all AEZs, capturing the variety of landscapes across India.

# 2. High-Resolution Boundary Delineation and High-Confidence Filtering

High-resolution imagery (zoom 17, about 1.19 m) is downloaded for each selected block. Two computer-vision pipelines operate on these tiles, and their outputs are then filtered to keep only high-confidence segments.

## 2.1 Farm and Non-Agricultural Boundaries

We use the approach of Wang et al. (2022), whose **FracTAL-ResUNet** model generates:

- field extent  
- boundary probability  
- distance-to-boundary

><div style="background:white; padding:10px; display:block; text-align:center;"> <img src="/assets/img/Fractal Res-Unet.png" alt="FracTAL-ResUNet outputs" style="max-width:100%; height:auto;"> </div>
> How FracTAL-ResUNet processes 1.19 m high-resolution satellite imagery to delineate boundaries in mixed landscapes containing both farmlands and scrublands. In the next step, we retain only those farm and scrubland boundaries with very high confidence.

These outputs are merged and processed by **hierarchical watershed segmentation** to obtain closed polygons.

To delineate farm and scrubland boundaries, we extended the approach of Wang et al. (2022), which uses high-resolution imagery for field extraction but does not separate fields from adjacent scrublands. We generalized this method to mixed landscapes using the insight that, unlike naturally shaped scrublands, agricultural fields exhibit lower geometric and textural randomness, which can be captured by entropy, rectangularity, and segment size. To separate the boundaries of farms from non-agricultural regions (which include scrublands), we compute the following for each segment:

#### Entropy

$$
H = - \sum_{i=1}^{L} p_i \log_2(p_i)
$$

Segment-level entropy:

$$
\overline{H}_S
= \frac{1}{|S^+|}
\sum_{x \in S^+} H(x)
$$

#### Rectangularity

$$
R = \frac{A_{\text{contour}}}{A_{\text{rect}}}
$$

#### Size  
Computed as the pixel area of the segment.

><div style="background:white; padding:10px; display:block; text-align:center;"> <img src="/assets/img/Segments.png" alt="Example farm, scrubland, and plantation segments" style="width:60%; height:auto;"> </div>
> Segments corresponding to farms, scrublands, and plantations: A) Farms. Farms typically exhibit low entropy because of their smooth textural appearance in RGB imagery. Their rectangular geometry is well captured by rectangularity, and in India most farms are relatively small, so they can be filtered well by size. B) Scrublands. Scrublands display high entropy due to their naturally rugged and heterogeneous texture. FracTAL-ResUNet often delineates them with irregular boundaries, resulting in low rectangularity scores. Size matters for them too, as the patches are generally very large. C) Plantations. Plantations may appear rectangular, but their gridded planting patterns yield higher entropy values. As a result, they are filtered out at this stage; however, they are later captured by our YOLO model, which detects plantation-specific structural cues.

## 2.2 Plantation Boundaries

For plantations, we fine-tuned a YOLO detection model to identify plantations across heterogeneous landscapes at the same spatial resolution. To train this model, we curated sparse ground truth from multiple regions and expanded it using augmentation techniques such as CutMix.

><div style="background:white; padding:10px; display:block; text-align:center;"> <img src="/assets/img/plantations_ARCH.jpg" alt="Plantation model training and inference" style="max-width:100%; height:auto;"> </div>
> Training and inference workflow of the YOLO model trained on our plantation dataset. To improve robustness, we apply CutMix-based augmentation, grafting plantation patches onto tiles that either lack plantations or contain plantation-like gridded patterns. This reduces false positives and helps the model better discriminate true plantation structures.

## 2.3 High-Confidence Filtering

To keep only high-confidence segments for farms, non-agricultural land (including scrublands), and plantations, we apply the following rules.

### Farm rules

- Entropy < 1.0  
- Rectangularity > 0.67  
- Size ∈ [500, 2,000] m²  
- At least three neighboring farm candidates

### Scrubland / non-agricultural rules

- Size ∈ [60,000, 5,000,000] m²  
- More than 50% non-agricultural pixels in IndiaSAT V3

### Plantation rules

- Size ∈ [1,000, 20,000] m²  
- Model confidence > 0.5

><div style="background:white; padding:10px; display:block; text-align:center;"> <img src="/assets/img/Seperating Boundaries.png" alt="Selecting high-confidence boundaries" style="width:50%; height:auto;"> </div>
> Selecting high-confidence boundaries for farms, scrublands, and plantations from the full set of detected boundaries. These selected boundaries are the basis for sample extraction. Since only a small number of samples is needed from each tile, we retain just a few high-confidence boundaries per tile; the remaining segments fall within the grey region.

### Overlap hierarchy

$$
\text{Plantation} > \text{Farm} > \text{Scrubland}
$$

# 3. AEZ-Specific Training

Once we have the high-confidence segments, we generate samples from each of these grids uniformly. For each sample, **Google's 64-dimensional satellite embeddings** for the **past 3 years** are collected. The 4,436 processed blocks yield 1,461,450 labeled training vectors, well beyond the roughly 400,000 vectors that fit Google Earth Engine's training-data limit. We therefore train **a separate Random Forest classifier for each AEZ**, which keeps more of the locally generated samples and lets each model learn region-specific decision boundaries. The resulting models produce farm, non-agricultural, and plantation predictions at **10 m spatial resolution**.

><div style="background:white; padding:10px; display:block; text-align:center;"> <img src="/assets/img/Sample.png" alt="Pan-India sample locations" style="max-width:100%; height:auto;"> </div>
> Pan-India sample locations, with farm, scrubland, and plantation samples shown as black dots.

# 4. Integration with IndiaSAT V3

The AEZ-level outputs are merged with the IndiaSAT V3 framework:

1. Keep built-up, water, and barren classes from IndiaSAT  
2. Insert farm, non-agricultural, and plantation predictions  
3. Split farms into cropping-intensity classes (8, 9, 10, 11)  
4. Split non-agricultural land into tree/forest (6) and scrubland (12)  
5. Assign plantations as class (13)

# Results

We compared our maps with ESA WorldCover and Google Dynamic World on the four public reference datasets with both farm and scrub labels over India (Dynamic World Test Tiles 2019, SRS Validation 2020, Geo-Wiki 2015, and GLV 2015). Our maps achieve the **highest overall accuracy on all four**, between **2.57 and 4.35 percentage points** above the next-best product.

On three further class-specific checks, our maps also have the highest recall: 95.67% for open land on Global Pasture Watch, 90.82% for farms on 10K Fields, and 95.29% for farms on AgriFieldNet. Full results, per-AEZ accuracy, and sensitivity analyses are in the [extended version](https://doi.org/10.31223/X5VV62).

# Data and Code

- **Maps:** annual pan-India 10 m LULC maps for 2017–2025 on [Zenodo](https://doi.org/10.5281/zenodo.25161825), under CC BY 4.0.  
- **Classes:** 1 Built-up · 2 Water (Kharif) · 3 Water (Kharif + Rabi) · 4 Water (Kharif + Rabi + Zaid) · 5 Croplands · 6 Tree/Forest · 7 Barren Land · 8 Single Kharif · 9 Single Non-Kharif · 10 Double · 11 Triple · 12 Shrub/Scrub · 13 Orchard Plantation  
- **Code:** [github.com/ramank1137/Scrubland-Field-Delineation](https://github.com/ramank1137/Scrubland-Field-Delineation)

# Conclusion

This methodology enables accurate mapping of scrublands, farms, and plantations across India by combining high-resolution, computer-vision-derived boundaries with AEZ-specific modeling. It produces India's first nationwide plantation layer and significantly improves the distinction between scrublands and rain-fed agriculture.

# Citation

```bibtex
@inproceedings{kumar2027multiresolution,
  title     = {Multi-Resolution Satellite Data Processing for Contextually Relevant Land Use--Land Cover Mapping},
  author    = {Kumar, Raman and Dar, Aatif Nisar and Seth, Aaditeshwar},
  booktitle = {Proceedings of the AAAI Conference on Artificial Intelligence (AAAI-27), AI for Social Impact Track},
  year      = {2027},
  note      = {Extended version: https://doi.org/10.31223/X5VV62}
}
```
