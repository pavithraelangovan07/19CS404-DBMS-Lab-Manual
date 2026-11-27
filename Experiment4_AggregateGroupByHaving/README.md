# Experiment 4: Aggregate Functions, Group By and Having Clause
## NAME:E.PAVITHRA
## REG NO:212224220072
## AIM
To study and implement aggregate functions, GROUP BY, and HAVING clause with suitable examples.

## THEORY

### Aggregate Functions
These perform calculations on a set of values and return a single value.

- **MIN()** – Smallest value  
- **MAX()** – Largest value  
- **COUNT()** – Number of rows  
- **SUM()** – Total of values  
- **AVG()** – Average of values

**Syntax:**
```sql
SELECT AGG_FUNC(column_name) FROM table_name WHERE condition;
```
### GROUP BY
Groups records with the same values in specified columns.
**Syntax:**
```sql
SELECT column_name, AGG_FUNC(column_name)
FROM table_name
GROUP BY column_name;
```
### HAVING
Filters the grouped records based on aggregate conditions.
**Syntax:**
```sql
SELECT column_name, AGG_FUNC(column_name)
FROM table_name
GROUP BY column_name
HAVING condition;
```

**Question 1**
--
How many medical records were created in each month?

Sample table:MedicalRecords Table



For example:

Result
Month       TotalRecords
----------  ------------
2023-12     2
2024-01     6
2024-02     2


```sql
SELECT strftime('%Y-%m',Date) AS Month,COUNT(RecordID) AS TotalRecords
FROM MedicalRecords
GROUP BY Month
ORDER BY Month;
```

**Output:**

<img width="846" height="472" alt="image" src="https://github.com/user-attachments/assets/40e662f7-0f78-4211-a09d-4681b48f542d" />


**Question 2**
---
How many appointments are scheduled for each doctor?

Sample table:Appointments Table



For example:

Result
DoctorID    TotalAppointments
----------  -----------------
3           3
4           2
6           1
7           3
10          1


```sql
SELECT DoctorID,COUNT(AppointmentID) AS TotalAppointments
FROM Appointments
GROUP BY DoctorID;
```

**Output:**

<img width="971" height="731" alt="image" src="https://github.com/user-attachments/assets/55ff6c48-1d42-4b14-8616-dea9ff5e8cda" />


**Question 3**
---
What is the count of male and female patients?

Sample table: Patients Table



For example:

Result
Gender      TotalPatients
----------  -------------
Female      5
Male        5


```sql
SELECT Gender,COUNT(PatientID) AS TotalPatients
FROM Patients
GROUP BY Gender;
```

**Output:**

<img width="833" height="497" alt="image" src="https://github.com/user-attachments/assets/b0c404fe-a18b-4616-93fe-6d63ba7a67aa" />


**Question 4**
---
Write a SQL query to find  how many employees work in California?

Table: employee

name        type
----------  ----------
id          INTEGER
name        TEXT
age         INTEGER
city        TEXT
income      INTEGER
 

For example:

Result
employees_in_california
-----------------------
2


```sql
SELECT COUNT(id) AS employees_in_california
FROM employee
WHERE city='California';
```

**Output:**

<img width="762" height="428" alt="image" src="https://github.com/user-attachments/assets/2989e479-6cad-4b87-97b6-a8cb4306ccaa" />


**Question 5**
---
Write a SQL query to Calculate the average email length (in characters) for people who lives in Mumbai city

Table: customer

name        type
----------  ----------
id          INTEGER
name        TEXT   
city        TEXT
email       TEXT
phone       INTEGER
For example:

Result
avg_email_length_below_30
-------------------------
14.0

```sql
SELECT AVG(LENGTH(email)) AS avg_email_length_below_30
FROM customer
WHERE city='Mumbai';
```

**Output:**

<img width="836" height="332" alt="image" src="https://github.com/user-attachments/assets/63c0f444-bbfc-47fd-a996-d89cce2a48ac" />


**Question 6**
---
Write a SQL query to find the number of employees who are having the same age removing the duplicate values.

Sample table: employee

id

name

age

address

salary

1

Paul

32

California

20000

4

Mark

25

Richtown

65000

5

David

27

Texas

85000

 

For example:

Result
COUNT
----------
4


```sql
SELECT COUNT(DISTINCT age ) AS COUNT
FROM employee;
```

**Output:**

<img width="536" height="420" alt="image" src="https://github.com/user-attachments/assets/445869a8-f1ae-492e-ac6a-2c0918044517" />


**Question 7**
---
Write a SQL query to find how many employees have an income greater than 50K?

Table: employee

name        type
----------  ----------
id          INTEGER
name        TEXT
age         INTEGER
city        TEXT
income      INTEGER
For example:

Result
employees_count
---------------
8

```sql
SELECT COUNT(*) AS employees_count
FROM employee
WHERE income>50000;
```

**Output:**

<img width="770" height="452" alt="image" src="https://github.com/user-attachments/assets/177820a2-0473-4d8c-81a4-0fefa97a1ed9" />


**Question 8**
---
Write the SQL query that achieves the grouping of data by age intervals using the expression (age/5)5, calculates the average age for each group, and excludes groups where the average age is not less than 24.

Sample table: customer1



For example:

Result
age_group   AVG(age)
----------  ----------
20          23.0


```sql
SELECT (age/5)*5 AS age_group,AVG(age) AS "AVG(age)"
FROM customer1
GROUP BY age_group
HAVING AVG(age)<24;
```

**Output:**

<img width="723" height="427" alt="image" src="https://github.com/user-attachments/assets/e56de0f3-a6f7-46b9-bd5d-cfa420e81304" />


**Question 9**
---
Write the SQL query that achieves the grouping of data by age, calculates the minimum income for each age group, and includes only those age groups where the minimum income is less than 400,000.

Sample table: employee



For example:

Result
age         MIN(income)
----------  -----------
32          200000
40          350000


```sql
SELECT age,MIN(Income) AS "MIN(income)"
FROM employee
GROUP BY age
HAVING MIN(Income)<400000;
```

**Output:**

<img width="783" height="512" alt="image" src="https://github.com/user-attachments/assets/97ba2584-7c12-47d0-94e5-45f8221e7025" />


**Question 10**
---
Write the SQL query that performs grouping by age groups and displays the maximum salary for each group, excluding groups where the maximum salary is not greater than 8000. 

Note: Calculate the age group as multiples of 5.

Eg., 20,22,23 comes in age group 20. 

25,27,29 comes in age group 25.

Sample table: customer1



For example:

Result
age_group   MAX(salary)
----------  -----------
20          10000
25          8500


```sql
SELECT (age/5)*5 AS age_group,MAX(salary) AS "MAX(salary)"
FROM customer1
GROUP BY age_group
HAVING MAX(salary)>8000;
```

**Output:**

<img width="720" height="467" alt="image" src="https://github.com/user-attachments/assets/edc281c6-9f85-409c-a2c6-4792c9a4c893" />

<img width="1917" height="1147" alt="image" src="https://github.com/user-attachments/assets/e032097e-2acb-464d-a176-bc01768f9318" />


## RESULT
Thus, the SQL queries to implement aggregate functions, GROUP BY, and HAVING clause have been executed successfully.
