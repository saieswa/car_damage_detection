# Vision-Based Car Damage Detection

An AI-powered computer vision system for automated car damage detection and classification using deep learning object detection models. This project compares the performance of **YOLOv8** and **Faster R-CNN** for detecting multiple categories of vehicle damages in real-world scenarios.

---

## Overview

This project aims to automate vehicle damage inspection using deep learning and computer vision techniques. The system detects and classifies different types of damages from car images, helping support applications such as:

- Insurance claim assessment
- Automated vehicle inspection
- Smart garage systems
- Predictive maintenance
- AI-driven quality assurance

The project evaluates two state-of-the-art object detection models:

- **YOLOv8** — optimized for real-time detection
- **Faster R-CNN** — optimized for high-accuracy analysis

---

## Damage Categories

The model detects the following damage types:

- Crack
- Dent
- PDR-Dent
- Paint-Crack
- Paint-Fading
- Rust
- Scratch

---

## Tech Stack

### Languages & Frameworks
- Python
- PyTorch
- OpenCV
- Ultralytics YOLOv8
- Torchvision

### Deep Learning Models
- YOLOv8n
- Faster R-CNN
- ResNet-50 Backbone
- Feature Pyramid Network (FPN)

### Tools
- Jupyter Notebook
- Google Colab
- Git & GitHub

---

## Dataset

The dataset consists of annotated car images containing multiple categories of vehicle damages with bounding box labels for supervised object detection training.

### Dataset Features
- Real-world vehicle damage images
- Multiple damage categories
- Bounding box annotations
- Train / Validation / Test split

---

# Project Workflow

```text
Dataset Collection
        ↓
Image Annotation
        ↓
Data Preprocessing & Augmentation
        ↓
Model Training
   ↙             ↘
YOLOv8       Faster R-CNN
   ↘             ↙
Performance Evaluation
        ↓
Damage Detection Results
```

---

# YOLOv8 Implementation

## Model
- YOLOv8n (Nano Version)

## Training Features
- Image resizing
- Data augmentation
  - Rotation
  - Flipping
  - Scaling
- Custom YAML configuration
- Multiple training epochs

## Advantages
- Fast inference speed
- Lightweight deployment
- Real-time detection capability
- Efficient edge-device performance

---

# Faster R-CNN Implementation

## Model
- Faster R-CNN with ResNet-50 + FPN backbone

## Training Features
- Transfer learning
- Fine-tuning on custom dataset
- Bounding box regression
- Classification optimization

## Advantages
- Better localization accuracy
- Improved complex-scene detection
- Higher precision in cluttered images
- Suitable for offline inspection systems

---

# Evaluation Metrics

The models were evaluated using:

| Metric | Description |
|---|---|
| mAP | Mean Average Precision |
| Precision | Correct positive predictions |
| Recall | Ability to detect damages |
| IOU | Intersection over Union |
| Inference Time | Real-time performance evaluation |

---

# Results Comparison

| Feature | YOLOv8 | Faster R-CNN |
|---|---|---|
| Inference Speed | Very Fast | Moderate |
| Real-Time Capability | Excellent | Limited |
| Detection Accuracy | High | Very High |
| Complex Damage Detection | Good | Better |
| Deployment Efficiency | Excellent | Moderate |

---

# Sample Applications

- Automated vehicle inspection systems
- Insurance damage assessment
- Smart manufacturing inspection
- AI-based garage automation
- Industrial quality control workflows

---

# Future Improvements

- Deploy as a web application
- Mobile-based real-time detection
- Damage severity estimation
- Repair cost prediction
- Multi-angle vehicle inspection
- Cloud deployment using AWS/GCP

---

# Installation

## Clone Repository

```bash
git clone https://github.com/your-username/car-damage-detection.git
cd car-damage-detection
```

---

## Install Dependencies

```bash
pip install -r requirements.txt
```

---

# Run YOLOv8 Detection

```bash
python yolov8_detect.py
```

---

# Run Faster R-CNN Detection

```bash
python faster_rcnn_detect.py
```

---

# Folder Structure

```text
car-damage-detection/
│
├── dataset/
├── models/
├── notebooks/
├── outputs/
├── yolov8/
├── faster_rcnn/
├── requirements.txt
├── README.md
└── app.py
```

---

# Key Learnings

- Deep learning-based object detection
- Computer vision workflows
- Transfer learning techniques
- Model evaluation & optimization
- Real-time AI deployment concepts
- Industry 4.0 inspection systems

---

# Conclusion

This project demonstrates the effectiveness of deep learning models in automated vehicle damage detection. YOLOv8 achieved superior real-time performance, while Faster R-CNN provided better precision in detailed inspection scenarios. The system highlights the potential of AI-driven visual inspection in smart automation and Industry 4.0 environments.

---

# Author

**Sai Eswari P**

- GitHub: https://github.com/your-username
- LinkedIn: https://linkedin.com/in/your-profile
