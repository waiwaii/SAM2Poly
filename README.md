# SAM2Poly

**SAM2Poly: Polygonal Building Segmentation via Contour Relation Modeling with Frozen SAM**

## Introduction

Building segmentation aims to delineate the spatial extent of buildings in remote sensing imagery and provides essential information for urban mapping and geospatial analysis. Advances in deep learning have substantially improved the identification of building regions, with many methods producing pixel-wise segmentation masks. In high-resolution imagery, however, accurate building segmentation also requires preserving boundary details and characteristic shape structures, particularly the edges and corners of individual buildings. Pixel-wise masks describe building coverage but do not explicitly encode these geometric relationships.

## Overview

We propose SAM2Poly, a parameter-efficient framework that learns polygon geometry from the pretrained visual representations of frozen SAM. Its Contour Relation Modeling (CRM) module uses initial building contours as geometric priors and integrates local structural relationships and global contour dependencies to guide point positioning and corner identification.

When initialized directly from frozen SAM predictions, only CRM, with 3.17 million trainable parameters, requires training, and the features extracted for mask generation are reused for refinement. CRM can also refine polygons supplied by existing extraction methods.

Experiments on Inria, WHU, and four SpaceNet cities show improvements in polygon geometry under both initialization settings. Additional evaluations of corner accuracy, computational cost, and cross-city transfer demonstrate the effectiveness of the proposed refinement framework.

## Main Contributions

- We propose SAM2Poly, a parameter-efficient framework that extends the segmentation capabilities of frozen SAM to explicit building polygon geometry without modifying its architecture or pretrained weights.

- We develop a Contour Relation Modeling (CRM) module that associates pretrained visual evidence with evolving contour structure, integrating local structural relationships and global dependencies to guide boundary alignment and corner identification.

- Experiments on Inria, WHU, and SpaceNet demonstrate the effectiveness of CRM under two initialization settings. Additional geometric evaluation, computational analysis, and cross-city transfer experiments characterize its refinement capability and practical trade-offs.

## Code Availability

**Coming Soon!**

The source code is currently being prepared and will be released in this repository.

Stay tuned for future updates.

Thank you for your interest in SAM2Poly!
