# Salifort Motors HR Analytics: Employee Attrition & Performance

![PACE Framework](images/pace.png)

## 📌 Project Overview
This project focuses on analyzing employee data for **Salifort Motors** to understand the key factors driving employee attrition. By leveraging data analytics and machine learning, the goal is to predict whether an employee is likely to leave the company. This insight allows the HR department to take proactive measures to improve employee retention and satisfaction.

The project follows the **PACE** (Plan, Analyze, Construct, Execute) framework to ensure a structured and data-driven approach.

## 📂 Project Structure

```
DA-P2-Salifort_Motors_EMP_ATTRITION/
├── data/
│   ├── HR_dataset_RAW.csv       # Original dataset
│   └── HR_dataset_CLEANED.csv   # Processed dataset used for modeling
├── images/                      # Images and plots used in notebooks
├── models/                      # Saved machine learning models (e.g., .pkl files)
├── notebooks/
│   ├── 01_Plan_Phase.ipynb      # Data loading, initial inspection, and cleaning
│   ├── 02_Analyze_Phase.ipynb   # Exploratory Data Analysis (EDA) and visualization
│   └── 03_Construct_Phase.ipynb # Feature engineering, model building, and evaluation
├── README.md                    # Project documentation
├── LICENSE                      # MIT LICENSE
└── requirements.txt             # Python dependencies
```

## 📊 Dataset
The dataset contains information about employees at Salifort Motors. Key features include:
- **satisfaction_level**: Employee satisfaction score.
- **last_evaluation**: Score from the last performance evaluation.
- **number_project**: Number of projects assigned.
- **average_montly_hours**: Average monthly working hours.
- **time_spend_company**: Years spent at the company.
- **Work_accident**: Whether the employee had a work accident.
- **left**: Target variable (1 if left, 0 if stayed).
- **promotion_last_5years**: Whether the employee was promoted in the last 5 years.
- **department**: Functional department.
- **salary**: Salary level (low, medium, high).

## 🛠️ Methodology

### 1. Plan Phase (`01_Plan_Phase.ipynb`)
- **Objective**: Define the problem and scope.
- **Actions**: Load raw data, check for missing values, duplicates, and outliers. Understand the data structure.

### 2. Analyze Phase (`02_Analyze_Phase.ipynb`)
- **Objective**: Discover patterns and relationships.
- **Actions**: Perform Exploratory Data Analysis (EDA) using visualizations (histograms, boxplots, heatmaps) to identify trends related to attrition.

### 3. Construct Phase (`03_Construct_Phase.ipynb`)
- **Objective**: Build predictive models.
- **Actions**:
    - **Feature Engineering**: One-hot encoding for departments, ordinal encoding for salary.
    - **Model Selection**: Logistic Regression, Decision Tree, Random Forest, XGBoost.
    - **Evaluation**: Compare models using metrics like Accuracy, Precision, Recall, F1-Score, and ROC-AUC.
    - **Feature Importance**: Identify which factors contribute most to attrition.

## 🚀 Installation & Usage

1. **Clone the repository**:
   ```bash
   git clone <repository-url>
   cd DA-P2-IBM_EMP_ATTRITION
   ```

2. **Create a virtual environment** (optional but recommended):
   ```bash
   python -m venv venv
   source venv/bin/activate  # On Windows: venv\Scripts\activate
   ```

3. **Install dependencies**:
   ```bash
   pip install -r requirements.txt
   ```

4. **Run the Notebooks**:
   Launch Jupyter Notebook or VS Code to explore the notebooks in the `notebooks/` directory sequentially.

## 🤖 Models & Results
The project evaluates multiple models to find the best predictor for employee attrition.

| Model | Accuracy |
| :--- | :--- |
| Logistic Regression | 0.819484 |
| Decision Tree | 0.980987 |
| Random Forest | 0.971648 |
| XGBoost | 0.978319 |

- **Logistic Regression**: Baseline model for interpretability.
- **Decision Tree**: Captures non-linear relationships.
- **Random Forest**: Ensemble method to reduce overfitting.
- **XGBoost**: Gradient boosting for high performance.

*Key findings regarding feature importance (e.g., satisfaction level, number of projects) are detailed in the Construct Phase notebook.*

## 📦 Dependencies
- Python 3.x
- pandas
- numpy
- matplotlib
- seaborn
- scikit-learn
- xgboost


## 🤝 Contributing
Contributions, issues, and feature requests are welcome! Feel free to check the [issues page](issues).

## 📄 License

This project is licensed under the **MIT License**. See the [LICENSE](LICENSE) file for details.


## 👨‍💻 Developed By

**Rupam Mondal**  

📧 Email: [Mail](rupam.mondal2022@uem.edu.in)  
🔗 [LinkedIn](https://www.linkedin.com/in/rupam-mondal-data-science )
