# Quantum Machine Learning vs Classical Machine Learning (Fraud and Diabetes Prediction)

This repository implements a complete machine learning workflow and compares Classical Machine Learning (CML) models with Quantum Machine Learning (QML) models using Qiskit. Experiments are conducted on two datasets:
1. Credit Card Fraud Detection
2. Diabetes Prediction (PIMA Indians Diabetes Dataset)

The repository includes preprocessing, feature selection, classical baselines, quantum trials, final quantum models, and final evaluations using ROC-AUC and Accuracy.

---

## Repository Contents

### Notebooks
- preprocessing.ipynb  
  Preprocessing pipeline: data cleaning, scaling/normalization, feature selection, and saving the final datasets.

- classical_models.ipynb  
  Classical model baselines: Logistic Regression, Random Forest, and a Neural Network (MLPClassifier), including evaluation.

- quantum_model_trials.ipynb  
  Quantum model experimentation: circuit trials, optimizer testing, and tuning.

- quantum_model_final.ipynb  
  Final quantum model configuration and evaluation.

- d2.ipynb  
  Combined workflow notebook used to consolidate results and generate the final comparison table.

### Datasets
- dataset.csv  
  Raw fraud dataset (100,000 rows, 8 columns).

- final_dataset.csv  
  Processed fraud dataset (100,000 rows, 5 columns).

- diabetes.csv  
  Raw diabetes dataset (768 rows, 9 columns).

- final_diabetes.csv  
  Processed diabetes dataset (768 rows, 5 columns).

---

## Repository Structure

```text
.
├── classical_models.ipynb
├── preprocessing.ipynb
├── quantum_model_trials.ipynb
├── quantum_model_final.ipynb
├── d2.ipynb
├── dataset.csv
├── final_dataset.csv
├── diabetes.csv
├── final_diabetes.csv
└── README.md
```

---

## Workflow Overview

```mermaid
flowchart TD
    A[Raw Datasets: dataset.csv and diabetes.csv] --> B[Preprocessing and Feature Selection: preprocessing.ipynb]
    B --> C[Final Datasets: final_dataset.csv and final_diabetes.csv]
    C --> D[Classical Baselines: classical_models.ipynb]
    C --> E[Quantum Trials: quantum_model_trials.ipynb]
    E --> F[Final Quantum Model: quantum_model_final.ipynb]
    D --> G[Final Comparison: d2.ipynb]
    F --> G
```

---

## Dataset Details

### Fraud Detection
Input file: dataset.csv  
Output file: final_dataset.csv  

Raw dataset shape: 100000 x 8  
Target column: fraud  

Raw features:
- distance_from_home
- distance_from_last_transaction
- ratio_to_median_purchase_price
- repeat_retailer
- used_chip
- used_pin_number
- online_order

Final features in final_dataset.csv:
- ratio_to_median_purchase_price
- online_order
- distance_from_home
- repeat_retailer
- fraud (target)

---

### Diabetes Prediction
Input file: diabetes.csv  
Output file: final_diabetes.csv  

Raw dataset shape: 768 x 9  
Target column: Outcome  

Raw features:
- Pregnancies
- Glucose
- BloodPressure
- SkinThickness
- Insulin
- BMI
- DiabetesPedigreeFunction
- Age

Final features in final_diabetes.csv:
- Glucose
- BMI
- Pregnancies
- Age
- Outcome (target)

---

## Methods Implemented

### Classical Machine Learning Models
The following classical models are trained and evaluated:
- Logistic Regression
- Random Forest
- Neural Network (MLPClassifier)

Evaluation metrics:
- Accuracy
- ROC-AUC
- Confusion Matrix
- Classification Report

---

### Quantum Machine Learning Models (Qiskit)
This project uses a hybrid quantum-classical approach based on a variational quantum circuit (VQC):
1. Preprocessed classical features are encoded into a quantum circuit (feature map).
2. A parameterized circuit (ansatz) is applied.
3. The circuit is executed using a simulator backend.
4. A classical optimizer updates circuit parameters based on model performance.
5. Final predictions are generated and evaluated using standard metrics.

Quantum backend:
- Qiskit Aer simulator (qiskit_aer)

Shots (measurement repetitions):
- A common shot count is 1024 to estimate measurement probabilities.
- Higher shot counts can improve stability but increase runtime.

Optimizer:
- COBYLA (gradient-free classical optimizer)

Outputs:
- Circuit execution produces measurement counts.
- Counts are converted to probabilities.
- Probabilities are mapped to class predictions.

QML variants evaluated in this repository:
- QML-only (2-layer VQC)
- QML + Logistic Regression co-processor (2-layer VQC features combined with Logistic Regression)

---

## Results

Two result tables are produced in this project, corresponding to different notebooks.

### Results from quantum_model_final.ipynb

| Model                           | ROC-AUC   | Accuracy  |
|--------------------------------|-----------|-----------|
| Logistic Regression             | 0.957550  | 0.91025   |
| Random Forest                   | 0.978611  | 0.97525   |
| Neural Network                  | 0.969264  | 0.95995   |
| QML-only (2-layer)              | 0.879726  | 0.91270   |
| QML + LR Co-processor (2-layer) | 0.885702  | 0.96015   |

### Results from d2.ipynb

| Model                           | ROC-AUC   | Accuracy  |
|--------------------------------|-----------|-----------|
| Logistic Regression             | 0.806296  | 0.714286  |
| Random Forest                   | 0.822037  | 0.766234  |
| Neural Network                  | 0.823333  | 0.759740  |
| QML-only (2-layer)              | 0.771574  | 0.649351  |
| QML + LR Co-processor (2-layer) | 0.776389  | 0.753247  |

Note: Quantum model performance can vary slightly due to shot-based sampling and optimizer initialization.

---

## How to Run

### Install Dependencies

```bash
pip install numpy pandas matplotlib seaborn scikit-learn qiskit qiskit-aer scipy
```

### Recommended Execution Order
1. preprocessing.ipynb
2. classical_models.ipynb
3. quantum_model_trials.ipynb
4. quantum_model_final.ipynb
5. d2.ipynb

---

## Author
Piyoosh Pranav
