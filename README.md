## Title:

Diabetes Risk Prediction and Patient Segmentation using Machine Learning

## Executive Summary:

This project develops a data-driven healthcare analytics system to analyze patient medical records and predict diabetes risk. The workflow combines exploratory data analysis, clustering, and supervised machine learning to both understand patient patterns and identify individuals at risk.

First, patient characteristics are analyzed through statistical visualization and clustering to discover natural groupings in the population. Then multiple classification models are trained to predict diabetes outcomes using clinical measurements such as glucose level, BMI, blood pressure, and age. The final model can evaluate new patient data and provide early risk warnings to support preventive medical decisions.

## Business Problem:

Diabetes is a chronic disease where early detection significantly reduces complications and treatment costs. However:
- Many patients remain undiagnosed until symptoms become severe
- Manual screening requires lab testing and doctor time
- Hospitals need scalable screening tools
- Preventive care requires risk prioritisation

Healthcare providers need a predictive system that can:
- Identify high-risk patients early
- Support doctors in screening decisions
- Reduce diagnostic delays
- Improve preventive treatment planning

This project builds a machine learning model to automatically predict diabetes likelihood from patient health indicators.

## Methodology:
### 1) Data Preparation
The dataset contains medical features:
- Pregnancies
- Glucose
- Blood Pressure
- Skin Thickness
- Insulin
- BMI
- Diabetes Pedigree Function
- Age
- Outcome (Target: Diabetes / No Diabetes)

Missing values were checked, and the dataset was inspected before modelling.

### 2) Exploratory Data Analysis (EDA)
Performed statistical visualization to understand relationships between medical variables and diabetes risk:

- Glucose vs Insulin
  The scatter plot between Glucose and Insulin highlights the body’s metabolic response to blood sugar levels.
  - Healthy individuals typically maintain moderate glucose levels with proportionate insulin production
      - Some patients show high glucose with low insulin → possible insulin resistance or impaired insulin secretion
  - Others show high insulin with high glucose → early stage Type-2 diabetes where the body produces insulin but cells cannot utilize it effectively
  Insight:
  Glucose alone does not determine diabetes — the relationship between glucose and insulin response is critical.
  This explains why both variables are strong predictors in the classification model.

- BMI vs Age
The scatter plot between BMI and Age reveals lifestyle and metabolic risk patterns:
  - Younger patients generally cluster at lower BMI values
  - Higher BMI values appear across multiple age groups but increase in frequency with age
  - Older patients with elevated BMI form a high-risk cluster for diabetes
  Insight:
  Diabetes risk is not caused only by age or weight individually — it increases significantly when both factors interact.
  This interaction effect helps the model identify high-risk patients even before symptoms appear.

### 3) Patient Segmentation (Unsupervised Learning)
Used K-Means Clustering:
- Applied the Elbow Method to determine optimal clusters
- Grouped patients based on medical similarity
- Visualized clusters using Glucose and BMI
The K-Means model segmented patients into two natural medical profiles: a metabolically healthy group and a high-risk group characterized by elevated glucose and BMI levels, representing potential pre-diabetic populations.

### 4) Predictive Modelling (Supervised Learning)
**Feature Set:**
All medical indicators

**Target:**
Diabetes Outcome (0 / 1)

**Train-Test Split:**
70% training / 30% testing

**Algorithms Compared:**
- Logistic Regression
- Random Forest
- Multinomial Naive Bayes
- Support Vector Machine
- Decision Tree
- K-Nearest Neighbor
- Gaussian Naive Bayes

**Evaluation Metrics:**
- Accuracy
- Precision
- Recall
- F1 Score

### 5) Prediction System
The trained model predicts diabetes risk for new patients and outputs a medical recommendation:
- Low risk => no immediate concern
- High risk => recommend diagnostic tests (A1C / blood sugar)

## Skills:
- **Machine Learning:** Classification modelling, Model comparison, Performance evaluation, Predictive healthcare analytics
- **Unsupervised Learning:** K-Means clustering, Elbow method, Patient segmentation
- **Exploratory Data Analysis:** Feature relationship interpretation, Correlation analysis
- **Python Libraries:** Scikit-learn, Pandas, NumPy, Seaborn, Matplotlib
- **Healthcare Analytics:** Risk stratification, Preventive screening modelling

## Results
- The system successfully predicts diabetes risk using medical indicators
- Clustering reveals patient groups with different health profiles
- The model can evaluate new patients and provide early warning recommendations

## Business Recommendation
Hospitals and clinics can use this model as a pre-screening decision support tool:
- Prioritise high-risk patients
- Reduce unnecessary lab tests
- Support preventive care programs
- Lower long-term treatment costs

This enables proactive healthcare instead of reactive treatment.
