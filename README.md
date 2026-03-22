# 🎯 YouTube Comment Sentiment Analysis — End-to-End MLOps Pipeline

A production-ready MLOps project that analyzes the sentiment of YouTube comments in real time. This project covers everything from data collection to model deployment using industry-standard tools and best practices.

---

## 💡 About This Project

This system takes YouTube comments as input and classifies each one as **Positive**, **Neutral**, or **Negative**. It also generates visual insights including pie charts, word clouds, and monthly sentiment trend graphs — giving content creators a deeper understanding of their audience.

The entire pipeline is automated, version-controlled, and deployed on AWS with a CI/CD workflow using GitHub Actions.

---

## 🧪 Experiments

Six experiments were tracked using MLflow hosted on AWS EC2. Each experiment built on the previous one to improve model performance.

**Experiment 1 — Random Forest Baseline**  
Started with a simple Bag of Words vectorization and trained a Random Forest classifier to establish a baseline accuracy.

**Experiment 2 — BoW vs TF-IDF**  
Compared Bag of Words and TF-IDF vectorization across unigrams, bigrams, and trigrams. TF-IDF consistently outperformed BoW.

**Experiment 3 — TF-IDF Trigram Max Features Tuning**  
Tested different max_features values (1000 to 10000) with TF-IDF trigrams to find the sweet spot between performance and speed.

**Experiment 4 — Handling Class Imbalance**  
Applied different techniques including SMOTE, ADASYN, undersampling, and class weights to deal with the imbalanced dataset. SMOTE gave the best improvement on minority classes.

**Experiment 5 — XGBoost with Hyperparameter Tuning**  
Used Optuna to tune XGBoost hyperparameters automatically. Logged only the best model to MLflow.

**Experiment 6 — LightGBM with Detailed Hyperparameter Tuning**  
Ran extensive Optuna trials on LightGBM tuning learning rate, max depth, num leaves, regularization, and more. This became the final production model.

---

## ⚙️ Setup Instructions

### Step 1 — Clone the repository
```bash
git clone https://github.com/RajGenStack/End-to-end-Youtube-Sentiment.git
cd End-to-end-Youtube-Sentiment
```

### Step 2 — Create and activate virtual environment
```bash
python -m venv youtube
source youtube/Scripts/activate   # Windows
source youtube/bin/activate        # Mac/Linux
```

### Step 3 — Install dependencies
```bash
pip install -r requirements.txt
```

### Step 4 — Configure AWS credentials
```bash
aws configure
```
Enter your AWS Access Key ID, Secret Access Key, and region when prompted.

### Step 5 — Run the DVC pipeline
```bash
dvc repro
```
This will run all stages automatically — data ingestion, preprocessing, model building, and evaluation.

### Step 6 — Start the Flask API
```bash
python flask_app/app.py
```
The API will be available at `http://localhost:5000`

---

## 🔑 YouTube API Key Setup

To fetch live comments from YouTube, you need an API key from Google Cloud Platform.

1. Go to [Google Cloud Console](https://console.cloud.google.com/)
2. Create a new project
3. Enable **YouTube Data API v3**
4. Go to **Credentials** and create an **API Key**
5. Copy the key and use it in your requests

**Video guide to get your YouTube API key:**  
https://www.youtube.com/watch?v=i_FdiQMwKiw

---

## 🔌 API Endpoints

### POST /predict
Send a list of comments and get sentiment predictions back.

**Request:**
```json
{
    "comments": [
        "This tutorial saved my life, explained everything so clearly!",
        "Worst explanation I have ever seen, totally confused me",
        "Not bad, covered the basics well enough"
    ]
}
```

**Response:**
```json
[
    {"comment": "This tutorial saved my life...", "sentiment": 1},
    {"comment": "Worst explanation I have ever seen...", "sentiment": -1},
    {"comment": "Not bad, covered the basics...", "sentiment": 0}
]
```

### POST /predict_with_timestamps
Same as `/predict` but also accepts timestamps for each comment. Used to generate trend analysis over time.

### POST /generate_chart
Accepts sentiment counts and returns a pie chart image showing the distribution of positive, neutral, and negative comments.

### POST /generate_wordcloud
Accepts a list of comments and returns a word cloud image highlighting the most frequently used words.

### POST /generate_trend_graph
Accepts comments with timestamps and returns a monthly trend graph showing how sentiment has changed over time.

---

## 🏷️ Sentiment Labels

| Label | Meaning |
|-------|---------|
| `1` | Positive |
| `0` | Neutral |
| `-1` | Negative |

---

## ☁️ AWS Deployment

The project is fully deployed on AWS using the following services.

**EC2** is used to host both the MLflow tracking server and the Flask application inside Docker containers.

**S3** stores all MLflow artifacts including trained models, vectorizers, and confusion matrix images.

**ECR** stores the Docker image of the Flask application.

**IAM** manages permissions — the deployment user needs `AmazonEC2FullAccess` and `AmazonEC2ContainerRegistryFullAccess`.

---

## 🔄 CI/CD with GitHub Actions

Every time code is pushed to the `main` branch, the following happens automatically:

1. Docker image is built from the latest code
2. Image is pushed to AWS ECR
3. EC2 instance pulls the latest image
4. Flask application is redeployed without any manual steps

### GitHub Secrets Required

Add these secrets in your GitHub repository settings before running the workflow:

```
AWS_ACCESS_KEY_ID
AWS_SECRET_ACCESS_KEY
AWS_REGION
AWS_ECR_LOGIN_URI
ECR_REPOSITORY_NAME
```

---

## 🛠️ Tech Stack

**Machine Learning** — LightGBM, XGBoost, Scikit-learn, Optuna  
**NLP** — NLTK, TF-IDF Vectorizer  
**Experiment Tracking** — MLflow  
**Data Versioning** — DVC  
**Imbalance Handling** — imbalanced-learn (SMOTE, ADASYN)  
**API** — Flask, Flask-CORS  
**Containerization** — Docker  
**Cloud** — AWS EC2, S3, ECR  
**CI/CD** — GitHub Actions  
**Language** — Python 3.11  

---

## 👨‍💻 Author

**Rajan Sharma**  
[RajGenStack — YouTube Channel](https://youtube.com/@RajGenStack)  
Making cloud and MLOps education free and accessible for everyone.