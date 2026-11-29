# Machine Learning Zoomcamp - Homework
This repository contains my code for assignments and projects for the **Machine Learning ZoomCamp 2026** course by **[DataTalks](https://github.com/DataTalksClub/machine-learning-zoomcamp/tree/main)**
## Structure
This repository is organised by week/module

* **`01-intro/`** - Homework 1: Introduction to Machine Learning
* **`02-regression/`** - Homework 2: Machine Learning for Regression
* **`03-classification/`** - Homework 3: Machine Learning for Classification
* **`04-evaluation/`** - Homework 4: Evaluation Metrics for Classification
* **`05-deployment`** - Homework 5: Deployment of Models
* **`06-trees`** - Homework 6: Decision Trees and Ensemble Learning
* **`08-deep learning`** - Homework 8: Neural Networks and Deep Learning Models

## Module Contents

### Module 1: Introduction to Machine Learning
* **Topics Covered:**
  * Introduction to Numpy
  * Introduction to Pandas
  * Linear Algebra Basics
  * Machine Learning concepts (supervised learning, model selection, crisp-dm etc)

### Module 2: Machine Learning for Regression
* **Topics Covered:**
  * Linear Regression (simple, vector, training)
  * Feature Engineering
  * Regularisation
  * Model Tuning
  * Validation Framework

### Module 3: Machine Learning for Classification
* **Topics Covered:**
  * Logistic Regression (training, intepretation)
  * One-hot encoding
  * Mutual Information and Risk Ratio
  * Correlation

### Module 4: Evaluation Metrics for Classification
* **Topics Covered:**
  * Accuracy, Precision and Recall
  * Confusion Table Analysis
  * ROC Curves and AUC score
  * Cross-Validation

### Module 5: Deployment of Machine Learning Models
* **Topics Covered:**
  * Utilizing Pickle to save and load models
  * Operationalizing Web Services using FastAPI and uvicorn
  * Application Containerization with Docker

### Module 6: Decision Trees and Ensemble Learning
* **Topics Covered:**
  * Decision Tree Learning and Tuning
  * Random Forest Classification and Regression
  * XGBoost Parameter Tuning

### Module 8: Deep Learning for Image Classification
* **Topics Covered:**
  * Introduction to PyTorch
  * Using pre-trained models (MobileNetV2)
  * Understanding Convolutional Neural Networks (CNNs)
  * Hyperparameter Tuning: Learning Rate Optimization
  * Data Augmentation for Better Tuning


## Projects
* **Midterm Project:**
  * Created a prediction model to predict probability of an individual having Diabetes.
  * Extensive EDA to understand data types and evaluate multi-collinearity.
  * Used XGBoost, Random Forest and Logistic Regression to evaluate most suitable model for given dataset.
  * **Training (`train.py`)**: Trains a RandomForest classifier on health data and saves the artifact.
  * **Serving (`predict.py`)**: Exposes a FastAPI prediction endpoint using Pydantic validation.
  * **Containerization (`Dockerfile`)**: Packages the application into a lightweight Docker container for reproducible deployments.
  * Outlined instructions to allow users to replicate model and adjust parameters for their own use. 
 
## Learning Log
This repo serves as a means to track my progress as well as a summary of machine learning projects that I have completed throughout the course
