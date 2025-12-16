# Text Classification with Feature Extraction

This project focuses on text classification using various feature extraction techniques and classical machine learning models.

## Overview

We explore three main types of features extracted from text datasets:

1. **Bag-of-Words (BoW)** – Using unigrams for word counts.
2. **TF-IDF** – Capturing word importance across documents.
3. **N-grams (N ≥ 2)** – Including sequences of multiple words.

Each feature type is used to train multiple models, including Softmax (Logistic Regression), Linear SVM, Random Forest, and Gradient Boosting, with hyperparameter tuning to optimize performance.

---

## Project Pipeline

### 1. Load Dataset
Load the raw text dataset and create training, validation, and test splits.

### 2. Exploratory Data Analysis (EDA)
- **Check imbalance** across classes.
- **Check outliers** in text lengths or missing data.
- **Most frequent words** using raw Bag-of-Words.
- **TF-IDF distribution** analysis.
- **t-SNE visualization** of classes.

### 3. Data Preprocessing
- **Text noise removal**
  - `clean_footer`
  - `extract_body_text`
  - Build structured dataframe
- **Remove outliers**
  - Empty or NaN texts
  - Very short texts
  - Other outliers
- **Text preprocessing**
  - Lowercasing, tokenization, stopword removal, lemmatization

### 4. Feature Extraction and Training

#### A. Bag-of-Words
- **Vectorization**: CountVectorizer (unigrams)
- **Training Results**
  | Model | Train | Validation | Test |
  |-------|-------|------------|------|
  | Softmax | 0.807 | 0.739 | 0.665 |
  | SVM | 0.872 | 0.786 | 0.698 |
  | Random Forest (no hyperparams) | 0.746 | 0.672 | 0.622 |
  | Random Forest (tuned) | 0.816 | 0.733 | 0.687 |
  | Gradient Boosting (untuned) | 0.628 | 0.611 | 0.558 |
  | Gradient Boosting (tuned) | 0.794 | 0.711 | 0.652 |

#### B. TF-IDF
- **Vectorization**: TF-IDF
- **Training Results**
  | Model | Train | Validation | Test |
  |-------|-------|------------|------|
  | Softmax | 0.839 | 0.798 | 0.732 |
  | SVM Linear | 0.853 | 0.801 | 0.741 |
  | Random Forest | 0.816 | 0.757 | 0.706 |
  | Gradient Boosting | 0.649 | 0.618 | 0.574 |

#### C. N-grams (N ≥ 2)
- **Vectorization**: CountVectorizer and TF-IDF N-grams
- **Training Results**
  | Model | Train | Validation | Test |
  |-------|-------|------------|------|
  | Softmax | 0.815 | 0.755 | 0.683 |
  | SVM Linear | 0.837 | 0.767 | 0.699 |
  | Random Forest | 0.564 | 0.522 | 0.458 |
  | Gradient Boosting | 0.634 | 0.615 | 0.559 |

---

## Key Insights
- Feature extraction methods significantly impact model performance.
- TF-IDF generally outperforms raw Bag-of-Words.
- N-grams capture more context but may lead to sparser representations.
- Hyperparameter tuning improves Random Forest and Gradient Boosting results.

---

## Repository Link
Full code and notebooks are available at:  
[https://github.com/AidanAcartis/Text-feature-extraction-classification](https://github.com/AidanAcartis/Text-feature-extraction-classification)
