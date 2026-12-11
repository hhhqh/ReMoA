<h1 align="center">ReMoA</h1>

<p align="center">
  <strong>Cross-Satellite Moving Vehicle Detection in Satellite Videos<br>
  via Spatial Detail Recovery and Motion-Guided Adaptation</strong>
</p>

<p align="center">
  <em>ISPRS Journal of Photogrammetry and Remote Sensing · Under Review</em>
</p>

<p align="center">
  <a href="https://huggingface.co/facebook/dinov3-vitl16-pretrain-sat493m"><img src="https://img.shields.io/badge/Backbone-DINOv3-587E96?style=flat-square" alt="DINOv3"></a>
  <img src="https://img.shields.io/badge/Trainable%20Parameters-3.47M-789787?style=flat-square" alt="3.47M trainable parameters">
  <img src="https://img.shields.io/badge/Code-Coming%20Soon-8A929A?style=flat-square" alt="Code coming soon">
</p>

## Overview

ReMoA adapts frozen vision foundation representations to the spatial precision and motion sensitivity required for tiny moving vehicle detection in satellite videos. It addresses three challenges: weak vehicle responses at pixel-level scales, appearance ambiguity between moving vehicles and static structures, and observation differences across satellite platforms.

Built upon a frozen [DINOv3 ViT-L/16](https://huggingface.co/facebook/dinov3-vitl16-pretrain-sat493m) backbone, ReMoA combines spatial detail recovery with motion-guided adaptation. The complete detector has **3.47M trainable parameters**, including the detection head.

## Method

<p align="center">
  <img src="assets/framework.png" alt="ReMoA architecture: frozen DINOv3 backbone, SDA-FPA, DRIFT, and center-based detection head" width="100%">
</p>
<p align="center"><em>Overview of the ReMoA framework.</em></p>

- **SDA-FPA — Sub-pixel Detail-Aware Feature Pyramid Adapter.** Integrates pixel-native details with multilevel foundation features through dynamic sampling and asymmetric fusion to recover fine-grained vehicle localization cues.
- **DRIFT — Differential Radiance-Decoupled Injection with Fused Temporal Streams.** Extracts contrast-aware motion evidence, consolidates temporal responses across support frames, and selectively injects motion-supported features into the target-frame representation.
- **Detection head.** Predicts vehicle centers, bounding-box sizes, and local offsets from the adapted representation.

## Datasets

| Dataset | Satellite | Evaluation setting | Data access |
| :--- | :--- | :--- | :--- |
| **VISO** | Jilin-1 | 67 training, 3 validation, and 7 test sequences; HiEUM-refined test annotations | [Benchmark](https://github.com/QingyongHu/VISO) · [Refined annotations](https://github.com/ChaoXiao12/Moving-object-detection-in-satellite-videos-HiEUM) |
| **SDM-Car** | Luojia 3-01 | Official 64/15/20 training/validation/test split; native-scale 640 × 640 evaluation crops | [Dataset and downloads](https://github.com/TanedaM/SDM-Car#download) |
| **SkySat** | SkySat-1 | External evaluation only; two spatial crops from the same 700 consecutive frames of a single acquisition | [Annotations](https://github.com/zhangjunpeng9354/satellite_video_mod_groundtruth) · [Footage preview](https://www.youtube.com/watch?v=lKNAY5ELUZY) · [Data access](https://docs.planet.com/data/imagery/skysat/item-types/skysatvideo/) |

The [SkySat benchmark description](https://www.mdpi.com/2072-4292/18/1/112) provides acquisition and annotation details. The publicly available footage is a preview; access to the original video is handled by the data provider.

## Results

### In-domain detection

| Training source | Test dataset | F1 (%) |
| :--- | :--- | ---: |
| VISO | VISO | **90.2** |
| SDM-Car | SDM-Car | **80.3** |

### Cross-satellite transfer

| Training source | Test dataset | F1 (%) | F1 retention (%) |
| :--- | :--- | ---: | ---: |
| VISO | SDM-Car | **63.6** | 79.2 |
| SDM-Car | VISO | **82.1** | 91.0 |
| VISO | SkySat | **85.2** | — |
| SDM-Car | SkySat | **85.6** | — |

F1 retention is defined relative to the corresponding target-domain in-domain F1. Retention is not reported for SkySat because no SkySat in-domain model is trained.

**Evaluation protocol.** Training and checkpoint selection use only source-domain data. Evaluation preserves native pixel spacing. For methods producing confidence scores, predictions with scores greater than 0.30 are retained and greedily matched to the nearest unmatched ground-truth center in descending confidence order, subject to a maximum center-to-center distance of five pixels. Recall, precision, and F1 are computed separately for each test video and averaged with equal weight across videos.

## Code Release

The manuscript is currently under review. The implementation, data preparation instructions, training and evaluation configurations, and commands to reproduce the reported results will be made publicly available in this repository upon acceptance.
