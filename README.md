# Customer Spending & Churn Analysis

End-to-end data analytics project covering data cleaning, 
EDA, inferential statistics, regression, and churn prediction.

## Dataset
- File: `customer.csv`
- Size: 500 customers
- Features: Age, Gender, Income, Region, SpendingScore,
  PurchaseFrequency, ProductCategory, LoyaltyMember,
  TenureMonths, Complaints, PromotionResponse, Churn

## Tech Stack
Python | Pandas | NumPy | Scikit-learn | Statsmodels | 
Seaborn | Matplotlib

## Project Structure
1. **Data Cleaning** — removed duplicates, imputed missing 
   values with mean, verified data types
2. **EDA** — histograms, pie chart, bar chart for key variables
3. **Inferential Statistics** — Chi-Square test (Region vs 
   Product Category)
4. **Regression Model** — OLS linear regression 
   (Income → SpendingScore)
5. **Classification Model** — Logistic regression 
   to predict churn

## Results

### Chi-Square Test
| Metric | Value |
|--------|-------|
| Chi-square statistic | 13.006 |
| Degrees of freedom | 9 |
| P-value | 0.162 |

No significant association between Region and Product Category.

### OLS Regression — Income vs Spending Score
| Metric | Value |
|--------|-------|
| Slope | -0.00000854 |
| P-value | 0.849 |
| R² | 0.000 |

Income does not predict Spending Score.

### Churn Classification
| Metric | Value |
|--------|-------|
| Accuracy | 55.3% |

Model struggles with class imbalance — churners are 
underrepresented in the dataset.

## Key Findings
- Customer base is diverse with no extreme skew in age 
  or spending
- Product preferences are consistent across all regions
- Income is not a driver of spending behavior
- Churn is weakly predicted by tenure, complaints, and 
  promotion response — behavioral data needed

## Limitations & Next Steps
- Apply SMOTE to handle class imbalance
- Add features: satisfaction score, days since last purchase,
  service interaction history
- Try ensemble models (Random Forest, XGBoost)

## Ethical Considerations
- Customer PII should be anonymized before modeling
- Class imbalance can lead to biased predictions
- Model decisions must be explainable and auditable

## Context
Mini Data Analytics Project — Fall 2025
