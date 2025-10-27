
# 🧠 IBM Employee Attrition Prediction – HR Analytics Project 

## 📌 Overview  
This project aims to analyze employee attrition data and build a predictive model that identifies employees who are likely to leave the organization. It combines **exploratory data analysis (EDA)**, **predictive modeling**, and **business intelligence visualization** using **Power BI** and **machine learning models**.

## 🎯 Objectives  
- Understand key factors contributing to employee attrition.  
- Visualize HR metrics and attrition trends interactively.  
- Build a classification model to predict potential employee exits.  
- Provide data-driven recommendations to prevent attrition.

## 🧩 Dataset Description  
The dataset (`data.csv`) contains employee records with various demographic, job, and satisfaction attributes.

| Feature | Description |
|----------|-------------|
| `Age` | Age of the employee |
| `Department` | Department name (Sales, HR, R&D) |
| `MonthlyIncome` | Employee’s monthly salary |
| `JobSatisfaction` | Satisfaction level (1–4 scale) |
| `OverTime` | Whether employee works overtime (Yes/No) |
| `Attrition` | Target variable (Yes = Employee left) |

> The dataset was analyzed and modeled using **Python (Jupyter Notebook)** and visualized through **Power BI**.

## 🧮 Project Workflow

### **1️⃣ Data Understanding & Cleaning**
- Removed missing or inconsistent records.  
- Converted categorical variables (e.g., Gender, Department, OverTime) into numerical form.  
- Standardized feature scales for model compatibility.

### **2️⃣ Exploratory Data Analysis (EDA)**
Visuals created:  
- **Attrition Count (Yes/No):** Displays imbalance between employee exits and retention.  
- **Attrition Rate by Department:** Identifies high-risk departments.  
- **Correlation Matrix:** Shows relationships between numeric variables.  

### **3️⃣ Model Building**
- Implemented **Random Forest Classifier** for prediction.  
- Evaluated performance using **confusion matrix**, **ROC curve**, and **AUC score**.  
- Interpreted model decisions with **SHAP analysis** for explainability.

### **4️⃣ Visualization in Power BI**
Key dashboards include:  
- Attrition summary by demographics and department.  
- Salary vs Attrition trendline.  
- Interactive filters for job role, age group, and income range.

## 📊 Technical Outputs

| Visualization | Insight |
|----------------|----------|
| **Attrition Count** | Shows imbalance; most employees retained. |
| **Attrition by Department** | Sales department has the highest attrition. |
| **Correlation Matrix** | Salary variables are strongly correlated. |
| **Confusion Matrix** | Model predicts "No Attrition" better than "Yes". |
| **ROC Curve** | High AUC (>0.8) shows strong predictive performance. |
| **SHAP Plot** | Reveals how features like Age and DailyRate affect predictions. |

## 🧠 Model Performance Summary

| Metric | Score |
|--------|--------|
| **Accuracy** | 84.5% |
| **Precision** | 81.2% |
| **Recall** | 73.6% |
| **F1-Score** | 77.2% |
| **AUC (ROC)** | 0.86 |

## 💡 Attrition Prevention Recommendations
- Increase **job satisfaction** in high-turnover departments (Sales & HR).  
- Monitor **overtime frequency** and **workload distribution**.  
- Implement **early warning systems** for high-risk employees based on model scores.  
- Improve **salary parity** and **growth opportunities** to retain skilled talent.  
- Conduct regular **employee engagement surveys** for continuous feedback.

## 🧰 Tools & Technologies Used
- **Languages:** Python, DAX, M Language  
- **Libraries:** pandas, matplotlib, seaborn, scikit-learn, shap  
- **Visualization:** Power BI  
- **Modeling:** Random Forest Classifier  
- **IDE:** Jupyter Notebook  

## 📁 Project Structure

```
Employee_Attrition_Prediction/
│
├── data/
│   └── data.csv
│
├── notebooks/
│   └── HR_Attrition.ipynb
│
├── reports/
│   ├── Model_Accuracy_Report.pdf
│   ├── Attrition_Prevention_Suggestions.pdf
│
├── visuals/
│   ├── Attrition Count(yes:no).jpeg
│   ├── Attrition rate by dept.jpeg
│   ├── Correlation Matrix.jpeg
│   ├── Random Forest.jpeg
│   ├── roc curve.jpeg
│   └── shap.jpeg
│
└── README.md
```

## 🚀 How to Run
1. Clone the repository.  
2. Open `HR_Attrition.ipynb` in Jupyter Notebook.  
3. Run all cells to preprocess data and train the model.  
4. Open Power BI and import the CSV file.  
5. Use DAX measures and visuals as shown in the project steps.  

## 👨‍💻 Author
**Khaja Siddique Ahmed**  
Data Analyst | Power BI Developer | ML Enthusiast  
