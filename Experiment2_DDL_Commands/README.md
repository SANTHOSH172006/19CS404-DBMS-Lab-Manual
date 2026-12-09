# Experiment 2: DDL Commands

## AIM
To study and implement DDL commands and different types of constraints.

## THEORY

### 1. CREATE
Used to create a new relation (table).

**Syntax:**
```sql
CREATE TABLE (
  field_1 data_type(size),
  field_2 data_type(size),
  ...
);
```
### 2. ALTER
Used to add, modify, drop, or rename fields in an existing relation.
(a) ADD
```sql
ALTER TABLE std ADD (Address CHAR(10));
```
(b) MODIFY
```sql
ALTER TABLE relation_name MODIFY (field_1 new_data_type(size));
```
(c) DROP
```sql
ALTER TABLE relation_name DROP COLUMN field_name;
```
(d) RENAME
```sql
ALTER TABLE relation_name RENAME COLUMN old_field_name TO new_field_name;
```
### 3. DROP TABLE
Used to permanently delete the structure and data of a table.
```sql
DROP TABLE relation_name;
```
### 4. RENAME
Used to rename an existing database object.
```sql
RENAME TABLE old_relation_name TO new_relation_name;
```
### CONSTRAINTS
Constraints are used to specify rules for the data in a table. If there is any violation between the constraint and the data action, the action is aborted by the constraint. It can be specified when the table is created (using CREATE TABLE) or after it is created (using ALTER TABLE).
### 1. NOT NULL
When a column is defined as NOT NULL, it becomes mandatory to enter a value in that column.
Syntax:
```sql
CREATE TABLE Table_Name (
  column_name data_type(size) NOT NULL
);
```
### 2. UNIQUE
Ensures that values in a column are unique.
Syntax:
```sql
CREATE TABLE Table_Name (
  column_name data_type(size) UNIQUE
);
```
### 3. CHECK
Specifies a condition that each row must satisfy.
Syntax:
```sql
CREATE TABLE Table_Name (
  column_name data_type(size) CHECK (logical_expression)
);
```
### 4. PRIMARY KEY
Used to uniquely identify each record in a table.
Properties:
Must contain unique values.
Cannot be null.
Should contain minimal fields.
Syntax:
```sql
CREATE TABLE Table_Name (
  column_name data_type(size) PRIMARY KEY
);
```
### 5. FOREIGN KEY
Used to reference the primary key of another table.
Syntax:
```sql
CREATE TABLE Table_Name (
  column_name data_type(size),
  FOREIGN KEY (column_name) REFERENCES other_table(column)
);
```
### 6. DEFAULT
Used to insert a default value into a column if no value is specified.

Syntax:
```sql
CREATE TABLE Table_Name (
  col_name1 data_type,
  col_name2 data_type,
  col_name3 data_type DEFAULT 'default_value'
);
```

**Question 1**
<img width="942" height="526" alt="image" src="https://github.com/user-attachments/assets/cb06ca68-8fe7-4e58-88a1-c7857a245b0f" />
```
ALTER TABLE Student_details
ADD COLUMN State TEXT;
```

**Output:**

<img width="1182" height="222" alt="image" src="https://github.com/user-attachments/assets/20f4ff9b-09b4-4933-ab3c-db1b1a81e8ab" />



**Question 2**

<img width="637" height="275" alt="image" src="https://github.com/user-attachments/assets/d7179c6e-4a28-4125-b3d5-f726856a5777" />

```
CREATE TABLE Orders(
OrderID INTEGER,
OrderDate TEXT,
CustomerID INTEGER
);
```
**Output:**

<img width="1235" height="225" alt="image" src="https://github.com/user-attachments/assets/f0593274-fa23-42cc-9b5b-c25a0d666602" />



**Question 3**
<img width="667" height="237" alt="image" src="https://github.com/user-attachments/assets/43eb0a3d-a5fc-475b-8981-49c32a59eed5" />

```
INSERT INTO Customers (CustomerID, Name, Address, Email)
SELECT CustomerID, Name, Address, Email
FROM Old_customers;
```
**Output:**

<img width="1091" height="177" alt="image" src="https://github.com/user-attachments/assets/042f7e3b-d921-46b8-8400-9051f1f1ccbb" />



**Question 4**

<img width="1262" height="271" alt="image" src="https://github.com/user-attachments/assets/e82b3fb3-7972-4417-af2f-2ec7406da11c" />

```
CREATE TABLE ProjectAssignments(
AssignmentID INT PRIMARY KEY,
EmployeeID INT,
ProjectID INT,
AssignmentDate DATE NOT NULL,
FOREIGN KEY (EmployeeID) REFERENCES Employees(EmployeeID),
FOREIGN KEY (ProjectID) REFERENCES Projects(ProjectID)
);
```

**Output:**
<img width="1262" height="217" alt="image" src="https://github.com/user-attachments/assets/0ec62029-ddb9-46af-a62b-f038933c4491" />


**Question 5**

<img width="1157" height="272" alt="image" src="https://github.com/user-attachments/assets/9124119b-1ffe-4cdc-8f3d-20ae74a52553" />

```
CREATE TABLE Invoices (
    InvoiceID INTEGER PRIMARY KEY,
    InvoiceDate DATE,
    Amount REAL CHECK (Amount > 0),
    DueDate DATE CHECK (DueDate > InvoiceDate),
    OrderID INTEGER,
    FOREIGN KEY (OrderID) REFERENCES Orders(OrderID)
);
```
**Output:**
<img width="1332" height="207" alt="image" src="https://github.com/user-attachments/assets/5782a683-6f1c-47fe-9306-ed04a610006b" />

**Question 6**

<img width="730" height="252" alt="image" src="https://github.com/user-attachments/assets/032f6bf8-6fbc-4a91-b557-8290b10c43ec" />

```
alter table Student_details
add Date_of_birth  Date;
```
**Output:**
<img width="1277" height="197" alt="image" src="https://github.com/user-attachments/assets/6b61c6ee-85ae-4f0d-8bbd-7609b5b2a9a0" />

**Question 7**

<img width="736" height="305" alt="image" src="https://github.com/user-attachments/assets/c076790f-42f7-47f0-8c85-2bad9e99b30d" />

```
CREATE TABLE item (
item_id TEXT PRIMARY KEY,
item_desc TEXT NOT NULL,
rate INTEGER NOT NULL,
icom_id TEXT CHECK (Length(4)),
FOREIGN KEY (icom_id)REFERENCES company(com_id)
     ON UPDATE CASCADE
     ON DELETE CASCADE
);
```
**Output:**

<img width="1066" height="195" alt="image" src="https://github.com/user-attachments/assets/ff004fa4-2d86-4494-bd37-a4cd5cbf3f31" />


**Question 8**
<img width="1057" height="577" alt="image" src="https://github.com/user-attachments/assets/3c7d5098-19ad-4488-bd6f-811962421973" />

```
ALTER TABLE Companies ADD COLUMN designation varchar(50);
ALTER TABLE Companies ADD COLUMN net_salary number;
ALTER TABLE Companies ADD COLUMN dob date;
```
## **Output:**

<img width="1267" height="322" alt="image" src="https://github.com/user-attachments/assets/cdeb2d94-6457-4282-8967-c8a2baea90da" />

## **Question 9**

<img width="1152" height="317" alt="image" src="https://github.com/user-attachments/assets/987c0a7b-0785-4692-96b3-3aa0de2d9eeb" />

```
INSERT INTO Products
(ProductID,Name,Category,Price,Stock)
VALUES(106,'Fitness Tracker','Wearables','',''),
       (107,'Laptop','Electronic',999.99,50),
       (108,'Wireless Earbud','Accessorie','',100);
```
**Output:**

<img width="1092" height="182" alt="image" src="https://github.com/user-attachments/assets/97148d9c-8de6-4894-b653-47d0842aba9a" />

**Question 10**

<img width="1046" height="245" alt="image" src="https://github.com/user-attachments/assets/cc9138db-2471-4bdc-90c1-0c556df686b8" />

```
CREATE TABLE Attendance(
AttendanceID INTEGER PRIMARY KEY,
EmployeeID INTEGER,
AttendanceDate DATE,
Status TEXT CHECK(Status='Present'OR Status='Absent'OR Status='Leave'),
FOREIGN KEY(EmployeeID) REFERENCES Employees(EmployeeID)
);
```
**Output:**

<img width="1315" height="190" alt="image" src="https://github.com/user-attachments/assets/be927cf8-d198-4d8a-aec4-2efb9f0adecb" />


## RESULT
Thus, the SQL queries to implement different types of constraints and DDL commands have been executed successfully.
