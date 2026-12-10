# InvestiGuard NG

Fake Investment & Ponzi Scheme Detector | TechCrush AI/ML Cohort 9 Capstone Project

InvestiGuard NG is a web application that screens investment message text and classifies it as lower risk or high risk / potential scam using a trained Logistic Regression model with TF-IDF features.

## Problem
Investment scams and Ponzi schemes are often promoted through social media and messaging platforms using exaggerated returns, urgency, testimonials, recruitment incentives or impersonation. It can be hard to tell legitimate marketing from suspicious promotions. This project provides a preliminary text-based risk signal.

## What It Does
Paste an investment message into the app and it will return a binary prediction, model scores and cautionary advice. It does not verify company registration, scan URLs, inspect attachments, authenticate public figures, access private messages or determine whether a scheme is legally fraudulent. Label 0 means lower risk according to the model, not verified legitimate. Label 1 means potential risk, not a legal finding of fraud.

## How It Works
Text cleaning, TF-IDF with unigrams and bigrams, Logistic Regression with C=1.0, L2 regularisation, lbfgs solver, max_iter=1000. The vectorizer was fitted on training texts only to prevent leakage.

## Data
1200 synthetic development records and 99 separately collected external real-world records. Synthetic validation accuracy was 100%, scheme-family LOGO accuracy was 94.81%, external accuracy was 70.71% with 85.25% precision and 72.22% recall for the high-risk class.

## How To Run
pip install -r http://requirements.txt
streamlit run http://app.py

## Team
Team of Thirteen , TechCrush Africa AI & ML Cohort 9.

## Disclaimer
This is an educational decision-support prototype. A lower-risk result is not permission to invest. Always verify offers through official channels and avoid sharing sensitive information.
