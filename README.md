# Awesome Multi-Dimension Change Detection

[![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

Papers, datasets and tools for detecting change between two or more observations of the same place, across images (2D), height maps (2.5D), point clouds and reconstructed scenes (3D), and time series (4D).

The inputs differ, but the difficulty is shared: **two observations of an unchanged place are never identical.** This list is organised around that difficulty. It is selective rather than exhaustive, and it records known problems with datasets and results alongside the results themselves.

**New here?** Read [Before you trust a number](#before-you-trust-a-number), then follow [Getting started](docs/getting-started.md). Running experiments? Use the [Evaluation guide](docs/evaluation.md).

## Contents

- [One question, five kinds of input](#one-question-five-kinds-of-input)
- [Before you trust a number](#before-you-trust-a-number)
- [Datasets](#datasets)
  - [Images](#images) · [Height and 2D–3D](#height-and-2d3d) · [Urban point clouds](#urban-point-clouds) · [Scenes and rooms](#scenes-and-rooms) · [Time series](#time-series)
- [Papers](#papers)
  - [Surveys](#surveys)
  - [2D images](#2d-images)
  - [2.5D height](#25d-height)
  - [3D point clouds](#3d-point-clouds)
  - [3D scenes and maps](#3d-scenes-and-maps)
  - [4D time series](#4d-time-series)
  - [Pretrained and predictive 3D representations](#pretrained-and-predictive-3d-representations)
- [Tools](#tools)
- [Related lists](#related-lists)
- [Contributing](#contributing)

## One question, five kinds of input

| Input | What is compared | Why an unchanged place still looks different | Baseline to beat first |
|---|---|---|---|
| **2D** image pair | Colour, texture, semantics | Light, season, viewing angle, leaning buildings, misregistration | U-Net on the stacked pair |
| **2.5D** height maps | One surface height per cell | Empty cells, interpolation, lost façades, vertical bias | Height difference with an uncertainty threshold |
| **3D** point clouds | Surfaces in space | Point density, occlusion, registration error, matching to the wrong surface | Cloud-to-cloud distance and M3C2 |
| **3D** reconstructed scenes | Rendered views, or the primitives themselves | Scale drift, pose error, non-unique reconstruction | Render and compare |
| **4D** time series | Trajectories, onset, rate | Seasonal cycles, weather, correlated noise | Per-location trend or filter |

## Before you trust a number

Published problems worth knowing before you choose a benchmark or copy a table.

| Problem | What was found | What to do |
|---|---|---|
| **Leaked split** | In a widely reused random split of WHU-CD, about 85% of the test set also appears in training ([Corley 2024](https://arxiv.org/abs/2402.06994)) | Use the original split, and say which one you used |
| **Retracted results** | The SHREC 2021 street-scene paper was [retracted](https://doi.org/10.1016/j.cag.2024.104127) because its released code ran testing on the training set. The notice describes invalid results and does not say the data are affected | Do not cite its scores. SLPCCD is built from the same data, so check how labels and splits were derived |
| **Weak baselines** | On the original WHU-CD split, averaged over 10 seeds, a plain U-Net reaches 81.9 F1, against 75.7 for ChangeFormer and 72.7 for BIT ([Corley 2024](https://arxiv.org/abs/2402.06994)) | Train a simple baseline under your own protocol, with several seeds |
| **Collapse on new data, 2D** | One supervised network trained on LEVIR-CD scores 84.9 IoU there, 50.3 on WHU-CD and 1.5 on S2Looking ([Li 2025](https://arxiv.org/abs/2501.12931)) | Report at least one dataset the model never saw |
| **Collapse on new data, street scenes** | A scene change detector falls from 77.6% in its own domain to 8.0% in an unseen environment ([Kim 2024](https://arxiv.org/abs/2409.06214)) | Same |
| **Collapse on new data, 3D** | Networks trained on urban point clouds lose 16 to 65 points of overall accuracy on other scenes, while C2C and M3C2 stay steadier ([Wang 2026](https://doi.org/10.5194/isprs-annals-xi-2-2026-639-2026)) | Keep geometric baselines in every table |
| **Simulation gap** | In one comparison, five networks reach 84–94 mIoU on simulated Urb3DCD-V1 and 61–79 on real HKCD. The label sets differ, so the drop is only indicative ([Wu 2026](https://openaccess.thecvf.com/content/CVPR2026/html/Wu_SRGCD_Stability-Driven_Region_Growth_Framework_for_3D_Change_Detection_CVPR_2026_paper.html)) | Do not rest a claim on simulated data alone |

## Datasets

"Watch for" lists what is easy to miss. Check each source for its current licence before use.

### Images

| Dataset | Content | Links | Watch for |
|---|---|---|---|
| **LEVIR-CD** (2020) | 637 building-change pairs, 1024 × 1024 | [paper](https://doi.org/10.3390/rs12101662) · [data](https://github.com/justchenhao/LEVIR) | LEVIR-CD+ is a different, larger release |
| **WHU-CD** (2019) | Aerial building change, one city | [paper](https://doi.org/10.1109/tgrs.2018.2858817) | The leaked random split described above |
| **S2Looking** (2021) | 5,000 off-nadir satellite pairs, 65,920 change instances | [paper](https://arxiv.org/abs/2107.09244) · [data](https://github.com/S2Looking/Dataset) | Large viewing angles and rural scenes |
| **BANDON** (2023) | Off-nadir aerial pairs with roof, façade and offset labels | [paper](https://arxiv.org/abs/2301.10922) · [data](https://github.com/fitzpchao/BANDON) | Offsets are not absolute heights |
| **SECOND** (2020) | 4,662 pairs, six land-cover classes | [paper](https://arxiv.org/abs/2010.05687) | Semantic change needs its own metrics |
| **HRSCD** (2018) | Large-scale semantic change with land-cover maps | [paper](https://arxiv.org/abs/1810.08452) | Labels derive from existing land-cover maps |
| **Hi-UCD** (2020) | 0.1 m aerial images of Estonia, three dates, nine classes | [paper](https://arxiv.org/abs/2011.03247) | Three dates, so avoid leaking a place across splits |
| **FOTBCD** (2026) | About 28,000 pairs at 0.2 m across 28 French departments | [paper](https://arxiv.org/abs/2601.22596) | Test departments are geographically held out |
| **xBD** (2019) | Pre- and post-disaster imagery, 850,736 building annotations | [paper](https://arxiv.org/abs/1911.09296) · [baseline](https://github.com/DIUx-xView/xView2_baseline) | Graded damage, not binary change |

### Height and 2D–3D

| Dataset | Content | Links | Watch for |
|---|---|---|---|
| **3DCD** (2023) | Optical image pairs with elevation-change labels | [paper](https://doi.org/10.1016/j.isprsjprs.2022.12.009) · [code](https://github.com/VMarsocci/3DCD) | Height is a target, not a test-time input |
| **DSM-to-image set** (2024) | Earlier DSM, later aerial image, three Dutch cities | [paper](https://doi.org/10.1016/j.inffus.2024.102358) · [code](https://github.com/qaz670756/MMCD) | The two dates use different modalities |
| **SMARS** (2023) | Simulated 2D/3D pairs for segmentation and building change | [paper](https://doi.org/10.1016/j.isprsjprs.2023.09.013) | Simulated |

### Urban point clouds

| Dataset | Sensor and content | Links | Watch for |
|---|---|---|---|
| **MultiChange3D** (2026) | Six sensor types, 10 scenes from rooms to a city, 2–4 dates each; added, removed, unchanged | [paper](https://doi.org/10.5194/isprs-annals-xi-2-2026-639-2026) · [data](https://github.com/3DOM-FBK/multichange3d) | Non-commercial data licence; the vineyard scene has no ground truth |
| **3DBiCD** (2026) | Building change with class and instance labels | [data](https://doi.org/10.6084/m9.figshare.31745017) · [MSENet code](https://github.com/zhanwenxiao/MSENet) | Read PLY fields by name; their order can differ between dates |
| **HKSCD, UtrechtCD** (2026) | Semantic change in photogrammetric (Hong Kong) and LiDAR (Utrecht) clouds | [paper](https://doi.org/10.1016/j.jag.2026.105246) | City and sensor change together, so a transfer gap has two causes |
| **HKCD** (2024) | Photogrammetric Hong Kong, 8.1 km², about 128 million points, binary labels | [paper](https://doi.org/10.1109/tgrs.2024.3436854) · [code](https://github.com/zhanwenxiao/PGN3DCD) | Sometimes described elsewhere as LiDAR. Check overlap before pairing it with other Hong Kong sets |
| **NYC-SCD** (2025) | Airborne LiDAR, 2014 and 2017, 22.5 km², semantic change | [paper](https://arxiv.org/abs/2501.14004) · [code](https://github.com/WHU-USI3DV/ME-CPT) | Confirm the download is available |
| **LoDA** (2026) | Vehicle LiDAR of Subiaco, 2023 and 2025, object-level labels | [paper](https://arxiv.org/abs/2608.05356) | One district, two dates |
| **SceneEdited** (2025) | 800+ driving scenes with 23,000+ synthesised edits, LiDAR and images | [paper](https://arxiv.org/abs/2511.15153) · [toolkit](https://github.com/ChadLin9596/ScenePoint-ETK) | Changes are synthetic |
| **SHREC 2023** | Real and synthesised city scenes | [paper](https://doi.org/10.1016/j.cag.2023.06.025) | Object-level street change |
| **SLPCCD** (2023) | Dutch street scenes, 2016 and 2020 | [paper](https://doi.org/10.1109/tgrs.2023.3295386) · [data](https://github.com/wangle53/3DCDNet) | Derived from the SHREC 2021 data; see above |
| **Urb3DCD** (2021) | Simulated airborne LiDAR at several densities and noise levels | [paper](https://doi.org/10.3390/rs13132629) · [code](https://github.com/IdeGelis/torch-points3d-SiamKPConvVariants) | V1 and V2 have different classes; state which one |

### Scenes and rooms

| Dataset | Content | Links | Watch for |
|---|---|---|---|
| **3RScan** (2019) | 1,482 scans of 478 indoor spaces that change naturally | [paper](https://arxiv.org/abs/1908.06109) · [data](https://github.com/WaldJohannaU/3RScan) | Built for object re-localisation |
| **Nothing Stands Still** (2025) | Repeated scans of buildings under construction | [paper](https://doi.org/10.1016/j.isprsjprs.2025.01.010) · [site](http://nothing-stands-still.com) | The task is registration under change |
| **SceneDiff** (2025) | 350 before/after video pairs, 1,009 changed objects | [paper](https://arxiv.org/abs/2512.16908) · [code](https://github.com/yuqunw/scene_diff) | Camera paths differ between visits |
| **PASLCD** (2024) | Multi-view scenes with lighting variation | [paper](https://arxiv.org/abs/2412.03911) · [code](https://github.com/chumsy0725/MV-3DCD) | Views are not aligned |
| **VL-CMU-CD** (2018) | Street-view pairs | [paper](https://doi.org/10.1007/s10514-018-9734-5) | Similar viewpoints, so an easier geometric case |
| **ChangeVPR** (2024) | Urban, suburban and rural street-view pairs | [paper](https://arxiv.org/abs/2409.06214) | Made for testing generalisation |

### Time series

| Dataset | Content | Links | Watch for |
|---|---|---|---|
| **Kijkduin** (2022) | Hourly laser scans of 1 km of coast for about six months, over 4,000 epochs | [paper](https://doi.org/10.1038/s41597-022-01291-9) | Neighbouring epochs are strongly correlated |
| **Hessigheim 3D** (2021) | High-resolution clouds and meshes from several dates | [paper](https://doi.org/10.1016/j.ophoto.2021.100001) | Labelled for semantic segmentation, not change |
| **SpaceNet 7 / MUDS** (2021) | Monthly satellite mosaics, 24 dates, over 11 million building labels with persistent IDs | [paper](https://arxiv.org/abs/2102.04420) | Labels are finer than the 4 m pixels |
| **DynamicEarthNet** (2022) | Daily multispectral images of 75 areas, monthly land-cover labels | [paper](https://arxiv.org/abs/2203.12560) · [code](https://github.com/aysim/dynnet) | Labels are monthly, images are daily |

## Papers

Notes summarise abstracts unless marked **◆**, which means the methods and results were also checked. Preprints are labelled. Quote numbers from the paper, not from this page.

### Surveys

- [Qin 2016](https://doi.org/10.1016/j.isprsjprs.2016.09.013) — 3D change detection from imagery, LiDAR and city models. A thorough map of the classical methods.
- [Stilla 2023](https://doi.org/10.1016/j.isprsjprs.2023.01.010) — Urban objects in point clouds, including uncertainty and reliability.
- [Xiao 2023](https://doi.org/10.1016/j.jag.2023.103258) — Buildings, street scenes, trees and construction sites, with public data.
- [Kharroubi 2022](https://doi.org/10.3390/geomatics2040025) — Point cloud methods, datasets and metrics.
- [Cheng 2023](https://arxiv.org/abs/2305.05813) — A decade of deep learning on remote sensing images. *Preprint.*
- [Gomroki 2026](https://doi.org/10.3390/rs18101606) — 2D and 3D urban methods side by side.

### 2D images

**Baselines and reality checks**

- **A Change Detection Reality Check** — A plain U-Net is still a top performer on LEVIR-CD and WHU-CD. ◆ [Corley 2024](https://arxiv.org/abs/2402.06994) · ICLR workshop · [code](https://github.com/isaaccorley/a-change-detection-reality-check)
- **EO change detection benchmark** — Ten architectures on ten datasets under one protocol, with compute cost. [Tomanič 2026](https://arxiv.org/abs/2608.28247) · *preprint*
- **FC-Siam** — Fully convolutional Siamese networks, the origin of most later designs. [Daudt 2018](https://arxiv.org/abs/1810.08462) · ICIP · [code](https://github.com/rcdaudt/fully_convolutional_change_detection)

**Supervised architectures**

- **STANet** — Spatial-temporal attention; introduces LEVIR-CD. [Chen 2020](https://doi.org/10.3390/rs12101662) · Remote Sensing · [code](https://github.com/justchenhao/STANet)
- **BIT** — Models the pair as a small set of semantic tokens. [Chen 2021](https://arxiv.org/abs/2103.00208) · TGRS · [code](https://github.com/justchenhao/BIT_CD)
- **ChangeFormer** — Siamese transformer encoder with a light decoder. [Bandara 2022](https://arxiv.org/abs/2201.01293) · IGARSS · [code](https://github.com/wgcban/ChangeFormer)
- **Changer** — Exchanges features between dates, including an exchange with no parameters. [Fang 2022](https://arxiv.org/abs/2209.08290) · TGRS · [code](https://github.com/likyoo/open-cd)
- **ChangeMamba** — State-space models for binary change, semantic change and damage. [Chen 2024](https://arxiv.org/abs/2404.03425) · TGRS · [code](https://github.com/ChenHongruixuan/ChangeMamba)

**Fewer or no change labels**

- **ChangeStar** — Learns change from unpaired single-date labels. [Zheng 2021](https://arxiv.org/abs/2108.07002) · ICCV · [code](https://github.com/Z-Zheng/ChangeStar)
- **Changen2** — Generates labelled change sequences for pretraining. [Zheng 2024](https://arxiv.org/abs/2406.17998) · *preprint*
- **AnyChange** — Matches the two dates inside SAM's latent space, with no training. [Zheng 2024](https://arxiv.org/abs/2402.01188) · NeurIPS · [code](https://github.com/Z-Zheng/pytorch-change-models)
- **DynamicEarth** — Defines open-vocabulary change detection and builds two training-free pipelines from existing models. ◆ [Li 2025](https://arxiv.org/abs/2501.12931) · *preprint* · [code](https://github.com/likyoo/DynamicEarth)
- **AdaptOVCD** — Training-free fusion at data, feature and decision level. [Dou 2026](https://arxiv.org/abs/2602.06529) · *preprint*
- **SpotDiff** — Combines DINOv3, feature upsampling and SAM 3 without training. [Upadhyaya 2026](https://arxiv.org/abs/2611.17172) · *preprint*
- **LIND** — Turns a few annotated pairs into a linear building classifier on frozen features. ◆ [Lu 2026](https://arxiv.org/abs/2611.22964) · *preprint*

**Viewpoint and misalignment**

- **MTGCD-Net** — Uses roof-to-footprint offsets to handle leaning buildings; introduces BANDON. [Pang 2023](https://arxiv.org/abs/2301.10922) · SCIS · [code](https://github.com/fitzpchao/BANDON)
- **DiffRegCD** — Registration and change detection in one model. [Madani 2025](https://arxiv.org/abs/2511.07935) · WACV 2026
- **GeSCF** — Zero-shot scene change detection with a benchmark for generalisation. [Kim 2024](https://arxiv.org/abs/2409.06214) · CVPR 2025
- **Robust SCD** — Frozen foundation features with full-image cross-attention. [Lin 2024](https://arxiv.org/abs/2409.16850) · [code](https://github.com/ChadLin9596/Robust-Scene-Change-Detection)
- **GeoSCD** — Geometric priors for overlap, correspondence and explicit occlusion, with no training. [Liu 2025](https://arxiv.org/abs/2509.11292) · *preprint* · [code](https://github.com/ZilingLiu/GeoSCD)

**Prediction and language**

- **ChangeJEPA** — Predicts the later representation, then compares. Training also uses change labels. ◆ [Wijenayake 2026](https://arxiv.org/abs/2611.05570) · *preprint*
- **TEOChat** — Vision-language assistant for temporal Earth observation. [Irvin 2024](https://arxiv.org/abs/2410.06234) · ICLR 2025 · [code](https://github.com/ermongroup/TEOChat)

### 2.5D height

- **First airborne-laser building change** — Compares surface models from two dates. [Murakami 1999](https://doi.org/10.1016/s0924-2716%2899%2900006-4) · ISPRS J.
- **DEM uncertainty** — Decides which elevation differences exceed survey error. Written for rivers, useful everywhere. [Wheaton 2009](https://doi.org/10.1002/esp.1886) · ESPL
- **Stereo DSM fusion** — Joins height change with image similarity in satellite stereo. [Tian 2014](https://doi.org/10.1109/tgrs.2013.2240692) · TGRS
- **LiDAR against photogrammetry** — Detects change when each date comes from a different sensor. [Zhang 2019](https://doi.org/10.5194/isprs-annals-iv-2-w5-453-2019) · ISPRS Annals
- **MTBIT** — Predicts elevation change from two optical images; introduces 3DCD. [Marsocci 2023](https://doi.org/10.1016/j.isprsjprs.2022.12.009) · ISPRS J. · [code](https://github.com/VMarsocci/3DCD)
- **Multitask DSM-to-image** — Keeps height change and semantic change consistent. [Liu 2024](https://doi.org/10.1016/j.inffus.2024.102358) · Information Fusion · [code](https://github.com/qaz670756/MMCD)
- **HPMoE** — Fuses optical images and DSMs through height prompts and a mixture of experts. [Liu 2026](https://doi.org/10.1016/j.isprsjprs.2026.09.037) · ISPRS J.
- **DPG-CD** — Bridges earlier DSM and later image with an estimated depth prior. [Zhang 2026](https://arxiv.org/abs/2605.07151) · *preprint*

### 3D point clouds

**Distances and their uncertainty**

- **M3C2** — Measures change along the local normal, with a confidence interval. Start here. [Lague 2013](https://doi.org/10.1016/j.isprsjprs.2013.04.009) · ISPRS J.
- **M3C2-EP** — Propagates sensor and alignment error to every point. [Winiwarter 2021](https://doi.org/10.1016/j.isprsjprs.2021.06.011) · ISPRS J.
- **Multi-directional change** — Finds the direction of movement instead of assuming the normal. [Williams 2021](https://doi.org/10.1016/j.isprsjprs.2020.12.002) · ISPRS J.
- **Correspondence-driven M3C2** — Matches planar patches to lower uncertainty on rough surfaces. [Zahs 2022](https://doi.org/10.1016/j.isprsjprs.2021.11.018) · ISPRS J.
- **City-scale LiDAR change** — Object-level decisions gated by a local detection limit. No separate occlusion model. ◆ [Albaqami 2025](https://arxiv.org/abs/2510.21112) · *preprint*
- **LoDA** — Detection-limit-aware pipeline and benchmark. [Wang 2026](https://arxiv.org/abs/2608.05356) · *preprint*

**Occlusion and missing data**

Separating "changed" from "not observed" has a long history in laser scanning. Read these before proposing it as new.

- **Conflicting evidence along the laser ray** — Dempster–Shafer comparison of airborne scans. [Hebel 2013](https://doi.org/10.1016/j.isprsjprs.2013.09.005) · ISPRS J.
- **Empty, occupied, unknown** — Occupancy consistency for mobile mapping. [Xiao 2013](https://doi.org/10.5194/isprsannals-ii-5-w2-331-2013) · ISPRS Annals; extended in [Xiao 2015](https://doi.org/10.1016/j.isprsjprs.2015.04.011) · ISPRS J.
- **Changed, unchanged, unknown** — Labels buildings "unknown" when either date lacks data. [Xu 2015](https://doi.org/10.3390/rs71215867) · Remote Sensing
- **Voxel structure for large cities** — Scalable storage of free and occupied space. [Gehrung 2018](https://doi.org/10.5194/isprs-annals-iv-2-97-2018) · ISPRS Annals
- **Points plus voxels** — Handles incomplete observations at lower cost. [Gehrung 2020](https://doi.org/10.5194/isprs-annals-v-2-2020-703-2020) · ISPRS Annals
- **Certainty index** — Combines model probability with visibility at both dates. [van Arnhem 2025](https://repository.tudelft.nl/record/uuid:b1526eae-f17d-497c-a741-f4528479b03b) · MSc thesis

**Supervised networks**

- **Six methods compared** — DSM difference, C2C, M3C2, random forest and two networks; introduces Urb3DCD. [de Gélis 2021](https://doi.org/10.3390/rs13132629) · Remote Sensing
- **Siamese KPConv** — Multi-class change directly on raw points. [de Gélis 2023](https://doi.org/10.1016/j.isprsjprs.2023.02.001) · ISPRS J.
- **Change needs change information** — Hand-crafted features, above all one that measures change, add 4.70 points of change-class mIoU. [de Gélis 2023](https://arxiv.org/abs/2304.12639) · *preprint* · [code](https://github.com/IdeGelis/torch-points3d-SiamKPConvVariants)
- **3DCDNet** — Point-based street-level network; introduces SLPCCD. [Wang 2023](https://doi.org/10.1109/tgrs.2023.3295386) · TGRS · [code](https://github.com/wangle53/3DCDNet)
- **PGN3DCD** — Prior knowledge for rare changes; introduces HKCD. [Zhan 2024](https://doi.org/10.1109/tgrs.2024.3436854) · TGRS · [code](https://github.com/zhanwenxiao/PGN3DCD)
- **ME-CPT** — Cross-temporal point transformer with a segmentation task. [Zhang 2025](https://arxiv.org/abs/2501.14004) · *preprint* · [code](https://github.com/WHU-USI3DV/ME-CPT)
- **Semantic and geometric fusion** — Object-level features with a random forest. [Kharroubi 2025](https://doi.org/10.3390/rs17071311) · Remote Sensing
- **MSENet** — Change at the level of building instances. [Zhan 2026](https://doi.org/10.1016/j.isprsjprs.2026.03.016) · ISPRS J. · [code](https://github.com/zhanwenxiao/MSENet)
- **MISNet** — Multi-task semantic change; introduces HKSCD and UtrechtCD. [Zhan 2026](https://doi.org/10.1016/j.jag.2026.105246) · JAG
- **SRGCD** — Grows unchanged regions outward from reliable seeds. Code not yet released as of October 2026. ◆ [Wu 2026](https://openaccess.thecvf.com/content/CVPR2026/html/Wu_SRGCD_Stability-Driven_Region_Growth_Framework_for_3D_Change_Detection_CVPR_2026_paper.html) · CVPR · [repo](https://github.com/pengmoubuaixuexi/SRGCD)

**Without change labels**

- **Optimal transport** — Unbalanced transport between clouds with different coverage. [Fiorucci 2023](https://doi.org/10.1109/IGARSS52108.2023.10283101) · IGARSS
- **Implicit surfaces** — Fits a continuous surface per date, then compares. [Naylor 2023](https://arxiv.org/abs/2307.15428) · *preprint*
- **Deep clustering with contrastive learning** — Brings change vector analysis to point clouds. [de Gélis 2023](https://doi.org/10.1016/j.ophoto.2023.100044) · ISPRS Open J.
- **DC3DCD** — Unsupervised clusters that a person then names. [de Gélis 2023](https://doi.org/10.1016/j.isprsjprs.2023.10.022) · ISPRS J.
- **MUCD** — Trains a segmenter by asking unchanged regions to stay consistent. Trained on SLPCCD, it transfers to Urb3DCD better than the same segmenter trained with labels. ◆ [Wu 2025](https://doi.org/10.1609/aaai.v39i8.32918) · AAAI
- **ROI similarity** — Compares local structure rather than single points. [Wang 2026](https://doi.org/10.3390/electronics15204629) · Electronics

### 3D scenes and maps

**From images, through reconstruction**

- **City-scale change from SfM** — Non-rigid registration before comparing two reconstructions. [Yew 2021](https://arxiv.org/abs/2103.14314) · ICRA
- **3DGS-CD** — Finds moved, added and removed objects with Gaussian splatting. [Lu 2024](https://arxiv.org/abs/2411.03706) · RA-L
- **MV-3DCD** — Learns a change channel inside a Gaussian scene, without labels. [Galappaththige 2024](https://arxiv.org/abs/2412.03911) · CVPR 2025 · [code](https://github.com/chumsy0725/MV-3DCD)
- **O-SCD** — Online, label-free and pose-agnostic. [Galappaththige 2025](https://arxiv.org/abs/2511.12370) · CVPR 2026; successor [O-SCD++](https://arxiv.org/abs/2610.24462) · *preprint*
- **GS-DIFF** — Compares Gaussians directly and models how two reconstructions of an unchanged scene drift apart. ◆ [Galappaththige 2026](https://arxiv.org/abs/2605.07203) · *preprint*
- **SCaR-3D** — Signed-distance differencing with multi-view voting. [Zhou 2025](https://arxiv.org/abs/2512.22830) · 3DV 2026
- **PlenoCI** — A feature that stays stable between independent reconstructions. [Lai 2026](https://arxiv.org/abs/2609.28930) · *preprint*
- **SceneDiff** — Aligns two videos and compares regions only where both can see. No training. ◆ [Wu 2025](https://arxiv.org/abs/2512.16908) · ECCV 2026 · [code](https://github.com/yuqunw/scene_diff)
- **VGGT-CD** — Training-free registration between dates. The numbers cover registration; change maps are shown only as examples. ◆ [Zhang 2026](https://arxiv.org/abs/2605.16859) · *preprint* · [code](https://github.com/WZ-CS/VGGT-CD)
- **VGGT-Δ** — Light adapters on a frozen geometry model, trained on synthetic pairs. [Masquil 2026](https://arxiv.org/abs/2612.12912) · *preprint*

**From scans, for robots and maps**

- **Objects Can Move** — Discovers objects because they moved rigidly. [Adam 2022](https://arxiv.org/abs/2208.09870) · ECCV · [code](https://github.com/katadam/ObjectsCanMove)
- **POCD** — Probabilistic object state for semi-static scenes. [Qian 2022](https://arxiv.org/abs/2205.01202) · RSS
- **Panoptic Multi-TSDFs** — Object-level volumes that stay consistent over time. [Schmid 2021](https://arxiv.org/abs/2109.10165) · ICRA 2022 · [code](https://github.com/ethz-asl/panoptic_mapping)
- **LT-mapper** — Lifelong LiDAR maps from repeated sessions. [Kim 2021](https://arxiv.org/abs/2107.07712) · *preprint* · [code](https://github.com/gisbi-kim/lt-mapper)
- **RangeNetCD** — Unsupervised LiDAR change against a map, at robot speed. [Krawciw 2023](https://arxiv.org/abs/2309.10924) · CRV 2024
- **GMM and earth mover's distance** — Light unsupervised change detection for space habitats. [Santos 2024](https://doi.org/10.2514/6.2024-1960) · AIAA · [code](https://github.com/nasa/isaac/tree/master/anomaly/gmm-change-detection)
- **Chamelion** — Online change for construction sites, trained on synthesised edits. [Jang 2026](https://arxiv.org/abs/2602.08189) · RA-L

### 4D time series

**Terrain and structures**

- **4D filtering** — Uses redundancy in space and time to reveal very small movement. [Kromer 2015](https://doi.org/10.3390/rs71013029) · Remote Sensing
- **4D objects-by-change** — Segments a process in space and time rather than comparing pairs. [Anders 2020](https://doi.org/10.1016/j.isprsjprs.2019.11.025) · ISPRS J.; automated in [Anders 2021](https://doi.org/10.1016/j.isprsjprs.2021.01.015) · ISPRS J.
- **Full temporal information** — Recovers slow change that pairwise comparison misses. [Anders 2022](https://doi.org/10.1109/lgrs.2022.3148920) · GRSL
- **Kalman filtering** — Tracks change and its uncertainty at every location. [Winiwarter 2023](https://doi.org/10.5194/esurf-11-593-2023) · ESurf

**Satellite records**

- **BFAST** — Splits a series into trend, season and breaks. [Verbesselt 2010](https://doi.org/10.1016/j.rse.2009.08.014) · RSE · [code](https://github.com/bfast2/bfast)
- **LandTrendr** — Fits yearly trajectories of disturbance and recovery. [Kennedy 2010](https://doi.org/10.1016/j.rse.2010.07.008) · RSE · [code](https://github.com/eMapR/LT-GEE)
- **CCDC** — Continuous change and land cover from every clear Landsat view. [Zhu 2014](https://doi.org/10.1016/j.rse.2014.01.011) · RSE · [code](https://github.com/GERSL/CCDC)
- **Continuous urban change** — Consistent change between consecutive dates. [Hafner 2024](https://arxiv.org/abs/2406.17458) · TGRS · [code](https://github.com/sebastianhafner/ContUrbanCD)
- **TiMo** — Foundation model for satellite image time series. [Qin 2025](https://arxiv.org/abs/2505.08723) · *preprint*

**Evolving scenes**

- **ChronoGS** — Separates what persists from what changes across periods. [Wang 2025](https://arxiv.org/abs/2511.18794) · CVPR 2026
- **ReScene4D** — Keeps object identity across sparse indoor revisits. [Steiner 2026](https://arxiv.org/abs/2601.11508) · CVPR 2026

### Pretrained and predictive 3D representations

Not change detectors, but candidate feature extractors and pretraining objectives.

- **Sonata** — Point features that work under linear probing; analyses the shortcut where features collapse to simple geometry. [Wu 2025](https://arxiv.org/abs/2503.16429) · CVPR · [code](https://github.com/facebookresearch/sonata)
- **Concerto** — Joint 2D–3D self-supervision. [Zhang 2025](https://arxiv.org/abs/2510.23607) · NeurIPS · [code](https://github.com/Pointcept/Concerto)
- **I-JEPA** — Predicts the representation of hidden image regions. [Assran 2023](https://arxiv.org/abs/2301.08243) · CVPR
- **Point-JEPA** — [Saito 2024](https://arxiv.org/abs/2404.16432) · [code](https://github.com/Ayumu-J-S/Point-JEPA); **3D-JEPA** — [Hu 2024](https://arxiv.org/abs/2409.15803). The same idea for point clouds. *Preprints.*
- **AD-L-JEPA** — Predicts bird's-eye-view features from driving LiDAR. [Zhu 2025](https://arxiv.org/abs/2501.04969) · AAAI 2026 · [code](https://github.com/HaoranZhuExplorer/adljepa)
- **J3PA** — Removes the position leak that lets a predictor cheat on point clouds. [Nässlander 2026](https://arxiv.org/abs/2611.35165) · *preprint*
- **SR-JEPA** — Asks what a predictor infers when a whole object is missing. [Zhou 2026](https://arxiv.org/abs/2608.05774) · *preprint*

## Tools

- [CloudCompare](https://github.com/CloudCompare/CloudCompare) — View clouds, compute C2C and M3C2, inspect errors by eye.
- [py4dgeo](https://github.com/3dgeo-heidelberg/py4dgeo) — M3C2, M3C2-EP, 4D objects-by-change and registration in Python.
- [Open3D](https://github.com/isl-org/Open3D) and [PDAL](https://github.com/PDAL/PDAL) — Point cloud processing and pipelines.
- [CSF](https://github.com/jianboqi/CSF) — Ground filtering without labels.
- [Open-CD](https://github.com/likyoo/open-cd) — Toolbox of 2D change detectors.
- [TorchGeo](https://github.com/torchgeo/torchgeo) — Geospatial datasets, samplers and models for PyTorch.
- [Pointcept](https://github.com/Pointcept/Pointcept) — 3D backbones and pretraining.

## Related lists

- [awesome-remote-sensing-change-detection](https://github.com/wenhwu/awesome-remote-sensing-change-detection) — Broad and frequently updated; go there for 2D coverage.
- [Awesome-Scene-Change-Detection](https://github.com/DoongLi/Awesome-Scene-Change-Detection) — Scene change detection for robotics.

## Contributing

Open an issue or pull request. For each paper, please include:

1. A DOI or arXiv link, the venue, and code if it exists.
2. One sentence saying what the work does. For a method, name the source of false change it addresses.
3. A quick check that the paper has not been retracted or superseded.

Corrections are as welcome as additions, especially leaked splits, broken downloads and failed reproductions. Please link the evidence.

*DOIs and retraction records last checked in December 2026.*
