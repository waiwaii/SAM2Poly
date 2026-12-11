# SAM2Poly

**SAM2Poly: Polygonal Building Segmentation via Contour Relation Modeling with Frozen SAM**

## Introduction

Accurate building footprint extraction from high-resolution remote sensing imagery is essential for urban mapping and geospatial analysis. Although the Segment Anything Model (SAM) demonstrates strong segmentation capabilities, its pixel-wise masks do not explicitly represent the corners and edges that characterize building geometry.

To address this limitation, SAM2Poly is proposed as a parameter-efficient framework for polygonal building segmentation that preserves the original architecture and pretrained weights of SAM.

## Overview

SAM2Poly introduces a Contour Relation Modeling (CRM) module that utilizes initial building contours as geometric priors and integrates multi-scale visual features from frozen SAM with contour-level geometric information.

By modeling local structural relationships and global contour dependencies, CRM progressively refines contour point positions and identifies building corners, generating geometrically accurate and structurally consistent building polygons.

The framework supports both contour initialization from frozen SAM predictions and polygon refinement based on existing building extraction methods.

## Highlights

- Parameter-efficient polygonal building segmentation with frozen SAM.
- Contour Relation Modeling for boundary alignment and corner identification.
- Integration of local structural relationships and global contour dependencies.
- Flexible contour initialization and polygon refinement.
- Evaluation on Inria, WHU, and SpaceNet datasets.

## Code Availability

**Coming Soon!**

The source code is currently being prepared and will be released in this repository.

Stay tuned for future updates.

Thank you for your interest in SAM2Poly!
