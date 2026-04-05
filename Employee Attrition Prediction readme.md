 Employee Attrition Prediction using Machine Learning

Problem Statement

Employee attrition is a major concern for organizations as it leads to increased hiring costs and loss of productivity.
In this project, I aimed to build a machine learning model that can predict whether an employee is likely to leave the company based on various factors.



 Dataset

Instead of using an existing dataset, I created a synthetic dataset to simulate real-world employee behavior.

The dataset includes features such as:

* Age
* Monthly Income
* Overtime
* Job Satisfaction
* Work-Life Balance
* Years at Company
* Performance Rating

Attrition was generated using rule-based logic. For example, employees with overtime and lower income were given a higher probability of leaving.



 Data Cleaning & Preprocessing

Basic data cleaning steps were performed before analysis:

* Checked for missing values
* Checked for duplicate records
* Cleaned column names to remove any extra spaces

Since the dataset was synthetically generated, it was already clean and did not require heavy preprocessing.

Additional preprocessing steps included:

* Encoding categorical variables
* Feature scaling using StandardScaler
* Splitting the dataset into training and testing sets


 Exploratory Data Analysis (EDA)

EDA was performed using visualizations to understand patterns in the dataset.

Some key observations:

* Employees working overtime are more likely to leave
* Lower income is associated with higher attrition
* Poor work-life balance increases the chance of leaving
* Job satisfaction plays an important role in retention



 Models Used

 1. Logistic Regression

* Accuracy: **80.5%**
* Provided good interpretability
* Helped identify key factors affecting attrition

 2. K-Nearest Neighbors (KNN)

* Hyperparameter tuning performed to find optimal K
* Best performance at **K = 7**
* Accuracy: **~82%**



Model Comparison

| Model               | Accuracy |
| ------------------- | -------- |
| Logistic Regression | 80.5%    |
| KNN (K=7)           | ~82%     |

KNN slightly outperformed logistic regression, suggesting that the dataset contains some non-linear patterns.
However, logistic regression remains valuable due to its interpretability.



 Key Insights

* Overtime is the strongest factor driving employee attrition
* Higher income reduces the likelihood of employees leaving
* Job satisfaction and work-life balance significantly impact retention
* Employees staying longer in the same role show a slightly higher tendency to leave
* Features like age and job role have minimal impact



 Tech Stack

* Python
* Pandas
* NumPy
* Seaborn & Matplotlib
* Scikit-learn

 Conclusion

This project helped me understand the complete machine learning workflow — from data creation and preprocessing to model building, evaluation, and comparison.

It also highlighted the importance of not just building models, but interpreting results and extracting meaningful insights that can be useful in real-world decision-making.


