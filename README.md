#sqlite-bookstore-database-analysis
Relational bookstore database project using SQLite, Python, and Pandas for database design, querying, and data analysis in Google Colab.

#SQLite Bookstore Database Analysis

#Project Overview
This project demonstrates how to design and manage a relational database for a small online bookstore using SQLite. The database stores information about books, customers, and orders. The project also integrates Python and Pandas to analyze the data and generate insights.

#Technologies Used
- Python
- SQLite
- Pandas
- Google Colab

#Database Tables
The database contains three main tables:

#Books
Stores book details including title, author, price, and stock quantity.

#Customers
Stores customer information such as name, email, city, and join date.

#Orders
Stores order transactions linking customers and books, including quantity, order date, and total amount.

#Tasks Performed

Task 1: Database Design
- Created SQLite database `bookstore.db`
- Designed Books, Customers, and Orders tables
- Applied constraints such as Primary Keys, Foreign Keys, and Unique constraints
- Displayed table schemas

Task 2: Data Insertion and Querying
- Inserted book, customer, and order records
- Performed SQL queries to:
  - Find customers from Mumbai
  - Filter books based on price and stock
  - Count total orders
  - Identify the customer with the most orders
  - Calculate total revenue

Task 3: Pandas Integration and Analysis
- Loaded SQL tables into Pandas DataFrames
- Merged tables to create a comprehensive order report
- Calculated:
  - Average order value
  - Orders by city
  - Most popular book
- Created a discounts table and calculated discounted prices

Key Insights
This project helped in understanding how relational databases work and how to manage data using SQLite. It also demonstrated how SQL queries and Pandas can be combined to analyze data efficiently.

#Files Included
- `Sameer_sk_assignment1.ipynb` – Google Colab notebook containing all tasks and outputs.

#Author
Sameer SK
