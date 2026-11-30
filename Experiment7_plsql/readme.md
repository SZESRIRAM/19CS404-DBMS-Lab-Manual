# Experiment 7: PL/SQL – Variables, Control Structures and Loops

## AIM
To write and execute simple PL/SQL programs using variables, loops, and conditional statements.


## THEORY

PL/SQL, which stands for Procedural Language extensions to the Structured Query Language (SQL). It is a combination of SQL along with the procedural features of programming languages.

**Syntax:**
```sql
DECLARE 
   <declarations section> 
BEGIN 
   <executable command(s)>
EXCEPTION 
   <exception handling> 
END;
```

### Basic Components of PL/SQL Block:
- DECLARE: Section to declare variables and constants.
- BEGIN: The execution section that contains PL/SQL statements.
- EXCEPTION: Handles errors or exceptions that occur in the program.
- END: Marks the end of the PL/SQL block.

## PROGRAMS AND EXPECTED OUTPUT

### 1. Greatest of Two Numbers

```sql
SET SERVEROUTPUT ON

DECLARE
    a NUMBER := 45;
    b NUMBER := 80;
BEGIN
    IF a > b THEN
        DBMS_OUTPUT.PUT_LINE('Greater number is: ' || a);
    ELSIF b > a THEN
        DBMS_OUTPUT.PUT_LINE('Greater number is: ' || b);
    ELSE
        DBMS_OUTPUT.PUT_LINE('Both numbers are equal: ' || a);
    END IF;
END;
/
```

**Expected output**

<img width="228" height="177" alt="image" src="https://github.com/user-attachments/assets/2f580481-6162-4e6d-829e-a9a7b933ddf0" />


### 2. Sum of the First N Natural Numbers

```sql
SET SERVEROUTPUT ON

DECLARE
    n PLS_INTEGER := 10;
    i PLS_INTEGER := 1;
    total NUMBER := 0;
BEGIN
    WHILE i <= n LOOP
        total := total + i;
        i := i + 1;
    END LOOP;

    DBMS_OUTPUT.PUT_LINE(
        'Sum of first ' || n || ' natural numbers is: ' || total
    );
END;
/
```

**Expected output**

<img width="328" height="185" alt="image" src="https://github.com/user-attachments/assets/c260839b-ebd7-4c9b-9203-cfb744bd1f46" />


### 3. Fibonacci Series

```sql
SET SERVEROUTPUT ON

DECLARE
    n PLS_INTEGER := 7;
    current_term NUMBER := 0;
    next_term NUMBER := 1;
    following_term NUMBER;
    sequence_text VARCHAR2(32767);
BEGIN
    FOR i IN 1 .. n LOOP
        IF i > 1 THEN
            sequence_text := sequence_text || ', ';
        END IF;

        sequence_text := sequence_text || current_term;
        following_term := current_term + next_term;
        current_term := next_term;
        next_term := following_term;
    END LOOP;

    DBMS_OUTPUT.PUT_LINE('n = ' || n);
    DBMS_OUTPUT.PUT_LINE('Fibonacci sequence: ' || sequence_text);
END;
/
```

**Expected output**

<img width="323" height="161" alt="image" src="https://github.com/user-attachments/assets/8a44c786-fad2-44e3-8048-34a3425469ba" />


### 4. Reverse a Number

```sql
SET SERVEROUTPUT ON

DECLARE
    n NUMBER := 1535;
    remaining NUMBER := ABS(n);
    reversed NUMBER := 0;
BEGIN
    WHILE remaining > 0 LOOP
        reversed := reversed * 10 + MOD(remaining, 10);
        remaining := TRUNC(remaining / 10);
    END LOOP;

    DBMS_OUTPUT.PUT_LINE('n = ' || n);
    DBMS_OUTPUT.PUT_LINE('Reversed number is ' || (SIGN(n) * reversed));
END;
/
```

**Expected output**

<img width="342" height="126" alt="image" src="https://github.com/user-attachments/assets/0fbeae79-4762-493c-8efb-19c6fd1e73a8" />


### 5. Largest of Three Numbers

```sql
SET SERVEROUTPUT ON

DECLARE
    a NUMBER := 10;
    b NUMBER := 9;
    c NUMBER := 15;
    largest NUMBER;
BEGIN
    IF a >= b AND a >= c THEN
        largest := a;
    ELSIF b >= c THEN
        largest := b;
    ELSE
        largest := c;
    END IF;

    DBMS_OUTPUT.PUT_LINE('a = ' || a || ', b = ' || b || ', c = ' || c);
    DBMS_OUTPUT.PUT_LINE('Largest of three numbers is ' || largest);
END;
/
```

**Expected output**

<img width="332" height="115" alt="image" src="https://github.com/user-attachments/assets/c73722a4-c053-4064-a2d8-5ad17b932666" />

