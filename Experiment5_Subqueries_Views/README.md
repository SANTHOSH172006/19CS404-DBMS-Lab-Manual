# Experiment 5: Subqueries and Views

## AIM
To study and implement subqueries and views.

## THEORY

### Subqueries
A subquery is a query inside another SQL query and is embedded in:
- WHERE clause
- HAVING clause
- FROM clause

**Types:**
- **Single-row subquery**:
  Sub queries can also return more than one value. Such results should be made use along with the operators in and any.
- **Multiple-row subquery**:
  Here more than one subquery is used. These multiple sub queries are combined by means of ‘and’ & ‘or’ keywords.
- **Correlated subquery**:
  A subquery is evaluated once for the entire parent statement whereas a correlated Sub query is evaluated once per row processed by the parent statement.

**Example:**
```sql
SELECT * FROM employees
WHERE salary > (SELECT AVG(salary) FROM employees);
```
### Views
A view is a virtual table based on the result of an SQL SELECT query.
**Create View:**
```sql
CREATE VIEW view_name AS
SELECT column1, column2 FROM table_name WHERE condition;
```
**Drop View:**
```sql
DROP VIEW view_name;
```

**Question 1**

<img width="702" height="447" alt="image" src="https://github.com/user-attachments/assets/67373040-8116-406c-bef8-b02dc100e1fd" />

```
SELECT * 
FROM CUSTOMERS 
WHERE SALARY > 4500;
```
**Output:**

<img width="852" height="285" alt="image" src="https://github.com/user-attachments/assets/0b457ade-f701-4c5e-ab17-81f22d9b7676" />



**Question 2**

<img width="736" height="432" alt="image" src="https://github.com/user-attachments/assets/b750a4b8-dfce-455f-80f3-cb4ad45b8e7e" />

```
SELECT *
FROM Employee
WHERE age < (
    SELECT AVG(age)
    FROM Employee
    WHERE income > 250000
);
```

**Output:**

<img width="982" height="335" alt="image" src="https://github.com/user-attachments/assets/1de83d20-af08-468d-9b52-dde7a35e8090" />


**Question 3**

<img width="767" height="476" alt="image" src="https://github.com/user-attachments/assets/83624625-b4a8-4e63-8c68-a6771f95640e" />

```
SELECT s.salesman_id, s.name
FROM salesman s
JOIN customer c ON s.salesman_id = c.salesman_id
GROUP BY s.salesman_id, s.name
HAVING COUNT(*) > 1;
```
**Output:**

<img width="492" height="310" alt="image" src="https://github.com/user-attachments/assets/aad810e3-08ae-40ac-a4d8-d227614c464d" />



**Question 4**

<img width="832" height="406" alt="image" src="https://github.com/user-attachments/assets/df38070e-e7c5-48ce-81e4-a4ea5b78b8cc" />

```
SELECT *
FROM Employee
WHERE age < (
    SELECT AVG(age)
    FROM Employee
    WHERE income > 1000000
);
```
**Output:**

<img width="945" height="277" alt="image" src="https://github.com/user-attachments/assets/ae510dc2-d94f-4a3b-a7f7-b17bc54b40e6" />


**Question 5**

<img width="707" height="487" alt="image" src="https://github.com/user-attachments/assets/ed55c954-e38f-4bdc-8e75-51a9c4ce4644" />

```
SELECT c.customer_id, c.cust_name, c.city, c.grade, c.salesman_id
FROM customer c
WHERE c.customer_id = (
    SELECT s.salesman_id - 2001
    FROM salesman s
    WHERE s.name = 'Mc Lyon'
);
```
**Output:**

<img width="1106" height="217" alt="image" src="https://github.com/user-attachments/assets/bf31e170-e6b1-441d-aa6e-dc2921dc6b74" />


**Question 6**

<img width="675" height="347" alt="image" src="https://github.com/user-attachments/assets/76b5cc12-d885-4bda-a148-b246466e3b73" />

```
SELECT medication_id, medication_name, dosage
FROM Medications
WHERE dosage = (SELECT MAX(dosage) FROM Medications);
```
**Output:**

<img width="642" height="286" alt="image" src="https://github.com/user-attachments/assets/53974260-d09c-4c94-811d-97077d957d45" />


**Question 7**


<img width="937" height="511" alt="image" src="https://github.com/user-attachments/assets/986d3a53-7082-4a5b-8b5d-e16d5e8eb37e" />

```
SELECT * 
FROM CUSTOMERS
WHERE SALARY > 1500;
```
**Output:**

<img width="1257" height="572" alt="image" src="https://github.com/user-attachments/assets/b0d7e2f4-9f93-4e84-9178-fd89f67c1597" />


**Question 8**

<img width="777" height="452" alt="image" src="https://github.com/user-attachments/assets/19705da3-5344-4aad-b15f-97dc44dbcf64" />

```
SELECT *
FROM CUSTOMERS
WHERE SALARY < 2500;
```
**Output:**

<img width="995" height="322" alt="image" src="https://github.com/user-attachments/assets/21225ec4-ccf6-4445-9670-ede2bb3fe38e" />


**Question 9**

<img width="715" height="412" alt="image" src="https://github.com/user-attachments/assets/240076c4-df6d-4e52-b47b-d1632177d217" />

```
SELECT *
FROM CUSTOMERS
WHERE SALARY = 1500;
```

**Output:**


<img width="925" height="242" alt="image" src="https://github.com/user-attachments/assets/ab5e9a18-e2bb-46bb-aeae-3c138adcde18" />


**Question 10**


<img width="762" height="370" alt="image" src="https://github.com/user-attachments/assets/6f56cf31-a68d-4238-b4a7-d1baf2068268" />

```
SELECT name
FROM customer
WHERE phone IN (
    SELECT phone
    FROM customer
    GROUP BY phone
    HAVING COUNT(*) = 1
);
```
**Output:**


<img width="482" height="305" alt="image" src="https://github.com/user-attachments/assets/c3cedc0e-7e0c-4d99-a807-f27c5ffecb64" />

## RESULT
Thus, the SQL queries to implement subqueries and views have been executed successfully.
