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
--
<img width="1183" height="593" alt="image" src="https://github.com/user-attachments/assets/a86334ff-f737-4d04-9f1d-c0f2561b7425" />



```sql
SELECT * FROM Employee
WHERE age < (
    SELECT AVG(age) FROM Employee
    WHERE income > 1000000
);
```

**Output:**

<img width="1256" height="425" alt="image" src="https://github.com/user-attachments/assets/01cd4b66-2380-4e3c-9ab2-4e1b6af13f72" />



**Question 2**
---
<img width="1225" height="512" alt="image" src="https://github.com/user-attachments/assets/00826346-edad-41ad-b23f-d5376c021043" />



```sql
SELECT ord_no, purch_amt, ord_date, customer_id, salesman_id
FROM orders
WHERE salesman_id IN (
    SELECT salesman_id FROM salesman
    WHERE city = 'New York'
);
```

**Output:**

<img width="1255" height="447" alt="image" src="https://github.com/user-attachments/assets/d316dc5c-593c-4c38-98c7-6059793e5bf9" />



**Question 3**
---
<img width="1017" height="522" alt="image" src="https://github.com/user-attachments/assets/5d635683-2352-468d-9d55-a1f968944c8b" />



```sql
SELECT * FROM customer
WHERE customer_id = (
    SELECT salesman_id - 2001
    FROM salesman
    WHERE name = 'Mc Lyon'
);
```

**Output:**

<img width="890" height="671" alt="image" src="https://github.com/user-attachments/assets/0e6d63fd-5b17-4387-8041-0675cb22eced" />


**Question 4**
---
<img width="1102" height="536" alt="image" src="https://github.com/user-attachments/assets/0e8f7ed1-9e7d-465e-9a33-9ef53fe261ad" />



```sql
SELECT * FROM customer
WHERE city != (
    SELECT city FROM customer
    WHERE id = (SELECT MAX(id) FROM customer)
);
```

**Output:**

<img width="1230" height="417" alt="image" src="https://github.com/user-attachments/assets/d865b7f6-49e7-4733-9575-0e5676758480" />



**Question 5**
---
<img width="971" height="677" alt="image" src="https://github.com/user-attachments/assets/9637ccd8-5eeb-4091-9767-3ccbe60b07d3" />



```sql
SELECT * FROM CUSTOMERS
WHERE SALARY > 4500;
```

**Output:**
<img width="1211" height="422" alt="image" src="https://github.com/user-attachments/assets/ae0c4205-285a-423d-a4b6-f8450d785090" />


**Question 6**
---
<img width="1142" height="532" alt="image" src="https://github.com/user-attachments/assets/8f8b55b8-dbfd-444e-9d17-5e25505ae206" />



```sql
SELECT name, city FROM customer
WHERE city IN (
    SELECT city FROM customer
    WHERE id IN (3, 7)
);
```

**Output:**
<img width="651" height="422" alt="image" src="https://github.com/user-attachments/assets/5abcb608-be67-479a-8547-cef092b91bbd" />



**Question 7**
---
<img width="933" height="505" alt="image" src="https://github.com/user-attachments/assets/488cac4f-eb79-419a-be72-8e28b67d7aa7" />


```sql
SELECT ord_no, purch_amt, ord_date, customer_id, salesman_id
FROM orders
WHERE salesman_id IN (
    SELECT salesman_id FROM salesman
    WHERE city = 'New York'
);
```

**Output:**
<img width="1270" height="496" alt="image" src="https://github.com/user-attachments/assets/05a5df94-b30a-48e3-8d16-77097eeffef9" />



**Question 8**
---
<img width="1240" height="621" alt="image" src="https://github.com/user-attachments/assets/b3ad84cc-8ad3-4568-9b2a-5e868a31f490" />



```sql
SELECT * FROM Grades g
WHERE grade = (
    SELECT MAX(grade) FROM Grades
    WHERE subject = g.subject
);
```

**Output:**
<img width="1252" height="382" alt="image" src="https://github.com/user-attachments/assets/7f16ff03-6b2c-4467-a05f-7488b79f86c2" />



**Question 9**
---


<img width="1067" height="668" alt="image" src="https://github.com/user-attachments/assets/d3596af5-2f4a-4ee9-9a73-b52b0a7504d7" />


```sql
SELECT * FROM CUSTOMERS
WHERE SALARY < 2500;
```

**Output:**
<img width="1202" height="450" alt="image" src="https://github.com/user-attachments/assets/56d981a3-a4c0-4890-9abb-aeee3954a18d" />



**Question 10**
---
<img width="1160" height="651" alt="image" src="https://github.com/user-attachments/assets/4cf93b3d-2f2c-48a3-9060-679dd172e77e" />



```sql
SELECT * FROM Employee
WHERE age < (
    SELECT AVG(age) FROM Employee
    WHERE income > 250000
);
```

**Output:**

<img width="1252" height="515" alt="image" src="https://github.com/user-attachments/assets/5a68f4d7-c3b1-43b5-b3b0-aa99bd8ffc27" />




## RESULT
Thus, the SQL queries to implement subqueries and views have been executed successfully.
