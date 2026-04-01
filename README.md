#  Delivery Time Prediction
### The objective of this project is to build a regression model that predicts the delivery time for orders placed through Porter.The model will use various features such asthe items ordered, the restaurant location, the order protocol, and the availability of delivery partners.

**Data Pipeline**
- Data Loading
- Data Preprocessing and Feature Engineering
- Exploratory Data Analysis
- Model Building
- Model Inference

**The dataset contains information on orders placed through Porter, with the following columns:**
## Data Understanding
The dataset contains information on orders placed through Porter, with the following columns:

| Field                     | Description                                                                                 |
|---------------------------|---------------------------------------------------------------------------------------------|
| market_id                 | Integer ID representing the market where the restaurant is located.                         |
| created_at                | Timestamp when the order was placed.                                                        |
| actual_delivery_time      | Timestamp when the order was delivered.                                                     |
| store_primary_category    | Category of the restaurant (e.g., fast food, dine-in).                                      |
| order_protocol            | Integer representing how the order was placed (e.g., via Porter, call to restaurant, etc.). |
| total_items               | Total number of items in the order.                                                         |
| subtotal                  | Final price of the order.                                                                   |
| num_distinct_items        | Number of distinct items in the order.                                                      |
| min_item_price            | Price of the cheapest item in the order.                                                    |
| max_item_price            | Price of the most expensive item in the order.                                              |
| total_onshift_dashers     | Number of delivery partners on duty when the order was placed.                              |
| total_busy_dashers        | Number of delivery partners already occupied with other orders.                             |
| total_outstanding_orders  | Number of orders pending fulfillment at the time of the order.                              |
| distance                  | Total distance from the restaurant to the customer.                                         |

## Tech Stack

- Python – Core programming and data processing  
- Pandas – Data cleaning, transformation, and feature engineering  
- NumPy – Numerical computations and array operations  
- Seaborn – Data visualization and exploratory data analysis (EDA)  
- Scikit-learn – Machine learning models (Linear Regression) and preprocessing

## 📊 Data Processing Steps

### 1. Data Loading
- Loaded dataset using `pandas.read_csv()`

### 2. Data Preprocessing

#### 2.1 Fixing Data Types
- Converted `created_at` and `actual_delivery_time` to datetime format  
- Converted `store_primary_category` and `order_protocol` to categorical type  

#### 2.2 Feature Engineering
- Created `deliveryTime_InMinutes` (target variable)  
- Extracted:
  - `order_hour` (hour of order)
  - `order_week` (week number)
  - `is_weekend` (1 = weekend, 0 = weekday)

## EDA Feature Distribution
<img width="1477" height="990" alt="image" src="https://github.com/user-attachments/assets/64ecbc53-7047-4117-bb69-3d34d79cbf0a" />

### Here some of the categorical plots 
<img width="1489" height="228" alt="image" src="https://github.com/user-attachments/assets/47aba5d0-d21a-47a7-b4c3-b9697d3d5d2e" />

### Visualise the distribution of the target variable to understand its spread and any skewness
<img width="1189" height="490" alt="image" src="https://github.com/user-attachments/assets/e46742a0-fe45-4413-a64a-6f258a81d50d" />

### Distribution of time_taken for different hours
<img width="889" height="590" alt="image" src="https://github.com/user-attachments/assets/a399b5a3-c47e-4c85-a348-8c53129fe274" />

### Mean delivery time per hour
<img width="989" height="590" alt="image" src="https://github.com/user-attachments/assets/45fa3e3a-7f1c-42b6-8aa5-cdef6fa804ab" />

### Correlation analysis
<img width="686" height="435" alt="image" src="https://github.com/user-attachments/assets/db9351f1-9451-4e54-9aec-0446b4768a56" />

### Handling outliers
<img width="1489" height="1229" alt="image" src="https://github.com/user-attachments/assets/29689b76-a687-42b9-8840-09d2d93be33e" />
**I handle these outliers using capping method so  I avoid the data loss**
### after handlign outliers plot looking like this
<img width="1489" height="1229" alt="image" src="https://github.com/user-attachments/assets/1632077c-d41f-4419-9045-63d55e69eba8" />

## Model Building
### these are the libraries i used
import sklearn
from sklearn.model_selection import train_test_split
from sklearn.preprocessing import MinMaxScaler
import statsmodels.api as sm
from statsmodels.stats.outliers_influence import variance_inflation_factor
from sklearn.model_selection import train_test_split
from sklearn.feature_selection import RFE
from sklearn.linear_model import LinearRegression
from sklearn.metrics import r2_score, mean_absolute_error, mean_squared_error

### Trained a Linear Regression model to predict delivery time based on engineered features
<img width="734" height="584" alt="image" src="https://github.com/user-attachments/assets/d24dfa40-f7e9-405d-a4fe-264de2499fee" />


**but features are correalted to each other so i removed some of the featurs**
<img width="394" height="572" alt="image" src="https://github.com/user-attachments/assets/113343c9-e495-407c-827d-06e98c12de84" />
**after dropping some of the features summary look like this**
<img width="634" height="439" alt="image" src="https://github.com/user-attachments/assets/b61904ee-46ed-42a0-aff1-de2c979565f3" />





