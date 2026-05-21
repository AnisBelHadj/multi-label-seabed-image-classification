# Multi-Label Seabed Image Classification

A comparative study of deep learning and machine learning models for classifying seabed images into three ecologically significant categories: **algae**, **rocks**, and **sand**.

---

## 📋 Table of Contents

- [Overview](#overview)
- [Dataset](#dataset)
- [Models](#models)
- [Requirements](#requirements)
- [Project Structure](#project-structure)
- [Usage](#usage)
- [Results](#results)
- [Citation](#citation)

---

## Overview

Accurate classification of seabed imagery is critical for marine science applications such as habitat mapping, biodiversity assessment, environmental monitoring, and sustainable resource management. This project evaluates five models for multi-label seabed image classification:

- **ResNet50** (pre-trained, fine-tuned)
- **VGG16** (pre-trained, fine-tuned)
- **Custom CNN** (depthwise separable convolutions + global average pooling)
- **SVM** (features extracted from VGG16 `block5_pool`)
- **Random Forest** (features extracted from VGG16 `block5_pool`)

All deep learning models are trained with **binary cross-entropy loss**, **Adam optimizer**, **5-fold cross-validation**, **class weighting**, and **early stopping**.

---

## Dataset

The dataset comprises **1,259 labeled seabed images** sourced from:

| Source | Description |
|--------|-------------|
| [Blue Bot Dataset](https://www.kaggle.com/datasets/hiyaro/sandyrockyterrainbb) | Sandy and rocky terrain (3840×2160 px) |
| [RUIE-Benchmark](https://github.com/dlut-dimt/Realworld-Underwater-Image-Enhancement-RUIE-Benchmark) | Real-world underwater images (400×300 px) |
| [U45 Dataset](https://github.com/IPNUISTlegal/underwater-test-dataset-U45-/tree/master) | Underwater test images (256×256 px) |

**Class distribution:**

| Class | Proportion |
|-------|-----------|
| Rocks | 42.69% |
| Sand  | 40.52% |
| Algae | 16.77% |

Images were manually labeled (multi-label: one image can belong to multiple classes). Class imbalance is addressed via class weighting during training.

---

## Models

### Deep Learning

| Model | Description |
|-------|-------------|
| **ResNet50** | Pre-trained on ImageNet. Final FC layer replaced. Initial layers frozen. |
| **VGG16** | Pre-trained on ImageNet. Final classification layer replaced. Initial layers frozen. |
| **Custom CNN** | 3 conv layers (32→64→128 filters), depthwise separable convolutions, global average pooling, sigmoid output. |

### Machine Learning

Features are extracted from the `block5_pool` layer of VGG16 (512-dimensional vector per image, resized to 150×150).

| Model | Description |
|-------|-------------|
| **SVM** | One-vs-Rest strategy, linear kernel. |
| **Random Forest** | 100 decision trees, Gini impurity criterion. |

---

## Requirements

```bash
# Deep Learning
tensorflow>=2.x
torch>=1.x
torchvision

# Machine Learning
scikit-learn>=1.x

# Data & Utils
numpy
pandas
Pillow
matplotlib
```

Install all dependencies:

```bash
pip install tensorflow torch torchvision scikit-learn numpy pandas Pillow matplotlib
```

> **Note:** The notebook is designed to run on **Google Colab** with data stored on Google Drive.

---

## Project Structure

```
multi-label-seabed-image-classification/
│
├── Multi_Label_Classification.ipynb   # Main notebook (all models)
├── README.md                          # This file
│
└── data/  (not included — see Dataset section)
    ├── combined_annotations.pkl       # Image filenames + labels
    └── all_data/                      # All seabed images
```

---

## Usage

1. **Clone the repository**

```bash
git clone https://github.com/AnisBelHadj/multi-label-seabed-image-classification.git
cd multi-label-seabed-image-classification
```

2. **Upload data to Google Drive** following the paths defined in the notebook:

```
/content/drive/MyDrive/Stage4eme_Data/combined_annotations.pkl
/content/drive/MyDrive/Stage4eme_Data/all_data/
```

3. **Open the notebook in Google Colab** and run cells sequentially:

| Section | Description |
|---------|-------------|
| Data Loading & Preprocessing | Load annotations, one-hot encode labels, build generators |
| ResNet50 | 5-fold CV + fine-tuning |
| VGG16 | 5-fold CV + fine-tuning |
| Custom CNN (PyTorch) | Architecture definition, 5-fold CV, best-param training |
| Feature Extraction | VGG16 `block5_pool` features for ML models |
| SVM | One-vs-Rest SVM training and evaluation |
| Random Forest | RF training and evaluation |

---

## Results

| Model | Accuracy | Macro Avg F1-score |
|-------|----------|--------------------|
| ResNet50 | 32.27% | 0.36 |
| VGG16 | 60.71% | 0.60 |
| Custom CNN | 82.01% | 0.80 |
| **SVM** | **82.14%** | **0.91** |
| Random Forest | 78.17% | 0.91 |

**Key findings:**
- The **custom CNN** outperforms both pre-trained deep learning models, demonstrating the value of domain-specific architecture design.
- The **SVM** achieves the highest accuracy (82.14%) by combining VGG16 feature extraction with a linear classifier.
- Pre-trained models (ResNet50, VGG16) underperform due to the domain gap between ImageNet and underwater imagery.
- All models struggle most with the **algae** class (lowest recall), likely due to class imbalance (16.77%).

---

## Citation

If you use this code or dataset in your research, please cite:

```bibtex
@article{belhadjhassin2026multilabel,
  author    = {Bel Hadj Hassin, Anis and Omri, Elyes},
  title     = {Multi-Label Seabed Image Classification: A Comparative Study of Deep Learning and Machine Learning Models},
  journal   = {Journal of King Abdulaziz University: Marine Sciences},
  volume    = {36},
  number    = {1},
  year      = {2026},
  doi       = {10.64064/1658-4325.3586},
  publisher = {King Abdulaziz University Scientific Publishing Centre}
}
```

> Bel Hadj Hassin, A., & Omri, E. (2026). Multi-Label Seabed Image Classification: A Comparative Study of Deep Learning and Machine Learning Models. *Journal of King Abdulaziz University: Marine Sciences*, 36(1). https://doi.org/10.64064/1658-4325.3586
