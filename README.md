# Student Employability Prediction System 🎓🤖

A comprehensive machine learning solution that predicts student employability based on academic performance, technical skills, internships, and other key factors. This project helps educational institutions and students identify placement potential and areas for improvement.

![Python](https://img.shields.io/badge/Python-3.8%2B-blue)
![Machine Learning](https://img.shields.io/badge/Machine-Learning-orange)
![Scikit-Learn](https://img.shields.io/badge/Scikit--Learn-1.2%2B-green)
![Status](https://img.shields.io/badge/Status-Active-success)

# Project Overview

This project implements multiple machine learning algorithms to predict whether a student will be placed in campus recruitment drives. The system analyzes various student attributes to provide insights into employability factors and helps in early intervention for students needing additional support.

# Features

- Multiple ML Models: Random Forest, Logistic Regression, K-Means Clustering, XGBoost
- Comprehensive Dataset: 300+ synthetic student records with realistic features
- Feature Importance Analysis: Identify key factors affecting employability
- Model Comparison: Evaluate and compare different algorithms
- Easy Deployment: Ready-to-use prediction pipeline
- Visual Analytics: Interactive plots and insights

# Dataset Description

The dataset includes 300 student records with the following features:

| Feature | Description | Type |
|---------|-------------|------|
| `Student_ID` | Unique identifier | Numeric |
| `Academic_Performance_GPA` | Grade Point Average (2.0-4.0) | Numeric |
| `Academic_Performance_TestScore` | Standardized test scores (60-100) | Numeric |
| `Technical_Skills` | Programming languages and tools | Categorical |
| `Soft_Skills_Communication` | Communication rating (1-5) | Numeric |
| `Soft_Skills_Leadership` | Leadership rating (1-5) | Numeric |
| `Internship_Experience` | Number, duration, and companies | Mixed |
| `Projects_Research_Work` | Number of projects completed | Numeric |
| `Extracurricular_Activities` | Participation in activities | Categorical |
| `Certifications` | Professional certifications | Categorical |
| `Department_Specialization` | Academic department | Categorical |
| `Placement_Status` | Target variable (Placed/Not Placed) | Binary |


# Requirements

Python 3.8+
pandas
numpy
scikit-learn
xgboost
matplotlib
seaborn
jupyter

# Implemented Algorithms:

**Random Forest Classifier** - Primary model with 92% accuracy
**Logistic Regression** - Interpretable baseline model
**XGBoost** - Gradient boosting for improved performance
**K-Means Clustering** - Unsupervised student segmentation

# Performance Comparison:

Model	               Accuracy	 Precision  Recall	 F1-Score
Random Forest	       92%	     0.91	      0.93	   0.92
XGBoost	             90%	     0.89	      0.91	   0.90
Logistic Regression	 85%	     0.84	      0.86	   0.85

# Future Enhancements

Real-time prediction API
Interactive dashboard
Integration with college management systems
Natural language processing for resume analysis
Recommendation system for skill improvement
Multi-institutional dataset expansion
