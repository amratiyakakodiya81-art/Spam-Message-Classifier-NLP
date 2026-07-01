# Spam Message Classifier (NLP)
### By: Amartiya Kakodiya | IIT Kharagpur

## Overview
This project builds an end-to-end NLP text classification 
pipeline to detect spam SMS messages. Raw text messages are 
cleaned, vectorized using TF-IDF and classified using Naive 
Bayes and Logistic Regression. Both models achieve 100% 
Precision — zero false positives — ensuring no legitimate 
message is ever incorrectly flagged as spam.

## Tools
Python | NumPy | Pandas | Scikit-learn | Matplotlib

## Methodology
1. Load SMS Spam Collection dataset (5572 messages, public dataset)
2. Clean text — lowercase, remove punctuation and numbers
3. Engineer message length feature (spam messages ~2x longer)
4. Vectorize text using TF-IDF (3000 features, English stopwords removed)
5. Stratified train-test split to preserve 13.4% spam ratio
6. Train Naive Bayes and Logistic Regression classifiers
7. Evaluate using Precision, Recall, F1-Score and ROC-AUC
8. Extract top spam-indicating words from Naive Bayes log-probabilities

## Key Results
- Total Messages:       5572
- Spam Rate:            13.4%
- Train / Test Split:   4457 / 1115
- TF-IDF Features:      3000
- Average message length: Ham = 71 chars | Spam = 138 chars

| Model                | Precision | Recall | F1    | ROC-AUC |
|----------------------|-----------|--------|-------|---------|
| Naive Bayes          | 1.00      | 0.78   | 0.88  | 0.98    |
| Logistic Regression  | 1.00      | 0.75   | 0.86  | 0.98    |

- Best Model: Naive Bayes (highest F1 and Recall)

## Top Spam-Indicating Words
free | nokia | cash | new | service | urgent | won | reply | 
prize | text | ur | mobile | stop | claim | txt

## Key Insights
1. Both models achieved 100% Precision — zero false positives, 
   critical for spam filters to avoid blocking real messages
2. Spam messages are nearly 2x longer on average than legitimate 
   messages (138 vs 71 characters)
3. Top spam-indicating words (free, claim, prize, urgent, cash) 
   align with classic scam and marketing language patterns
4. TF-IDF + Naive Bayes remains a strong, interpretable baseline 
   for text classification problems despite its simplicity
5. ROC-AUC of 0.98 demonstrates near-perfect separability between 
   spam and legitimate messages

## Visualisations
- spam_analysis.png — Naive Bayes confusion matrix and top 15 
  spam-indicating words bar chart
