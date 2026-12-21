# 🏦 Bank Customer Churn Predictor 

An AWS pipeline that cleans messy bank data, monitors itself, and predicts which customers are likely to leave.

## ⚙️ How it works
1. Two raw CSV files land in S3
2. Lambda checks both files are there, then starts Glue
3. Glue (PySpark) cleans, validates and joins the data, then saves it as Parquet
4. EventBridge and SNS email me if the job succeeds or fails
5. CloudWatch tracks rows read, rejected and written, with an alarm for bad data
6. Athena queries the clean data with SQL
7. Grafana shows pipeline health and customer churn
8. SageMaker trains an XGBoost model on the clean data

## 🛠️ Tech stack
**Languages:** Python, PySpark, SQL
**AWS:** S3, Lambda, Glue, EventBridge, SNS, CloudWatch, Athena, SageMaker
**Other:** Grafana, XGBoost, scikit-learn

## 🔍 Data problems I found
- The credit card column was an exact copy of the active member column, so I dropped it
- 3 customers had a placeholder salary of -999999
- France was written three different ways
- Money was stored as text, and there were duplicate rows

Full list: [data_issues.md](data_issues.txt)

## 📈 Results
If we contact only the riskiest 10% of customers:
- 🎯 **Precision: 82%** of the people we contact were going to leave (random: 20%, so 4x better)
- 📞 **Recall: 40%** of everyone who leaves gets contacted (random: 10%, max possible: ~49%)
- 📊 **PR-AUC: 0.87** (random: 0.20)
  
## 📊 Dashboards

### Pipeline health
![Pipeline health](dashboards/pipeline_health.png)


## ⚠️ Limits
- The data has no dates, so I can't confirm every column was recorded before the customer left
- The pipeline reloads everything each time instead of only new data

## 📁 Data
[Bank Customer Churn, Maven Analytics](https://mavenanalytics.io/data-playground/bank-customer-churn)
