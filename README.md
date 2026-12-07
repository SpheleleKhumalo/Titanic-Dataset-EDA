🚢 Titanic Dataset - Exploratory Data Analysis (EDA)
📌 Project Overview

This project explores the famous Titanic dataset to identify the factors that influenced passenger survival during the Titanic disaster.

Using Python for data cleaning, visualization, and exploratory data analysis, the project investigates how demographic and socioeconomic characteristics such as gender, age, and passenger class impacted survival outcomes.

The analysis demonstrates data cleaning, feature engineering, data visualization, and insight generation techniques commonly used in real-world data analyst workflows.

🎯 Objectives

The main goals of this project were to:

Understand the structure and quality of the dataset
Perform data cleaning and preprocessing
Explore passenger demographics
Analyze survival patterns
Identify key factors influencing survival
Create informative visualizations to support findings
🛠️ Technologies Used
Python
Pandas
NumPy
Matplotlib
Seaborn
Plotly
Jupyter Notebook
📂 Dataset

The dataset contains information about Titanic passengers, including:

Passenger Class (Pclass)
Gender (Sex)
Age
Fare
Embarkation Port
Family Relationships
Survival Status

Target Variable:

Survived
0 = Did Not Survive
1 = Survived
🔍 Data Cleaning

The following preprocessing steps were performed:

Checked for missing values
Handled missing age values
Removed duplicates
Verified data types
Created age groups for age-based analysis
Prepared data for visualization
📊 Exploratory Data Analysis
Survival Distribution

Analyzed the overall proportion of survivors and non-survivors.

Finding:

More passengers died than survived.
Survival Rate by Gender

https://img.shields.io/badge/Insight-Gender-blue

Key Findings:

Female passengers had a survival rate of approximately 74%.
Male passengers had a survival rate of approximately 19%.
Females were nearly four times more likely to survive than males.
Gender was one of the strongest predictors of survival.
Survival Rate by Age Group

Age categories:

Child
Teenager
Young Adult
Adult
Senior

Key Findings:


| Age Group | Survival Rate |
|-----------|--------------|
| Child | 58.0% |
| Teenager | 42.9% |
| Young Adult | 35.3% |
| Adult | 40.0% |
| Senior | 22.7% |

Insights:

Children had the highest survival rate.
Seniors had the lowest survival rate.
Age influenced survival, but less strongly than gender and passenger class.
Survival Rate by Passenger Class

Key Findings:

|Passenger Class|Survival Rate|
|-----------|---------|
|1st Class	|63.0%|
|2nd Class	|47.3%|
|3rd Class	|24.2%|

Insights:

First-class passengers had the highest survival rates.
Survival rates consistently decreased from 1st to 3rd class.
Passenger class was one of the strongest predictors of survival.
Survival by Gender and Passenger Class

A heatmap was used to explore the interaction between gender and passenger class.

Key Findings:

1st-class females had the highest survival rates.
3rd-class males had the lowest survival rates.
Both gender and passenger class significantly affected survival outcomes.
📈 Key Insights

✅ Female passengers were far more likely to survive than males.

✅ Children had the highest survival rate among age groups.

✅ First-class passengers had a much higher chance of survival compared to passengers in lower classes.

✅ Gender and passenger class were the strongest predictors of survival.

✅ Survival outcomes were heavily influenced by social and economic factors.

💡 Conclusion

The analysis reveals that survival during the Titanic disaster was not random. Gender and passenger class had the greatest influence on survival outcomes, while age played a secondary role. Female passengers, children, and first-class travelers were significantly more likely to survive than male passengers, seniors, and third-class travelers.

This project demonstrates practical skills in:

Data Cleaning
Exploratory Data Analysis (EDA)
Statistical Insight Generation
Data Visualization
Storytelling with Data
