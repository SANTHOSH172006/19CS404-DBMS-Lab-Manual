# Experiment 3: DML Commands

## AIM
To study and implement DML (Data Manipulation Language) commands.

## THEORY

### 1. INSERT INTO
Used to add records into a relation.
These are three type of INSERT INTO queries which are as
A)Inserting a single record
**Syntax (Single Row):**
```sql
INSERT INTO table_name (field_1, field_2, ...) VALUES (value_1, value_2, ...);
```
**Syntax (Multiple Rows):**
```sql
INSERT INTO table_name (field_1, field_2, ...) VALUES
(value_1, value_2, ...),
(value_3, value_4, ...);
```
**Syntax (Insert from another table):**
```sql
INSERT INTO table_name SELECT * FROM other_table WHERE condition;
```
### 2. UPDATE
Used to modify records in a relation.
Syntax:
```sql
UPDATE table_name SET column1 = value1, column2 = value2 WHERE condition;
```
### 3. DELETE
Used to delete records from a relation.
**Syntax (All rows):**
```sql
DELETE FROM table_name;
```
**Syntax (Specific condition):**
```sql
DELETE FROM table_name WHERE condition;
```
### 4. SELECT
Used to retrieve records from a table.
**Syntax:**
```sql
SELECT column1, column2 FROM table_name WHERE condition;
```
**Question 1**

<img width="1002" height="215" alt="image" src="https://github.com/user-attachments/assets/ba1f1d2a-95d7-47e1-bfcd-396959ac447e" />

```
UPDATE products
SET product_name = 'Grapefruit'
WHERE product_id = 4;
```
**Output:**

<img width="1202" height="236" alt="image" src="https://github.com/user-attachments/assets/7e9968e8-b08d-4300-845f-70d547b8970b" />


**Question 2**

<img width="1217" height="620" alt="image" src="https://github.com/user-attachments/assets/dd4f5ee7-1e6f-4ea6-a4cb-7cd85791991a" />

```
update EMPLOYEES set email='not available' ,commission_pct ='0.55' where department_id ='110';
```
**Output:**

<img width="1252" height="237" alt="image" src="https://github.com/user-attachments/assets/0208195c-7d1d-45ae-81c4-7fb95da3db22" />



**Question 3**

<img width="662" height="310" alt="image" src="https://github.com/user-attachments/assets/5d85339a-9c7b-4cae-af86-421427c2d37f" />

```
update Suppliers set address='58 Lakeview, Magnolia' where supplier_id=5;
```
**Output:**

<img width="1322" height="302" alt="image" src="https://github.com/user-attachments/assets/fb70fb1e-ae35-4c16-9f34-cb0e3685d3a1" />



**Question 4**

<img width="1127" height="577" alt="image" src="https://github.com/user-attachments/assets/eb7bf157-7634-43ef-9c2f-0ba1e7ddd594" />


```
UPDATE employees SET salary = CASE department_id 
                          WHEN 40 THEN salary+(salary*.25) 
                          WHEN 90 THEN salary+(salary*.15)
                          WHEN 110 THEN salary+(salary*.10)
                          ELSE salary
                        END;
```
**Output:**

<img width="1311" height="332" alt="image" src="https://github.com/user-attachments/assets/fbdc799d-b60f-4d36-a46a-57c0d570203c" />


**Question 5**

<img width="855" height="405" alt="image" src="https://github.com/user-attachments/assets/ebc1983c-b121-4e17-90be-37f5d7671109" />


```
UPDATE Employees
set salary=salary*2
where department_id=20
and job_id like '%MAN';
```
**Output:**

<img width="1257" height="231" alt="image" src="https://github.com/user-attachments/assets/6eeaaf90-f8fa-44e2-bc04-fdbe6161b88b" />


**Question 6**

<img width="522" height="96" alt="image" src="https://github.com/user-attachments/assets/7f619184-778c-4d9f-b072-c475bf38701b" />


```
DELETE FROM Doctors
WHERE doctor_id = 1;
```
**Output:**

<img width="892" height="156" alt="image" src="https://github.com/user-attachments/assets/c9c59793-23ef-4648-bccf-094506cae8c2" />



**Question 7**

<img width="1092" height="355" alt="image" src="https://github.com/user-attachments/assets/f8682c08-1be5-4276-bf76-7fec7fbb2a52" />


```
DELETE FROM customer
WHERE CUST_NAME LIKE '%Holmes%';
```
**Output:**

<img width="1330" height="372" alt="image" src="https://github.com/user-attachments/assets/4c1aef99-e6af-4e38-a7eb-0b5e4a32bd20" />


**Question 8**

<img width="592" height="325" alt="image" src="https://github.com/user-attachments/assets/08304f63-6ac2-4dbb-8d97-4bd5bb3bc26d" />


```
DELETE FROM Doctors
WHERE doctor_id BETWEEN 2 AND 4;
```
**Output:**

<img width="857" height="535" alt="image" src="https://github.com/user-attachments/assets/8391e318-872b-41d0-a5ef-6b4814ca4d6d" />


**Question 9**

<img width="1072" height="695" alt="image" src="https://github.com/user-attachments/assets/2d868c17-5e67-466c-bc6c-06c875b79854" />


```
DELETE FROM customer
WHERE agent_code IN ('A003', 'A008');
```
**Output:**

<img width="520" height="772" alt="image" src="https://github.com/user-attachments/assets/68484613-bdab-4df4-9019-981e73159664" />


**Question 10**

<img width="1102" height="427" alt="image" src="https://github.com/user-attachments/assets/8c777563-272c-4ddd-9732-7ae4941fc50b" />

```
DELETE FROM customer
WHERE LENGTH(CUST_NAME) = 6;

```
**Output:**

<img width="1325" height="521" alt="image" src="https://github.com/user-attachments/assets/4d9fbc62-69a4-4aa7-9841-c8296d70159b" />


## RESULT
Thus, the SQL queries to implement DML commands have been executed successfully.
