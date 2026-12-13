# Cardio - Cardiac Arrhythmia Classification

<div align="center">

<img src="https://img.shields.io/badge/Machine%20Learning-Decision%20Tree-8A2BE2?style=for-the-badge" />
<img src="https://img.shields.io/badge/Platform-Web%20Based-00A6A6?style=for-the-badge" />
<img src="https://img.shields.io/badge/Inference-Browser%20Based-005CED?style=for-the-badge" />

### Intelligent Cardiac Arrhythmia Analysis Powered by Machine Learning

**A browser-based cardiac arrhythmia classification platform using an entropy-based decision tree model trained on 5,000 patient records.**

<br/>

![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=flat-square&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=flat-square&logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-ES6-F7DF1E?style=flat-square&logo=javascript&logoColor=black)
![Machine Learning](https://img.shields.io/badge/Machine%20Learning-Decision%20Tree-8A2BE2?style=flat-square)
![Dataset](https://img.shields.io/badge/Dataset-5000%20Records-00A6A6?style=flat-square)

</div>

---

## 📖 About

CardioAI is a lightweight, browser-based platform designed for cardiac arrhythmia classification and research.

The system uses a machine learning decision tree developed from a real-world dataset containing **5,000 patient records and 22 original variables**.

To simplify the prediction process and improve usability, the model uses four selected cardiac features.

The platform allows users to enter patient measurements and receive an instant model-generated classification directly in their browser, without requiring a backend server, external API, or dataset upload.

## ✨ Features

- ❤️ Cardiac arrhythmia classification.
- 🧠 Entropy-based decision tree prediction engine.
- 🎯 Four selected predictive features.
- ⚡ Instant browser-based inference using JavaScript.
- 🚀 No backend or external API required.
- 📂 No Excel or CSV upload required.
- 📊 Machine learning model evaluation metrics.
- 🔍 Feature importance analysis.
- 🎨 Modern medical dashboard interface.
- 🌐 Fully responsive design.
- 🇬🇧 / 🇮🇷 Designed for an accessible and user-friendly experience.

## 🏗️ Model Architecture

The classification engine is based on an entropy-based decision tree with a C5-style rule representation.

```text
        Patient Measurements
                 │
                 ▼
       Selected Cardiac Features
                 │
                 ▼
          Decision Engine
                 │
                 ▼
        Entropy-Based Tree
                 │
                 ▼
         Classification
                 │
          ┌──────┴──────┐
          ▼             ▼
       Class 0        Class 1
```

**Model Specifications:**

| Parameter | Value |
|---|---|
| Dataset Size | 5,000 records |
| Original Variables | 22 |
| Selected Predictors | 4 |
| Target Variable | arrhythmia |
| Algorithm | Entropy-based Decision Tree |
| Maximum Tree Depth | 5 |
| Minimum Samples per Leaf | 30 |
| Training Split | 75% |
| Test Split | 25% |
| Random State | 42 |
| Inference | JavaScript |

**Important:** The model uses a C5-style decision tree representation. It is not a native IBM SPSS Modeler C5.0 model export.

## 🧬 Selected Features

The model uses four features selected through feature importance analysis.

| Feature | Importance | Description |
|---|---:|---|
| T Wave Inversion | 31.80% | T-wave inversion indicator |
| QT Interval | 28.52% | Ventricular electrical interval |
| LF/HF Ratio | 23.19% | Heart rate variability ratio |
| P Wave Amplitude | 16.48% | P-wave amplitude measurement |

**Feature Importance Distribution:**

```text
T Wave Inversion    ████████████████ 31.80%
QT Interval         ██████████████   28.52%
LF/HF Ratio         ████████████     23.19%
P Wave Amplitude    ████████         16.48%
```

The `patient_id` column is excluded from all model predictors.

## 📊 Model Performance

The model was evaluated on a stratified holdout test set containing 25% of the original dataset.

| Evaluation Metric | Score |
|---|---:|
| Accuracy | 72.48% |
| Precision | 74.09% |
| Recall | 48.41% |
| F1-Score | 58.55% |
| ROC-AUC | 78.53% |

### Confusion Matrix

| Actual / Predicted | Class 0 | Class 1 |
|---|---:|---:|
| Class 0 | 663 | 85 |
| Class 1 | 259 | 243 |

The evaluation results represent the model's performance on the held-out test dataset and do not establish clinical diagnostic accuracy.

## 🖥️ User Interface

The application provides a simplified diagnostic-style interface.

Users can:

1. Enter QT Interval.
2. Enter T Wave Inversion.
3. Enter LF/HF Ratio.
4. Enter P Wave Amplitude.
5. Click the analysis button.
6. View the model-generated classification.

The internal decision tree and its technical rules are hidden from the user to maintain a clean and focused interface.

## 🚀 Installation & Usage

No installation or backend setup is required.

**Step 1:** Download or clone the project.

```bash
git clone https://github.com/USERNAME/CardioAI.git
```

**Step 2:** Navigate to the project directory.

```bash
cd CardioAI
```

**Step 3:** Open the HTML application.

```text
CardioAI.html
```

Open the file directly in any modern web browser.

**Step 4:** Enter the four cardiac measurements and run the classification.

The prediction engine operates locally in the browser.

## ⚙️ Technology Stack

| Technology | Purpose |
|---|---|
| HTML5 | Application structure |
| CSS3 | Responsive interface and visual design |
| JavaScript ES6 | Internal classification engine |
| SVG | Interface icons and graphics |

## 📁 Project Structure

```text
Cardio/
│
├── Cardio.html
└── README.md
```

The application is designed as a standalone HTML file containing its interface, styling, and prediction logic.

## ⚠️ Limitations & Disclaimer

- The decision tree is an entropy-based C5-style implementation, not a native IBM SPSS Modeler C5.0 export.
- The model uses four selected predictors from the original dataset.
- The meaning of target labels 0 and 1 must be confirmed using the dataset documentation.
- The model has a recall of 48.41%, which indicates that a substantial proportion of positive cases were not identified in the holdout evaluation.
- The model is intended for educational and research purposes only.
- It is not validated for clinical diagnosis, treatment decisions, or emergency medical assessment.

## 🎯 Project Goal

The goal of CardioAI is to demonstrate how machine learning and decision tree classification can be integrated into a simple, accessible web-based cardiac analysis interface.

By combining selected cardiac features, an interpretable classification engine, and a modern user interface, CardioAI provides a research-oriented approach to cardiac arrhythmia analysis.

---

<div align="center">

###  Cardio

**Intelligent Cardiac Analysis | Machine Learning | Web-Based Classification**

Made for cardiac data analysis and academic research.

</div>

### 👨‍💻 Designed & Developed By : Narges Gordpur

Deep Learning · Neural Networks · Computer Vision

<br/>

[![Live Demo](https://img.shields.io/badge/demo-live-brightgreen?style=for-the-badge)](https://Narges-gordpur.github.io/Cardio/)

</div>