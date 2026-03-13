# AI-Based Latent Fingerprint Enhancement System

## Overview

This project presents an **AI-powered latent fingerprint enhancement pipeline** designed to improve the readability of degraded or low-contrast fingerprints while preserving forensic integrity. The system enhances ridge structures, increases ridge–valley contrast, and provides explainable visualizations showing where enhancement occurs.

The goal of this project is to create a **forensically safe enhancement system** that does not hallucinate new ridge structures but instead improves the clarity of existing fingerprint patterns.

The pipeline is implemented and executed on **Google Colab** with data stored in **Google Drive**.

---

# Key Features

### 1. AI-Based Enhancement

A deep learning model is trained to convert **latent fingerprints (low quality)** into **enhanced fingerprints (clear ridge structures)**.

### 2. High-Resolution Output

Enhanced fingerprints are restored to the **original resolution** to ensure ridge details remain visible during zoom or forensic inspection.

### 3. Ridge Contrast Enhancement

Additional enhancement using **CLAHE (Contrast Limited Adaptive Histogram Equalization)** improves ridge–valley contrast.

### 4. Ridge Sharpening

Edge-preserving sharpening enhances ridge boundaries without creating artificial structures.

### 5. Explainable AI Visualization

The system generates visual explanations showing where enhancement occurs:

* **Enhancement Strength Map**
* **Enhancement Overlay Map**

These help verify that the model modifies **existing ridge regions** rather than introducing artifacts.

### 6. Automated Processing Pipeline

The system processes multiple fingerprint images automatically and generates organized outputs.

### 7. Processing Reports

Each processed fingerprint generates a **text report** containing:

* Image name
* Processing steps
* Structure-aware loss metrics

### 8. Master Dataset Metrics

All processing metrics are stored in:

* `fingerprint_processing_log.csv`
* `fingerprint_processing_log.xlsx`

These logs enable dataset analysis and performance monitoring.

### 9. Dataset Analysis Charts

The pipeline automatically generates visual analytics such as:

* Structure-aware loss distribution
* Loss comparison plots

### 10. Research-Style Comparison Sheets

For each fingerprint, the system generates a **comparison visualization** showing:

* Latent fingerprint
* AI enhanced fingerprint
* CLAHE enhanced fingerprint
* Enhancement strength map
* Enhancement overlay

These figures are suitable for **presentations, reports, and research papers**.

---

# Project Pipeline

Latent Fingerprint
↓
AI Enhancement Model
↓
CLAHE Contrast Enhancement
↓
Ridge Sharpening
↓
Enhancement Strength Visualization
↓
Overlay Explanation
↓
Processing Reports & Dataset Metrics

---

# Folder Structure

```
Project/

Input/
    latent fingerprint images

Output/
    IMG_xxxx/
        latent.png
        ai_enhanced.png
        clahe_enhanced.png
        ridge_sharpened.png
        enhancement_strength.png
        enhancement_overlay.png
        comparison_sheet.png

Processing_Report/
    IMG_xxxx.txt

fingerprint_processing_log.csv
fingerprint_processing_log.xlsx

structure_loss_distribution.png
loss_comparison_chart.png
```

---

# Technologies Used

* Python
* TensorFlow / Keras
* OpenCV
* NumPy
* Matplotlib
* Pandas
* Google Colab
* Google Drive

---

# Model Training

The model is trained using a **paired dataset** consisting of:

* **Latent fingerprints** (degraded)
* **Plain fingerprints** (clear ridge structures)

Training uses a **structure-aware loss function** combining:

* L1 loss (pixel difference)
* Gradient loss (ridge structure preservation)

This ensures that enhancement improves ridge clarity without altering fingerprint topology.

---

# Evaluation Metrics

During evaluation, the following metrics are used:

* Structural Similarity Index (SSIM)
* Peak Signal-to-Noise Ratio (PSNR)
* Structure-Aware Loss

Dataset-level metrics are recorded in the master processing log.

---

# Running the Pipeline

1. Upload latent fingerprint images to the **Input** folder.
2. Run the processing script in **Google Colab**.
3. The system will automatically generate:

   * Enhanced images
   * Visualization maps
   * Comparison sheets
   * Processing reports
   * Dataset metrics

All results will be saved in the **Output** and **Processing_Report** folders.

---

# Current Status

Completed:

* Fingerprint enhancement model
* Explainable enhancement visualization
* Automated processing pipeline
* High-resolution output generation
* Processing reports
* Dataset analysis metrics

---

# Future Work

Planned extensions include:

* Automatic **minutiae extraction**
* **Overlapping fingerprint separation**
* Ridge orientation flow analysis
* Complete forensic fingerprint analysis pipeline

---

# Author

Developed by **Rudraunsh Yadav**

This project explores the use of **AI for forensic fingerprint enhancement**, focusing on explainability, structure preservation, and research-oriented evaluation.
