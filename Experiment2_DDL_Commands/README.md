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
--
<img width="1183" height="502" alt="image" src="https://github.com/user-attachments/assets/5d365dfb-64f8-4730-824e-e07484675bba" />

-- 

```sql
ALTER TABLE Companies RENAME COLUMN name TO first_name;
ALTER TABLE Companies ADD COLUMN mobilenumber number;
ALTER TABLE Companies ADD COLUMN DOB Date;
```

**Output:**

<img width="697" height="285" alt="image" src="https://github.com/user-attachments/assets/2b1be163-42fb-4d9a-a24f-9d7d4af67aa2" />


**Question 2**
---
<img width="1225" height="392" alt="image" src="https://github.com/user-attachments/assets/ccafef92-4185-4f9f-8bc9-177580421a8d" />


```sql
CREATE TABLE contacts(
    contact_id INTEGER PRIMARY KEY,
    first_name TEXT NOT NULL,
    last_name TEXT NOT NULL,
    email TEXT,
    phone TEXT NOT NULL CHECK (LENGTH(phone) >= 10)
);
```

**Output:**

<img width="1205" height="341" alt="image" src="https://github.com/user-attachments/assets/8a044b69-fdd4-43df-b4dc-323e0e433d6f" />



**Question 3**
---

<img width="1127" height="250" alt="image" src="https://github.com/user-attachments/assets/ff652f25-9893-4b86-9d63-0605655ba8be" />


```sql
INSERT INTO Employee (EmployeeID,Name,Position,Department,Salary) VALUES (001,'Sarah Parker','Manager','HR',60000);
```

**Output:**

![Output3](output.png)

**Question 4**
---
<img width="1215" height="297" alt="image" src="https://github.com/user-attachments/assets/fe4382bd-a24a-4325-9edf-a6f2d39b0efe" />


```sql
ALTER TABLE Student_details ADD COLUMN Email VARCHAR(50);
ALTER TABLE Student_details ADD COLUMN MARKS INT DEFAULT 0;
```

**Output:**

<img width="1207" height="237" alt="image" src="https://github.com/user-attachments/assets/2c1fe1b1-4f5e-4570-830c-f76f732f1f1a" />


**Question 5**
---
<img width="1207" height="420" alt="image" src="https://github.com/user-attachments/assets/97d9e000-86cd-4ae2-8494-1e79e08d73d1" />


```sql
CREATE TABLE Products(
    ProductID INTEGER PRIMARY KEY,
    ProductName TEXT UNIQUE NOT NULL,
    Price REAL CHECK (Price > 0),
    StockQuantity INTEGER CHECK (StockQuantity >= 0)
);
```

**Output:**

<img width="1200" height="287" alt="image" src="https://github.com/user-attachments/assets/7e5e71b2-9218-4ad2-9d3a-ecd09d8fb468" />


**Question 6**
---
<img width="1012" height="453" alt="image" src="https://github.com/user-attachments/assets/9774caf2-18ea-432c-8219-6ce53d46cc4e" />


```sql
CREATE TABLE item(
    item_id TEXT PRIMARY KEY,
    item_desc TEXT NOT NULL,
    rate INTEGER NOT NULL,
    icom_id TEXT,
    FOREIGN KEY (icom_id) REFERENCES company(com_id)
        ON UPDATE SET NULL
        ON DELETE SET NULL
    );
```

**Output:**

<img width="1211" height="357" alt="image" src="https://github.com/user-attachments/assets/a0c8c645-719d-4721-99f7-569b20460dc2" />

**Question 7**
---
<img width="902" height="455" alt="image" src="https://github.com/user-attachments/assets/8f95e4bc-f1b2-4b80-a338-76f7c608e0aa" />


```sql
INSERT INTO Student_details (RollNo,Name,Gender,Subject,MARKS) VALUES (202,'Ella King','F','Chemistry',87),(203,'James Bond','M','Literature',78)
```

**Output:**

<img width="1193" height="262" alt="image" src="https://github.com/user-attachments/assets/ef648145-6ed3-4302-b1f1-095767a98cc5" />


**Question 8**
---
<img width="676" height="343" alt="image" src="https://github.com/user-attachments/assets/a0ddfe8b-3f19-4718-85d0-7b136fef213a" />


```sql
INSERT INTO Employee SELECT * FROM Former_employees;
```

**Output:**

<img width="1196" height="268" alt="image" src="https://github.com/user-attachments/assets/777f3cf6-1e66-459c-af7b-800822e34d19" />


**Question 9**
---
<img width="923" height="467" alt="image" src="https://github.com/user-attachments/assets/c4aba6f3-e57e-4ba4-b3c1-55aeacf9249c" />


```sql
CREATE TABLE Employees(
    EmployeeID INTEGER,
    FirstName TEXT,
    LastName TEXT,
    HireDate DATE
    );
```

**Output:**

<img width="1212" height="320" alt="image" src="https://github.com/user-attachments/assets/4f4739b3-5acb-4d0d-ae2f-4feba54b9900" />


**Question 10**
---
<img width="1227" height="393" alt="image" src="https://github.com/user-attachments/assets/29f8cfe0-eac6-4e46-939e-36536888560e" />


```sql
CREATE TABLE Invoices(
    InvoiceID INTEGER PRIMARY KEY,
    InvoiceDate DATE,
    Amount REAL CHECK (Amount>0),
    DueDate Date CHECK (DueDate > InvoiceDate),
    OrderID INTEGER,
    FOREIGN KEY (OrderID) REFERENCES Orders(OrderID)
);
```

**Output:**

<img width="1192" height="285" alt="image" src="https://github.com/user-attachments/assets/17a2ab23-c0c5-460f-97f1-ea547982f87b" />


## RESULT
Thus, the SQL queries to implement different types of constraints and DDL commands have been executed successfully.
