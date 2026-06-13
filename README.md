CREATE DATABASE joins_db;
USE joins_db;

CREATE TABLE departments (dept_id INT PRIMARY KEY,dept_name VARCHAR(30));

CREATE TABLE employees (emp_id INT PRIMARY KEY,emp_name VARCHAR(50),dept_id INT,salary DECIMAL(10,2));

CREATE TABLE projects (project_id INT PRIMARY KEY,project_name VARCHAR(50),dept_id INT);


INSERT INTO departments VALUES(1,'IT'),(2,'HR'),(3,'Finance'),(4,'Sales');

INSERT INTO employees VALUES(101,'Ravi',1,50000),(102,'Priya',2,45000),(103,'Arjun',1,60000),(104,'Sneha',4,55000),(105,'Kiran',NULL,65000);

INSERT INTO projects VALUES(1,'CRM System',1),(2,'Recruitment Portal',2),(3,'Payroll System',3),(4,'Sales Dashboard',4),(5,'Inventory App',NULL);

#Task1
SELECT e.emp_name, d.dept_name FROM employees INNER JOIN departments d ON e.dept_id = d.dept_id;

#Task2
SELECT e.emp_id, e.emp_name, d.dept_name FROM employees e INNER JOIN departments d ON e.dept_id = d.dept_id;

#Task3
SELECT e.emp_id, e.emp_name, d.dept_name FROM employees e LEFT JOIN departments d ON e.dept_id = d.dept_id;

#Task4
SELECT d.dept_name, e.emp_name FROM employees e RIGHT JOIN departments d ON e.dept_id = d.dept_id;

#Task5
SELECT emp_id, emp_name FROM employees WHERE dept_id IS NULL;

#Task6
SELECT d.dept_name, p.project_name FROM departments d INNER JOIN projects p ON d.dept_id = p.dept_id;

#Task7
SELECT p.project_name, d.dept_name FROM projects p LEFT JOIN departments d ON p.dept_id = d.dept_id;

#Task8
SELECT e.emp_name, d.dept_name, p.project_name FROM employees INNER JOIN departments d ON e.dept_id = d.dept_id INNER JOIN projects p ON d.dept_id = p.dept_id;

#Task9
SELECT d.dept_name FROM departments d LEFT JOIN employees e ON d.dept_id = e.dept_id WHERE e.emp_id IS NULL;

#Task10
UPDATE employees SET manager_id = NULL WHERE emp_id = 101; UPDATE employees SET manager_id = 101 WHERE emp_id = 102; UPDATE employees SET manager_id = 101 WHERE emp_id = 103; UPDATE employees SET manager_id = 103 WHERE emp_id = 104; UPDATE employees SET manager_id = 103 WHERE emp_id = 105;

SELECT e.emp_name AS Employee, m.emp_name AS Manager FROM employees e LEFT JOIN employees m ON e.manager_id = m.emp_id;
