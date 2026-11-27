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
```
Write a SQL statement to increase the salary of employees under the department 40, 90 and 110 according to the company rules.
Salary will be increased by 25% for the department 40, 15% for department 90 and 10% for the department 110 and the rest of the departments will remain same.
Employees table
---------------
employee_id
first_name
last_name
email
phone_number
hire_date
job_id
salary
commission_pct
manager_id
department_id
```

**Output:**
<img width="1245" height="862" alt="image" src="https://github.com/user-attachments/assets/422559bd-8946-4553-9d56-40138c6fe4fb" />


**Question 2**
```
Write a SQL query to reduce the reorder level by 30% where cost price is more than 50 and quantity in stock is less than 100 in the products table.
Products Table 
name          type       
----------    ---------- 
product_id     INT PRIMARY KEY        
product_name   VARCHAR(10) 
category       VARCHAR(50) 
cost_price     DECIMAL(10) 
sell_price     DECIMAL(10) 
reorder_lvl    INT        
quantity       INT        
supplier_id    INT   
```

**Output:**
<img width="1242" height="812" alt="image" src="https://github.com/user-attachments/assets/d108187c-4926-48d7-bd0e-856dabb1c32e" />


**Question 3**
```
Decrease the reorder level by 30 percent where the product name contains 'cream' and quantity in stock is higher than reorder level in the products table.
PRODUCTS TABLE
name               type
-----------------  ---------------
product_id         INT
product_name       VARCHAR(100)
category           VARCHAR(50)
cost_price         DECIMAL(10,2)
sell_price         DECIMAL(10,2)
reorder_lvl        INT
quantity           INT
supplier_id        INT
```

**Output:**
<img width="1247" height="850" alt="image" src="https://github.com/user-attachments/assets/3c1f87a9-9879-4377-8c41-7267c91682a6" />


**Question 4**
```
Write a SQL statement to Update the per_unit_price to 25 and total_price accordingly in purchases table where purchase_date is '2022-08-15' and product_id is 12.
```

**Output:**
<img width="1270" height="843" alt="image" src="https://github.com/user-attachments/assets/f1cf79c9-e5ed-4181-9dff-22b1b9f8b9a2" />


**Question 5**
```
Write a SQL statement to Update the address to '58 Lakeview, Magnolia' where supplier ID is 5 in the suppliers table.
Suppliers Table 
name               type
-----------------  ---------------
supplier_id        INT
supplier_name      VARCHAR(100)
contact_person     VARCHAR(100)
phone_number       VARCHAR(20)
email              VARCHAR(100)
address            VARCHAR(250)
```

**Output:**
<img width="1247" height="757" alt="image" src="https://github.com/user-attachments/assets/7fc48e3b-eb8d-4858-bcd4-7fd148384eeb" />


**Question 6**
```
Write a SQL query to Delete customers from 'customer' table where 'CUST_NAME' contains the substring 'Holmes'.
Sample table: Customer
+-----------+-------------+-------------+--------------+--------------+-------+-------------+-------------+-------------+---------------+--------------+------------+  
|CUST_CODE  | CUST_NAME   | CUST_CITY   | WORKING_AREA | CUST_COUNTRY | GRADE | OPENING_AMT | RECEIVE_AMT | PAYMENT_AMT |OUTSTANDING_AMT| PHONE_NO     | AGENT_CODE |
+-----------+-------------+-------------+--------------+--------------+-------+-------------+-------------+-------------+---------------+--------------+------------+
| C00013    | Holmes      | London      | London       | UK           |     2 |     6000.00 |     5000.00 |     7000.00 |       4000.00 | BBBBBBB      | A003       |
| C00001    | Micheal     | New York    | New York     | USA          |     2 |     3000.00 |     5000.00 |     2000.00 |       6000.00 | CCCCCCC      | A008       |
| C00020    | Albert      | New York    | New York     | USA          |     3 |     5000.00 |     7000.00 |     6000.00 |       6000.00 | BBBBSBB      | A008       |
```

**Output:**
<img width="1277" height="857" alt="image" src="https://github.com/user-attachments/assets/a6389851-315d-4162-8820-549c578c3c73" />

**Question 7**
```
Write a SQL query to Delete customers from 'customer' table where 'OPENING_AMT' is between 4000 and 6000.
Sample table: Customer
+-----------+-------------+-------------+--------------+--------------+-------+-------------+-------------+-------------+---------------+--------------+------------+  
|CUST_CODE  | CUST_NAME   | CUST_CITY   | WORKING_AREA | CUST_COUNTRY | GRADE | OPENING_AMT | RECEIVE_AMT | PAYMENT_AMT |OUTSTANDING_AMT| PHONE_NO     | AGENT_CODE |
+-----------+-------------+-------------+--------------+--------------+-------+-------------+-------------+-------------+---------------+--------------+------------+
| C00013    | Holmes      | London      | London       | UK           |     2 |     6000.00 |     5000.00 |     7000.00 |       4000.00 | BBBBBBB      | A003       |
| C00001    | Micheal     | New York    | New York     | USA          |     2 |     3000.00 |     5000.00 |     2000.00 |       6000.00 | CCCCCCC      | A008       |
| C00020    | Albert      | New York    | New York     | USA          |     3 |     5000.00 |     7000.00 |     6000.00 |       6000.00 | BBBBSBB      | A008       |
```

**Output:**
<img width="1290" height="336" alt="image" src="https://github.com/user-attachments/assets/db1dc293-8b59-4e72-a2dd-92f797eafb4b" />
<img width="1282" height="413" alt="image" src="https://github.com/user-attachments/assets/6dd75b6b-fd64-44cc-8ffd-e329143594d0" />


**Question 8**
```
Write a SQL query to Delete a Specific Surgery which was made on 28th Feb 2024.
Sample table: Surgeries
attributes: surgery_id, patient_id, surgeon_id, surgery_date
```

**Output:**
<img width="875" height="672" alt="image" src="https://github.com/user-attachments/assets/53f52012-dc25-4e8c-a786-9f835deeeff5" />

**Question 9**
```
Write a SQL query to delete a doctor from Doctors table whose Specialization is 'Pediatrics' and First name is 'Michael'.
Sample table: Doctors
attributes : doctor_id, first_name, last_name, specialization
```

**Output:**
<img width="842" height="622" alt="image" src="https://github.com/user-attachments/assets/19594200-7b20-4541-aae9-7f23b817d239" />


**Question 10**
Write a SQL query to Delete All Doctors whose ID ranges from 2 to 4.
Sample table: Doctors
attributes : doctor_id, first_name, last_name, specialization

**Output:**
<img width="837" height="860" alt="image" src="https://github.com/user-attachments/assets/c9f4a59b-525a-4a8f-b369-aef880a673d1" />


## RESULT
Thus, the SQL queries to implement DML commands have been executed successfully.
