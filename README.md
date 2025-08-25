# Bank Customer Turnover Prediction

A machine learning project to predict bank customer churn using classification algorithms. This project analyzes customer behavior patterns and predicts whether a customer is likely to leave the bank based on various demographic and account-related features.

## 📊 Project Overview

Customer churn prediction is crucial for banks to:
- Identify at-risk customers before they leave
- Implement targeted retention strategies
- Reduce customer acquisition costs
- Improve customer lifetime value

This project uses machine learning techniques to analyze customer data and predict churn probability.

## 📁 Project Structure

```
Bank-Turnover-Prediction/
├── README.md                    # Project documentation
├── notebook1821fe5392.ipynb    # Main analysis notebook
└── Churn_Modelling.csv         # Customer dataset
```

## 📈 Dataset Description

The dataset contains **10,000 customer records** with the following features:

### Customer Demographics
- **CustomerId**: Unique customer identifier
- **Surname**: Customer's last name
- **Geography**: Customer's country (France, Spain, Germany)
- **Gender**: Customer's gender (Male/Female)
- **Age**: Customer's age

### Account Information
- **CreditScore**: Customer's credit score
- **Tenure**: Number of years with the bank
- **Balance**: Current account balance
- **NumOfProducts**: Number of bank products used
- **HasCrCard**: Whether customer has a credit card (1/0)
- **IsActiveMember**: Whether customer is active (1/0)
- **EstimatedSalary**: Customer's estimated salary

### Target Variable
- **Exited**: Whether customer left the bank (1 = Yes, 0 = No)

## 🔬 Analysis Workflow

The notebook follows a comprehensive data science workflow:

1. **Data Import and Exploration**
   - Loading and initial examination of the dataset
   - Basic statistical analysis

2. **Data Preprocessing Part 1**
   - Removing unnecessary identifier columns
   - Initial data cleaning

3. **Exploratory Data Analysis**
   - Visualization of categorical and numerical variables
   - Pattern identification and insights

4. **Data Preprocessing Part 2**
   - Label encoding for categorical variables
   - Correlation analysis with heatmaps

5. **Machine Learning Models**
   - Data preparation and train/test split
   - Outlier removal using Z-Score
   - Model implementation:
     - Decision Tree Classifier
     - Random Forest Classifier

## 🛠️ Requirements

To run this project, you'll need the following Python packages:

```python
pandas              # Data manipulation and analysis
numpy               # Numerical computing
matplotlib          # Data visualization
seaborn             # Statistical data visualization
scikit-learn        # Machine learning algorithms
shap                # Model explainability
warnings            # Warning control
```

## 🚀 Getting Started

1. **Clone the repository**
   ```bash
   git clone https://github.com/Modou-Lamin-Jagne/Bank-Turnover-Prediction.git
   cd Bank-Turnover-Prediction
   ```

2. **Install dependencies**
   ```bash
   pip install pandas numpy matplotlib seaborn scikit-learn shap
   ```

3. **Run the analysis**
   - Open `notebook1821fe5392.ipynb` in Jupyter Notebook or JupyterLab
   - Execute cells sequentially to reproduce the analysis

## 📊 Key Features

- **Data Visualization**: Comprehensive EDA with charts and plots
- **Feature Engineering**: Categorical encoding and correlation analysis
- **Outlier Detection**: Z-score based outlier removal
- **Model Comparison**: Multiple algorithms for performance comparison
- **Model Interpretability**: SHAP integration for feature importance

## 🎯 Model Performance

The project implements and compares:
- **Decision Tree**: Interpretable model with feature importance
- **Random Forest**: Ensemble method for improved accuracy

## 📞 Contact

**Project Author**: Modou-Lamin-Jagne  
**GitHub**: [@Modou-Lamin-Jagne](https://github.com/Modou-Lamin-Jagne)

## 📄 License

This project is open source and available under the MIT License.

---

*This project demonstrates practical application of machine learning for business intelligence in the banking sector.*