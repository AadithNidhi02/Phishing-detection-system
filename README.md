# Phishing Email Detection System using Machine Learning

## Overview

This project implements a simple phishing detection system using machine learning. It classifies email messages as either phishing or legitimate based on their textual content.

## Objective

To develop a basic machine learning model that can identify phishing emails using natural language processing techniques.

## Technologies Used

* Python
* Pandas
* Scikit-learn
* TF-IDF Vectorization
* Naive Bayes Classifier

## How It Works

1. Email text is converted into numerical features using TF-IDF.
2. A Naive Bayes model is trained on labeled data.
3. The model predicts whether a new email is phishing or legitimate.

## Project Structure

phishing-detector/
│
├── phishing_model.py
├── dataset.csv
├── requirements.txt
├── README.md
└── .gitignore

## How to Run

1. Install dependencies:
   pip install -r requirements.txt

2. Run the program:
   python phishing_model.py

3. Enter an email message to classify.

## Output

The system outputs:

* Classification (Phishing or Legitimate)
* Confidence percentage

## Example

Input: "Click here to verify your account immediately"
Output: PHISHING (92.45% confidence)

## Limitations

* Uses a small dataset
* Does not analyze URLs or attachments
* Basic model (not production-level)

## Conclusion

This project demonstrates how machine learning can be used to detect phishing emails using text-based classification techniques.
