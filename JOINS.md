CREATE TABLE departments (
    department_id INT PRIMARY KEY,
    department_name VARCHAR(50)
);
CREATE TABLE employees (
    employee_id INT PRIMARY KEY,
    first_name VARCHAR(50),
    last_name VARCHAR(50),
    email VARCHAR(100),
    hire_date DATE,
    job_title VARCHAR(50),
    salary DECIMAL(10, 2),
    department_id INT,
    FOREIGN KEY (department_id) REFERENCES departments(department_id)
);
INSERT INTO departments (department_id, department_name) VALUES
(1, 'Human Resources'),
(2, 'Engineering'),
(3, 'Marketing'),
(4, 'Sales');
INSERT INTO employees (employee_id, first_name, last_name, email, hire_date, job_title, salary, department_id) VALUES
(1, 'John', 'Doe', 'john.doe@example.com', '2020-01-15', 'Software Engineer', 80000.00, 2),
(2, 'Jane', 'Smith', 'jane.smith@example.com', '2019-03-22', 'Project Manager', 90000.00, 2),
(3, 'Mike', 'Johnson', 'mike.j@example.com', '2021-07-30', 'Data Analyst', 75000.00, 1),
(4, 'Emily', 'Davis', 'emily.d@example.com', '2018-11-12', 'UX Designer', 70000.00, 2),
(5, 'David', 'Wilson', 'david.wilson@example.com', '2022-05-10', 'Systems Analyst', 72000.00, 3),
(6, 'Sarah', 'Brown', 'sarah.brown@example.com', '2023-02-28', 'Marketing Coordinator', 68000.00, 3);
SELECT 
    d.department_name,
    COUNT(e.employee_id) AS number_of_employees
FROM 
    departments d
INNER JOIN 
    employees e ON d.department_id = e.department_id
GROUP BY 
    d.department_name
HAVING 
    COUNT(e.employee_id) > 1;
SELECT 
    d.department_name,
    AVG(e.salary) AS average_salary
FROM 
    departments d
LEFT JOIN 
    employees e ON d.department_id = e.department_id
GROUP BY 
    d.department_name
HAVING 
    AVG(e.salary) IS NOT NULL AND AVG(e.salary) > 70000;
SELECT 
    d.department_name,
    MAX(e.salary) AS max_salary
FROM 
    employees e
RIGHT JOIN 
    departments d ON e.department_id = d.department_id
GROUP BY 
    d.department_name
HAVING 
    MAX(e.salary) IS NOT NULL;

SELECT 
    d.department_name,
    SUM(e.salary) AS total_salary
FROM 
    departments d
FULL OUTER JOIN 
    employees e ON d.department_id = e.department_id
GROUP BY 
    d.department_name
HAVING 
    SUM(e.salary) IS NOT NULL AND SUM(e.salary) > 150000;

![image](https://github.com/user-attachments/assets/470992eb-7307-4ee7-89d3-e156a10e05eb)
