# Mapping Swiss Ecosystems with Deep Learning

![Prediction correctness on the test set across Switzerland](figures/prediction_map.png)

**EPFL, Image Processing for Earth Observation (ENV-540, Prof. Devis Tuia), Dec 2025 – Jan 2026**
Team of 2: Dany Montandon, Loïc Trochen · Full report: [report.pdf](report.pdf)

## In short
Can we predict the ecosystem type (17 EUNIS classes) of any location in Switzerland
from aerial images and environmental data? We trained and compared deep learning models
on **16,925 locations**, using 50 cm swissIMAGE aerial photos and **48 SWECO25
environmental variables** (climate, soil, vegetation, land use, hydrology).

## What we did
- Built and compared three model families in **PyTorch**: image-only CNNs (ResNet-18,
  transfer learning, hypercolumns), tabular MLPs, and a **multimodal** image + tabular network
- Used a geographic train/validation/test split (60/10/30) to avoid spatial autocorrelation
- Tuned hyperparameters on validation macro-F1 (class imbalance) and evaluated on the held-out test set
- Explained predictions with **permutation importance** by variable group and mapped errors in space

## Key results
- The tabular MLP performed best (validation accuracy ≈ 0.57, macro-F1 ≈ 0.56) and was also the cheapest to run
- RGB images alone stayed below 0.47 macro-F1 and overfitted; adding images did not beat the tabular model
- Vegetation and land-use variables carry most of the signal, followed by climate and soil
- Errors are spread evenly across Switzerland and concentrate in transitional ecosystems such as grasslands

## My contribution
[TO CONFIRM] Co-designed the model comparison, analysed and interpreted the results, and co-wrote the report.
Dany Montandon led the code implementation.

---

# Technical documentation

## 1. Overview

This repository contains the code, data preparation steps, and trained models required to reproduce our analysis of **Swiss ecosystems using aerial imagery and environmental (tabular) variables**.

The complete methodology, experiments, and discussion of results are presented in the accompanying **`report.pdf`**.

---

## 2. Repository Structure

```text
.
├── data/
│   ├── .gitkeep
│   └── dataset_split.csv
├── models/
│   ├── .gitkeep
│   └── TabularStandard_0.pt
├── figures/
│   └── .gitkeep
├── utils/
│   ├── eunis_label.py
│   ├── scripts.py
│   └── sweco_group_of_variables.py
├── ipeo_project.ipynb
├── inference.ipynb
├── environment.yml
├── experiment_log.csv
├── report.pdf
└── README.md

```

### Main files

- **`ipeo_project.ipynb`**  
  Main notebook containing the full pipeline: data preparation, model training, hyperparameter selection, and analysis.

- **`inference.ipynb`**  
  Lightweight notebook performing inference on a small set of test samples using the best trained model.

- **`report.pdf`**  
  Final report describing the methodology, experiments, and results.

---

## 3. Environment Setup

Create and activate the Conda environment using:

```bash
conda env create -f environment.yml
conda activate ecosystem_project
```

## 4. Data Preparation

### 4.1 Required Data

- Place the archive `images.zip` inside the `data/` folder:
    - data/images.zip

- The file `dataset_split.csv` is already provided and **must remain** in the `data/` directory.

### 4.2 Image Preprocessing (Run Once)

In `ipeo_project.ipynb`, run **only the first two cells** to:

- Unzip `images.zip`
- Convert the original `.tif` images to `.png` for faster loading

⚠️ **Important**  
This preprocessing step needs to be executed **only once**.  
After the images are extracted and converted to `.png`, these cells can be skipped in all subsequent runs.

---

## 5. Model Training and Experiments

After preprocessing, run the remainder of `ipeo_project.ipynb` normally.

The notebook performs:

- Tabular data processing  
- Image processing  
- Training of **Tabular**, **Image**, and **Combined** models  
- Model selection using **validation macro-F1 score**  
- Evaluation:
    - Metrics
    - Confusion matrices
    - Permutation importance

Random seeds are fixed to ensure reproducibility when notebooks are run in the same order.

---

## 6. Inference

The `inference.ipynb` notebook:

- Loads the trained parameters of the best model  
- Runs inference on selected test samples  
- Displays predicted ecosystem classes  

### Model File

The trained model `TabularStandard_0.pt` is already included in:
- models/TabularStandard_0.pt


⚠️ **Note**  
Re-running `ipeo_project.ipynb` with the same architecture and hyperparameters will overwrite this file.  
If this happens, the original model used in the report can be downloaded here:
👉 [`LINK`](https://drive.google.com/file/d/1ONwLruxUrxspUkGJzkXuHhHDbcjmfZz2/view?usp=sharing)

### Test Samples Used

The inference notebook evaluates the following randomly selected test sample IDs:

```python
[
  '2743707_1218749',
  '2708579_1271348',
  '2748834_1205701',
  '2556236_1203945',
  '2496165_1116505'
]
```

## 7. Experiment Order (Summary)

Recommended execution order:

- 1. Data preparation
    - Unzip images
    - Convert `.tif` → `.png`
- 2. Model training
    - Run `ipeo_project.ipynb`
- 3. Evaluation
    - Metrics, confusion matrices, importance analysis
- 4. Inference
    - Run `inference.ipynb` on test samples

## 8. Reproducibility

- Random seeds are fixed.
- All results reported in report.pdf are fully reproducible using this repository.