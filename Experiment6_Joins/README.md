# Experiment 6: Joins

## AIM
To study and implement different types of joins.

## THEORY

SQL Joins are used to combine records from two or more tables based on a related column.

### 1. INNER JOIN
Returns records with matching values in both tables.

**Syntax:**
```sql
SELECT columns
FROM table1
INNER JOIN table2
ON table1.column = table2.column;
```

### 2. LEFT JOIN
Returns all records from the left table, and matched records from the right.

**Syntax:**

```sql
SELECT columns
FROM table1
LEFT JOIN table2
ON table1.column = table2.column;
```
### 3. RIGHT JOIN
Returns all records from the right table, and matched records from the left.

**Syntax:**

```sql
SELECT columns
FROM table1
RIGHT JOIN table2
ON table1.column = table2.column;
```
### 4. FULL OUTER JOIN
Returns all records when there is a match in either left or right table.

**Syntax:**

```sql
SELECT columns
FROM table1
FULL OUTER JOIN table2
ON table1.column = table2.column;
```

**Question 1**
--
<img width="1277" height="631" alt="image" src="https://github.com/user-attachments/assets/0397f17e-80d2-4483-8dce-d9b2b9081941" />


```sql
SELECT
    c.cust_name AS "Customer Name",
    c.city,
    s.name AS Salesman,
    s.commission
FROM customer c
INNER JOIN salesman s
ON c.salesman_id = s.salesman_id;
```

**Output:**

<img width="1247" height="812" alt="image" src="https://github.com/user-attachments/assets/536d8d65-5794-43b1-9dbc-bcbc83a6f47c" />


**Question 2**
---
<img width="1255" height="615" alt="image" src="https://github.com/user-attachments/assets/6535ebee-9510-435d-b11b-2f86366a2505" />


```sql
SELECT
    c.cust_name AS "Customer Name",
    c.city,
    s.name AS Salesman,
    s.city,
    s.commission
FROM customer c
INNER JOIN salesman s
ON c.salesman_id = s.salesman_id
WHERE c.city <> s.city
AND s.commission > 0.12;
```

**Output:**

<img width="1282" height="635" alt="image" src="https://github.com/user-attachments/assets/7ba76381-6244-4f5e-915e-bcf1d777a36f" />


**Question 3**
---
<img width="1223" height="782" alt="image" src="https://github.com/user-attachments/assets/7a7c1b81-975b-4dd3-a8ad-420d08a21310" />


```sql
SELECT
    c.cust_name,
    c.city,
    o.ord_no,
    o.ord_date,
    o.purch_amt AS "Order Amount",
    s.name,
    s.commission
FROM customer c
LEFT JOIN orders o
    ON c.customer_id = o.customer_id
LEFT JOIN salesman s
    ON o.salesman_id = s.salesman_id;
```

**Output:**

<img width="1241" height="781" alt="image" src="https://github.com/user-attachments/assets/75fbab99-ff01-40a6-b5ff-88962d127e4c" />


**Question 4**
---
<img width="1260" height="466" alt="image" src="https://github.com/user-attachments/assets/9ac8ca66-985f-4f3a-b55d-b797745e3be8" />


```sql
SELECT
    o.ord_no,
    o.ord_date,
    o.purch_amt,
    c.cust_name AS "Customer Name",
    c.grade,
    s.name AS Salesman,
    s.commission
FROM orders o
INNER JOIN customer c
    ON o.customer_id = c.customer_id
INNER JOIN salesman s
    ON o.salesman_id = s.salesman_id;
```

**Output:**

<img width="1273" height="782" alt="image" src="https://github.com/user-attachments/assets/a7c2d532-3fca-41f0-a6b6-7696d38ac9de" />


**Question 5**
---
<img width="1240" height="365" alt="image" src="https://github.com/user-attachments/assets/0826e072-77b8-479b-ab95-f21304c624ff" />


```sql
SELECT s.name
FROM salesman s
LEFT JOIN customer c
ON s.salesman_id = c.salesman_id
WHERE c.city = 'London';
```

**Output:**

<img width="562" height="472" alt="image" src="https://github.com/user-attachments/assets/ffed4256-cdbd-414f-b5a8-8a8cce6bb157" />


**Question 6**
---
<img width="1202" height="607" alt="image" src="https://github.com/user-attachments/assets/73a31044-c8ca-4043-babd-c711de83aceb" />


```sql
SELECT p.*
FROM patients p
INNER JOIN doctors d
ON p.doctor_id = d.doctor_id
WHERE d.first_name = 'John'
AND d.last_name = 'Smith';

```

**Output:**
<img width="1245" height="415" alt="image" src="https://github.com/user-attachments/assets/ee8e87ab-31e3-4a45-8e1b-6eb610aca6a9" />


**Question 7**
---
<img width="1137" height="340" alt="image" src="https://github.com/user-attachments/assets/79f6435d-fe83-4cd1-a1d3-618f3da35791" />


```sql
SELECT c.*
FROM customer c
LEFT JOIN salesman s
ON c.salesman_id = s.salesman_id
WHERE s.name = 'Mc Lyon';
```

**Output:**

<img width="1267" height="385" alt="image" src="https://github.com/user-attachments/assets/01154945-53cf-4f75-b676-03ac0471cb09" />


**Question 8**
---
<img width="1232" height="767" alt="image" src="https://github.com/user-attachments/assets/361ba51a-c777-4576-a010-88764a0751d0" />


```sql
SELECT
    o.ord_no,
    o.purch_amt,
    c.cust_name,
    c.city
FROM orders o
INNER JOIN customer c
ON o.customer_id = c.customer_id
WHERE o.purch_amt BETWEEN 500 AND 2000;
```

**Output:**
<img width="1232" height="480" alt="image" src="https://github.com/user-attachments/assets/34862e10-76bb-4f3f-9e4f-8260916bb0cd" />


**Question 9**
---
<img width="1067" height="597" alt="image" src="https://github.com/user-attachments/assets/5169cb07-4855-48fc-b2b1-01ccfd19af27" />


```sql
SELECT
    s.name AS Salesman,
    c.cust_name,
    c.city
FROM salesman s
INNER JOIN customer c
ON s.city = c.city;
```

**Output:**
<img width="1103" height="686" alt="image" src="https://github.com/user-attachments/assets/65d78503-00e0-4b7d-9d26-195ebaf77012" />


**Question 10**
---
<img width="1242" height="636" alt="image" src="https://github.com/user-attachments/assets/5dacb8f3-d0b7-45ba-9453-3b7ab4f5452b" />


```sql
SELECT c.cust_name, c.city, c.grade,
       s.name AS Salesman, s.city
FROM customer c
JOIN salesman s
ON c.salesman_id = s.salesman_id
WHERE c.grade < 300
ORDER BY c.customer_id;
```

**Output:**

<img width="1242" height="702" alt="image" src="https://github.com/user-attachments/assets/8187b41f-3238-4187-8ff8-7fd6f5b589b9" />


## RESULT
Thus, the SQL queries to implement different types of joins have been executed successfully.
