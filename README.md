# XAI-CameraHMR

Explainability analysis of CameraHMR for perspective-aware 3D human pose and shape estimation.

## Overview

This repository contains an explainable AI (XAI) project built around **CameraHMR: Aligning People with Perspective**.

CameraHMR improves monocular 3D human pose and shape estimation by introducing:
- **HumanFoV**, a model that predicts camera field of view from images of people
- a **perspective-aware CameraHMR** model that uses camera information during prediction
- **DenseKP** and **CamSMPLify** to generate improved pseudo-ground-truth with dense surface keypoints and a full perspective camera model

The goal of this project is not to reproduce the paper from scratch, but to **analyze and explain why CameraHMR works better than weak-perspective baselines such as HMR2.0**, especially in challenging cases like:
- strong foreshortening
- off-center subjects
- wide-angle or non-default camera intrinsics
- non-average body shapes