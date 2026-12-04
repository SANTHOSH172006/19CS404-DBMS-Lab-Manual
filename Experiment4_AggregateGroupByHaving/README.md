# Experiment 4: Aggregate Functions, Group By and Having Clause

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

<img width="747" height="366" alt="image" src="https://github.com/user-attachments/assets/2d6b0efc-4f84-4ff0-a4e7-b5f86d017036" />

```
select specialty,gender,count(*) as TotalDoctors
from Doctors
group by specialty,gender;
```
**Output:**

<img width="656" height="427" alt="image" src="https://github.com/user-attachments/assets/60d8267c-3b98-4d67-8cfe-978518509c59" />

**Question 2**

<img width="402" height="422" alt="image" src="https://github.com/user-attachments/assets/b915bd46-9bcd-4b09-873a-89f3dbd92762" />


```
SELECT InsuranceCompany, COUNT(PatientID) AS TotalPatients
FROM Insurance
GROUP BY InsuranceCompany;
```
**Output:**

<img width="567" height="452" alt="image" src="https://github.com/user-attachments/assets/04f80c98-cf53-48cc-bb25-8b035711affa" />

**Question 3**


<img width="771" height="357" alt="image" src="https://github.com/user-attachments/assets/fbf52ab0-2826-4584-afb4-37397e8c0e37" />


```
select specialty,gender,count(*) as TotalDoctors
from Doctors
group by specialty,gender;
```
**Output:**

![image](https://github.com/user-attachments/assets/38f989b2-c1f9-4278-8f02-1497e0eebb7a)


**Question 4**

<img width="685" height="371" alt="image" src="https://github.com/user-attachments/assets/cd0a95af-d0eb-45e4-b298-f7683f6edc94" />

```
SELECT SUM(inventory) AS total_available_amount
FROM fruits
WHERE price > 0.5;

```
**Output:**

<img width="492" height="232" alt="image" src="https://github.com/user-attachments/assets/472bc4c3-495a-4468-a6bd-a6eb2bff4d80" />


**Question 5**

<img width="502" height="307" alt="image" src="https://github.com/user-attachments/assets/46f0dae3-95c7-41b6-97c5-2877f8891d2b" />

```
SELECT name, email, LENGTH(email) AS min_email_length
FROM customer
WHERE LENGTH(email) = (
      SELECT MIN(LENGTH(email))
      FROM customer
)
LIMIT 1;
```
**Output:**

<img width="746" height="232" alt="image" src="https://github.com/user-attachments/assets/ea6018d3-f533-48ee-9fe7-99e4c1974f97" />



**Question 6**
<img width="672" height="322" alt="image" src="https://github.com/user-attachments/assets/9a8a4a56-a341-46c4-97b8-a9310869d843" />


```
SELECT AVG(LENGTH(email)) AS avg_email_length_below_30
FROM customer
WHERE city = 'Mumbai';
```
**Output:**

<img width="476" height="192" alt="image" src="https://github.com/user-attachments/assets/ff6407b7-a3fe-4437-a1e8-bfcc7bb53ac7" />


**Question 7**

<img width="536" height="316" alt="image" src="https://github.com/user-attachments/assets/4b5149f4-dffd-4eff-a261-57002d53bad3" />


```
select SUM(income) as total_income
from employee
where age >=40;
```
**Output:**

<img width="522" height="212" alt="image" src="https://github.com/user-attachments/assets/779a9992-48d5-4d90-aad8-5c95a12fda95" />


**Question 8**

<img width="1312" height="290" alt="image" src="https://github.com/user-attachments/assets/22d4df16-0967-43c0-a6b8-b48da08acfac" />

```
SELECT(age / 5) * 5 AS age_group , MIN(age)
FROM customer1
GROUP BY age_group
HAVING MIN(age) < 25;
```
**Output:**

<img width="430" height="202" alt="image" src="https://github.com/user-attachments/assets/6124c7a7-aa69-4f26-a547-82bf83f12e32" />


**Question 9**

<img width="1201" height="320" alt="image" src="https://github.com/user-attachments/assets/91d0924f-223b-469f-8cc1-ee00973ad338" />

```
SELECT age, MIN(income) AS "MIN(income)"
FROM employee
GROUP BY age
HAVING MIN(income) < 400000;
```
**Output:**

<img width="512" height="252" alt="image" src="https://github.com/user-attachments/assets/18140010-70c4-4501-ac11-cdaf106f081b" />


**Question 10**

<img width="1295" height="277" alt="image" src="https://github.com/user-attachments/assets/bdeacde2-83ab-4de1-9644-7fdff3e73641" />

```
select (age/5)*5 as age_group,
AVG(age)
from customer1
group by (age/5)*5
having AVG(age)<24;
```
**Output:**

<img width="522" height="207" alt="image" src="https://github.com/user-attachments/assets/f72c06a9-44d9-48f6-bf1f-6a198938a514" />


## RESULT
Thus, the SQL queries to implement aggregate functions, GROUP BY, and HAVING clause have been executed successfully.
