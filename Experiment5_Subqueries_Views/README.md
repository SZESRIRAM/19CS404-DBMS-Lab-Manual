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
SELECT COUNT(DISTINCT salesman_id) as COUNT
FROM orders;
```

**Output:**
<img width="383" height="303" alt="image" src="https://github.com/user-attachments/assets/a2837bcf-753b-4833-8c95-319f987b4f13" />


**Question 8**
---
<img width="1203" height="455" alt="image" src="https://github.com/user-attachments/assets/f5b0f16f-0eaa-4495-8b4d-9888bb390986" />


```sql
SELECT jdate, AVG(workhour) as "AVG(workhour)"
From employee1
GROUP BY jdate
HAVING AVG(workhour) < 10;
```

**Output:**
<img width="665" height="313" alt="image" src="https://github.com/user-attachments/assets/14032f04-eb60-49a3-a189-525a4b4b9a74" />


**Question 9**
---
<img width="1202" height="507" alt="image" src="https://github.com/user-attachments/assets/49d3fe42-98f5-4acc-b874-7ad37859625a" />


```sql
SELECT p.category_id, p.product_name, p.price as Price
FROM products p
JOIN (
    SELECT
    category_id,MAX(price) as Price
    FROM products
    GROUP BY category_id
    HAVING MAX(price) > 15
)m
ON p.category_id = m.category_id
AND p.price = m.Price;
```

**Output:**
<img width="852" height="382" alt="image" src="https://github.com/user-attachments/assets/74bbc01b-8ca5-4b38-8310-5099c6ac8cc3" />


**Question 10**
---
<img width="1220" height="502" alt="image" src="https://github.com/user-attachments/assets/00ecc128-c578-46d4-bccd-8b1904b4d1a2" />


```sql
SELECT age, AVG(income) AS "AVG(income)"
FROM employee
GROUP BY age
HAVING AVG(income) BETWEEN 300000 AND 500000
```

**Output:**

<img width="627" height="328" alt="image" src="https://github.com/user-attachments/assets/f71f8189-b6fc-4651-b1e0-3922f4e7b8d5" />



## RESULT
Thus, the SQL queries to implement subqueries and views have been executed successfully.
