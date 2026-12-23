Customer Shopping Behavior Analysis
Python · pandas · MySQL · MySQL Workbench · Power BI
Overview
Which products drive revenue, and do subscribers spend more per purchase? This project uses Python to prepare retail purchase data, MySQL to compare customer groups, and Power BI to explore spending patterns.

Clothing generated 44.7% of recorded revenue. Purchase volume explains much of that lead. Clothing accounted for 1,737 purchases, while Footwear had the highest average purchase amount at $60.26.
Dataset
[customer_shopping_behavior.csv](customer_shopping_behavior.csv) contains 3,900 purchase records, 3,900 unique customer IDs and 18 original columns. Each row includes one purchase, customer demographics, product details, shipping method, subscription status and previous purchase count.

Revenue is the sum of the recorded purchase amounts in USD. The dataset gives a count of earlier purchases without their amounts, so these totals exclude earlier spending.
Tools and workflow
1. Explore in Jupyter Notebook. Use pandas to inspect data types, summary statistics and missing values.
2. Clean and prepare the data. Fill 37 missing review ratings with the median for each product category. Standardize column names and remove promo_code_used after confirming it matches discount_applied in every row.
3. Create analysis fields. Use pd.qcut() to divide customers into four age groups based on the dataset's age distribution. Convert purchase frequency labels into approximate days between purchases.
4. Load and query MySQL. Write the cleaned DataFrame to customer_behavior.customer using SQLAlchemy and PyMySQL. Use MySQL Workbench to compare spending, discounts, ratings and customer segments.
5. Visualize in Power BI. Connect the report to MySQL and compare revenue and purchase counts across groups.
Results
Category	Purchases	Revenue	Average purchase
Clothing	1,737	$104,264	$60.03
Accessories	1,240	$74,200	$59.84
Footwear	599	$36,093	$60.26
Outerwear	324	$18,524	$57.17
Total	3,900	$233,081	$59.76
Do subscribers spend more? Subscribers represented 27% of customers and averaged $59.49 per purchase. Non-subscribers averaged $59.87. The small difference gives little evidence of a spending advantage for subscribers in this sample. Comparing lifetime spending would require transaction histories.
MySQL example
Run this query in MySQL Workbench to reproduce the subscription comparison.
SELECT
    subscription_status,
    COUNT(DISTINCT customer_id) AS customers,
    ROUND(AVG(purchase_amount), 2) AS average_purchase_usd,
    SUM(purchase_amount) AS revenue_usd
FROM customer_behavior.customer
GROUP BY subscription_status;
Power BI dashboard
Open [customer_behavior_dashboard.pbix](customer_behavior_dashboard.pbix) in Power BI Desktop. The dashboard shows customer count, average purchase amount, average review rating and subscription share. Paired charts compare revenue and purchase counts by category and age group.

Try selecting Clothing in the category filter, then switch between Yes and No under subscription status. Compare the average purchase amount alongside the customer count to see how group size affects total revenue. Clear all filters to return to the full dataset.
How to run
1. Download the CSV, [Jupyter notebook](Customer_Shopping_Behavior_Analysis_Project.ipynb) and Power BI file into the same folder.
2. Start MySQL Server. In MySQL Workbench, run the following statement.
   CREATE DATABASE IF NOT EXISTS customer_behavior;
3. Open a terminal in the project folder and run the following commands.
   python -m pip install notebook pandas sqlalchemy pymysql cryptography
   jupyter notebook
4. Open the notebook and replace the Windows-specific CSV path in the first cell with the following line.
   df = pd.read_csv("customer_shopping_behavior.csv")
5. Check the MySQL connection cell. Set the username, host and port to match your server. The notebook defaults to root on localhost:3306. Run the cells in order and enter your MySQL password when prompted.
6. Verify the import in Workbench. The first load should return 3,900 rows.
   SELECT COUNT(*) FROM customer_behavior.customer;
7. Install MySQL Connector/NET for Power BI Desktop. Open the report, check File → Options and settings → Data source settings, and update the connection if your server differs. Choose Database authentication, enter your MySQL credentials and select Refresh.
Running the notebook again: The export uses if_exists="fail" to protect the existing table. Skip the final export cell if the table is already loaded and unchanged.
Report and presentation
For a written report or Gamma presentation, start with the category revenue comparison, explain the difference between purchase volume and average spend, and finish with the subscription findings. Include the one-purchase-per-customer limitation when discussing loyalty.
