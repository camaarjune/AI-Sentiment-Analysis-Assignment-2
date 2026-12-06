# Airline Sentiment Analysis Using Machine Learning and BERT

## Project Overview
This project implements airline sentiment classification using the Twitter US Airline Sentiment dataset.

The objective is to classify customer reviews into three categories:
- Positive
- Negative
- Neutral

## Models Implemented
1. TF-IDF + Support Vector Machine (SVM)
2. BERT-base (bert-base-uncased)

## Dataset
- Dataset: Twitter US Airline Sentiment
- Total records: 14,640
- Features: text and airline_sentiment

## Methodology
The implementation follows Variant I, where emojis are removed.

The SVM preprocessing pipeline includes lowercase conversion, contraction handling, URL removal, tokenization, stopword removal, lemmatization, and stemming.

BERT uses the original text with emojis removed.

## Results

| Metric | TF-IDF + SVM | BERT-base |
|---|---:|---:|
| Accuracy | 79.54% | 23.49% |
| Macro Precision | 74.90% | 32.86% |
| Macro Recall | 70.75% | 33.86% |
| Macro F1 | 72.53% | 14.68% |

## Experiment Tracking
MLflow was used to track model parameters, evaluation metrics, and model artifacts.

## Technologies
Python, Google Colab, Pandas, NLTK, Scikit-learn, PyTorch, Hugging Face Transformers, MLflow.

## Project Files
- Assignment_2_Sentiment_Analysis.ipynb
- Sentiment analysis of emoji fused.pdf
- final_results.csv
- screenshots/mlflow_screenshot.png
