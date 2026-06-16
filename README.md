# Titanic Dataset Analysis Report

## 1. Project Title

**Titanic Survival Analysis b**

---

## 2. Objective

The objective of this project is to analyze the Titanic dataset and identify the factors that influenced passenger survival. The project focuses on data cleaning, exploratory data analysis (EDA), and visualization to uncover meaningful patterns and insights.

---

## 3. Dataset Description

The Titanic dataset contains information about passengers aboard the RMS Titanic, including:

* Passenger ID
* Survival Status
* Passenger Class (Pclass)
* Name
* Gender (Sex)
* Age
* Number of Siblings/Spouses Aboard (SibSp)
* Number of Parents/Children Aboard (Parch)
* Ticket Number
* Fare
* Cabin
* Port of Embarkation (Embarked)

The target variable is:

**Survived**

* 0 = Did Not Survive
* 1 = Survived

---

## 4. Data Cleaning

Before performing analysis, the dataset contained missing values in several columns.

### Steps Performed

#### 4.1 Handling Missing Values in Age

Missing values in the Age column were replaced with the median age.

```python
data['Age'] = data['Age'].fillna(data['Age'].median())
```

#### 4.2 Handling Missing Values in Embarked

Missing values in the Embarked column were replaced with the most frequent value (mode).

```python
data['Embarked'] = data['Embarked'].fillna(data['Embarked'].mode()[0])
```

#### 4.3 Dropping Cabin Column

The Cabin column contained a large number of missing values and was removed from the dataset.

```python
data.drop('Cabin', axis=1, inplace=True)
```

After cleaning, the dataset was free from significant missing values and ready for analysis.

---

## 5. Exploratory Data Analysis

### Question 1:

### Who survived more: Males or Females?

A bar chart was created to compare survival rates by gender.

#### Findings

* Female passengers had a significantly higher survival rate than male passengers.

#### Conclusion

Female passengers were much more likely to survive than male passengers.

---

### Question 2:

### Did Passenger Class Affect Survival?

A bar chart was used to compare survival rates among passenger classes.

#### Findings

* First-Class passengers had the highest survival rate.
* Second-Class passengers had a moderate survival rate.
* Third-Class passengers had the lowest survival rate.

#### Conclusion

Passenger class had a major impact on survival. Higher-class passengers had better chances of survival.

---

### Question 3:

### What Was the Survival Rate by Age Group?

Passengers were divided into the following age groups:

* Child (0–12)
* Teen (13–18)
* Young Adult (19–35)
* Adult (36–60)
* Senior (60+)

#### Findings

* Children had the highest survival rate.
* Adults and young adults showed moderate survival rates.
* Senior passengers had the lowest survival rate.

#### Conclusion

Age influenced survival outcomes, with younger passengers generally having better survival chances.

---

## 6. Data Visualizations

### 6.1 Survival Rate by Gender

Visualization:

* Bar Chart

Insight:

* Females survived at a much higher rate than males.

---

### 6.2 Survival Rate by Passenger Class

Visualization:

* Bar Chart

Insight:

* Survival probability decreased from First Class to Third Class.

---

### 6.3 Passenger Age Distribution

Visualization:

* Histogram

Insight:

* Most passengers were between 20 and 40 years old.
* The passenger population was primarily composed of adults.

---

### 6.4 Survival Rate by Age Group

Visualization:

* Bar Chart

Insight:

* Children showed the highest survival rate.
* Seniors showed the lowest survival rate.

---

### 6.5 Survival by Class and Gender

Visualization:

* Grouped Bar Chart

Insight:

* Female passengers had higher survival rates across all classes.
* First-Class females had the highest survival rate.
* Third-Class males had the lowest survival rate.
* Both gender and passenger class significantly affected survival.

---

## 7. Key Findings

1. Female passengers were more likely to survive than male passengers.
2. First-Class passengers had the highest survival rates.
3. Third-Class passengers had the lowest survival rates.
4. Children showed better survival chances than older passengers.
5. Most passengers were adults between 20 and 40 years old.
6. Gender and passenger class were the strongest factors influencing survival.

---

## 8. Conclusion

This project successfully analyzed the Titanic dataset using Python and data visualization techniques. The analysis revealed that survival was strongly influenced by gender, passenger class, and age. Female passengers, children, and First-Class travelers had significantly higher survival rates compared to male passengers, seniors, and Third-Class travelers.

The project demonstrates how data cleaning, exploratory data analysis, and visualization can be used to extract meaningful insights from real-world datasets and support data-driven decision making.

---

## 9. Tools and Libraries Used

* Python
* Pandas
* NumPy
* Matplotlib
* Seaborn
* Jupyter Notebook

---

## 10. Outcome

The project provided valuable insights into passenger survival patterns on the Titanic and strengthened practical skills in:

* Data Cleaning
* Exploratory Data Analysis (EDA)
* Data Visualization
* Statistical Interpretation
* Business Insight Generation
