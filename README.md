# 🤖 AI-Based Sentiment Analyzer

## 📌 Overview

This project is an AI-powered Sentiment Analysis system that classifies text into **Positive** or **Negative** sentiment using Natural Language Processing (NLP).

It leverages a pre-trained transformer model to analyze real-world text data such as movie reviews, user feedback, or social media content.

---

## 🚀 Features

* 🔍 Analyze sentiment of user input text
* 📊 Works on real dataset (IMDb movie reviews)
* ⚡ Uses pre-trained transformer model (no training required)
* 📈 Generates accuracy and evaluation metrics
* 🧠 Handles long text using truncation
* 💬 Interactive input for real-time prediction

---

## 🛠️ Technologies Used

* Python 🐍
* Natural Language Processing
* Hugging Face Transformers
* DistilBERT
* Matplotlib
* Scikit-learn

---

## 📊 Dataset

* **IMDb Movie Reviews Dataset**
* 50,000 labeled reviews (Positive / Negative)
* Loaded using the `datasets` library

---

## ⚙️ Installation

```bash
pip install transformers datasets matplotlib scikit-learn
```

---

## ▶️ Usage

### 1. Load Dataset

```python
from datasets import load_dataset
dataset = load_dataset("imdb")
```

### 2. Load Model

```python
from transformers import pipeline

classifier = pipeline(
    "sentiment-analysis",
    model="distilbert-base-uncased-finetuned-sst-2-english"
)
```

### 3. Predict Sentiment

```python
text = "This movie was fantastic!"
result = classifier(text, truncation=True)
print(result)
```

---

## 📈 Evaluation

* Accuracy Score
* Classification Report
* Confusion Matrix

Example:

```python
from sklearn.metrics import accuracy_score
accuracy = accuracy_score(true_labels, pred_labels)
```

---

## 💬 Interactive Mode

```python
while True:
    text = input("Enter review (or type exit): ")
    if text.lower() == "exit":
        break
    result = classifier(text, truncation=True)
    print(result)
```

---

## 🧠 How It Works

* Uses a pre-trained transformer model based on deep learning
* Converts input text into tokens
* Predicts sentiment using learned patterns from large datasets
* Outputs label with confidence score

---

## 📁 Project Structure

```
Sentiment-Analyzer/
│── sentiment_analysis.ipynb
│── README.md
│── requirements.txt
```

---

## 🎯 Future Improvements

* Add Neutral sentiment class
* Build web app using Flask/Streamlit
* Fine-tune model for higher accuracy
* Deploy on cloud (AWS / Render)

---

## 👨‍💻 Author

Chanaksh Choudhari

---
