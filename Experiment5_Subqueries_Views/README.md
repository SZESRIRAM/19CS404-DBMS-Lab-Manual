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
<img width="613" height="653" alt="image" src="https://github.com/user-attachments/assets/0b636976-44fc-47e8-8d07-bc651205f13e" />


```sql
SELECT DATE(AppointmentDateTime) as AppointmentDate, COUNT(*) AS TotalAppointments
FROM Appointments
GROUP BY DATE(AppointmentDateTime);
```

**Output:**

<img width="777" height="632" alt="image" src="https://github.com/user-attachments/assets/75ccfd98-930f-4d56-a6ad-c135ad2c35f6" />


**Question 2**
---
<img width="993" height="658" alt="image" src="https://github.com/user-attachments/assets/a582d309-85dd-4a20-9640-148e2390b994" />


```sql
SELECT Medication, ROUND(AVG(CAST(Dosage AS REAL)),1) AS AvgDosage
FROM Prescriptions
GROUP BY Medication
ORDER BY Medication;
```

**Output:**

<img width="707" height="740" alt="image" src="https://github.com/user-attachments/assets/b45247ef-4171-4c46-8234-b25cb0e6b00c" />


**Question 3**
---
<img width="1015" height="682" alt="image" src="https://github.com/user-attachments/assets/5e7a5c28-9384-44ba-ada8-79a0c967d622" />


```sql
SELECT InsuranceCompany,ROUND(AVG(EndDate - StartDate),1) AS AvgCoverageDurationDays
FROM Insurance
GROUP BY InsuranceCompany
ORDER BY InsuranceCompany;
```

**Output:**

<img width="890" height="671" alt="image" src="https://github.com/user-attachments/assets/0e6d63fd-5b17-4387-8041-0675cb22eced" />


**Question 4**
---
<img width="701" height="450" alt="image" src="https://github.com/user-attachments/assets/c66dc9cb-b500-4e39-83e6-f25bddeae144" />


```sql
SELECT SUM(income) as total_income
FROM employee
WHERE age >= 40;
```

**Output:**

<img width="411" height="326" alt="image" src="https://github.com/user-attachments/assets/4f97de14-5222-46e0-9f8d-8aacd43c52bf" />


**Question 5**
---
<img width="986" height="481" alt="image" src="https://github.com/user-attachments/assets/a35e6e8e-7daf-4056-885b-75ba73a5e12b" />


```sql
SELECT COUNT(city) as COUNT
FROM customer
WHERE city <> 'Noida';
```

**Output:**
<img width="391" height="315" alt="image" src="https://github.com/user-attachments/assets/371a8996-fb63-4480-ab63-5e7efc55daad" />

**Question 6**
---
<img width="808" height="523" alt="image" src="https://github.com/user-attachments/assets/98aa527d-8a39-4da7-bf9b-41625e8a3bfb" />


```sql
SELECT SUM(inventory) as total
FROM fruits
WHERE unit = 'LB';
```

**Output:**

<img width="405" height="310" alt="image" src="https://github.com/user-attachments/assets/2493694f-4072-43bd-ae70-287bef4c9ca3" />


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
