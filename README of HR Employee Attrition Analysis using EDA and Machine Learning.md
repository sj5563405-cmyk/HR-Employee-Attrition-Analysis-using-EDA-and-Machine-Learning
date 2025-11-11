# HR Employee Attrition Analysis

This project performs exploratory data analysis (EDA) and preprocessing on an HR dataset to understand employee behavior, satisfaction, promotions, and attrition trends. The analysis helps identify factors influencing employees' decisions to stay or leave the company.

## 📊 Project Overview
- Load and clean HR dataset (`HR_file.csv`)
- Handle duplicates and missing values
- Explore numerical and categorical columns
- Visualize relationships using Matplotlib and Seaborn
- Encode categorical data using LabelEncoder
- Prepare data for further machine learning modeling

## 📁 Dataset
The dataset used is named **`HR_file.csv`**, which contains features such as:
- `Satisfaction Level`
- `Last Evaluation`
- `Number of Projects`
- `Monthly Hours`
- `Total Time at the Company`
- `Promoted in Last 5 yrs`
- `Departments`
- `Salary`
- `Quit the Company` (target variable)

> Note: Make sure to place the dataset in the same folder as the notebook or update the path in the `pd.read_csv()` function.

## ⚙️ Requirements
Install the required Python libraries before running the notebook:

```bash
pip install -r requirements.txt
```

## 🚀 How to Run
1. Clone or download this repository.
2. Place the `HR_file.csv` in the root directory.
3. Open the notebook:
   ```bash
   jupyter notebook "Untitled (1).ipynb"
   ```
4. Run all cells to see the analysis and visualizations.

## 📈 Visualizations
The notebook generates:
- Count plots for categorical variables  
- Histograms and distribution plots for satisfaction levels  
- Cross-tabulations and group-level summaries  

## 🧠 Next Steps
- Implement logistic regression or decision tree models for prediction.
- Tune hyperparameters for better accuracy.
- Create dashboards for insights.

---

### 👨‍💻 Author
**Harshal Jadhav**  
3rd-year BCom student exploring Data Analytics and Machine Learning.
