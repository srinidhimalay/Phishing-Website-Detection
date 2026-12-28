# Phishing Website Detection Using Machine Learning

## Overview

This project implements a supervised machine learning approach to classify websites as legitimate or phishing using pre-extracted URL, website content, domain and reputation features. Decision Tree and Random Forest classifiers are trained and compared using multiple classification metrics. Random Forest achieves the best observed test accuracy of **96.66%**.

## Objective

To identify phishing websites based on their characteristics, evaluate feature selection using Recursive Feature Elimination with Cross-Validation (RFECV), and compare the performance of tree-based classification models.

## Dataset

The project uses `phishing_dataset_3.csv`.

| Attribute | Value |
| --- | ---: |
| Total samples | 10,630 |
| Original columns | 90 |
| Numerical input features after preprocessing | 87 |
| Legitimate websites | 4,915 |
| Phishing websites | 5,715 |
| Missing values | 0 |
| Duplicate rows (excluding index) | 0 |
| Training samples | 8,504 |
| Testing samples | 2,126 |

The target column, `status`, is encoded as `0` for legitimate websites and `1` for phishing websites. Features include URL length, hostname length, IP address indicators, suspicious URL patterns, hyperlinks, domain age, web traffic, DNS records and search engine indexing.

## Technologies Used

- Python
- Pandas
- Scikit-learn
- Matplotlib
- Seaborn
- Jupyter Notebook

## Project Workflow

1. **Data exploration:** Inspect dataset dimensions, data types, missing values, duplicate records and class distribution.
2. **Data preprocessing:** Remove the index and raw URL columns, encode the target labels and separate input features from the target. Oversampling is not used because the classes are relatively balanced. Feature scaling is unnecessary for the selected tree-based models.
3. **Train-test split:** Perform a stratified 80:20 split with `random_state=42` to preserve class proportions.
4. **Correlation analysis:** Calculate Pearson correlations using only the training dataset and visualize them with a heatmap.
5. **Feature selection:** Apply RFECV using Random Forest, five-fold cross-validation and F1-score as the scoring metric. RFECV retains all 87 features, so both final models are trained using the complete feature set.
6. **Model training:** Train Decision Tree and Random Forest classifiers on the training dataset.
7. **Model evaluation:** Evaluate predictions on the held-out test dataset using accuracy, precision, recall, F1-score, specificity and confusion matrices.
8. **Model comparison:** Compare evaluation metrics using a table and grouped bar chart.

## Machine Learning Models

### Decision Tree Classifier

A tree-based classifier that recursively splits data using feature thresholds. Entropy is used to measure impurity and determine splits.

- Criterion: `entropy`
- Maximum depth: `50`
- Random state: `42`

### Random Forest Classifier

An ensemble of decision trees trained with randomized sampling and feature selection. Aggregating predictions helps reduce variance compared with an individual decision tree.

- Number of estimators: `100`
- Random state: `42`
- Parallel processing: `n_jobs=-1`

## Results

| Evaluation metric | Decision Tree | Random Forest |
| --- | ---: | ---: |
| Accuracy | 94.45% | **96.66%** |
| Precision | 95.47% | **97.69%** |
| Recall | 94.14% | **96.06%** |
| F1-score | 94.80% | **96.87%** |
| Specificity | 94.81% | **97.36%** |
| False positives | 51 | **26** |
| False negatives | 67 | **45** |

Precision, recall and F1-score use phishing as the positive class. Specificity measures the proportion of legitimate websites correctly classified.

Random Forest outperforms Decision Tree across all recorded metrics, improving accuracy by 2.21 percentage points and reducing the number of missed phishing websites from 67 to 45.

## Project Structure

```text
Phishing/
├── Phi.ipynb
├── phishing_dataset_3.csv
├── requirements.txt
└── README.md
```

## Installation and Execution

Open a terminal in the project directory and create a virtual environment:

```bash
python -m venv env
```

Activate the environment on Windows:

```cmd
env\Scripts\activate
```

On Linux or macOS:

```bash
source env/bin/activate
```

Install dependencies and Jupyter Notebook:

```bash
python -m pip install -r requirements.txt
python -m pip install notebook
```

If a requirements file is unavailable, install the notebook dependencies directly:

```bash
python -m pip install pandas scikit-learn matplotlib seaborn notebook
```

Ensure `phishing_dataset_3.csv` is in the same directory as the notebook, then launch Jupyter:

```bash
jupyter notebook
```

Open `Phi.ipynb` and run all cells sequentially. RFECV may take considerable time because it evaluates feature subsets using five-fold cross-validation.

## Limitations

- The project uses pre-extracted features rather than extracting features from live URLs.
- Results are based on a stratified held-out test split and do not guarantee equivalent performance on unseen domains or newly emerging phishing websites.
- Hyperparameter tuning, model persistence and deployment are outside the current scope.

## Conclusion

This project demonstrates the application of supervised machine learning to phishing website detection. RFECV identified retaining all 87 input features as the best configuration among the evaluated subsets. Random Forest achieved the strongest observed performance, with 96.66% test accuracy and a 96.87% F1-score, while producing fewer false positives and false negatives than Decision Tree.
