# harshithmoviereview
Day 1-4 AI/ML project
##
📌 Project Overview

Movie Review Sentiment Analysis is a Natural Language Processing (NLP) and Machine Learning project that classifies movie reviews as Positive or Negative based on their textual content.

The project uses the IMDB Dataset of 50K Movie Reviews to train and evaluate sentiment classification models. It implements both traditional machine learning and deep learning approaches and provides an interactive web application using Streamlit.

🎯 Objectives
Analyze movie reviews using Natural Language Processing.
Perform Exploratory Data Analysis (EDA) on the dataset.
Clean and preprocess textual data.
Build a sentiment classification model using TF-IDF and Logistic Regression.
Develop an LSTM-based deep learning model using Keras.
Compare the performance of machine learning and deep learning models.
Create an interactive sentiment analyzer using Streamlit.
📂 Dataset

Dataset Name: IMDB Dataset of 50K Movie Reviews

Source: Kaggle

🔗 Download Dataset – IMDB 50K Movie Reviews

Dataset Information:

Total reviews: 50,000
Columns:
review: Contains movie review text.
sentiment: Contains the sentiment label (positive or negative).
Positive reviews: 25,000
Negative reviews: 25,000
🛠️ Technologies Used
Technology	Purpose
Python	Programming language
Pandas	Data manipulation
NumPy	Numerical operations
Matplotlib & Seaborn	Data visualization
NLTK	Text preprocessing
Scikit-learn	TF-IDF and Logistic Regression
TensorFlow / Keras	LSTM deep learning model
Streamlit	Web application
Jupyter Notebook	Model development
⚙️ Project Workflow
1. Exploratory Data Analysis (EDA)
Load and understand the dataset.
Check missing and duplicate values.
Analyze positive and negative sentiment distribution.
Visualize review length distribution.
Explore frequently occurring words.
2. Data Cleaning and Preprocessing
Remove HTML tags from reviews.
Convert text to lowercase.
Remove unnecessary special characters.
Tokenize review text.
Remove stopwords where appropriate.
Prepare text for machine learning and deep learning models.
3. Model Building

Model 1: TF-IDF + Logistic Regression

Convert text into numerical features using TF-IDF.
Train a Logistic Regression classifier.
Evaluate using accuracy, precision, recall, and F1-score.

Model 2: LSTM (Long Short-Term Memory)

Tokenize and sequence the review text.
Apply padding to make sequences uniform.
Build an LSTM neural network using Keras.
Train and evaluate the model.
Compare results with the TF-IDF baseline.
4. Model Comparison

Compare both models based on:

Accuracy
Precision
Recall
F1-score
Training time
Prediction performance
5. Streamlit Web Application

Develop an interactive web application where users can:

Enter a movie review.
Click the Analyze Sentiment button.
Get a Positive or Negative prediction.
View the model's prediction confidence (if implemented).
📅 5-Day Project Timeline
Day	Milestone	Tasks
Day 1	Dataset & EDA	Load dataset, understand data, analyze sentiment distribution
Day 2	Review Analysis	Explore review length distribution and visualize data
Day 3	Text Preprocessing	Remove HTML tags, clean text, tokenize reviews
Day 4	Model Development	Build TF-IDF + Logistic Regression and LSTM; compare performance
Day 5	Deployment & Documentation	Build Streamlit app, prepare report, GitHub repository and demo
📁 Project Structure
text
Movie-Review-Sentiment-Analysis/
│
├── dataset/
│   └── IMDB Dataset.csv
│
├── notebooks/
│   ├── 01_EDA.ipynb
│   ├── 02_Text_Preprocessing.ipynb
│   └── 03_Model_Training.ipynb
│
├── models/
│   ├── logistic_regression.pkl
│   ├── tfidf_vectorizer.pkl
│   └── lstm_model.keras
│
├── app.py
├── requirements.txt
├── README.md
└── report.pdf


Note: The files and folders above represent the suggested project structure.

🚀 Installation and Setup
Step 1: Clone the Repository
bash
git clone https://github.com/your-username/Movie-Review-Sentiment-Analysis.git

Step 2: Navigate to the Project Folder
bash
cd Movie-Review-Sentiment-Analysis

Step 3: Install Dependencies
bash
pip install -r requirements.txt

Step 4: Download the Dataset

Download the IMDB Dataset from Kaggle and place IMDB Dataset.csv inside the dataset/ folder.

Step 5: Run the Streamlit Application
bash
streamlit run app.py


The application will open in your browser.

📊 Expected Output

The application will classify user-entered movie reviews into two categories:

😊 Positive: The review expresses a favorable opinion about the movie.
😞 Negative: The review expresses an unfavorable opinion about the movie.

Example:

Movie Review	Predicted Sentiment
This movie was fantastic, with amazing acting and a great storyline!	Positive
The movie was boring, poorly written, and a complete waste of time.	Negative

These are illustrative examples, not measured model predictions.

🌟 Stretch Goal
Pretrained Hugging Face Sentiment Analysis

As an additional improvement, compare the trained models with a pretrained Hugging Face sentiment analysis pipeline.

Possible implementation:

python
from transformers import pipeline

sentiment_pipeline = pipeline("sentiment-analysis")

review = "This movie was absolutely fantastic!"
result = sentiment_pipeline(review)

print(result)


Compare its predictions with Logistic Regression and LSTM.

🔮 Future Improvements
Experiment with advanced models such as BERT.
Improve text preprocessing techniques.
Perform hyperparameter tuning.
