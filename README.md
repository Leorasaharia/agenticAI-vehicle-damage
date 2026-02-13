# 🚗 AI Vehicle Damage Detection & Intelligent Assessment System

An explainable AI-driven computer vision system for automated vehicle damage analysis.  
This project uses deep learning and explainable AI techniques to detect vehicle damage, estimate severity, and provide interpretable analytics for insurance, inspection, and automotive workflows.

---

## 📌 Overview

Manual vehicle inspections are often:

- Time-consuming
- Subjective
- Error-prone
- Difficult to scale

This project introduces an AI-powered pipeline that:

✅ Detects damage presence from vehicle images  
✅ Provides explainable AI heatmaps  
✅ Estimates severity automatically  
✅ Generates structured analytics outputs  
✅ Mimics real-world insurance inspection systems

---

## 🎯 Key Features

- AI-based vehicle damage classification
- Explainable AI using GradCAM
- Severity estimation based on visual attention area
- Analytics dashboard visualization
- Confidence score analysis
- Premium inspection-style dashboard preview

---
## 📊 Dataset: https://www.kaggle.com/datasets/anujms/car-damage-detection
---
## 🧠 Model Architecture

### Framework

- Ultralytics YOLOv8 (Classification)

### Model Used

- `yolov8n-cls`

### Pipeline

```

Input Image
↓
YOLOv8 Classification Model
↓
Damage Prediction + Confidence
↓
GradCAM Explainability
↓
Heatmap-based Severity Estimation
↓
Analytics Dashboard Visualization

```

---

## 📊 Dataset

Dataset sourced via Kaggle API.

Structure:

```

damage/
images of damaged vehicles

whole/
images of non-damaged vehicles

```

Images include:

- Real-world conditions
- Different lighting environments
- Multiple vehicle types

---

## 🔬 Explainable AI

GradCAM is used to:

- Highlight image regions influencing model decisions
- Provide visual interpretability
- Approximate damage localization without bounding box annotations

---

## 📈 Evaluation & Analytics

The project includes:

- Training loss & accuracy tracking
- Confusion matrix analysis
- Precision / Recall / F1 score evaluation
- Confidence distribution analysis
- Dashboard visualization

---

## 🧪 Severity Estimation

Severity is calculated based on:

```

severity_score = highlighted_damage_area / total_image_area

```

Classification:

- Low severity
- Medium severity
- High severity

---

## 🖥️ Dashboard Preview

The system generates a premium analytics dashboard showing:

- Uploaded vehicle image
- Damage probability chart
- Explainable AI heatmap
- Prediction summary
- Severity estimation

---

## 🚀 Tech Stack

- Python
- PyTorch
- Ultralytics YOLOv8
- GradCAM
- OpenCV
- Matplotlib
- Google Colab

---

## 🔮 Future Improvements

- Damage localization using object detection models
- Vehicle part detection for functional damage assessment
- Multi-view vehicle inspection
- Repair cost estimation
- Full deployment dashboard
