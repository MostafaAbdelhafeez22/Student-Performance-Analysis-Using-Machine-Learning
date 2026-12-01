Student Performance Analysis Using Machine Learning

A Machine Learning project that analyzes student performance using Regression, Classification, and Clustering techniques.

Project Overview

This project explores the factors associated with student academic performance and applies machine learning algorithms to predict exam scores, classify students into Pass and Fail categories, and discover groups of students with similar characteristics.

The project uses the Student Performance Factors dataset from Kaggle.

Project Objectives

Explore and analyze student performance data.

Identify relationships between student characteristics and exam scores.

Predict students' exam scores using Regression.

Classify students into Pass and Fail categories.

Group similar students using Clustering.

Evaluate machine learning models using appropriate metrics.

Visualize and interpret the results.

Dataset

Dataset Name: Student Performance Factors

Source: Kaggle

Download Dataset

Dataset information:

Description

Value

Number of Records

6,607

Number of Columns

20

Numerical Features

7

Categorical Features

13

Target Variable

Exam_Score

Main Features

The dataset includes:

Hours_Studied

Attendance

Parental_Involvement

Access_to_Resources

Extracurricular_Activities

Sleep_Hours

Previous_Scores

Motivation_Level

Internet_Access

Tutoring_Sessions

Family_Income

Teacher_Quality

School_Type

Peer_Influence

Physical_Activity

Learning_Disabilities

Parental_Education_Level

Distance_from_Home

Gender

Exam_Score

Technologies Used

Python

Google Colab

Pandas

NumPy

Matplotlib

Seaborn

Scikit-learn

Project Workflow

1. Data Loading and Exploration

Load the dataset.

Inspect dataset structure and data types.

Examine statistical summaries.

Identify missing values and duplicates.

2. Exploratory Data Analysis (EDA)

Numerical feature distributions.

Exam score distribution.

Correlation heatmap.

Categorical features analysis.

Outlier inspection using boxplots.

3. Data Preprocessing

Remove duplicate records.

Handle missing values using median and mode imputation.

Encode categorical variables using One-Hot Encoding.

Apply feature scaling where required.

Separate features and target variables.

4. Machine Learning Models

A. Regression — Linear Regression

Used to predict students' examination scores.

Evaluation Metrics:

Mean Squared Error (MSE)

Root Mean Squared Error (RMSE)

R-squared (R²)

Results:

Metric

Score

MSE

3.256

RMSE

1.804

R²

0.77

B. Classification — Decision Tree Classifier

Used to classify students into:

Pass: Exam_Score ≥ 60

Fail: Exam_Score < 60

The threshold of 60 is a project-defined classification rule.

Evaluation Metrics:

Accuracy

Precision

Recall

F1-score

Confusion Matrix

Results:

Metric

Score

Accuracy

98.7%

Fail Precision

0.36

Fail Recall

0.29

Fail F1-score

0.32

Pass F1-score

0.99

Note: The dataset has a significant class imbalance, with 6,539 Pass records and 68 Fail records. Therefore, accuracy alone does not fully represent classification performance. The model has limited ability to identify Fail cases.

C. Clustering — K-Means

Used to group students based on similarities in their features.

Configuration:

Number of clusters: K = 3

Cluster selection: Elbow Method

Evaluation: Silhouette Score

Result:

Metric

Score

Silhouette Score

0.055

The low Silhouette Score indicates weak separation between the resulting clusters.

Key Findings

The Linear Regression model achieved an R² score of 0.77.

The regression model produced an RMSE of approximately 1.80 exam-score points.

The classification dataset is highly imbalanced toward the Pass category.

The Decision Tree achieved 98.7% accuracy but showed limited recall for the Fail class.

K-Means identified three exploratory groups, although the clusters were not strongly separated.

Appropriate evaluation metrics are essential for understanding model performance.

Visualizations

The project includes:

Numerical Feature Distributions

Exam Score Distribution

Correlation Heatmap

Categorical Features vs. Exam Score

Numerical Features Boxplots

Actual vs. Predicted Values

Classification Confusion Matrix

Elbow Method

K-Means Cluster Visualization

Average Exam Score per Cluster

Project Structure

Student-Performance-Analysis/
│
├── README.md
├── Student_Performance_Analysis.ipynb
└── dataset/
    └── StudentPerformanceFactors.csv

The actual folder and notebook names may differ depending on the uploaded files.

How to Run the Project

Download or clone this repository.

Open the Jupyter Notebook using Google Colab.

Upload the dataset if it is not already available.

Run the notebook cells in order.

Review the generated visualizations and model evaluation results.

Future Improvements

Improve minority-class detection using class weighting or resampling.

Compare additional classification algorithms.

Apply cross-validation and hyperparameter tuning.

Improve clustering quality by testing alternative algorithms and features.

Use preprocessing pipelines to reduce data leakage.

Team Members

[Student 1 Name]

[Student 2 Name]

Institution

Badr University in Assiut (BUA)
Faculty of Artificial Intelligence & Data Management
Academic Year: 2026

Project Notebook

Open Google Colab Notebook

Acknowledgments

We would like to thank the dataset contributors and the open-source Python community for providing the tools and resources used in this project.
