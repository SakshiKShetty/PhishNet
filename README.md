# PhishNet – Intent Aware Intelligent Phishing Email Detection and Prevention System

## Overview

PhishNet is an intelligent phishing email detection and prevention system that combines Machine Learning, Deep Learning, and Natural Language Processing (NLP) to identify phishing emails and assist users in making informed security decisions.

The system follows a multi-layer architecture that analyzes incoming emails, detects phishing attempts, identifies attacker intent, generates a dynamic risk score, provides explainable predictions, detects phishing campaigns, and recommends appropriate actions based on the detected threat.

The Adaptive Learning module is currently under development to enable continuous learning from newly identified phishing emails.

---

## Features

- Gmail API integration for real-time email retrieval
- Email preprocessing and feature extraction
- Random Forest-based phishing email classification
- BERT-based intent analysis
- Dynamic risk score generation
- Explainable AI for transparent predictions
- Campaign detection to identify similar phishing attacks
- Automated decision engine (Allow / Warn / Block)
- Adaptive Learning module (Under Development)

---

## System Architecture

```
Incoming Email
        │
        ▼
Gmail API Integration
        │
        ▼
Email Preprocessing
        │
        ▼
Feature Extraction
        │
        ▼
Random Forest Classification
        │
        ▼
BERT Intent Analysis
        │
        ▼
Risk Score Generation
        │
        ▼
Explainable AI
        │
        ▼
Campaign Detection
        │
        ▼
Decision Engine
(Allow / Warn / Block)
        │
        ▼
Adaptive Learning
(Currently Under Development)
```

---

## Pipeline

### Gmail API Integration

Retrieves incoming emails securely using the Gmail API.

### Email Preprocessing

Extracts and cleans email content including subject, body, sender information, URLs, and metadata.

### Random Forest Classification

Performs binary classification to determine whether an email is phishing or legitimate.

### BERT Intent Analysis

Analyzes the semantic meaning of the email to identify the attacker's intent.

### Risk Score Generation

Generates a dynamic phishing risk score based on outputs from the detection pipeline.

### Explainable AI

Provides explanations for predictions by highlighting the important factors that influenced the model's decision.

### Campaign Detection

Identifies phishing campaigns by grouping emails with similar characteristics and attack patterns.

### Decision Engine

Based on the generated risk score, the system recommends one of the following actions:

- Allow
- Warn
- Block

### Adaptive Learning

The Adaptive Learning module is currently under development and is intended to continuously improve the model by learning from newly identified phishing emails.

---

## Technologies Used

- Python
- Google Colab
- Scikit-learn
- Transformers (BERT)
- Pandas
- NumPy
- Gmail API
- Jupyter Notebook

---

## Repository Structure

```
PhishNet/
│
├── PHISHNET_training.ipynb
├── PHISHNET_demo.ipynb
├── README.md
└── requirements.txt
```

---

## How to Run

1. Clone this repository.
2. Install the required dependencies.
3. Configure your Gmail API credentials.
4. Open the notebooks using Google Colab or Jupyter Notebook.
5. Run the training notebook to train the models.
6. Run the demo notebook to test phishing email detection on incoming emails.

---

## Current Status

The project includes Gmail integration, phishing email classification, intent analysis, explainable AI, campaign detection, dynamic risk scoring, and an automated decision engine.

The Adaptive Learning module is currently being implemented to improve the system's ability to detect evolving phishing attacks.

---

## Authors

- Nidhi B Shetty
- Prajna Prabhu
- Sakshi Shetty
- Shreya D Suvarna

Department of Computer Science and Engineering  
St. Joseph Engineering College, Mangaluru
