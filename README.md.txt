# Credit Card Fraud Detection (Machine Learning)

## Overview
Built a fraud detection model on highly imbalanced transaction data (~0.17% fraud cases). Focused on precision-recall tradeoff instead of accuracy.

## Problem
Fraud detection datasets are highly imbalanced, making accuracy misleading. The goal is to maximize fraud detection (recall) while controlling false positives (precision).

## Approach
- Data preprocessing and exploration
- Logistic Regression baseline model
- Handled class imbalance using class_weight='balanced'
- Tuned classification threshold to optimize precision-recall tradeoff

## Results
- Recall improved to 92% (capturing most fraud cases)
- Precision improved from 5% → 21% using threshold tuning
- Demonstrated tradeoff between fraud detection and customer friction

## Key Learnings
- Importance of handling imbalanced datasets
- Why accuracy is not useful in fraud detection
- Business impact of precision vs recall tradeoff

## Tech Stack
- Python
- Pandas
- Scikit-learn
- Jupyter Notebook