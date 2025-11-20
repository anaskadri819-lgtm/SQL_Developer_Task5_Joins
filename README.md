# SQL_Developer_Task5_Joins

This repository contains Task 5 of the SQL Developer Internship:  
Using SQL JOINS (INNER, LEFT, RIGHT, FULL) to merge data from multiple tables.

## 📌 Objective  
Learn how to combine and query data from relational tables using all join types.

## 🛠 Tools  
- DB Browser for SQLite  
- MySQL Workbench  
- PostgreSQL (optional for FULL JOIN)

## 📂 Project Files  
- task5_joins.sql → SQL queries for all joins  
- Sample tables: Customers, Orders  

## 🧠 Concepts Covered  
- INNER JOIN  
- LEFT JOIN  
- RIGHT JOIN  
- FULL OUTER JOIN  
- NATURAL JOIN  
- CROSS JOIN  
- SELF JOIN  
- Cartesian Product  

## 📊 Tables Used

### Customers
| customer_id | name  | city  |
|-------------|--------|--------|
| 1           | Aman   | Delhi  |
| 2           | Riya   | Mumbai |
| 3           | Karan  | Pune   |
| 4           | Sara   | Delhi  |

### Orders
| order_id | customer_id | product  | amount |
|----------|--------------|-----------|--------|
| 101      | 1            | Laptop    | 55000 |
| 102      | 1            | Mouse     | 800   |
| 103      | 2            | Keyboard  | 1200  |
| 104      | 5            | Monitor   | 7000  |

## ⭐ Output Highlights
- INNER JOIN → customers with matching orders  
- LEFT JOIN → all customers, even if they have no orders  
- RIGHT JOIN → all orders, including those with invalid customer IDs  
- FULL JOIN → combines LEFT + RIGHT  

## 📬 Submission  
Upload the SQL file to GitHub and submit the link.
