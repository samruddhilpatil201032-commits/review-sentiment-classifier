# Product Review Sentiment Classifier

An ML application that classifies product reviews as positive or negative.

## Dataset
Amazon Polarity reviews (20,000 reviews used), loaded from Hugging Face.

## Approach
1. Loaded and cleaned review text (lowercase, removed HTML and punctuation)
2. Converted text to numerical features using TF-IDF (unigrams + bigrams, 5000 features)
3. Split data 80/20 into train and test sets
4. Trained a Logistic Regression model with Scikit-learn
5. Predicted sentiment on new reviews

## Results
- Accuracy: 83.3%
- F1-score: 0.838

## Tools
Python, Google Colab, Pandas, NumPy, Scikit-learn

## Example
"Great quality, totally worth the price!" -> Positive
"Broke after two days. Waste of money." -> Negative
