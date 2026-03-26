🍽️ DineSafe Risk Prediction Model
A Machine Learning Approach to Food Safety Inspections

📌 Overview
This project develops a multiclass classification model to predict the severity of food safety violations in restaurant inspections using Toronto’s DineSafe dataset.
Public health inspections generate large volumes of data, making it difficult to manually identify high-risk establishments. This project leverages machine learning to proactively detect restaurants likely to have severe violations and support better decision-making.

🎯 Objective
The goal of this project is to:
Predict violation severity levels:
0 → Minor
1 → Significant
2 → Crucial

Analyze historical inspection and violation patterns
Engineer meaningful features from inspection data
Compare multiple machine learning models
Improve detection of high-risk (crucial) violations

👉 Instead of using inspection outcomes (which are highly imbalanced), the project focuses on severity, which is more informative

📊 Dataset
Source: Toronto DineSafe Inspection Data
Each row represents a single inspection

Key features include:
Establishment details (type, location)
Inspection date & outcome
Violation descriptions
Historical compliance patterns

⚙️ Data Preprocessing
Key preprocessing steps:
✅ Text normalization (case standardization, removing inconsistencies)
✅ Handling missing values:
Replaced with meaningful labels (e.g., No Infraction)
✅ Type conversions (categorical, numeric, datetime, geospatial)
✅ Duplicate removal and consistency checks
✅ Feature engineering

Special handling:
Selected the most severe violation per inspection
Removed inconsistent records to maintain data integrity

🧠 Models Used
The project compares multiple machine learning models:
Multinomial Logistic Regression
Support Vector Machines (SVM)
Hierarchical Models
XGBoost Classifier
A strong focus was placed on:
Handling class imbalance
Improving recall for critical violations

📈 Evaluation Metrics
Models were evaluated using:
Precision
Recall (especially for high-risk class)
F1-score (macro & weighted)
Confusion Matrix
Feature Importance

🔍 Key Insights
Inspection outcomes (Pass/Fail) are not reliable indicators of risk
Severity provides a more accurate target variable
Restaurants show higher frequency of significant and crucial violations
Geographic and historical patterns help improve prediction accuracy

🚀 Results
XGBoost and hybrid models performed best in capturing high-risk cases
Feature engineering significantly improved model performance
The model demonstrates strong potential for:
Early risk detection
Supporting public health inspections

🛠️ Tech Stack
Python
Pandas, NumPy
Scikit-learn
XGBoost
Matplotlib / Seaborn
