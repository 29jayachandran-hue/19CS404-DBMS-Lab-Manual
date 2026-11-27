# Experiment 4: Aggregate Functions, Group By and Having Clause

## AIM
To study and implement aggregate functions, GROUP BY, and HAVING clause with suitable examples.

## THEORY

### Aggregate Functions
These perform calculations on a set of values and return a single value.

- **MIN()** – Smallest value  
- **MAX()** – Largest value  
- **COUNT()** – Number of rows  
- **SUM()** – Total of values  
- **AVG()** – Average of values

**Syntax:**
```sql
SELECT AGG_FUNC(column_name) FROM table_name WHERE condition;
```
### GROUP BY
Groups records with the same values in specified columns.
**Syntax:**
```sql
SELECT column_name, AGG_FUNC(column_name)
FROM table_name
GROUP BY column_name;
```
### HAVING
Filters the grouped records based on aggregate conditions.
**Syntax:**
```sql
SELECT column_name, AGG_FUNC(column_name)
FROM table_name
GROUP BY column_name
HAVING condition;
```

**Question 1**
```
How many patients are there in each age group category (e.g., under 20, 20-30, 30-40, etc.)?
Sample table: Patients Table
```

**Output:**

<img width="590" height="676" alt="image" src="https://github.com/user-attachments/assets/631e8897-bb7b-4893-aa04-81771d94d58f" />

**Question 2**
```
What is the total number of appointments scheduled by each doctor?
Sample table:Appointments Table
```

**Output:**

<img width="500" height="801" alt="image" src="https://github.com/user-attachments/assets/9bc97568-41e7-4d66-a098-8666874bee01" />

**Question 3**
```
What is the most common time slot for appointments for each doctor?
Sample table:Appointments Table
```
**Output:**

<img width="762" height="807" alt="image" src="https://github.com/user-attachments/assets/26551cf9-f125-4bda-8dae-edf388c83947" />

**Question 4**
```
Write a SQL query to calculate total available amount of fruits that has a price greater than 0.5 . Return total Count. 
Note: Inventory attribute contains amount of fruits
Table: fruits
name        type
----------  ----------
id          INTEGER
name        TEXT
unit        TEXT
inventory   INTEGER
price       REAL
```
**Output:**

<img width="517" height="587" alt="image" src="https://github.com/user-attachments/assets/86b2939c-fed3-40fb-a2dc-04f6b3714aa3" />

**Question 5**
```
Write a SQL query to Calculate the average email length (in characters) for people who lives in Mumbai city
Table: customer
name        type
----------  ----------
id          INTEGER
name        TEXT   
city        TEXT
email       TEXT
phone       INTEGER
```
**Output:**

<img width="476" height="612" alt="image" src="https://github.com/user-attachments/assets/36f78511-7648-4f72-90a2-0743f55bac93" />

**Question 6**
```
Write a SQL query to return the total number of rows in the 'customer' table where the city is not Noida.
Sample table: customer
```

**Output:**

<img width="336" height="630" alt="image" src="https://github.com/user-attachments/assets/9c65b4f4-f524-4cbd-aeda-16cbec313c61" />


**Question 7**
```
Write a SQL query to find the total income of employees aged 40 or above.
Table: employee
name        type
----------  ----------
id          INTEGER
name        TEXT
age         INTEGER
city        TEXT
income      INTEGER
```

**Output:**

<img width="310" height="641" alt="image" src="https://github.com/user-attachments/assets/3cc649a9-87dd-4508-9ae7-21c4df2e8e82" />


**Question 8**
```
Write the SQL query that achieves the grouping of data by age, calculates the minimum income for each age group, and includes only those age groups where the minimum income is less than 400,000.
Sample table: employee
```
**Output:**

<img width="387" height="688" alt="image" src="https://github.com/user-attachments/assets/94c49f55-67e2-4c15-8904-be90604a18e0" />


**Question 9**
```
Which cities (addresses) in the "customer1" table have an average salary lesser than Rs. 15000
Sample table: customer1
```

**Output:**

<img width="472" height="832" alt="image" src="https://github.com/user-attachments/assets/65ebda9b-c589-412c-9b61-21bde2e40a3d" />

**Question 10**
```
Write the SQL query that achieves the grouping of data by occupation, calculates the total work hours for each occupation, and excludes occupations where the total work hour sum is not greater than 20.
Sample table: employee1
```
**Output:**

<img width="432" height="752" alt="image" src="https://github.com/user-attachments/assets/29299e12-4023-45bb-96e6-ab52a56b3435" />


## RESULT
Thus, the SQL queries to implement aggregate functions, GROUP BY, and HAVING clause have been executed successfully.
