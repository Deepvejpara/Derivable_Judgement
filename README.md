# 📊 Derivable Judgement – Inferential Statistics Analysis

A data analysis project focused on **Inferential Statistics**, hypothesis testing, and confidence interval calculation using Python.
This project analyzes a healthcare dataset to discover statistical relationships between variables such as **smoking status, diabetes, gender, and hypertension**.

---

## 📁 Project Structure

| File                           | Description                                                                   |
| ------------------------------ | ----------------------------------------------------------------------------- |
| 📓 `Derivable_Judgement.ipynb` | Jupyter Notebook containing theoretical explanations and statistical analysis |
| 📊 `Dataset.csv`               | Healthcare dataset used for statistical testing and analysis                  |
| 📄 `README.md`                 | Project documentation                                                         |

---

## 🎯 Project Objectives

✅ Understand the concept of **Inferential Statistics**
✅ Formulate and test **statistical hypotheses**
✅ Perform **cross-tabulation analysis**
✅ Calculate **confidence intervals**
✅ Apply statistical concepts using **Python**

---

## 🧠 Theoretical Foundation

The project begins with explanations of key statistical concepts:

* 📌 **Inferential Statistics**
* 📌 **Population vs Sample**
* 📌 **Hypothesis Testing**
* 📌 **Confidence Intervals**
* 📌 **Statistical Decision Making**

These concepts provide the foundation for performing data analysis on the dataset.

---

## 📊 Dataset Information

The dataset contains **1000 healthcare records** with attributes such as:

| Column           | Description                  |
| ---------------- | ---------------------------- |
| `record_id`      | Unique patient identifier    |
| `age_group`      | Age category of the patient  |
| `gender`         | Patient gender               |
| `smoking_status` | Whether the patient smokes   |
| `diabetes`       | Diabetes condition indicator |
| `hypertension`   | Hypertension status          |
| `glucose_level`  | Measured blood glucose level |
| `visit_date`     | Date of hospital visit       |

This dataset is used to perform statistical tests and derive conclusions.

---

## 🔬 Statistical Analysis Performed

### 1️⃣ Hypothesis Testing

Two hypotheses were tested using **cross-tabulation**:

* Smoking status vs **Diabetes**
* Gender vs **Hypertension**

Example code:

```python
diabetes_smoking = pd.crosstab(data['smoking_status'], data['diabetes'])
gender_hypertension = pd.crosstab(data['gender'], data['hypertension'])
```

These tables help analyze relationships between categorical variables.

---

### 2️⃣ Confidence Interval Calculation

A function was created to compute the **confidence interval for a dataset**.

```python
def confidance_interval(data, cf=0.95):
    n = len(data)
    mean = np.mean(data)
    std = np.std(data, ddof=1)
```

Confidence intervals estimate the **range in which the true population mean lies**.

---

## 🛠️ Technologies Used

| Tool                | Purpose                        |
| ------------------- | ------------------------------ |
| 🐍 Python           | Data analysis and computation  |
| 📓 Jupyter Notebook | Interactive coding environment |
| 📊 Pandas           | Data manipulation              |
| 🔢 NumPy            | Numerical operations           |
| 📉 Matplotlib       | Data visualization             |
| 🎨 Seaborn          | Statistical plotting           |
| 📈 SciPy            | Statistical functions          |

---

## 🚀 How to Run the Project

1️⃣ Clone the repository

```bash
git clone https://github.com/yourusername/derivable-judgement.git
```

2️⃣ Install required libraries

```bash
pip install numpy pandas matplotlib seaborn scipy
```

3️⃣ Open the notebook

```bash
jupyter notebook Derivable_Judgement.ipynb
```

4️⃣ Run all cells to reproduce the analysis.

---

## 📌 Key Learning Outcomes

✔ Understanding **Inferential Statistics concepts**
✔ Applying **hypothesis testing to real-world data**
✔ Calculating **confidence intervals**
✔ Performing **data analysis using Python**

---

## 👨‍💻 Author

**Deep**

Student exploring **Data Analysis, AI/ML, and Cybersecurity**.

---

⭐ If you found this project useful, consider giving it a **star** on GitHub!
