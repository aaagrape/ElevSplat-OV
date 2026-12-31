<div align="center">

# 🛰️ ElevSplat-OV

### Elevation-Guided Feed-Forward 3D Gaussian Splatting for Open-Vocabulary Satellite Scene Understanding

![3D Gaussian Splatting](https://img.shields.io/badge/3D-Gaussian_Splatting-2563EB?style=flat-square)
![Satellite Imagery](https://img.shields.io/badge/Satellite-Imagery-0891B2?style=flat-square)
![Open Vocabulary](https://img.shields.io/badge/Open--Vocabulary-Segmentation-7C3AED?style=flat-square)
![Feed Forward](https://img.shields.io/badge/Feed--Forward-Reconstruction-059669?style=flat-square)
![Label Free](https://img.shields.io/badge/Label--Free-Learning-EA580C?style=flat-square)

**Joint open-vocabulary 3D semantic segmentation, elevation recovery, and novel-view synthesis from sparse-view satellite images.**

**⚡ 0.96 s per scene · 🎯 44.75% mIoU · 🏔️ 4.75 m DSM MAE on DFC-19**

</div>

---

## 🔍 Abstract

Open-vocabulary 3D scene understanding from sparse-view satellite imagery enables flexible semantic interpretation of large-scale environments beyond predefined categories. However, lifting 2D vision-language semantics into metric 3D space under nonlinear Rational Polynomial Coefficient (RPC) geometry remains challenging, particularly in the absence of semantic annotations and ground-truth elevation data.

We introduce **ElevSplat-OV**, a label-free, feed-forward 3D Gaussian Splatting framework that decouples vision-language semantics from geometric lifting. A feed-forward geometric backbone predicts pixel-aligned metric 3D Gaussians and per-pixel elevations in a single pass. The predicted elevations guide inverse and forward RPC projections to aggregate multi-view semantic features directly in the native embedding space of a frozen vision-language model.

Trained without semantic labels or ground-truth digital surface models (DSMs), ElevSplat-OV jointly produces novel-view RGB images, elevation maps, and 3D-consistent open-vocabulary segmentation in **0.96 seconds per scene**. Experiments on DFC-19 and zero-shot evaluation on MVS3D demonstrate its semantic accuracy, geometric fidelity, and cross-dataset generalization.

## 🌍 Introduction

Understanding satellite scenes in 3D requires both accurate geometric reconstruction and flexible semantic recognition. Given sparse satellite observations and arbitrary text queries, the goal is to recover metric scene geometry while identifying semantic regions across different viewpoints.

Existing 2D open-vocabulary models lack explicit 3D elevation context and are susceptible to single-view ambiguities. Meanwhile, existing 3D semantic Gaussian approaches often rely on computationally expensive per-scene optimization, compressed semantic representations, or camera models that inadequately capture satellite imaging geometry.

**ElevSplat-OV** addresses these challenges by using predicted elevation as the geometric link between multi-view satellite observations and dense vision-language features. This enables efficient, geometrically consistent semantic aggregation while preserving the open-vocabulary capabilities of pretrained vision-language models.

<div align="center">
  <img src="./introduction.png" alt="Motivation and performance comparison of ElevSplat-OV with 2D and 3D open-vocabulary methods" width="100%">
  <br>
  <em>Given three sparse satellite views and arbitrary text queries, ElevSplat-OV jointly recovers scene elevation, synthesizes novel views, and predicts 3D-consistent open-vocabulary semantics. The comparison on DFC-19 highlights its balance of semantic accuracy, elevation accuracy, and inference speed.</em>
</div>

## ⚙️ Method

### Overview

ElevSplat-OV takes sparse-view satellite images and their associated **RPC camera models** as input and constructs a semantic 3D Gaussian representation in a single forward pass.

The framework consists of a trainable RPC-aware geometric backbone and a frozen vision-language feature extraction branch. The geometric backbone estimates refined per-pixel elevations and predicts Gaussian geometry and appearance parameters. Guided by the recovered elevations, dense semantic features from multiple views are aligned through RPC projections and adaptively aggregated into a shared 3D representation.

Each Gaussian carries a native **512-dimensional CLIP embedding**, enabling direct open-vocabulary querying alongside novel-view rendering and elevation recovery.

<div align="center">
  <img src="./overview.png" alt="Overview of the ElevSplat-OV framework for elevation-guided multi-view semantic lifting and 3D Gaussian reconstruction" width="100%">
  <br>
  <em>Overview of ElevSplat-OV. Predicted elevations guide RPC-based multi-view feature alignment and geometry-aware semantic aggregation, enabling decoder-free open-vocabulary querying and novel-view rendering.</em>
</div>

### 📐 RPC-Aware Feed-Forward Geometry

A trainable geometric backbone incorporates structural guidance from a **frozen Depth Anything 3 (DA3) model** to estimate refined per-pixel elevations from sparse satellite observations.

The predicted elevations and RPC camera models establish the metric 3D positions of pixel-aligned Gaussians. Together with learned covariance, opacity, and appearance parameters, these Gaussians form a unified scene representation for elevation recovery and novel-view synthesis.

### 🏔️ Elevation-Guided Semantic Lifting

A frozen **CLIP + SimFeatUp** teacher extracts dense vision-language features from each input image. For every reference pixel, its predicted elevation enables inverse RPC projection into 3D space, followed by forward RPC projection into the remaining source views.

This elevation-guided correspondence allows semantic features from different viewpoints to be sampled at geometrically aligned locations while respecting the nonlinear satellite imaging geometry.

### 🧩 Geometry-Aware Multi-View Aggregation

A trainable geometry gate adaptively weights semantic observations from different views according to their geometric consistency. The resulting multi-view features are attached to individual 3D Gaussians in the original **512-dimensional CLIP embedding space**.

Preserving the native vision-language representation avoids lossy feature compression and supports consistent semantic interpretation across viewpoints.

### 💬 Decoder-Free Open-Vocabulary Querying

Arbitrary text queries are encoded into the same embedding space as the Gaussian semantic features. Direct similarity computation between visual and textual embeddings enables flexible semantic segmentation without an additional semantic decoder or a predefined category-specific classifier.

The reconstructed scene can therefore be queried with different semantic categories without retraining or per-scene optimization.

### 🎯 Label-Free Joint Learning

ElevSplat-OV is trained end-to-end without manually annotated semantic labels or ground-truth DSMs. The learning framework combines three complementary objectives:

- **Photometric Reconstruction** — supervises scene appearance and geometric reconstruction through multi-view image observations.
- **Stochastic Feature Distillation** — transfers dense semantic knowledge from the frozen vision-language teacher to the 3D Gaussian representation.
- **Cross-View Consistency** — encourages geometrically corresponding observations to maintain consistent semantic representations across viewpoints.

Together, these objectives enable joint learning of metric geometry, visual appearance, and open-vocabulary semantics from sparse-view satellite imagery.

## 📊 Experimental Results

### Quantitative Performance

ElevSplat-OV is evaluated on **DFC-19** and further tested on **MVS3D** in a zero-shot setting without fine-tuning.

| Dataset | Evaluation Setting | mIoU (%) ↑ | DSM MAE (m) ↓ |
|:--------|:-------------------|:----------:|:-------------:|
| DFC-19 | In-domain | **44.75** | **4.75** |
| MVS3D | Zero-shot | **33.72** | **5.15** |

### 🚀 Key Results

- **Semantic Accuracy** — improves mIoU by **3.80 percentage points** over the 2D open-vocabulary baseline SegEarth-OV on DFC-19.
- **3D Scene Understanding** — outperforms the evaluated 3D semantic methods by **12.23–33.22 percentage points** in mIoU.
- **Elevation Recovery** — reduces DSM MAE by **2.50–6.08 m** compared with the evaluated 3D semantic baselines.
- **Inference Efficiency** — processes each scene in **0.96 seconds**, achieving over **35× faster inference** than Feature 3DGS.
- **Zero-Shot Generalization** — achieves **33.72% mIoU** and **5.15 m DSM MAE** on MVS3D without fine-tuning.

## 🙏 Acknowledgements

This work benefits from advances in 3D Gaussian Splatting, satellite scene reconstruction, and open-vocabulary vision-language learning. We thank the authors of Depth Anything 3, CLIP, SimFeatUp, and the related research projects for their valuable contributions and publicly available resources.
