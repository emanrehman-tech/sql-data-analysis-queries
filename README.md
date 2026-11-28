-- ==========================================================
-- MySQL Data Analysis & Database Practice Portfolio
-- Author: Eman Rehman
-- Topics: Filtering, Aggregations, Joins, CASE, CTEs, Stored Procedures
-- ==========================================================

-- 1. BASIC FILTERING, WILDCARDS & SORTING
SELECT Customer, `Order ID`, City 
FROM demo1.csv_file 
WHERE City = 'Lahore';

SELECT Customer, City 
FROM demo1.csv_file 
WHERE City = 'Karachi' OR Customer = 'Ahmed';

SELECT * 
FROM demo1.csv_file 
WHERE City NOT IN ('Karachi', 'Lahore');

SELECT * 
FROM demo1.csv_file 
WHERE City LIKE '%bad' 
ORDER BY `Order ID` ASC, City DESC;

-- 2. STRING & NUMERIC AGGREGATION FUNCTIONS
SELECT CONCAT_WS(' - ', Customer, City, Sales) AS Customer_Info 
FROM demo1.csv_file;

SELECT 
    SUM(Sales) AS Total_Sales,
    COUNT(Sales) AS Total_Orders,
    ROUND(AVG(Sales), 2) AS Avg_Sales,
    MAX(Sales) AS Max_Sale,
    MIN(Sales) AS Min_Sale
FROM demo1.csv_file;

-- 3. GROUP BY & HAVING CLAUSE
SELECT City, SUM(Sales) AS Total_City_Sales 
FROM demo1.csv_file 
GROUP BY City 
HAVING SUM(Sales) >= 1000 
ORDER BY Total_City_Sales DESC;

-- 4. RELATIONAL JOINS (INNER, LEFT, RIGHT)
SELECT csv_file.Date, COUNT(category.name) AS Category_Count
FROM csv_file
INNER JOIN category ON csv_file.city = category.city
GROUP BY csv_file.Date;

SELECT csv_file.Date, COUNT(category.name) AS Category_Count
FROM csv_file
LEFT JOIN category ON csv_file.city = category.city
GROUP BY csv_file.Date;

-- 5. CONDITIONAL LOGIC (CASE STATEMENTS) & NULL HANDLING
SELECT city, country_id,
    CASE 
        WHEN country_id <= 30 THEN 'Low'
        WHEN country_id >= 70 THEN 'High'
        ELSE 'Average'
    END AS Category_Tier
FROM sakila.city;

SELECT Customer, COALESCE(Amount, 0) AS Clean_Amount 
FROM sales;

-- 6. COMMON TABLE EXPRESSIONS (CTEs)
WITH city_sales AS (
    SELECT City, SUM(Amount) AS Total_Sales
    FROM sales
    GROUP BY City
),
high_sales AS (
    SELECT * 
    FROM city_sales
    WHERE Total_Sales > 100000
)
SELECT * FROM high_sales;

-- 7. STORED PROCEDURES (IN & OUT PARAMETERS)
DELIMITER &&
CREATE PROCEDURE get_top_orders(IN row_limit INT)
BEGIN
    SELECT `Order ID`, Customer, Sales, City 
    FROM demo1.csv_file 
    LIMIT row_limit;
END &&
DELIMITER ;

DELIMITER &&
CREATE PROCEDURE get_max_sale(OUT max_val INT)
BEGIN
    SELECT MAX(Sales) INTO max_val 
    FROM demo1.csv_file;
END &&
DELIMITER ;
