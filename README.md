# Twitter Sentiment Analysis (Sentiment140)

This repository contains a complete sentiment analysis pipeline applied to the **Sentiment140** dataset.  
The goal is to classify tweets as **positive** or **negative** using classical machine-learning models and a recurrent neural network.

## Dataset

The project uses the **Sentiment140** dataset (1.6M labeled tweets):

🔗 [Sentiment140 dataset](https://www.kaggle.com/datasets/kazanova/sentiment140)

## Preprocessing

Tweets undergo a full preprocessing workflow:

- Remove URLs  
- Remove mentions (`@username`)  
- Remove emojis and special characters  
- Remove HTML tags  
- Remove numbers  
- Remove non-English words  
- Replace contractions (e.g., "don't" → "do not")  
- Remove repeating letters (e.g., "soooo" → "soo")  
- Remove punctuation  
- Remove stopwords  
- Stemming  
- Lemmatization  

## Vocabulary & Representation

After preprocessing, a vocabulary is constructed from the cleaned tokens.

Two text-representation strategies were tested:

- **Binary representation**: word present = 1, absent = 0  
- **Frequency representation**: word counts  

Both representations produced **similar results**.

## Classical Models

We trained and evaluated the following models:

- **K-Nearest Neighbors (KNN)**  
- **Logistic Regression (LR)**  
- **Support Vector Classifier (SVC)**  

**Results:** LR and SVC achieved the best performance, while KNN performed worse due to the sparse high-dimensional data.

## Deep Learning Model

We also trained a **Recurrent Neural Network (RNN)** on the same preprocessed dataset.

**Results:** The RNN significantly outperformed all classical models, showing its ability to capture sequential and contextual patterns in tweets.

## Authors

- Mohamed Amine DELIM
- Sami Ilyas NOUICER

## Report

🔗 [Full report (French)](https://github.com/AmineDelim/Twitter-Sentiment-Analysis/blob/main/Report_FR.pdf)