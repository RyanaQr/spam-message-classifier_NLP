# 📩 NLP-Based SMS Spam Detection
An NLP-based machine learning project that classifies SMS messages into Spam and Not Spam categories using text preprocessing, TF-IDF, and XGBoost classification.

![Python](https://img.shields.io/badge/Python-3.12-blue?logo=python)
![NLP](https://img.shields.io/badge/Domain-NLP-green)
![Machine Learning](https://img.shields.io/badge/Focus-Machine%20Learning-orange)
![XGBoost](https://img.shields.io/badge/Model-XGBoost-red)
![Jupyter](https://img.shields.io/badge/Notebook-Jupyter-F37626?logo=jupyter)

A Natural Language Processing (NLP) and machine learning project that classifies SMS messages into two categories: **spam** and **not_spam**. The workflow covers text preprocessing, feature extraction using Bag of Words and TF-IDF, model training with XGBoost, and evaluation using classification metrics and a confusion matrix.

## Project Overview

The goal of this project is to identify unwanted or promotional SMS messages while distinguishing them from legitimate messages.

The Python workflow includes:

1. Loading and exploring the raw SMS dataset.
2. Selecting the message and label columns.
3. Cleaning and preprocessing message text.
4. Converting text into numerical features.
5. Encoding the target labels.
6. Splitting the data into training and testing sets.
7. Training an XGBoost classifier.
8. Evaluating the model's predictions.

## Project Structure

The repository is organized into the following files:

```text
nlp-sms-spam-detection/
│
├── nlp_sms_spam_or_not_spam.py   # Python implementation of the workflow
├── nlp_sms_spam_or_not_spam.ipynb # Notebook for exploration and analysis
├── spam.csv                       # Raw SMS dataset
├── cleaned_sms.xlsx               # Cleaned SMS dataset
└── README.md                      # Project documentation
```

> Update the filenames in this tree if your files use different names. The current Python script writes the cleaned data to `cleaned_data.csv`; it does not currently export an Excel `.xlsx` file.

## Technologies and Libraries

- **Python** – project programming language
- **Pandas** and **NumPy** – data loading and manipulation
- **NLTK** – tokenization, stopword removal, lemmatization, and stemming
- **Regular Expressions (`re`)** – punctuation removal
- **Scikit-learn** – text vectorization, label encoding, train/test split, and evaluation metrics
- **XGBoost** – classification model
- **SciPy** – saving and loading sparse feature matrices
- **Joblib** – saving and loading the trained model
- **Matplotlib** and **Seaborn** – confusion matrix visualization

## Workflow

### 1. Data Loading and Exploration

The script loads the raw CSV file using Pandas and selects two columns from the input dataset:

- `v2` – SMS message text
- `v1` – original message label (`ham` or `spam`)

These columns are renamed to `text_message` and `label`. The script also checks the dataset for missing values, duplicate records, and class distribution.

### 2. Text Cleaning and Preprocessing

The following preprocessing steps are applied to the SMS messages:

- **Lowercasing:** converts text to lowercase.
- **Punctuation removal:** removes punctuation using a regular expression.
- **Label replacement:** changes the `ham` label to `not_spam`.
- **Tokenization:** splits each message into individual words using NLTK.
- **Stopword removal:** removes common English stopwords.
- **Lemmatization:** reduces tokens to their base dictionary forms using WordNet.
- **Stemming:** applies the Porter Stemmer to reduce tokens further.
- **Token joining:** combines the processed tokens into a single text string stored in `processed_text`.

The cleaned dataset is then saved for use in feature extraction.

### 3. Feature Extraction

The project uses two text vectorization approaches:

**Bag of Words (CountVectorizer)**

Converts messages into numerical vectors based on word occurrence counts.

**TF-IDF (TfidfVectorizer)**

Converts messages into numerical vectors based on term frequency and inverse document frequency. The implementation limits the vocabulary to a maximum of 3,000 features.

The target labels are converted into numerical values using Scikit-learn's `LabelEncoder`.

### 4. Model Training

The script uses the **XGBoost `XGBClassifier`** for binary classification.

- Input features: TF-IDF feature matrix
- Target: encoded SMS labels
- Training/test split: 80% training and 20% testing
- Random state: `42`
- Model parameter: `scale_pos_weight=2`
- Evaluation metric configured for training: `logloss`

### 5. Model Evaluation

The trained model predicts labels for the test dataset. The script evaluates the results using:

- **Accuracy** – overall proportion of correct predictions.
- **Precision** – proportion of predicted spam messages that are actually spam (for the positive class).
- **Recall** – proportion of actual spam messages correctly identified.
- **F1-score** – harmonic mean of precision and recall.
- **Classification report** – class-level precision, recall, F1-score, and support.
- **Confusion matrix** – visual summary of correct and incorrect predictions.
- **Log loss** – evaluates the predicted class probabilities.

The confusion matrix is plotted using Seaborn and Matplotlib.

## Setup and Installation

### 1. Clone the repository

```bash
git clone https://github.com/<your-username>/nlp-sms-spam-detection.git
cd nlp-sms-spam-detection
```

Replace `<your-username>` with your GitHub username.

### 2. Install the dependencies

```bash
pip install pandas numpy scikit-learn nltk scipy xgboost joblib matplotlib seaborn openpyxl
```

### 3. Download NLTK resources

The script downloads these resources during execution:

```python
nltk.download('punkt_tab')
nltk.download('stopwords')
nltk.download('wordnet')
```

### 4. Run the Python script

```bash
python nlp_sms_spam_or_not_spam.py
```

Make sure the raw dataset is in the expected location and update the file paths in the script to match your local repository.

## Input Dataset

The script expects a CSV dataset containing these columns:

| Column | Description |
|---|---|
| `v1` | SMS category (`ham` or `spam`) |
| `v2` | SMS message text |

Place the raw dataset in the repository and update the CSV loading path in the Python script if necessary.

## Notes and Reproducibility

- The current script uses Google Colab-style paths (`/content/sample_data/...`). These paths must be changed to local or repository-relative paths when running the project outside Colab.
- The script saves the cleaned data as `cleaned_data.csv`. If you want the repository's cleaned dataset to be an Excel file named `cleaned_sms.xlsx`, change the export statement to `df.to_excel("cleaned_sms.xlsx", index=False)` and ensure `openpyxl` is installed.
- The script creates intermediate files such as `y_encoded.npy`, `X_features.npz`, `X_tfidf.npz`, `y_test.npy`, and `y_pred.npy`, as well as the trained model `xgboost_spam_model.pkl`. These are generated artifacts and are not part of the five-file repository structure shown above unless you choose to commit them.
- For a stricter evaluation, fit the text vectorizer on the training data only, then use that fitted vectorizer to transform the test data. In the current workflow, TF-IDF is fitted before the train/test split, so information from the test messages can influence the vocabulary and IDF weights.

## Future Improvements

Possible extensions to this project include:

- Compare XGBoost with models such as Naive Bayes, Logistic Regression, and Support Vector Machines.
- Tune model hyperparameters using cross-validation.
- Evaluate class imbalance and compare different class-weighting strategies.
- Add a reusable prediction function for new SMS messages.
- Build a simple web interface or API for interactive spam detection.
- Track experiments and compare Bag of Words and TF-IDF performance.

## Author

**<Your Name>**

- GitHub: [<your-github-username>](https://github.com/<your-github-username>)

---

If you find this project useful, feel free to star the repository.
