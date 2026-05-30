# YOLO-Inspired PCB Defect Detection

This repository contains a Deep Learning for Visual Recognition course project exploring object detection and classification for printed circuit board defects using PyTorch.

The project compares a simple CNN-based object detection baseline with a YOLO-inspired grid-based model. The goal was not to build a production-level detector, but to understand the core mechanics of object detection, including bounding-box encoding, grid-based prediction, localization loss, object confidence, classification, and model evaluation.

## Project Overview

Printed circuit board defect detection is an important task for electronics manufacturing and quality control. In this project, synthetic PCB defect images are used to explore how object detection models can localize and classify defect types.

The repository includes:

- A CNN-based object detection baseline
- A YOLO-inspired grid-based object detector
- Custom dataset loading and annotation parsing
- YOLO-style grid encoding
- Experiments with learning rate, batch size, grid size, data augmentation, and ResNet-50 backbone
- Evaluation using IoU, precision, recall, and F1-score

## Dataset

The project uses the public PCB defect dataset available on Kaggle:

https://www.kaggle.com/datasets/akhatova/pcb-defects

The dataset is not included in this repository. Download it manually and place it under:

```text
data/pcb-defect-dataset/
