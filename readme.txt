An Intelligent Python-Based System for Anomaly Detection in Network Traffic
Overview

This project presents the design and implementation of an intelligent Python-based system for anomaly detection in network traffic. The system aims to identify suspicious or malicious activities within network data using machine learning techniques. It focuses on comparing supervised and unsupervised approaches within a unified framework to ensure fair evaluation and improved detection performance. The study uses benchmark datasets such as CICIDS2017 to simulate realistic network conditions and attack scenarios.

Motivation

With the rapid growth of digital communication, cloud computing, and IoT environments, network traffic has become increasingly complex and difficult to secure. Traditional intrusion detection systems (IDS), particularly signature-based methods, are limited in detecting new or evolving threats. This project is motivated by the need for intelligent, adaptive systems capable of identifying both known and unknown anomalies in real time.

Objectives
To develop a Python-based anomaly detection system
To preprocess and analyse network traffic data
To implement supervised and unsupervised machine learning models
To compare model performance using standard evaluation metrics
To evaluate computational efficiency and detection effectiveness
Methodology

The project follows a structured experimental approach. First, the CICIDS2017 dataset is collected and preprocessed to handle missing values and normalize features. Feature selection techniques are applied to reduce dimensionality and improve model performance.

Supervised models (e.g., Random Forest) and unsupervised models (e.g., Isolation Forest, One-Class SVM) are implemented within the same pipeline. The models are trained and tested using consistent conditions to ensure fair comparison.

Performance is evaluated using metrics such as accuracy, precision, recall, F1-score, and false positive rate. Additionally, computational efficiency is assessed through training and execution time.

Technologies Used
Python
Scikit-learn
Pandas and NumPy
Matplotlib and Seaborn
Jupyter Notebook
Dataset

The project uses the CICIDS2017 dataset, a widely recognised benchmark dataset for intrusion detection research. It contains realistic network traffic, including both benign and malicious activities such as DDoS attacks, brute force attacks, and web-based attacks.

Key Features
Unified framework for fair comparison of models
Support for both supervised and unsupervised learning
Realistic dataset for practical evaluation
Comprehensive performance analysis
Scalable and modular Python implementation
Results

The system enables effective detection of anomalies in network traffic and provides comparative insights into the strengths and limitations of different machine learning approaches. Supervised models typically achieve higher accuracy with labeled data, while unsupervised models demonstrate better capability in identifying unknown threats.

Contribution

This project contributes to the field of cybersecurity by addressing the gap of inconsistent evaluation in anomaly detection research. It provides a reproducible and unified framework that improves reliability and supports better decision-making in selecting appropriate detection techniques.

Future Work

Future improvements may include the integration of deep learning models, real-time deployment, and testing on additional datasets to enhance generalisation and scalability.