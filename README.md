# tfg-breast-cancer-wsi-segmentation
Bachelor's thesis (UPC-FIB) on deep learning segmentation of tumoral tissue (CIS/IC) in breast cancer H&amp;E Whole Slide Images, integrating the CONCH foundation model into a U-Net architecture. Report only (code is private due to collaboration with the DigiPatICS/ICS project).

# Segmentation of Tumoral Tissue in Breast Cancer H&E Whole Slide Images

Bachelor's Thesis (TFG) — Bachelor's Degree in Artificial Intelligence
Facultat d'Informàtica de Barcelona (FIB), Universitat Politècnica de Catalunya (UPC) — BarcelonaTech

**Author:** Anna Casanovas Poirier
**Thesis supervisor:** Verónica Vilaplana Besler (Department of Signal Theory and Communications)
**Thesis co-supervisor:** Lauren Jiménez Martín (Department of Signal Theory and Communications)
**Date:** 29/06/2026

---

## About this repository

This repository hosts the **written thesis report (PDF)** for my bachelor's thesis, developed within the **DigiPatICS** project framework in collaboration with the **Institut Català de la Salut (ICS)** hospitals in Catalonia.

> **Note on the code:** The implementation code developed for this thesis is **not published in this repository**. It was built as part of a collaboration with the DigiPatICS project and the ICS hospital network, and remains **private** in accordance with the terms of that collaboration. This repository is intended solely to make the written report publicly accessible.

## Abstract

This project contributes to the automated semantic segmentation of Hematoxylin & Eosin (H&E) stained Breast Cancer Whole Slide Images (WSIs) within the DigiPatICS project framework, across all Institut Català de la Salut (ICS) hospitals in Catalonia. The main goal is to achieve high-precision segmentation of two types of breast cancer tissue: **Carcinoma in Situ (CIS)** and **Invasive Carcinoma (IC)**. Since WSIs are extremely large, they cannot be processed as a whole; inference is instead performed on local tiles extracted at defined magnifications, which introduces spatial discontinuity challenges at tile boundaries.

The thesis builds upon an existing architecture that pairs a foundation model (CTransPath) encoder with a U-Net convolutional decoder, and evaluates every stage of the inference pipeline to propose improvements:

1. **Encoder replacement** — integrating **CONCH** (CONtrastive Captioning of Histopathology), a state-of-the-art computational pathology vision foundation model, as the core feature extractor, with **LoRA** fine-tuning.
2. **Spatial continuity reconstruction** — a probabilistic **weighted (Hann window) blending** of tiles as a spatial regularizer to reduce border discontinuities and edge artifacts from tile-level inference.
3. **Resolution study** — evaluation of different tile sizes and magnifications, including a **multi-resolution (HookNet-based) architecture** to jointly capture local cellular morphology and broader spatial context.

Experiments on a diverse clinical dataset of 96 fully annotated consensus WSIs show improvements over the baseline at both tile-level and slide-level evaluation when using the CONCH encoder, together with the proposed fusion and processing strategies. The final proposed model balances dense segmentation performance, spatial homogeneity, and interpretability, showing strong potential as a safe, regulatory-compliant human-in-the-loop triaging tool for digital pathology workflows.

**Keywords:** Digital Pathology, Breast Cancer, Semantic Segmentation, Foundation Models, CONCH, Weighted Blending Fusion, Multi-Resolution.

## Contents of the report

- Introduction and Clinical Context
- Theoretical Framework (U-Net, Vision Transformers & Foundation Models, Multi-resolution Architectures, Evaluation Metrics)
- Data
- The Baseline Model
- Proposed Changes (CONCH integration, LoRA fine-tuning, multi-resolution pipeline, HED stain augmentation, weighted tiling fusion, spatial uncertainty quantification)
- Experiments and Results
- Conclusions
- Appendices: Ethical & Social Implications, Environmental Impact, Cost Analysis, Work Plan & Project Management, Additional Tables and Results

## Context

This work was carried out within the **DigiPatICS** project, a digital pathology initiative spanning the hospitals of the Institut Català de la Salut (ICS) in Catalonia, in collaboration with the UPC Department of Signal Theory and Communications.

## Contact

Anna Casanovas Poirier — Facultat d'Informàtica de Barcelona (FIB), UPC
