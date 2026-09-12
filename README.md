# YouTube Comment Sentiment Analysis: End-to-End MLOps Pipeline

Classifies YouTube comments as positive, neutral or negative and turns them into audience insights (sentiment distribution, word clouds and monthly trends), surfaced through a Chrome extension. The project covers the full lifecycle: experiment tracking, a reproducible DVC training pipeline, model registration, a Flask inference API, and CI/CD to AWS.

![Python](https://img.shields.io/badge/Python_3.11-3776AB?style=flat-square&logo=python&logoColor=white)
![LightGBM](https://img.shields.io/badge/LightGBM-2C7BB6?style=flat-square)
![MLflow](https://img.shields.io/badge/MLflow-0194E2?style=flat-square&logo=mlflow&logoColor=white)
![DVC](https://img.shields.io/badge/DVC-13ADC7?style=flat-square&logo=dvc&logoColor=white)
![Flask](https://img.shields.io/badge/Flask-000000?style=flat-square&logo=flask&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
![AWS](https://img.shields.io/badge/AWS-FF9900?style=flat-square&logo=amazonwebservices&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white)

<p>
  <img alt="Last commit" src="https://img.shields.io/github/last-commit/RajGenStack/End-to-End-Sentiment-Analysis-MLOps?style=flat-square&labelColor=0d1117&color=ff6b35">
  <img alt="Top language" src="https://img.shields.io/github/languages/top/RajGenStack/End-to-End-Sentiment-Analysis-MLOps?style=flat-square&labelColor=0d1117&color=8b949e">
  <img alt="Repository size" src="https://img.shields.io/github/repo-size/RajGenStack/End-to-End-Sentiment-Analysis-MLOps?style=flat-square&labelColor=0d1117&color=8b949e">
</p>

## What this demonstrates

- A reproducible training pipeline: DVC stages with declared dependencies, parameters and outputs, so results can be rebuilt
- Experiment tracking and a model registry in MLflow, with artifacts in S3, rather than models saved by hand
- Serving the chosen model behind an HTTP API, packaged in a container
- Delivery to AWS: an image built and pushed to ECR, then redeployed on EC2 from GitHub Actions

## Architecture

```mermaid
flowchart LR
    subgraph Training
        DI["Data ingestion"] --> DP["Preprocessing"]
        DP --> MB["Model building<br/>TF-IDF + LightGBM"]
        MB --> ME["Evaluation"]
        ME --> MR["Model registration"]
    end
    subgraph Tracking["Experiment tracking"]
        MLF["MLflow server on EC2"] --> S3[("S3 artifacts")]
    end
    subgraph Serving
        EXT["Chrome extension"] -->|comments| API["Flask API"]
        API --> MOD["Model + vectorizer"]
    end
    ME -.logs.-> MLF
    MR -.registers.-> MLF
    YT["YouTube Data API v3"] --> EXT
```

## Experiments

Six experiments, tracked in MLflow on AWS EC2, each building on the last:

| # | Experiment | Outcome |
|---|---|---|
| 1 | Random Forest on Bag of Words | Baseline |
| 2 | Bag of Words vs TF-IDF across unigrams, bigrams and trigrams | TF-IDF consistently ahead |
| 3 | TF-IDF trigrams with `max_features` from 1,000 to 10,000 | Balance between accuracy and speed |
| 4 | Class imbalance: SMOTE, ADASYN, undersampling, class weights | SMOTE best on minority classes |
| 5 | XGBoost tuned with Optuna | Best model logged to MLflow |
| 6 | LightGBM with extensive Optuna tuning | **Chosen production model** |

Notebooks for each experiment are in `notebooks/`.

## Training pipeline (DVC)

`dvc.yaml` defines five stages, driven by `params.yaml`:

```text
data_ingestion → data_preprocessing → model_building → model_evaluation → model_registration
```

```bash
dvc repro
```

## Setup

```bash
git clone https://github.com/RajGenStack/End-to-End-Sentiment-Analysis-MLOps.git
cd End-to-End-Sentiment-Analysis-MLOps

python -m venv .venv
source .venv/bin/activate          # Windows: .venv\Scripts\activate
pip install -r requirements.txt

aws configure                      # needed for MLflow artifacts in S3
dvc repro                          # train, evaluate and register the model

python flask_app/app.py            # API on http://localhost:5000
```

## API

| Method | Path | Purpose |
|---|---|---|
| `POST` | `/predict` | Sentiment for a list of comments |
| `POST` | `/predict_with_timestamps` | Same, keeping each comment's timestamp for trend analysis |
| `POST` | `/generate_chart` | Pie chart of the sentiment distribution |
| `POST` | `/generate_wordcloud` | Word cloud of the most frequent words |
| `POST` | `/generate_trend_graph` | Monthly sentiment trend graph |

Labels: `1` positive, `0` neutral, `-1` negative.

```json
POST /predict
{ "comments": ["This tutorial saved my life!", "Worst explanation I have ever seen"] }
```

```json
[
  { "comment": "This tutorial saved my life!", "sentiment": 1 },
  { "comment": "Worst explanation I have ever seen", "sentiment": -1 }
]
```

## Chrome extension

`yt-chrome-plugin-frontend/` is an unpacked Chrome extension that reads a video's comments through the YouTube Data API and sends them to the API.

1. Create a YouTube Data API v3 key in the [Google Cloud Console](https://console.cloud.google.com/) (enable the API, then **Credentials → Create API key**).
2. Put your key and your API URL in `yt-chrome-plugin-frontend/popup.js`.
3. Open `chrome://extensions`, enable **Developer mode** and choose **Load unpacked**.

## CI/CD

`.github/workflows/cicd.yaml` runs on pushes to `main`:

```mermaid
flowchart LR
    A["Continuous integration<br/>lint + test steps"] --> B["Build Docker image"]
    B --> C["Push to Amazon ECR"]
    C --> D["Self-hosted runner on EC2:<br/>pull image, replace container"]
    D --> E["API served on :8080"]
```

Repository secrets: `AWS_ACCESS_KEY_ID`, `AWS_SECRET_ACCESS_KEY`, `AWS_REGION`, `AWS_ECR_LOGIN_URI` and `ECR_REPOSITORY_NAME`. The deploy job needs a self-hosted GitHub Actions runner registered on the EC2 instance.

## Tech stack

| Area | Tools |
|---|---|
| Machine learning | LightGBM, XGBoost, scikit-learn, Optuna, imbalanced-learn |
| NLP | NLTK, TF-IDF |
| MLOps | MLflow, DVC |
| Serving | Flask, Flask-CORS, Docker |
| Cloud | AWS EC2, S3, ECR |
| CI/CD | GitHub Actions |

## Credits

Based on [entbappy/End-to-end-Youtube-Sentiment](https://github.com/entbappy/End-to-end-Youtube-Sentiment).

---

<div align="center">
  <sub>Maintained by <a href="https://github.com/RajGenStack">Rajan Kumar</a> · <a href="https://www.linkedin.com/in/rajan-kumar42">LinkedIn</a></sub>
</div>
