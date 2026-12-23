# Customer Shopping Behavior Analysis

**Nikhil Patil** · Python · pandas · MySQL · Power BI

[Dashboard](customer_behavior_dashboard.pbix) · [Jupyter notebook](Customer_Shopping_Behavior_Analysis_Project.ipynb) · [Dataset](customer_shopping_behavior.csv) · [Run the project](#how-to-run)

| Customers | Revenue (USD) | Average purchase | Subscribers |
|---:|---:|---:|---:|
| **3,900** | **$233,081** | **$59.76** | **27%** |

## What drives revenue?

**Clothing leads on volume.** Customers made 1,737 clothing purchases, generating 44.7% of revenue. Footwear had the highest average purchase, but the gap between the highest and lowest category averages was just $3.09.

| Category | Purchases | Revenue | Average purchase |
|---|---:|---:|---:|
| Clothing | 1,737 | $104,264 | $60.03 |
| Accessories | 1,240 | $74,200 | $59.84 |
| Footwear | 599 | $36,093 | $60.26 |
| Outerwear | 324 | $18,524 | $57.17 |
| **Total** | **3,900** | **$233,081** | **$59.76** |

## Do subscribers spend more?

| Subscription | Customers | Revenue | Average purchase |
|---|---:|---:|---:|
| Yes | 1,053 | $62,645 | $59.49 |
| No | 2,847 | $170,436 | $59.87 |

Subscribers spent **$0.38 less per purchase** on average. Each customer appears once, so the data cannot tell us whether subscribers buy more often over time or spend more across their lifetime.

<details>
<summary><strong>View the MySQL query</strong></summary>

```sql
SELECT
    subscription_status,
    COUNT(DISTINCT customer_id) AS customers,
    ROUND(AVG(purchase_amount), 2) AS average_purchase_usd,
    SUM(purchase_amount) AS revenue_usd
FROM customer_behavior.customer
GROUP BY subscription_status;
```

</details>

## Power BI dashboard

The report pairs purchase counts with revenue by **category** and **age group**. A donut chart shows the share of subscribers. Four filters let you explore subscription status, gender, category and shipping type.

**Try it:** Select Clothing and switch between subscribed and non-subscribed customers. Compare the customer count and average purchase amount to see how each contributes to revenue.

## From CSV to dashboard

| Stage | Work completed |
|---|---|
| Python and pandas | Inspected 3,900 rows and 18 columns. Filled 37 missing ratings with the median rating for each product category. |
| Feature engineering | Grouped ages by quartile, converted purchase intervals to days and removed a duplicate promotion field. |
| MySQL | Loaded the cleaned data through SQLAlchemy and PyMySQL. Used MySQL Workbench to compare spending, ratings and discount usage. |
| Power BI | Built an interactive report with customer counts, purchase amounts and review ratings. |

## How to run

<details>
<summary><strong>Show setup instructions for Python, MySQL and Power BI</strong></summary>

1. Download the CSV, [Jupyter notebook](Customer_Shopping_Behavior_Analysis_Project.ipynb) and Power BI file into the same folder.
2. Start MySQL Server. In MySQL Workbench, run the following statement.

   ```sql
   CREATE DATABASE IF NOT EXISTS customer_behavior;
   ```

3. Open a terminal in the project folder and run the following commands.

   ```bash
   python -m pip install notebook pandas sqlalchemy pymysql cryptography
   jupyter notebook
   ```

4. Open the notebook and replace the Windows-specific CSV path in the first cell with the following line.

   ```python
   df = pd.read_csv("customer_shopping_behavior.csv")
   ```

5. Check the MySQL connection cell. Set the username, host and port to match your server. The notebook defaults to `root` on `localhost:3306`. Run the cells in order and enter your MySQL password when prompted.
6. Verify the import in Workbench. The first load should return 3,900 rows.

   ```sql
   SELECT COUNT(*) FROM customer_behavior.customer;
   ```

7. Install [MySQL Connector/NET](https://dev.mysql.com/downloads/connector/net/) for Power BI Desktop. Open the report, check **File → Options and settings → Data source settings**, and update the connection if your server differs. Choose **Database** authentication, enter your MySQL credentials and select **Refresh**.

**Running the notebook again:** The export uses `if_exists="fail"` to protect the existing table. Skip the final export cell if the table is already loaded and unchanged.

</details>
