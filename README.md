# Phishing Website Detection Using Machine Learning

## Overview
This project uses machine learning to classify websites as **legitimate** or **phishing** based on characteristics extracted from their URLs, domains, and webpage structure.

The work is implemented in the `Phishing.ipynb` Jupyter Notebook.

## Dataset
- File: `phishing_dataset_3.csv`
- Records: 10,630
- Columns: 90 (including the URL, an index column, and the target label)
- Target column: `status`
- Target classes: `legitimate` and `phishing`

The notebook removes the `Unnamed: 0` index column and the raw `url` column. It maps the target labels to numeric values:
- `legitimate` → `0`
- `phishing` → `1`

## Project Workflow
1. Load the dataset using Pandas.
2. Inspect the dataset, column types, and target distribution.
3. Remove the unnecessary index and raw URL columns.
4. Encode the target labels.
5. Explore class balancing using SMOTE.
6. Apply Recursive Feature Elimination (RFE) with a Random Forest estimator to identify important features.
7. Select the following 10 features:
   - `length_url`
   - `length_hostname`
   - `nb_www`
   - `longest_word_path`
   - `nb_hyperlinks`
   - `ratio_extHyperlinks`
   - `domain_age`
   - `web_traffic`
   - `google_index`
   - `page_rank`
8. Split the selected data into training and testing sets (80:20), using `random_state=42`.
9. Train a Decision Tree classifier with entropy as the splitting criterion, `max_depth=50`, and `random_state=42`.
10. Evaluate the model using accuracy.

**Note:** The notebook creates a SMOTE-resampled dataset, but the subsequent feature-selection and Decision Tree training cells use the cleaned original dataframe (`df`), rather than the resampled dataframe (`balanced_df`).

## Model and Result
- Algorithm: Decision Tree Classifier
- Splitting criterion: Entropy
- Maximum depth: 50
- Test size: 20%
- Random state: 42
- Accuracy recorded in the notebook: **92.99%**

This is the accuracy reported by the notebook's current train-test split. It is not a guarantee of performance on unseen real-world websites.

## Technologies Used
- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- imbalanced-learn (SMOTE)
- Jupyter Notebook

## How to Run

### 1. Clone the repository
```bash
git clone https://github.com/<your-username>/<your-repository>.git
cd <your-repository>
```

### 2. Create and activate a virtual environment

Windows CMD:
```cmd
python -m venv env
env\Scripts\activate
```

Windows PowerShell:
```powershell
python -m venv env
.\env\Scripts\Activate.ps1
```

### 3. Install dependencies
```bash
pip install -r requirements.txt
```

### 4. Check the dataset filename
Keep `phishing_dataset_3.csv` in the project root, in the same directory as `Phishing.ipynb`. The notebook expects this exact filename.

### 5. Launch Jupyter Notebook
```bash
jupyter notebook
```

Open `Phishing.ipynb` and run the cells in order.

## Repository Structure
```text
.
├── Phishing.ipynb
├── phishing_dataset_3.csv
├── requirements.txt
├── README.md
└── .gitignore
```

## Disclaimer
This project is an educational machine learning exercise. Its predictions should not be treated as the sole basis for deciding whether a website is safe.
