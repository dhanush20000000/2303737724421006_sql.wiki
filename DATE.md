CREATE TABLE employees (
    employee_id INT PRIMARY KEY,
    first_name VARCHAR(50),
    last_name VARCHAR(50),
    email VARCHAR(100),
    hire_date DATE,
    job_title VARCHAR(50),
    salary DECIMAL(10, 2)
);
INSERT INTO employees (employee_id, first_name, last_name, email, hire_date, job_title, salary) VALUES
(1, 'John', 'Doe', 'john.doe@example.com', '2020-01-15', 'Software Engineer', 80000.00),
(2, 'Jane', 'Smith', 'jane.smith@example.com', '2019-03-22', 'Project Manager', 90000.00),
(3, 'Mike', 'Johnson', 'mike.j@example.com', '2021-07-30', 'Data Analyst', 75000.00),
(4, 'Emily', 'Davis', 'emily.d@example.com', '2018-11-12', 'UX Designer', 70000.00),
(5, 'David', 'Wilson', 'david.wilson@example.com', '2022-05-10', 'Systems Analyst', 72000.00);
select * from employees;

![image](https://github.com/user-attachments/assets/6265c1c5-6d5a-436b-8ad7-8b3b52e61857)
