# Vietnam-Traffic-Sign-Detection
<div align="center">

# 🇻🇳 Vietnam Traffic Sign Detection Benchmark

### Benchmarking YOLO11s, Faster R-CNN and SSD300 on Vietnamese Traffic Sign Detection

<p align="center">
<img src="assets/banner.png" width="100%">
</p>

[![Python](https://img.shields.io/badge/Python-3.12-blue.svg)]()
[![PyTorch](https://img.shields.io/badge/PyTorch-2.x-red.svg)]()
[![YOLO11](https://img.shields.io/badge/YOLO-v11-green.svg)]()
[![License](https://img.shields.io/badge/License-MIT-yellow.svg)]()

</div>

---

# Overview

This project presents a comprehensive benchmark of three state-of-the-art object detection models:

- YOLO11s
- Faster R-CNN
- SSD300

for Vietnamese Traffic Sign Detection.

The project covers the complete pipeline including

- Dataset visualization
- Data preprocessing
- Class imbalance handling
- Data augmentation
- Model training
- Performance evaluation
- Model comparison

---

# Demo

<p align="center">

<img src="assets/demo.gif" width="850">

</p>

---

# Dataset

| Property | Value |
|------------|---------|
| Images | 3216 |
| Objects | 8334 |
| Classes | 52 |
| Annotation | YOLO |

---

# Pipeline

<p align="center">

<img src="assets/pipeline.png" width="900">

</p>

```
Dataset
      │
      ▼
Visualization
      │
      ▼
Preprocessing
      │
      ▼
Class Imbalance Handling
      │
      ▼
Data Augmentation
      │
      ▼
Training
      │
      ▼
Evaluation
      │
      ▼
Benchmark
```

---

# Models

| Model | Backbone | Detector |
|---------|------------|------------|
| YOLO11s | CSPDarkNet | One-stage |
| SSD300 | VGG16 | One-stage |
| Faster R-CNN | ResNet50 + FPN | Two-stage |

---

# Architectures

## YOLO11s

<p align="center">
<img src="assets/yolo_architecture.png">
</p>

---

## Faster R-CNN

<p align="center">
<img src="assets/fasterrcnn_architecture.png">
</p>

---

## SSD300

<p align="center">
<img src="assets/ssd300_architecture.png">
</p>

---

# Data Preprocessing

✔ Dataset Visualization

✔ Dataset Split

✔ Annotation Conversion

✔ Duplicate Image Removal (pHash)

✔ Weighted Sampling

✔ Albumentations

✔ Rare Class Augmentation

---

# Benchmark

| Model | Precision | Recall | F1 | mAP50 | mAP50-95 | FPS |
|---------|-----------|-----------|----------|-----------|------------|----------|
| YOLO11s | | | | | | |
| Faster R-CNN | | | | | | |
| SSD300 | 0.8876 | 0.7970 | 0.8398 | 0.7904 | 0.5072 | 38.02 |

---

# Training Curves

<p align="center">

<img src="assets/train_loss.png" width="47%">

<img src="assets/map_curve.png" width="47%">

</p>

---

# Visual Results

<p align="center">

<img src="assets/result1.jpg" width="32%">

<img src="assets/result2.jpg" width="32%">

<img src="assets/result3.jpg" width="32%">

</p>

---

# Repository Structure

```
Vietnam-Traffic-Sign-Detection/

│
├── assets/
│   ├── banner.png
│   ├── demo.gif
│   ├── pipeline.png
│   ├── yolo_architecture.png
│   ├── fasterrcnn_architecture.png
│   ├── ssd300_architecture.png
│   ├── result1.jpg
│   ├── result2.jpg
│   ├── result3.jpg
│
├── preprocessing/
│
├── models/
│   ├── yolov11/
│   ├── faster_rcnn/
│   └── ssd300/
│
├── notebooks/
│
├── checkpoints/
│
├── docs/
│   └── Report.pdf
│
├── requirements.txt
│
└── README.md
```

---

# Installation

```bash
git clone https://github.com/yourname/Vietnam-Traffic-Sign-Detection.git

cd Vietnam-Traffic-Sign-Detection

pip install -r requirements.txt
```

---

# Training

```bash
python train.py
```

---

# Inference

```bash
python predict.py
```

---

# Results

✔ 52 Vietnamese traffic sign classes

✔ Three benchmarked detectors

✔ Complete preprocessing pipeline

✔ Data imbalance handling

✔ PyTorch implementation

---

# Authors

- Ngô Thị Phương Uyên
- Trần Ngọc Mai
- Nguyễn Danh Quân
- Hoàng Ngọc Thịnh
- Nguyễn Thị Hải Yến
