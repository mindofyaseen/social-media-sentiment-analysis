# Social Media Sentiment Analysis  

This project performs **sentiment analysis on multi-platform social media posts** (Reddit, LinkedIn, Instagram, etc.).  
The goal is to classify posts into **Positive, Negative, or Neutral sentiments**, analyze trends over time, and visualize insights.  

---

## 📌 Project Overview
- **Text Preprocessing**  
  - Removed URLs, emojis, special characters  
  - Tokenization & Lemmatization using spaCy  
  - Removed stopwords  
  - Added sentiment labels (using TextBlob for initial annotations)

- **Modeling**  
  - Logistic Regression model trained on labeled data  
  - 80/20 Train-Test split  
  - Cross-validation applied  
  - Achieved accuracy ~80%  

- **Visualization**  
  - Sentiment Distribution (Seaborn)  
  - WordClouds for positive & negative posts  
  - Sentiment Trends over time  

---

## 🛠️ Tech Stack
- **Language:** Python 3.x  
- **Libraries:** NLTK, spaCy, scikit-learn, TextBlob, Matplotlib, Seaborn, WordCloud  

---

## 🚀 How to Run
1. Clone the repository:  
   ```bash
   git clone https://github.com/mindofyaseen/social-media-sentiment-analysis/
   cd social-sentiment-analysis
   pip install -r requirements.txt
   jupyter notebook

Outputs :

Cleaned dataset with sentiment labels
Classification model with >80% accuracy
Visualizations:
Sentiment distribution plot
WordClouds
Time-series sentiment trends

Author :
Muhammad Yaseen
