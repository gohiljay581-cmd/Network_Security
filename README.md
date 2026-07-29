# 🛡️ Network Security Phishing Detection System

> 🚀 End-to-End MLOps Pipeline for Detecting Phishing Attacks using Machine Learning, FastAPI, MongoDB Atlas, AWS S3, Docker, and CI/CD.

<p align="center">

![Python](https://img.shields.io/badge/Python-3.13-blue?style=for-the-badge&logo=python)
![FastAPI](https://img.shields.io/badge/FastAPI-API-green?style=for-the-badge&logo=fastapi)
![Scikit-Learn](https://img.shields.io/badge/Scikit--Learn-ML-orange?style=for-the-badge&logo=scikitlearn)
![MongoDB](https://img.shields.io/badge/MongoDB-Atlas-green?style=for-the-badge&logo=mongodb)
![AWS](https://img.shields.io/badge/AWS-S3-orange?style=for-the-badge&logo=amazonaws)
![Docker](https://img.shields.io/badge/Docker-Container-blue?style=for-the-badge&logo=docker)
![GitHub Actions](https://img.shields.io/badge/GitHub-Actions-black?style=for-the-badge&logo=githubactions)

</p>

---

# 📌 Overview

Cyber attacks are becoming increasingly sophisticated, making phishing detection a critical challenge for organizations.

This project presents a **production-ready Machine Learning pipeline** capable of identifying phishing attacks through an automated MLOps workflow.

The project follows industry-standard software engineering and MLOps practices, including:

- ✅ Data Ingestion
- ✅ Data Validation
- ✅ Data Transformation
- ✅ Model Training
- ✅ Model Evaluation
- ✅ Model Deployment
- ✅ AWS Cloud Integration
- ✅ Docker Containerization
- ✅ CI/CD using GitHub Actions
- ✅ REST API using FastAPI

---

# ✨ Features

- 🔹 End-to-End Machine Learning Pipeline
- 🔹 Automated Data Validation
- 🔹 Feature Engineering Pipeline
- 🔹 Model Versioning
- 🔹 FastAPI REST APIs
- 🔹 MongoDB Atlas Integration
- 🔹 AWS S3 Artifact Storage
- 🔹 Docker Support
- 🔹 GitHub Actions CI/CD
- 🔹 Modular Project Architecture
- 🔹 Custom Logging & Exception Handling

---

# 🏗️ Project Architecture

```
                MongoDB Atlas
                      │
                      ▼
             Data Ingestion
                      │
                      ▼
             Data Validation
                      │
                      ▼
          Data Transformation
                      │
                      ▼
             Model Training
                      │
                      ▼
           Model Evaluation
                      │
                      ▼
              Save Best Model
                      │
                      ▼
                AWS S3 Storage
                      │
                      ▼
              FastAPI Deployment
```

---

# 📂 Project Structure

```
NetworkSecurity/
│
├── app.py
├── Dockerfile
├── requirements.txt
├── setup.py
├── pyproject.toml
│
├── networksecurity/
│   ├── components/
│   ├── pipeline/
│   ├── cloud/
│   ├── entity/
│   ├── exception/
│   ├── logging/
│   ├── utils/
│   └── constant/
│
├── templates/
├── artifacts/
├── final_model/
├── notebook/
└── .github/workflows/
```

---

# ⚙️ Tech Stack

| Category | Technology |
|----------|------------|
| Language | Python |
| ML Library | Scikit-Learn |
| API | FastAPI |
| Database | MongoDB Atlas |
| Cloud | AWS S3 |
| Container | Docker |
| CI/CD | GitHub Actions |
| Version Control | Git & GitHub |
| Data Processing | Pandas, NumPy |

---

# 🔄 ML Pipeline

### 📥 Data Ingestion

- Connects to MongoDB Atlas
- Reads dataset
- Splits Train/Test Data
- Stores artifacts

---

### ✅ Data Validation

- Schema Validation
- Missing Value Detection
- Data Drift Checking
- Validation Reports

---

### 🔧 Data Transformation

- Feature Engineering
- Data Preprocessing
- Pipeline Creation
- Preprocessor Serialization

---

### 🤖 Model Training

- Multiple ML Models
- Hyperparameter Optimization
- Performance Comparison
- Best Model Selection

---

### 🚀 Deployment

- FastAPI REST API
- Prediction Endpoint
- Training Endpoint
- HTML Template Rendering

---

# ☁️ MLOps Workflow

✔ Data Versioning

✔ Artifact Management

✔ AWS S3 Synchronization

✔ Docker Containerization

✔ CI/CD Automation

✔ Model Deployment

---

# 🚀 Installation

### Clone Repository

```bash
git clone https://github.com/yourusername/NetworkSecurity.git

cd NetworkSecurity
```

---

### Create Environment

```bash
conda create -n network python=3.13 -y

conda activate network
```

---

### Install Dependencies

```bash
pip install -r requirements.txt
```

---

### Run Application

```bash
python app.py
```

---

# 📈 API Endpoints

## Train Model

```
GET /train
```

Triggers complete ML training pipeline.

---

## Predict

```
POST /predict
```

Accepts CSV file and predicts phishing attacks.

---

# 📊 Future Improvements

- Deep Learning Models
- MLflow Integration
- Kubernetes Deployment
- Real-time Streaming Prediction
- Monitoring Dashboard
- Automated Model Retraining

---

# 💼 Resume Highlights

✔ End-to-End MLOps Project

✔ Production-Level Architecture

✔ Cloud Deployment

✔ REST API Development

✔ Docker & CI/CD

✔ Machine Learning Pipeline

✔ Software Engineering Best Practices

---

# 📬 Connect With Me

**Gohil Jay Kishorbhai**

🎓 B.E. Computer Science & Engineering (Data Science)

📍 Gujarat, India

💼 Open to Data Science • Machine Learning • MLOps • Data Engineering Opportunities

---

# ⭐ If you found this project helpful...

Give this repository a ⭐ on GitHub!

It motivates me to build more real-world AI and MLOps projects.

---

## 📜 License

This project is licensed under the MIT License.