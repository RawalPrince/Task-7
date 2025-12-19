Task 7: Basic Sales Summary using SQLite and Python

-- Objective --

The objective of this task is to use SQL queries inside Python to extract basic sales information such as:
	•	Total quantity sold per product
	•	Total revenue per product

The extracted data is displayed using:
	•	Simple print statements
	•	A basic bar chart using matplotlib

⸻

-- Tools & Technologies Used --
	•	Python
	•	SQLite (built-in with Python)
	•	Jupyter Notebook
	•	Libraries:
	•	sqlite3
	•	pandas
	•	matplotlib


Dataset Description

A small SQLite database named sales_data.db is created with one table:

Table: sales

Column Name     |        Data Type
----------------|----------------------------
id              |     INTEGER (Primary Key)
product         |     TEXT
quantity        |     INTEGER
price           |     REAL



Sample sales data is inserted manually for demonstration.



Task Workflow
	1.	Connect to SQLite database using Python
	2.	Create sales table (if not exists)
	3.	Insert sample sales records
	4.	Execute SQL query to calculate:
	   •	Total quantity sold
	   •	Total revenue per product
	5.	Load query result into Pandas DataFrame
	6.	Display output using print statements
	7.	Visualize revenue using a bar chart
	8.	Save chart image
	9.	Close database connection

