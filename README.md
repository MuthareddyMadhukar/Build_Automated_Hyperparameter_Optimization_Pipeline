Automated XGBoost Hyperparameter Optimization Pipeline

A production-grade MLOps pipeline that automates hyperparameter tuning for an XGBoost Regressor on the California Housing dataset using Optuna for efficient search and MLflow for complete experiment tracking.

Project Overview:

This project showcases an end-to-end automated machine learning workflow that eliminates manual tuning. It intelligently searches for optimal model settings while reducing unnecessary computation using early-stopping based pruning strategies.

Key Features:

Intelligent Optimization: Utilizes Optuna’s Tree-structured Parzen Estimator (TPE) to efficiently explore a 7-dimensional hyperparameter search space.

Early Trial Pruning: Applies MedianPruner to stop underperforming trials early, cutting down total training time by approximately 30–50%.

Comprehensive Experiment Tracking: Logs every trial in MLflow, including hyperparameters, 5-fold cross-validation RMSE metrics, and trial outcomes.

Fully Containerized Setup: Docker-based environment ensures consistent and reproducible runs across different systems.

Model Artifact Management: Automatically saves the best-performing trained model as an MLflow artifact for future deployment or evaluation.

Technical Architecture:

Model: XGBoost Regressor
Optimization: Optuna (100 automated trials)
Tracking: MLflow with SQLite backend
Environment: Docker with Python 3.9-slim base image
Validation: 5-Fold Cross-Validation