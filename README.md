# Text Sentiment and Emotion Analysis Using NLP and Machine Learning

A Django-based web application that uses Natural Language Processing (NLP) and Machine Learning techniques to analyze text, identify sentiment, and detect emotions.

## 📌 Project Overview

The project analyzes English sentences and text to identify three sentiment categories:

- Positive
- Negative
- Neutral

It also identifies five emotional categories:

- Happiness
- Love
- Worry
- Sadness
- Hate

The application provides an interactive web interface where users can enter text and explore different NLP features.

## 🚀 Key Features

### 1. Sentiment Analysis
- Accepts user-provided text.
- Classifies text into Positive, Negative, or Neutral sentiment.
- Displays prediction confidence.

### 2. Emotion Detection
- Identifies emotions expressed in text.
- Supports Happiness, Love, Worry, Sadness, and Hate.

### 3. NLP Text Preprocessing
- Converts text into lowercase.
- Removes unnecessary punctuation and special characters.
- Performs tokenization.
- Removes stopwords.
- Applies stemming and lemmatization.

### 4. Interactive Sentiment Quiz
- Provides an interactive quiz to test sentiment classification knowledge.
- Displays feedback for answers.

### 5. User-Friendly Interface
- Simple and clean dashboard.
- Easy-to-use text input.
- Designed for academic learning and demonstration.

## 🛠️ Technology Stack

| Category | Technologies |
|---|---|
| Programming Language | Python |
| Web Framework | Django 4.2.27 |
| NLP Libraries | NLTK, TextBlob |
| Machine Learning | Scikit-learn |
| Data Processing | Pandas, NumPy |
| Frontend | HTML, CSS, JavaScript |
| Database | SQLite |

## 📂 Project Structure

```text
Text-Sentiment-and-Emotion-Analysis/
│
├── sentiment_emotion_analysis/
│   ├── manage.py
│   ├── sentiment/
│   ├── emotion/
│   ├── sentiment_or_emotion/
│   └── sentiment_emotion_analysis/
│
└── README.md
```

## 💻 Installation and Setup

### Step 1: Clone the Repository

```bash
git clone https://github.com/Yashikaa24/Text-Sentiment-and-Emotion-Analysis.git
```

### Step 2: Open the Project Folder

```bash
cd Text-Sentiment-and-Emotion-Analysis
```

### Step 3: Create a Virtual Environment

```bash
python -m venv .venv
```

Activate it on Windows:

```bash
.venv\Scripts\activate
```

### Step 4: Install Dependencies

```bash
pip install django==4.2.27 nltk textblob scikit-learn pandas numpy
```

### Step 5: Apply Database Migrations

Navigate to the folder containing `manage.py` and run:

```bash
python manage.py migrate
```

### Step 6: Run the Development Server

```bash
python manage.py runserver
```

### Step 7: Open in Browser

Visit:

http://127.0.0.1:8000/

## 🎯 Project Objective

The main objective of this project is to demonstrate how NLP and Machine Learning can be used to understand human language, classify sentiments, and identify emotions from textual data.

## 👩‍💻 Developer

**Yashika Singh**

B.Tech – Computer Science and Engineering (AI & ML)

## 📌 Repository

[Text Sentiment and Emotion Analysis – GitHub](https://github.com/Yashikaa24/Text-Sentiment-and-Emotion-Analysis)

---

*Developed as an academic NLP and Machine Learning project.*
