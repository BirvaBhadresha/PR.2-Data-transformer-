Data Transformer – SQL Project

Video -https://drive.google.com/file/d/1Ti8lp1vkhMalyFDOju54ISCHIVIXmx92/view?usp=drivesdk

📌 Project Overview

Data Transformer is a SQL-based project designed to practice and understand advanced SQL operations using MySQL.

This project simulates a Corporate Data Analysis System that manages customer information, sales transactions, and employee performance data.

It demonstrates how SQL queries can be used to retrieve, transform, analyze, and manage data efficiently.

🎯 Objectives

- Understand SQL JOIN operations.
- Practice subqueries.
- Work with date and string functions.
- Understand Window Functions.
- Use CASE expressions for conditional operations.
- Perform data analysis using MySQL.

🗄️ Database Structure

This project contains three tables:

1. Customers Table

Column| Description
CustomerID| Unique customer ID
FirstName| Customer's first name
LastName| Customer's last name
Email| Customer's email
RegistrationDate| Customer registration date

2. Orders Table

Column| Description
OrderID| Unique order ID
CustomerID| Customer ID
OrderDate| Date of order
TotalAmount| Total order amount

3. Employees Table

Column| Description
EmployeeID| Unique employee ID
FirstName| Employee's first name
LastName| Employee's last name
Department| Employee's department
HireDate| Employee joining date
Salary| Employee salary

⚙️ SQL Operations Performed

The project covers the following 17 tasks:

1. JOIN Operations

- INNER JOIN
- LEFT JOIN
- RIGHT JOIN
- FULL OUTER JOIN (using UNION)

2. Subqueries

- Find customers with orders above the average order amount.
- Find employees earning above the average salary.

3. Date Functions

- Extract year and month from order dates.
- Calculate the difference between two dates.
- Format dates using DATE_FORMAT().
- Insert current dates using CURDATE().

4. String Functions

- CONCAT() – Combine first and last names.
- REPLACE() – Replace specific text.
- UPPER() – Convert text into uppercase.
- LOWER() – Convert text into lowercase.
- TRIM() – Remove extra spaces.

5. Window Functions

- SUM() OVER() – Calculate running totals.
- RANK() OVER() – Rank orders based on amount.

6. CASE Expressions

- Assign discounts based on order amounts.
- Categorize employee salaries as High, Medium, or Low.

🛠️ Technologies Used

- MySQL
- MySQL Workbench
- SQL

▶️ How to Run the Project

1. Install MySQL Server and MySQL Workbench.
2. Open MySQL Workbench.
3. Create a new SQL query tab.
4. Copy the code from "DataTransformer.sql".
5. Execute the database creation query.
6. Create the Customers, Orders, and Employees tables.
7. Insert the sample data.
8. Execute the SQL queries one by one.
9. Check the results in the Result Grid.

📅 Date Handling

The project uses MySQL date functions to generate dates automatically.

Examples:

CURDATE()

DATE_SUB(CURDATE(), INTERVAL 2 DAY)

These functions help generate the current date and previous dates without manually entering them.

📂 Project Structure

Data-Transformer/
│
├── DataTransformer.sql
│
└── README.md

📚 Learning Outcomes

Through this project, I learned how to:

- Create and manage database tables.
- Retrieve data using different JOIN operations.
- Write queries using subqueries.
- Manipulate dates and strings.
- Perform calculations using Window Functions.
- Apply conditional logic using CASE expressions.
- Analyze customer, order, and employee data.
