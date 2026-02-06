# Spam-Email-Classifier
Spam Email Classifier that uses NLP with TF-IDF and Multinomial Naive Bayes to detect spam emails in real time.

**Spam Email Classifier**- A machine learning–based Spam Email Classification system that uses Natural Language Processing (NLP) to classify emails as Spam or Not Spam. The model is trained using TF-IDF Vectorization and Multinomial Naive Bayes, and deployed as an interactive Streamlit web application.

**Project Overview**- Spam emails pose a major challenge in digital communication. This project builds an efficient and lightweight solution to automatically detect spam emails in real time. It demonstrates an end-to-end ML pipeline, from data preprocessing and model training to deployment.

**Tech Stack**
      Language: Python
      Libraries: pandas, numpy, scikit-learn, nltk
      NLP: Text Cleaning, TF-IDF Vectorizer
      ML Algorithm: Multinomial Naive Bayes
      Model Saving: Pickle

⚙️ Project Workflow
1️⃣ Data Preprocessing

Converted text to lowercase

Removed punctuation and special characters

Removed stopwords

Applied stemming for normalization

2️⃣ Feature Engineering

Converted cleaned text into numerical features using TF-IDF Vectorizer

Reduced noise while preserving spam-indicative keywords

3️⃣ Model Training

Trained a Multinomial Naive Bayes classifier

Evaluated performance using accuracy, precision, recall, and F1-score

4️⃣ Model Saving

Saved trained model and vectorizer using pickle

Prepared files for future deployment or integration

📊 Model Performance Summary

High accuracy on unseen test data

Efficient handling of high-dimensional sparse text features

Fast inference suitable for real-time classification

⭐ Key Highlights (Recruiter-Focused)

End-to-end Machine Learning & NLP project

Clean and modular training pipeline

Industry-standard text classification approach

Deployment-ready application structure

Strong foundation for production integration

🔮 Future Enhancements

Deploy the Streamlit app on Streamlit Cloud / Render

Add email subject + body classification

Integrate Deep Learning models (LSTM / BERT)

Convert into a REST API using Flask

Dockerize for production readiness
