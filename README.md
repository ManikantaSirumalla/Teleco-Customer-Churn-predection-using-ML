# 🎯 Customer Churn Prediction Project

**Course:** DATA 602 - Advanced Machine Learning  
**Objective:** Predict telecommunications customer churn with ≥85% recall  
**Dataset:** IBM Telco Customer Churn (7,043 customers)

---

## 📋 Table of Contents

- [Project Overview](#project-overview)
- [Business Problem](#business-problem)
- [Dataset](#dataset)
- [Project Phases](#project-phases)
- [Key Features](#key-features)
- [Technologies Used](#technologies-used)
- [Installation](#installation)
- [Usage](#usage)
- [Results](#results)
- [Model Performance](#model-performance)
- [Key Insights](#key-insights)
- [Project Structure](#project-structure)
- [Contributing](#contributing)
- [License](#license)

---

## 🎯 Project Overview

This project focuses on predicting customer churn in the telecommunications industry using advanced machine learning techniques. The goal is to identify customers who are likely to cancel their service subscription, enabling proactive retention strategies.

### Business Problem

Customer churn is a critical issue for telecommunications companies. Losing customers directly impacts revenue and market share. This project aims to:

- **Predict churn** with high recall (≥85%) to catch most at-risk customers
- **Identify key factors** that drive customer churn
- **Provide actionable insights** for customer retention strategies
- **Optimize business resources** by targeting high-risk customers

---

## 📊 Dataset

**Source:** IBM Telco Customer Churn Dataset  
**Size:** 7,043 customers  
**Features:** 21 original features including:
- Demographics (gender, age, partner, dependents)
- Services (phone, multiple lines, internet, online security, etc.)
- Account information (tenure, contract, payment method)
- Charges (monthly charges, total charges)
- Target: Churn (Yes/No)

---

## 🔄 Project Phases

### Phase 1: Data Preprocessing & Feature Engineering
- Load and inspect the dataset
- Handle missing values and data quality issues
- Engineer **12 continuous features** from 3 original features:
  - Tenure-based features (tenure groups, tenure categories)
  - Monthly charges features (charge categories, charge ratios)
  - Total charges features (charge per month, charge ratios)
- Encode categorical variables using one-hot encoding
- Validate data quality and integrity

### Phase 2: Exploratory Data Analysis (EDA)
- Analyze target variable distribution
- Explore feature distributions (continuous and categorical)
- Perform correlation analysis
- Identify key patterns and relationships
- Generate comprehensive visualizations

### Phase 2.5: Multicollinearity Assessment & Mitigation
- Quantify multicollinearity using VIF (Variance Inflation Factor)
- Evaluate mitigation strategies
- Implement regularization approach
- Validate strategy effectiveness

### Phase 3: Model Preparation
- Perform stratified 80/20 train-test split
- Apply StandardScaler for feature scaling
- Prepare datasets for model training
- Validate data integrity

### Phase 4: Baseline Model
- Train Logistic Regression with L2 regularization
- Establish performance baseline
- Analyze train vs test performance
- Identify overfitting issues

### Phase 5: Comprehensive Model Comparison
- Train and compare **10+ machine learning algorithms**:
  - Logistic Regression
  - Random Forest
  - Gradient Boosting
  - XGBoost
  - Support Vector Machine (SVM)
  - K-Nearest Neighbors (KNN)
  - Decision Tree
  - Naive Bayes
  - AdaBoost
  - Neural Network
- Evaluate models using multiple metrics
- Compare performance across algorithms

### Phase 6: Threshold Optimization
- Optimize classification thresholds to achieve **≥85% recall**
- Balance precision and recall
- Analyze ROC curves and precision-recall curves
- Select optimal threshold for business objectives

### Phase 7: Hyperparameter Tuning
- Use GridSearchCV for hyperparameter optimization
- Optimize best-performing models
- Fine-tune model parameters
- Improve model performance

### Phase 8: Model Interpretability
- Analyze feature importance
- Understand model predictions
- Identify key drivers of churn
- Generate SHAP values (if applicable)

### Phase 9: Business Strategy & Conclusions
- Translate model insights into actionable strategies
- Provide recommendations for customer retention
- Calculate business impact
- Summarize key findings

---

## ✨ Key Features

- **Comprehensive Data Preprocessing:** Handles missing values, feature engineering, and encoding
- **Advanced Feature Engineering:** Creates 12 meaningful features from original data
- **Multicollinearity Handling:** Uses regularization to address feature correlation
- **Multiple Model Comparison:** Tests 10+ machine learning algorithms
- **Threshold Optimization:** Achieves ≥85% recall for business requirements
- **Hyperparameter Tuning:** Optimizes models using GridSearchCV
- **Model Interpretability:** Provides insights into feature importance
- **Business-Focused:** Translates technical results into actionable strategies

---

## 🛠️ Technologies Used

- **Python 3.11+**
- **Libraries:**
  - `pandas` - Data manipulation and analysis
  - `numpy` - Numerical computing
  - `matplotlib` - Data visualization
  - `seaborn` - Statistical visualization
  - `scikit-learn` - Machine learning algorithms
  - `statsmodels` - Statistical modeling
  - `xgboost` - Gradient boosting framework

---

## 📦 Installation

### Prerequisites

- Python 3.11 or higher
- pip package manager

### Setup

1. **Clone the repository:**
   ```bash
   git clone https://github.com/ManikantaSirumalla/Teleco-Customer-Churn-predection-using-ML.git
   cd Teleco-Customer-Churn-predection-using-ML
   ```

2. **Install required packages:**
   
   The notebook includes an automatic setup cell that installs all required packages. Alternatively, you can install them manually:
   
   ```bash
   pip install pandas numpy matplotlib seaborn scikit-learn statsmodels xgboost
   ```

3. **Download the dataset:**
   
   The IBM Telco Customer Churn dataset should be placed in the project directory. You can download it from:
   - [Kaggle - Telco Customer Churn](https://www.kaggle.com/datasets/blastchar/telco-customer-churn)
   - [IBM Sample Data Sets](https://community.ibm.com/community/user/businessanalytics/blogs/steven-macko/2019/07/11/telco-customer-churn-1113)

---

## 🚀 Usage

### Running the Notebook

1. **Open the Jupyter Notebook:**
   ```bash
   jupyter notebook final_project_for_cursor.ipynb
   ```
   
   Or use JupyterLab:
   ```bash
   jupyter lab final_project_for_cursor.ipynb
   ```

2. **Run cells sequentially:**
   - Start with the setup cell to install required packages
   - Follow the phases in order (Phase 1 → Phase 9)
   - Each phase is self-contained and can be run independently

3. **Execute all cells:**
   - Use `Cell → Run All` to execute the entire notebook
   - Or run cells individually using `Shift + Enter`

### Project Workflow

```
1. Setup Environment → Install packages
2. Phase 1 → Data Preprocessing & Feature Engineering
3. Phase 2 → Exploratory Data Analysis
4. Phase 2.5 → Multicollinearity Assessment
5. Phase 3 → Model Preparation
6. Phase 4 → Baseline Model
7. Phase 5 → Model Comparison
8. Phase 6 → Threshold Optimization
9. Phase 7 → Hyperparameter Tuning
10. Phase 8 → Model Interpretability
11. Phase 9 → Business Strategy & Conclusions
```

---

## 📈 Results

### Model Performance Highlights

- **Target Recall:** ≥85% (achieved)
- **Multiple models tested:** 10+ algorithms
- **Best performing models:** Optimized through hyperparameter tuning
- **Feature importance:** Key drivers of churn identified

### Key Metrics Evaluated

- **Accuracy:** Overall correctness of predictions
- **Precision:** Proportion of predicted churners who actually churn
- **Recall:** Proportion of actual churners correctly identified (target: ≥85%)
- **F1-Score:** Harmonic mean of precision and recall
- **ROC-AUC:** Area under the receiver operating characteristic curve
- **Precision-Recall AUC:** Area under the precision-recall curve

---

## 💡 Key Insights

### Top Churn Drivers

Based on the analysis, key factors that influence customer churn include:

1. **Contract Type:** Month-to-month contracts have higher churn
2. **Tenure:** Shorter tenure customers are more likely to churn
3. **Payment Method:** Electronic check payments correlate with churn
4. **Monthly Charges:** Higher charges increase churn risk
5. **Service Features:** Missing services (security, backup, etc.) increase churn

### Business Recommendations

1. **Target High-Risk Customers:** Focus retention efforts on customers with:
   - Month-to-month contracts
   - Short tenure (< 12 months)
   - Electronic check payment method
   - High monthly charges

2. **Improve Service Offerings:** 
   - Promote online security and backup services
   - Offer contract incentives
   - Provide payment method alternatives

3. **Proactive Engagement:**
   - Early intervention for at-risk customers
   - Personalized retention offers
   - Regular customer satisfaction surveys

---

## 📁 Project Structure

```
Teleco-Customer-Churn-predection-using-ML/
│
├── final_project_for_cursor.ipynb  # Main project notebook
├── README.md                        # Project documentation
├── LICENSE                          # MIT License
│
├── data/                            # Dataset directory (create if needed)
│   └── telco_customer_churn.csv    # Original dataset
│
└── outputs/                         # Generated outputs (created during execution)
    ├── cleaned_data.csv            # Preprocessed data
    ├── train_data.csv              # Training dataset
    ├── test_data.csv               # Test dataset
    └── visualizations/             # Saved plots and charts
```

---

## 🤝 Contributing

Contributions are welcome! If you'd like to contribute to this project:

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit your changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

---

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

---

## 👤 Author

**Manikanta Sirumalla**

- GitHub: [@ManikantaSirumalla](https://github.com/ManikantaSirumalla)
- Project Link: [https://github.com/ManikantaSirumalla/Teleco-Customer-Churn-predection-using-ML](https://github.com/ManikantaSirumalla/Teleco-Customer-Churn-predection-using-ML)

---

## 🙏 Acknowledgments

- IBM for providing the Telco Customer Churn dataset
- DATA 602 - Advanced Machine Learning course
- Open-source community for excellent machine learning libraries

---

## 📞 Contact

For questions, suggestions, or collaborations, please open an issue on GitHub.

---

**Note:** This project is part of the DATA 602 - Advanced Machine Learning course. The goal is to demonstrate proficiency in machine learning techniques, data preprocessing, model selection, and business application of ML models.
