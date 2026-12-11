# ReMoA

**Cross-Satellite Moving Vehicle Detection in Satellite Videos via Spatial Detail Recovery and Motion-Guided Adaptation**

Qinghua Tan, Hongyu Shi, Heng Qi, Xinyu Guo, Luliang Tang, Yafei Liu, Yingdong Gu, and Zhengxiong Gu

> **Under review at the ISPRS Journal of Photogrammetry and Remote Sensing.** We will open-source the implementation on GitHub upon acceptance, together with data preparation instructions, training and evaluation configurations, and commands to reproduce the reported results.

## Method

ReMoA detects tiny moving vehicles in satellite videos. It adapts frozen [DINOv3 ViT-L/16](https://huggingface.co/facebook/dinov3-vitl16-pretrain-sat493m) features to localize vehicles that occupy only a few pixels and distinguish them from bright, stationary structures. The complete detector has **3.47 million trainable parameters**, including the detection head.

![ReMoA architecture with a frozen DINOv3 backbone, a spatial detail adapter, a motion-guided temporal adapter, and a center-based detection head](assets/framework.png)

- **SDA-FPA** (Sub-pixel Detail-Aware Feature Pyramid Adapter) combines pixel-level image details with features from multiple DINOv3 layers. It uses learned fractional sampling offsets and asymmetric fusion to recover fine localization cues.
- **DRIFT** extracts motion evidence through contrast-aware feature differencing, consolidates it across support frames, and selectively injects it into the target-frame features. A lightweight detection head predicts vehicle centers, sizes, and offsets.

## Datasets

| Dataset | Satellite | Use in ReMoA | Data access |
| --- | --- | --- | --- |
| **VISO** | Jilin-1 | 67 training, 3 validation, and 7 held-out test sequences. Evaluation uses the HiEUM-refined test annotations. | [VISO benchmark and downloads](https://github.com/QingyongHu/VISO) · [HiEUM refined annotations](https://github.com/ChaoXiao12/Moving-object-detection-in-satellite-videos-HiEUM) |
| **SDM-Car** | Luojia 3-01 | Official split of 64 training, 15 validation, and 20 test sequences. Evaluation uses native-scale 640 × 640 crops. | [Official dataset and downloads](https://github.com/TanedaM/SDM-Car#download) |
| **SkySat** | SkySat-1 | External evaluation on two spatial crops from the same 700 consecutive frames of one acquisition. | [Vehicle annotations](https://github.com/zhangjunpeng9354/satellite_video_mod_groundtruth) · [Original footage preview](https://www.youtube.com/watch?v=lKNAY5ELUZY) · [SkySat Video product and data access](https://docs.planet.com/data/imagery/skysat/item-types/skysatvideo/) |

The [SkySat benchmark description](https://www.mdpi.com/2072-4292/18/1/112) provides acquisition and annotation details. The public footage is a preview. Access to the original video data is handled by the provider.

## Results

Training and checkpoint selection use only the source domain. Evaluation preserves native pixel spacing and matches each prediction to the nearest unmatched ground-truth center within five pixels.

| Training source | Test dataset | F1 (%) |
| --- | --- | ---: |
| VISO | VISO | 90.2 |
| SDM-Car | SDM-Car | 80.3 |
| VISO | SDM-Car | 63.6 |
| SDM-Car | VISO | 82.1 |
| VISO | SkySat | 85.2 |
| SDM-Car | SkySat | 85.6 |

Bidirectional transfer retains **79.2%** of the target-domain in-domain F1 from VISO to SDM-Car and **91.0%** from SDM-Car to VISO.
