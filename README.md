# Spam vs Ham Email Classifier using Machine Learning

## Project Overview

This project is a Machine Learning-based Spam vs Ham Email Classifier that predicts whether a message is:

* Spam
* Ham (Not Spam)

---

## Dataset Information

The dataset contains labeled text messages used for binary classification.

### Target Classes

* `Spam` → Unwanted or promotional message
* `Ham` → Legitimate or normal message

### Dataset Features

* Text messages
* Corresponding labels(Spam/Ham)

---

## Technologies Used

* Python
* pandas
* NumPy
* scikit-learn

---

## Machine Learning Algorithm Used

* Logistic Regression

The Logistic Regression model was trained on processed text data to classify whether a message is Spam or Ham.

---

## Natural Language Processing (NLP) Steps

The project includes basic NLP preprocessing techniques such as:

* Text cleaning
* Lowercasing
* Removing unnecessary characters
* Converting text into numerical features using vectorization

---

## Project Workflow

1. Load and preprocess the dataset
2. Clean and prepare text data
3. Convert text into numerical vectors
4. Split data into training and testing sets
5. Train the Logistic Regression model
6. Evaluate model performance
7. Predict whether a custom message is Spam or Ham

---

## Model Performance

| Metric            | Accuracy |
| ----------------- | -------- |
| Training Accuracy | 96.77%   |
| Testing Accuracy  | 96.68%   |

The model achieved high accuracy on both training and testing datasets, showing good generalization performance.

---

## Prediction System

The trained model can classify custom text messages as:

* Spam
* Ham

This demonstrates the inference capability of the Machine Learning model on unseen messages.

---

## Key Learning Outcomes

* Understanding binary classification
* Introduction to Natural Language Processing (NLP)
* Text preprocessing techniques
* Feature extraction using vectorization
* Training and evaluating ML models
* Building a text classification prediction system

---

## Future Improvements

* Experiment with advanced NLP models
* Use stemming and lemmatization
* Try Naive Bayes and SVM classifiers
* Deploy the classifier using Streamlit
* Improve preprocessing pipeline

---

## Author

Adithyan Anil Kumar
