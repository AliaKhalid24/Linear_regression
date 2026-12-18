# Salary Prediction using Linear Regression

Predicting employee **monthly salary (INR)** from experience, education, certifications, performance rating and city tier, using Linear Regression in Python.

## Dataset

The dataset has 2,000 employee records with these columns:

| Column | Description |
|---|---|
| `emp_id` | Employee ID (dropped, not useful for prediction) |
| `experience_years` | Years of work experience |
| `education_level` | Graduate / Postgraduate / Doctorate |
| `certifications` | Number of certifications |
| `performance_rating` | Rating from 1 to 5 |
| `city_tier` | Tier1 / Tier2 / Tier3 |
| `monthly_salary_inr` | **Target variable** |

## Project Steps

### 1. Data Cleaning
- Removed 22 duplicate rows
- Fixed inconsistent text in `education_level` and `city_tier` (extra spaces, mixed upper/lower case)
- Replaced impossible values (negative or unrealistic experience and certifications) with missing values
- Filled missing values: median for numeric columns, mode for `city_tier`
- Dropped the `emp_id` column
- Final dataset: 1,978 rows with no missing values

### 2. Data Visualization
- Salary distribution (histogram)
- Boxplots to check outliers
- Scatter plots of numeric features vs salary
- Boxplots of education level and city tier vs salary
- Correlation heatmap

### 3. Linear Regression
- One-hot encoded the categorical columns
- 80/20 train-test split
- Trained a `LinearRegression` model with scikit-learn
- Evaluated with MAE, RMSE and R2
- Plotted actual vs predicted values and residuals

## Results

| Metric | Value |
|---|---|
| MAE | about 4,234 INR |
| RMSE | about 6,399 INR |
| R2 score | 0.935 |

The model explains about 93.5% of the variation in salary.

**Key findings:**
- Each extra certification adds about 4,800 INR to monthly salary
- Each extra performance rating point adds about 3,200 INR
- Each extra year of experience adds about 3,000 INR
- Higher education levels and Tier 1 cities are linked with higher salaries

## Tools Used

- Python
- Pandas and NumPy
- Matplotlib and Seaborn
- Scikit-learn
- Google Colab
