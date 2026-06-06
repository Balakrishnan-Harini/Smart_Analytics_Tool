# Smart Analytics Tool – Titanic Dataset

## Project Overview

This project is a **Smart Analytics Tool** created using **Python and Jupyter Notebook**. The Titanic dataset was analyzed to understand passenger survival, age distribution, passenger class, and overall passenger demographics through data cleaning, KPIs, and visualizations.

---

## Objectives

* Load and explore the Titanic dataset
* Clean missing values
* Perform data analysis
* Generate Key Performance Indicators (KPIs)
* Create visualizations
* Understand passenger survival patterns

---

## Dataset Used

**Titanic Dataset**

Dataset Link:
https://raw.githubusercontent.com/mwaskom/seaborn-data/master/titanic.csv

---

## Technologies Used

* Python
* Jupyter Notebook
* Pandas
* Matplotlib
* Seaborn

---

## Data Cleaning

The following preprocessing steps were performed:

* Missing values in the **age** column were filled using median values.
* Missing values in **embarked** were filled using mode.
* The **deck** column was removed because it contained many missing values.

---

## Key Performance Indicators (KPIs)

The following KPIs were calculated:

* Total number of passengers
* Total survived passengers
* Average passenger age
* Average passenger fare

---

## Visualizations Used

### 1. Survival Count using Count Plot

This visualization shows the number of passengers who survived and did not survive.

```python
sns.countplot(x="survived", data=df)
plt.title("Survival Count")
plt.show()
```

---

### 2. Age Distribution using Histogram

This histogram shows how passenger ages are distributed.

```python
plt.hist(df["age"], bins=20)
plt.title("Age Distribution")
plt.xlabel("Age")
plt.ylabel("Number of Passengers")
plt.show()
```

---

### 3. Survival Percentage using Pie Chart

This pie chart represents the percentage of survived and non-survived passengers.

```python
survival_count = df["survived"].value_counts()

plt.pie(
    survival_count,
    labels=["Not Survived", "Survived"],
    autopct="%1.1f%%"
)

plt.title("Survival Percentage")
plt.show()
```

---

### 4. Passenger Class using Count Plot

This visualization shows the number of passengers in each class.

```python
sns.countplot(x="pclass", data=df)
plt.title("Passenger Class")
plt.show()
```

---

### 5. Survival Count using Bar Chart

This bar chart compares survived and non-survived passengers.

```python
survival_count = df["survived"].value_counts()

plt.bar(["Not Survived", "Survived"], survival_count)

plt.title("Survival Count")
plt.xlabel("Status")
plt.ylabel("Number of Passengers")
plt.show()
```

---

## How to Run the Project

### Step 1: Install Required Libraries

```bash
pip install pandas matplotlib seaborn notebook
```

### Step 2: Open Jupyter Notebook

```bash
jupyter notebook
```

### Step 3: Open the Notebook File

Open:

`smart_analytics_tool.ipynb`

### Step 4: Run All Cells

Click:

**Run → Run All Cells**

---

## Conclusion

This project successfully analyzed the Titanic dataset using Python and Jupyter Notebook. Different visualizations helped in understanding survival patterns, age distribution, passenger class distribution, and overall passenger demographics.
