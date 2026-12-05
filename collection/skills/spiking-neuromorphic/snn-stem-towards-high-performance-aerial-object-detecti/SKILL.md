---
name: snn-stem-towards-high-performance-aerial-object-detecti
description: "SNN-STEM: Towards High-Performance Aerial Object Detection with Frequency-Enhanced Spiking Neural Networks"
tags: [cs.CV, cs.NE]
source: arxiv
arxiv_id: 2611.41219
utility: 0.85
published: 2026-11-30
---

# SNN-STEM: Towards High-Performance Aerial Object Detection with Frequency-Enhanced Spiking Neural Networks

**Authors:** 
**Published:** 2026-11-30
**arXiv:** [2611.41219](https://arxiv.org/abs/2611.41219)
**Categories:** cs.CV, cs.NE
**Utility Score:** 0.85

## Abstract

Object detection from unmanned aerial vehicles (UAVs) is an important task in edge intelligence, but UAVs' endurance is severely limited by the high energy consumption of conventional Artificial Neural Networks (ANNs). While Spiking Neural Networks (SNNs) offer a promising, energy-efficient alternative, an accuracy gap remains in complex aerial scenes. In this paper, we identify that this gap may derive from the intrinsic frequency-domain properties of spiking neurons: they act as a temporal low-pass filter, attenuating high-frequency information crucial for encoding precision, and as a spatial "low-cut" filter, eroding low-frequency components vital for representing prevalent small objects in aerial imagery. To overcome these challenges, we propose SNN-STEM: spatial and temporal enhancement modules. Our temporal module enriches input with multi-frequency cues via a novel RGB-F encoding, while our spatial module supplements attenuated low-frequency signals using a frequency-aware shortcut. Extensive experiments on the VisDrone and VHR-10 datasets demonstrate that SNN-STEM consistently boosts the performance of state-of-the-art SNN detectors with minimal overheads. In particular, the enhanced SpikeYOLO models improve both mAP50 and mAP50:95 on VHR-10, supporting the effectiveness of SNN-STEM for high-performance, energy-efficient aerial object detection.

## Key Contributions

- SNN-STEM: spiking neurons act as temporal low-pass and spatial low-cut filters; frequency-domain compensation closes aerial-detection gap at edge power budgets
- Published 2026-11-30

## Activation

snn, stem, towards, high, performance, aerial, object, detecti, utility-0.85
