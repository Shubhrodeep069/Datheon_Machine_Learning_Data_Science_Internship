# NLP Sentiment Analysis on Customer Reviews

A Machine Learning project that analyzes customer reviews and classifies them as **Positive** or **Negative** using TF-IDF feature extraction and two classification algorithms.

## Project Overview

This project implements an NLP-based sentiment classification pipeline to understand customer opinions from textual reviews. It preprocesses review text, converts it into numerical features using TF-IDF, and trains two machine learning models to predict sentiment.

## Features

- Text cleaning and preprocessing
- Lowercase conversion and HTML tag removal
- Punctuation and special character removal
- Stopword removal while preserving negation words
- Word lemmatization
- TF-IDF feature extraction
- Sentiment classification using:
  - Multinomial Naive Bayes
  - Logistic Regression
- Model evaluation using accuracy and classification reports
- Custom review prediction through `predict_sentiment()`

## Technologies Used

- Python
- Pandas
- NumPy
- NLTK
- Scikit-learn
- Matplotlib
- Seaborn
- Jupyter Notebook

## Project Structure

project_4_NLP Sentiment Classification/
│
├── sentiment_reviews.csv
├── sentiment_analysis.ipynb
└── README.md


## Installation and Setup

1. Clone the repository:

```bash
git clone https://github.com/Shubhrodeep069/Datheon_Machine_Learning_Data_Science_Internship/tree/ff5da96bab4893b169df5209e3f3423da2efd6e0/project_4_NLP%20Sentiment%20Classification
```

2. Navigate to the project directory:

```bash
cd project_4_NLP Sentiment Classification
```

3. Install the required libraries:

```bash
pip install pandas numpy scikit-learn nltk matplotlib seaborn jupyter
```

4. Open Jupyter Notebook:

```bash
jupyter notebook
```

5. Open `sentiment_analysis.ipynb` and run the cells.

## Methodology

1. **Data Loading:** Load customer reviews from the CSV dataset.
2. **Data Cleaning:** Remove HTML tags, punctuation, and unnecessary characters.
3. **Text Preprocessing:** Convert text to lowercase, remove stopwords while retaining negation words, and perform lemmatization.
4. **Feature Extraction:** Convert cleaned text into numerical vectors using `TfidfVectorizer(max_features=5000)`.
5. **Model Training:** Train Multinomial Naive Bayes and Logistic Regression models.
6. **Evaluation:** Evaluate both models using accuracy and classification reports.
7. **Prediction:** Use a custom function to classify new customer reviews.

## Model Evaluation

The project evaluates both models using:

- Accuracy
- Precision
- Recall
- F1-score

**Note:** The supplied dataset contains only 10 original records, of which 9 were retained after filtering out neutral reviews. Therefore, the test set is very small, and the evaluation results should not be considered reliable indicators of real-world performance.

Update this section with the final accuracy scores after rerunning both models with the corrected preprocessing pipeline.

## Custom Prediction

The `predict_sentiment()` function accepts a new review and displays predictions from both trained models.

Example:

```python
predict_sentiment("This product is amazing and I love it!")
```

## Future Improvements

- Train and evaluate on a larger dataset.
- Improve model performance through hyperparameter tuning.
- Experiment with advanced NLP techniques.
- Add a user-friendly interface for sentiment prediction.

## Author

Developed as part of **Datheon Internship – Task 4: NLP Sentiment Classification on Customer Reviews**.