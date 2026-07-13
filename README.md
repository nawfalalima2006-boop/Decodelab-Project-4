# Project 4: NLP & Sentiment Analysis using Naive Bayes

## Overview

This project focuses on building a Natural Language Processing (NLP) pipeline to classify movie reviews as **Positive** or **Negative** using Machine Learning. The project converts unstructured text into numerical features using TF-IDF Vectorization and applies Naive Bayes classifiers for sentiment prediction.

This project was completed as part of the **DecodeLabs Data Science Internship**.

---

## Objectives

- Perform text preprocessing on unstructured data.
- Convert text into numerical features using TF-IDF.
- Train and evaluate Naive Bayes models.
- Compare Multinomial Naive Bayes and Complement Naive Bayes.
- Build an efficient sentiment classification pipeline.

---

## Dataset

**Dataset:** IMDb Movie Reviews Dataset

- Total Reviews: 50,000
- Classes:
  - Positive
  - Negative

---

## Technologies Used

- Python
- Pandas
- NumPy
- NLTK
- Scikit-learn
- SciPy
- Matplotlib
- WordCloud
- Joblib

---

## Project Workflow

1. Load Dataset
2. Data Exploration
3. Text Preprocessing
4. Stop-word Removal
5. POS-guided Lemmatization
6. TF-IDF Vectorization
7. Train-Test Split
8. Train Multinomial Naive Bayes
9. Train Complement Naive Bayes
10. Model Evaluation
11. Save Model
12. Predict New Reviews

---

## Text Preprocessing

- HTML Tag Removal
- Lowercase Conversion
- Punctuation Removal
- Number Removal
- Tokenization
- Custom Stop-word Removal
- POS Tagging
- WordNet Lemmatization

---

## Feature Engineering

- TF-IDF Vectorization
- Unigrams and Bigrams
- Maximum Features = 10000
- Minimum Document Frequency = 2
- SciPy CSR Sparse Matrix

---

## Machine Learning Models

### Multinomial Naive Bayes
- Laplace Smoothing (alpha = 1.0)
- Suitable for TF-IDF features

### Complement Naive Bayes
- Designed for handling class imbalance
- Used for comparison

---

## Model Evaluation

The models were evaluated using:

- Accuracy
- Precision
- Recall
- F1-Score
- Classification Report
- Confusion Matrix

---


## Results

- Successfully preprocessed unstructured text data.
- Converted text into TF-IDF sparse vectors.
- Built sentiment classification models using Naive Bayes.
- Achieved high classification performance on the IMDb dataset.
- Saved the trained model for future predictions.

---

## Future Improvements

- Deep Learning using LSTM
- GRU Networks
- BERT Transformer Model
- Real-time Sentiment Analysis
- Flask/Streamlit Web Application Deployment

---

## Author

**M. Nawfal Alima**

B.E. Computer Science and Engineering (Hons)

Mohamed Sathak Engineering College

Data Science Intern – DecodeLabs

