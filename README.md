```-- SQL retail project 1
CREATE DATABASE pg_admin_p1;

DROP TABLE IF EXISTS r_sales;
CREATE TABLE r_sales(
	
		transactions_id INT PRIMARY KEY,
		sale_date  DATE,
		sale_time TIME,
		customer_id INT, 
		gender VARCHAR(15), 
		age	 INT,
		category VARCHAR(20),
		quantity INT,
		price_per_unit FLOAT,
		cogs FLOAT,
		total_sale FLOAT
	);
	```
SELECT * FROM r_sales;


SELECT * FROM r_sales
WHERE
    transactions_id IS NULL
    OR
    sale_date IS NULL
    OR
    sale_time IS NULL
    OR
    gender IS NULL
    OR
    category IS NULL
    OR
    quantity IS NULL
    OR
    cogs IS NULL
    OR
    total_sale IS NULL;

--Data Exploration 

-- How many sales we have?
SELECT COUNT(*) AS total_sale FROM r_sales

-- How many unique customer we have?

SELECT COUNT(DISTINCT customer_id) AS total_sale FROM r_sales

-- How many category we have
	SELECT  DISTINCT category AS total_sale FROM r_sales

-- Data analysis & bussiness key problems & answer

1.  **Write a SQL query to retrieve all columns for sales made on '2022-11-05**:
   ```sql

	SELECT * FROM r_sales
	WHERE sale_date = '2022-11-05';

	```
3. **Write a SQL query to retrieve all transactions where the category is 'Clothing' and the quantity sold is more than 3 in the month of Nov-2022**:
   ```sql
   
	SELECT * FROM  r_sales
	WHERE category = 'Clothing'
	AND
	TO_CHAR ( sale_date, 'YYYY-MM') = '2022-11'
	AND 
	quantity > 3

	```

   3.**Write a SQL query to calculate the total sales (total_sale) for each category**:
   
   ```sql
   
	SELECT 
	category,
	SUM(total_sale) AS net_sale 
	FROM r_sales
	GROUP BY category;

	```

   4.**Write a SQL query to find the average age of customers who purchased items from the 'Beauty' category**:
   
   ```sql
   
	SELECT ROUND(AVG(age),2) AS avg_age
	FROM r_sales
	WHERE category ='Beauty'

	```

   5.**Write a SQL query to find all transactions where the total_sale is greater than 1000**:
   
   ```sql
   
	SELECT * FROM r_sales 
	WHERE total_sale  >1000

	```

   6.**Write a SQL query to find the total number of transactions (transaction_id) made by each gender in each category**:
   
   ```sql
   
	SELECT 
	category,
	gender,
	COUNT(transactions_id) AS total_transactions
	FROM r_sales
	GROUP BY category, gender
	ORDER BY 1

	```

 7.**Write a SQL query to calculate the average sale for each month. Find out best selling month in each year**:
 
```sql

	SELECT 
    EXTRACT(YEAR FROM sale_date) AS sale_year,
    EXTRACT(MONTH FROM sale_date) AS sale_month,
    AVG(total_sale) AS avg_sale,
    SUM(total_sale) AS total_monthly_sale
FROM r_sales
GROUP BY 1, 2
ORDER BY sale_year, total_monthly_sale DESC;

```

8.**Write a SQL query to find the top 5 customers based on the highest total sales**:
   
```sql

	SELECT  customer_id,  
	SUM(total_sale) AS t_sale 
	FROM r_sales
	GROUP BY 1
	ORDER BY 2 DESC
	LIMIT 5
	
```

9.**Write a SQL query to find the number of unique customers who purchased items from each category**:

```sql

	SELECT category,
	COUNT(DISTINCT customer_id) AS unique_customer
	FROM r_sales
	GROUP BY category
	
```

10.**Write a SQL query to create each shift and number of orders (Example Morning <=12, Afternoon Between 12 & 17, Evening >17)**:

```sql

	WITH hourly_sale
	AS
	( 
	SELECT *,
	CASE 
	WHEN EXTRACT(HOUR FROM sale_time) < 12 THEN 'Morning'
	WHEN EXTRACT(HOUR FROM sale_time)  BETWEEN 12 AND 17 THEN 'Afternoon'
	ELSE  'Evening'
	END AS shift
	FROM r_sales
	)
	SELECT 
	shift,
	COUNT(*) AS total_orders

	FROM hourly_sale
	GROUP BY shift
```
	
'''
