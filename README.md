# House Price Prediction
## Machine Learning Project using Random Forest Regressor
# Introductiomn

This project focuses on predicting house prices using machine learning techniques. The model is trained on a real-world housing dataset containing 21,613 rows and 24 features, including property size, location attributes, and house condition.

A Random Forest Regressor is used to capture complex relationships between features and deliver accurate predictions.

## Objectives
Perform data cleaning and preprocessing
Conduct Exploratory Data Analysis (EDA)
Apply feature engineering techniques
Build a regression model for price prediction
Evaluate model performance using standard metrics
Validate model using cross-validation
📂 Dataset
Name: KC House Data
Rows: 21,613
Columns: 24
Target Variable: price
⚙️ Technologies Used
Python
Pandas & NumPy (Data Processing)
Matplotlib & Seaborn (Visualization)
Scikit-learn (Machine Learning)
Google Colab
🔍 Project Workflow
1️⃣ Data Loading
Dataset loaded from Google Drive
2️⃣ Data Inspection
Checked structure, data types, and missing values
3️⃣ Data Cleaning
Handled missing values
Removed duplicates
Dropped unnecessary columns
4️⃣ Feature Engineering
Extracted year and month from date
Created house_age feature
Created renovated feature
5️⃣ Exploratory Data Analysis (EDA)
Price distribution (Histogram)
Correlation heatmap
Scatter plot (sqft vs price)
Boxplot (bedrooms vs price)
6️⃣ Model Building
Algorithm: Random Forest Regressor
Data split: 80% training, 20% testing
7️⃣ Model Evaluation
R² Score:0.8574571190608408
Mean Absolute Error (MAE): 72907.15761970854
MSE: 21549164096.002644
RMSE: 146796.33543110892

8️⃣ Cross Validation
5-Fold Cross Validation used for reliability:Cross Validation R2: 0.8755161655591278
📈 Key Insights
Living area (sqft_living) has a strong impact on price
Larger houses generally have higher prices
Random Forest effectively captures non-linear relationships
Feature engineering improved model performance
🚀 How to Run the Project
# 1. Clone the repository
git clone https://github.com/your-username/house-price-prediction.git

# 2. Open in Google Colab or Jupyter Notebook

# 3. Install required libraries
pip install pandas numpy matplotlib seaborn scikit-learn

# 4. Run the notebook step by step
📁 Project Structure
House-Price-Prediction/
│
├── data/
│   └── kc_house_data.csv
│
├── notebook/
│   └── house_price_prediction.ipynb
│
├── README.md
└── requirements.txt
💼 Internship Project

This project was completed as part of an internship, demonstrating practical skills in:

Data preprocessing
Data visualization
Machine learning modeling
Model evaluation techniques
✅ Conclusion

This project successfully builds a machine learning model for predicting house prices using the Random Forest algorithm.

The model achieves strong performance and demonstrates the importance of data preprocessing, feature engineering, and proper evaluation techniques. It can be effectively used for real-world housing price prediction tasks.
 
 Autor:Bushra Shaukat
