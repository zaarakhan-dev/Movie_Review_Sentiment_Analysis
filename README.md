#  Movie Review Sentiment Analysis using Natural Language Processing (NLP)

##  Project Overview

This project performs sentiment analysis on IMDb movie reviews using Natural Language Processing (NLP) and Machine Learning. The objective is to classify movie reviews as **Positive** or **Negative** based on the review text.

The project demonstrates a complete NLP workflow, including data exploration, feature extraction using TF-IDF, model training, evaluation, and prediction.

---

##  Dataset

- Dataset: IMDb 5000 Cleaned Movie Reviews
- Number of Records: 5000
- Features:
  - review
  - cleaned_review
  - sentiment

Target Variable:
- Positive
- Negative

---

##  Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- WordCloud

---

##  Exploratory Data Analysis

The following visualizations were created:

- Sentiment Distribution
- Review Length Distribution
- Positive Word Cloud
- Negative Word Cloud
- Accuracy Comparison Chart
- Confusion Matrix

---

##  Machine Learning Workflow

1. Load Dataset
2. Data Exploration
3. Review Length Analysis
4. Word Cloud Visualization
5. TF-IDF Feature Extraction
6. Train-Test Split
7. Model Training
8. Model Evaluation
9. Model Comparison
10. Custom Sentiment Prediction

---

##  Models Used

- Logistic Regression
- Multinomial Naive Bayes
- Linear SVM
- Random Forest

---

##  Model Performance

| Model | Accuracy |
|---------|---------|
| Logistic Regression | **88.0%** |
| Linear SVM | 87.1% |
| Naive Bayes | 83.6% |
| Random Forest | 83.5% |

### Best Model

**Logistic Regression**

Accuracy: **88%**

---

##  Evaluation Metrics

Accuracy: **88%**

Precision: **86.31%**

Recall: **88.51%**

F1 Score: **87.39%**

---

##  Project Structure

```
Movie_Review_Sentiment_Analysis/

│
├── data/
│   └── IMDB_Cleaned.csv
│
├── notebook/
│   └── Movie_Review_Sentiment_Analysis.ipynb
│
├── images/
│   ├── sentiment_distribution.png
│   ├── review_length_distribution.png
│   ├── positive_wordcloud.png
│   ├── negative_wordcloud.png
│   ├── model_comparison.png
│   └── confusion_matrix.png
│
├── report/
│   └── Project_Report.pdf
│
├── README.md
│
└── requirements.txt
```

---

##  Future Improvements

- Deep Learning using LSTM
- BERT-based Sentiment Analysis
- Flask Web Application
- Streamlit Dashboard
- Deploy using Docker

---

##  Author

**Zaara Khan**

Summer Internship Project

2026
