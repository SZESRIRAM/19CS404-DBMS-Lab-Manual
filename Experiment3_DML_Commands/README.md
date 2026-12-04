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
--
<img width="1048" height="308" alt="image" src="https://github.com/user-attachments/assets/7db15e16-ed3d-4619-b9c5-ad590aeb7c62" />


```sql
UPDATE suppliers
SET supplier_name = 'A1 Suppliers'
WHERE supplier_id = 8;
```

**Output:**

<img width="1202" height="390" alt="image" src="https://github.com/user-attachments/assets/6d84a115-25e0-4eec-9cf5-df188e3181b0" />


**Question 2**
---
<img width="1221" height="591" alt="image" src="https://github.com/user-attachments/assets/c2438ac2-1787-4d00-b041-82db207c127f" />


```sql
UPDATE Employees
SET salary = 8000
WHERE employee_id = 105
    AND salary < 5000;
```

**Output:**

<img width="1207" height="228" alt="image" src="https://github.com/user-attachments/assets/4a404d43-ecc4-499e-aed1-41a58099cbac" />

**Question 3**
---
<img width="1226" height="762" alt="image" src="https://github.com/user-attachments/assets/afdea776-7b70-4243-a0c4-0caa0534ff5f" />


```sql
UPDATE Employees
SET salary = CASE
    WHEN department_id = 40 THEN salary*1.25
    WHEN department_id = 90 AND employee_id = 100 THEN 27600
    WHEN department_id = 90 THEN salary*1.15
    WHEN department_id = 110 THEN salary*1.10
    ELSE salary
END
WHERE department_id IN (40,90,110);
```

**Output:**

<img width="1212" height="445" alt="image" src="https://github.com/user-attachments/assets/1f28804c-8350-40f3-a992-dbd8015045d7" />


**Question 4**
---
<img width="891" height="546" alt="image" src="https://github.com/user-attachments/assets/ee44691d-ba2b-4196-871b-58c54ee01b62" />


```sql
UPDATE Products
SET sell_price = ROUND(sell_price * 1.10)
WHERE supplier_id = 6;
```

**Output:**

<img width="1190" height="540" alt="image" src="https://github.com/user-attachments/assets/fe5cbb78-ae73-454f-b0b1-385d59a6a8c6" />


**Question 5**
---
<img width="752" height="220" alt="image" src="https://github.com/user-attachments/assets/f6673243-42a9-410f-be1d-8ebed1647107" />


```sql
UPDATE products
SET availability = availability*2
WHERE product_id = 1;
```

**Output:**

<img width="1197" height="250" alt="image" src="https://github.com/user-attachments/assets/4173cd94-0e13-4952-aa73-cb9aab92357a" />


**Question 6**
---
<img width="1222" height="511" alt="image" src="https://github.com/user-attachments/assets/681ae1ef-2d51-40dc-b913-0c172b6a4455" />


```sql
DELETE FROM customer
WHERE GRADE = 2
    AND CUST_NAME LIKE 'M%'
    AND PAYMENT_AMT < 3000;
```

**Output:**
<img width="1223" height="403" alt="image" src="https://github.com/user-attachments/assets/33afa9b9-6c75-4584-a6f7-3724b0276723" />


**Question 7**
---
<img width="777" height="573" alt="image" src="https://github.com/user-attachments/assets/2ce602fd-d5ba-4c43-85bc-0bbaffb0a1c0" />


```sql
DELETE FROM Doctors
WHERE specialization is NULL;
```

**Output:**

<img width="1197" height="647" alt="image" src="https://github.com/user-attachments/assets/1f482c84-8cfd-4ac8-9b0b-a763d58b8e9a" />


**Question 8**
---
<img width="1216" height="285" alt="image" src="https://github.com/user-attachments/assets/63fd77a8-c900-4989-bb6c-3c98e6297232" />


```sql
DELETE FROM Customer
WHERE OPENING_AMT BETWEEN 4000 AND 6000;
```

**Output:**

<img width="1181" height="538" alt="image" src="https://github.com/user-attachments/assets/81175d4e-bd8a-42ed-bed9-88f4d0607d8a" />


**Question 9**
---
<img width="1217" height="297" alt="image" src="https://github.com/user-attachments/assets/a15c96cc-2f3f-4a22-9978-3c7eade00f19" />


```sql
DELETE FROM customer
WHERE CUST_NAME LIKE '%Holmes%';
```

**Output:**

<img width="1182" height="548" alt="image" src="https://github.com/user-attachments/assets/4e6a4d56-3956-4515-b3d4-43eafac775f5" />


**Question 10**
---
<img width="1213" height="182" alt="image" src="https://github.com/user-attachments/assets/aa6373d0-09d1-49aa-9653-0b9f4d092686" />


```sql
DELETE From Doctors
WHERE specialization = 'Pediatrics'
    AND first_name = 'Michael';
```

**Output:**
<img width="1211" height="385" alt="image" src="https://github.com/user-attachments/assets/4969092b-d0c2-443d-9660-c5d0e3df6b98" />


## RESULT
Thus, the SQL queries to implement DML commands have been executed successfully.
