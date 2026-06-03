Task 3 - Writing Basic SELECT Queries
Objective

The objective of this task is to learn how to retrieve data from a database table using SQL queries.

Tools Used
DB Browser for SQLite
Concepts Covered
SELECT statement
WHERE clause
ORDER BY clause
LIMIT clause
Filtering data
Sorting data
Projection of columns
Database Used

A database named student.db was created with a table called students.

Table Structure

The students table contains the following columns:
id
name
age
course
marks
SQL Queries Performed
1. SELECT Query

Used to display all records from the table.

SELECT * FROM students;
2. WHERE Clause

Used to filter records based on condition.

SELECT * FROM students
3. ORDER BY Clause

Used to sort records in descending order of marks.

SELECT * FROM students
ORDER BY marks DESC;
4. LIMIT Clause

Used to display limited number of rows.

SELECT * FROM students
LIMIT 3;
5. Combined Query

Used multiple clauses together.

SELECT name, marks
FROM students WHERE marks > 80 ORDER BY marks DESC LIMIT 3;
