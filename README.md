# Network Intrusion Detection Using Machine Learning

A machine learning-based Network Intrusion Detection System (NIDS) that classifies network traffic into five categories using Random Forest, SMOTENC, and Information Gain-based feature selection.

## Project Overview

Network Intrusion Detection Systems help identify malicious activities in network traffic. However, imbalanced datasets make detecting rare attacks particularly challenging.

This project implements and evaluates three Random Forest-based approaches using the NSL-KDD dataset.

## Research Paper

**Reference Paper:**

*Intrusion Detection Using Random Forests Classifier with SMOTE and Feature Reduction*

- Authors: Abebe Tesfahun and D. Lalitha Bhaskari
- Year: 2013
- Conference: CUBE
- DOI: https://doi.org/10.1109/CUBE.2013.31

This project is an adapted implementation of the research paper using Python and Scikit-learn.

## Technologies Used

- Python
- Jupyter Notebook
- Pandas
- NumPy
- Scikit-learn
- Imbalanced-learn
- Matplotlib
- Seaborn

## Dataset

**NSL-KDD Dataset**

- Training records: 125,973
- Testing records: 22,544
- Original network traffic features: 41

The dataset contains normal traffic and different types of network attacks.

The dataset is not included in this repository. Download NSL-KDD separately and configure the dataset paths in the notebook.

## Attack Classification

The model classifies network traffic into five categories:

| Category | Description |
|---|---|
| Normal | Legitimate network traffic |
| DoS | Denial of Service |
| Probe | Network scanning and probing |
| R2L | Remote to Local |
| U2R | User to Root |

## Methodology

Three experiments were conducted:

**1. Baseline Random Forest**
- Data preprocessing
- Categorical encoding
- Random Forest classification

**2. SMOTENC + Random Forest**
- Handles class imbalance
- Uses SMOTENC for mixed numerical and categorical features
- Random Forest classification

**3. Information Gain + SMOTENC + Random Forest**
- Feature selection using `mutual_info_classif`
- Selected 24 encoded features
- SMOTENC for class balancing
- Random Forest classification

## Independent Test Results

| Model | Accuracy | Macro F1 |
|---|---:|---:|
| Baseline Random Forest | 75.65% | 0.4927 |
| SMOTENC + Random Forest | 75.53% | 0.5482 |
| IG + SMOTENC + Random Forest | 75.91% | 0.5032 |

**Key Findings:**

- SMOTENC improved the overall Macro F1 score.
- Feature selection produced the highest test accuracy.
- SMOTENC improved detection of minority attack categories, particularly R2L and U2R.
- Performance on unfamiliar attack types remains challenging.

## Important Observation

The validation results were considerably higher than independent test results. One important factor is that the independent test dataset contains attack types not encountered during training.

This highlights the importance of evaluating intrusion detection models on independent datasets rather than relying only on validation accuracy.

## Project Structure

```text
Intrusion-Detection/
│
├── intrusion_detection.ipynb
├── README.md
└── .gitignore
```

## How to Run

1. Clone the repository:

```bash
git clone https://github.com/arhum-dev/Intrusion-Detection.git
```

2. Open the project folder.

3. Install the required libraries:

```bash
pip install pandas numpy scikit-learn imbalanced-learn matplotlib seaborn jupyter
```

4. Download the NSL-KDD dataset separately.

5. Configure the training and testing dataset paths in the notebook.

6. Open and run:

```bash
jupyter notebook intrusion_detection.ipynb
```

## Future Improvements

- Improve detection of rare attack categories.
- Explore additional supervised learning algorithms.
- Investigate generalization to previously unseen attack types.
- Evaluate performance using additional network traffic datasets.

## Author

**Arhum Imran**

BS Cyber Security Student

GitHub: https://github.com/arhum-dev

---

*This project was developed for academic research and machine learning experimentation.*
