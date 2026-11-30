# NIDS: Real-Time Network Intrusion Detection Using Live Network Traffic

A Machine Learning-Based Network Intrusion Detection System for real-time traffic analysis, attack classification, and concept drift monitoring.

## 📌 Overview

NIDS is a research project focused on detecting malicious network activity using machine learning and live network traffic analysis.

Unlike traditional approaches that primarily evaluate models on previously captured datasets, this project explores real-time intrusion detection by capturing live network packets, constructing bidirectional network flows, extracting CICFlowMeter-style features, and classifying network activity using machine learning.

The system also incorporates label-free concept drift monitoring using the Population Stability Index (PSI) and the Kolmogorov–Smirnov (KS) test to identify changes in network traffic distributions.

## 🎯 Research Objectives

- Develop a real-time network intrusion detection pipeline.
- Extract 77 CICFlowMeter-style network flow features.
- Compare five machine learning classification algorithms.
- Detect malicious network traffic using Random Forest.
- Monitor changing network traffic patterns without ground-truth labels.
- Explore gated model retraining through a champion–challenger approach.

## ⚙️ Technologies Used

| Category | Technologies |
|---|---|
| Programming Language | Python |
| Data Processing | Pandas, NumPy |
| Machine Learning | Scikit-learn, XGBoost |
| Network Packet Capture | Scapy |
| Statistical Analysis | SciPy |
| Visualization & Dashboard | Streamlit |
| Model Serialization | Joblib |
| Dataset | CICIDS2017 |

## 🧠 Machine Learning Algorithms

Five classification algorithms were evaluated:

1. Logistic Regression
2. Gaussian Naive Bayes
3. Decision Tree
4. Random Forest
5. XGBoost

Random Forest was selected as the deployed live detector, considering its classification performance and integration into the real-time pipeline.

## 🏗️ System Architecture

The proposed system consists of four major phases:

1. **Offline Training:** CICIDS2017 dataset preprocessing, feature preparation, and model training.
2. **Live Detection:** Network packet capture using Scapy, bidirectional flow construction, feature extraction, and real-time classification.
3. **Drift Monitoring:** Monitoring network traffic distributions using PSI and KS statistical tests.
4. **Model Retraining:** A champion–challenger framework designed to evaluate and promote improved models.

## 📊 Experimental Results

The classifiers were evaluated using a stratified 80:20 train-test split on CICIDS2017.

| Model | Accuracy | Precision | Recall | F1-Score |
|---|---:|---:|---:|---:|
| Logistic Regression | 95.47% | 86.34% | 90.71% | 88.47% |
| Gaussian Naive Bayes | 73.02% | 41.22% | 96.03% | 57.68% |
| Decision Tree | 99.78% | 99.31% | 99.52% | 99.41% |
| Random Forest | 99.88% | 99.68% | 99.73% | 99.70% |
| XGBoost | 99.90% | 99.72% | 99.79% | 99.75% |

### Drift Monitoring Results

- False significant drift alarms on stable traffic: 0.4%.
- Detection rate for a 0.5 standard-deviation shift: 79.6%.
- PSI and KS combined for label-free drift monitoring.
- Computational cost: approximately 0.42 ms per variable per drift check.

*Results are based on the experiments documented in the research paper.*

## 🔍 Key Contributions

- Real-time packet-to-flow processing.
- Classification of live network traffic before connection termination.
- Comparative evaluation of five machine learning algorithms.
- Label-free statistical concept drift monitoring.
- Analysis of PSI small-sample bias.
- A proposed champion–challenger model promotion framework.
- Evaluation of false-positive rates and per-flow inference latency.

## ⚠️ Limitations and Future Work

The research identifies several areas for further improvement:

- Implementing complete flow expiration and lifecycle management.
- Computing the six currently unsupported bulk-transfer attributes.
- Validating drift detection on genuinely evolving network traffic.
- Completing challenger-training and model-promotion modules.
- Extending binary classification to multi-class attack detection.
- Evaluating the system on unseen network environments.

The retraining and promotion components have their orchestration, logging and dashboard integration in place, while the challenger-training and promotion modules remain under development.

## 📄 Research Paper

The complete research paper is available in this repository:

**NIDS: Real-Time Network Intrusion Detection Using Live Network Traffic**

See the PDF file in the repository for the complete methodology, experimental setup, results, comparative analysis, references, and conclusions.

## 👨‍💻 Authors

- Aditya Gupta
- Akhil Singh
- Anuj Gupta

**Project Supervisor:** Dr. Sunesh Malik

**Institution:** Department of Information Technology, Maharaja Surajmal Institute of Technology (MSIT), New Delhi, India.

## 🎓 Project Information

B.Tech Minor Project  
Department of Information Technology  
Maharaja Surajmal Institute of Technology, New Delhi

## 📚 Dataset & References

- CICIDS2017 — Canadian Institute for Cybersecurity.
- Research references and citations are provided in the full research paper.

---

**Note:** This repository documents the research paper and its proposed system. It should not be interpreted as a claim that every planned system component is fully implemented.

If you use or reference this research, please cite the original paper and its authors.
