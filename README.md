# Sentiment Analysis - IMDB Movie Reviews 🎬

## Overview
Built an NLP sentiment analysis model to classify movie reviews as positive or negative using machine learning.

## Dataset
50,000 IMDB movie reviews — perfectly balanced (25,000 positive, 25,000 negative)

Download from Kaggle:
👉 https://www.kaggle.com/datasets/lakshmi25npathi/imdb-dataset-of-50k-movie-reviews

## What I did
- Cleaned 50,000 reviews using regex (removed HTML tags, punctuation)
- Converted text to numbers using TF-IDF Vectorization
- Trained Logistic Regression and Random Forest models
- Built live prediction function to test any review

## Libraries
pandas, numpy, sklearn, plotly, re

## Results
| Model | Accuracy |
|---|---|
| Logistic Regression | 89.35% |
| Random Forest | 84.72% |

## Key Findings
- Logistic Regression outperforms Random Forest on text data
- TF-IDF with 5000 features captures sentiment patterns well
- Model correctly classifies unseen reviews in real time

## How to Run
1. Download dataset from Kaggle link above
2. Install requirements: pip install pandas numpy sklearn plotly
3. Open notebook in Jupyter or VS Code
4. Run all cells in order
