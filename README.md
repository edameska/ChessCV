# HybridChessNet ♟️

Hybrid deep learning system for chess piece detection and classification using computer vision and feature fusion.

## Overview

HybridChessNet combines:

- **CNN image features** for texture and visual patterns
- **Handcrafted geometric descriptors** for shape recognition

This improves robustness when distinguishing visually similar chess pieces.

## Features

- Multi-class chess piece classification (12 classes)
- Custom sliding-window detector for locating pieces
- Image preprocessing and segmentation pipeline
- Geometric feature extraction (moments, area, perimeter, aspect ratio)
- CNN + MLP late-fusion architecture
- Benchmark comparison with CNN-only and SVM baselines

## Tech Stack

- Python
- PyTorch
- OpenCV
- NumPy
- scikit-learn
- Matplotlib

## Results

- Hybrid model achieved up to **97% classification accuracy**
- Improved prediction consistency across multiple runs
- Outperformed standalone geometric and CNN baselines
