# MASAR: Drone-to-Satellite Geo-Localization System

> **Fork note:** this is a team project from the AI System Design course at Umm Al-Qura University. The original repository is [Maria0Mamdooh/MASAR-Project](https://github.com/Maria0Mamdooh/MASAR-Project); this fork adds my role below.

## Overview

MASAR is an AI-powered drone geo-localization system designed to determine the geographic location of a drone image by matching it with satellite imagery. The system is based on the TransGeo architecture and utilizes FAISS similarity search for efficient cross-view image retrieval.

The project also integrates Explainable Artificial Intelligence (XAI) techniques to improve transparency by visualizing the image regions that contribute most to localization decisions.

---

## Objectives

* Match drone-view images with corresponding satellite images.
* Improve retrieval efficiency using FAISS indexing.
* Evaluate localization performance using Recall@K metrics.
* Enhance model interpretability using XAI visualizations.
* Assess robustness through stress testing and load testing.

---

## Dataset

The project uses the University-1652 dataset, a benchmark dataset developed for cross-view geo-localization research.

Dataset Characteristics:

* 1,652 university buildings
* 72 universities
* Drone-view imagery
* Satellite-view imagery
* Ground-view imagery

The dataset was selected because it provides a realistic environment for training and evaluating drone-to-satellite localization models.

---

## Project Structure

```text
MASAR/
│
├── main.py
├── setup_dataset.py
├── preprocessing.py
├── data_loader.py
├── train.py
├── retrieval.py
├── evaluation.py
├── xai.py
├── testing.py
└── README.md
```

---

## Module Description

### setup_dataset.py

Handles dataset extraction, environment setup, path configuration, and TransGeo preparation.

### preprocessing.py

Contains image preprocessing, resizing, normalization, and augmentation pipelines.

### data_loader.py

Implements dataset classes and image-loading utilities for drone and satellite imagery.

### train.py

Loads and trains the TransGeo model using contrastive learning.

### retrieval.py

Performs feature extraction and FAISS-based similarity retrieval.

### evaluation.py

Computes Recall@1, Recall@5, Recall@10, inference latency, and evaluation visualizations.

### xai.py

Generates GradCAM saliency maps and feature importance visualizations.

### testing.py

Contains stress testing, load testing, performance monitoring, and deployment strategy simulations.

---

## Technologies Used

* Python
* PyTorch
* Vision Transformers (ViT)
* TransGeo
* FAISS
* NumPy
* SciPy
* Matplotlib
* PIL
* Google Colab

---

## Evaluation Metrics

The system is evaluated using:

* Recall@1
* Recall@5
* Recall@10
* Retrieval Latency
* Inference Time
* Stress Test Performance
* Load Test Performance

---

## Explainable AI Features

The project includes:

* GradCAM Saliency Maps
* Feature Importance Maps
* Visual Explanation Overlays

These techniques help explain why the model retrieves a particular satellite image for a given drone query.

---

## MASAR Development Team
Retaj Alhazmi

Manar Ahmed

Ghadeer Sami

Ghala Shahir

Maria Alzahery

AI System Design Project


---

## My contribution (Manar Ahmed)
- **Model training (`train.py`):**
  - Loads the TransGeo model (512-d embeddings) and runs a feature-shape check on a drone and satellite pair.
  - Trains it with a **symmetric contrastive (InfoNCE) loss**: drone and satellite features are L2-normalized, compared with a similarity matrix (temperature 0.07), and cross-entropy is applied in both directions.
  - Uses AdamW (lr 3e-5, weight decay 1e-4), a cosine-annealing schedule, batch size 16 and 20 epochs, then saves a checkpoint.
- **Experimentation plan (project report):** the evaluation metrics (Recall@1/5/10, latency) and the plan for iteratively improving the models.

## Notes
- The modules were written as Google Colab cells and are run in order (`main.py` imports them in sequence). Some files use variables defined in earlier modules, so they aren't standalone scripts.
- The repository contains code only; trained weights and run outputs (Recall@K results) are not included.
- Dataset: [University-1652](https://github.com/layumi/University1652-Baseline) (request access from the authors).
