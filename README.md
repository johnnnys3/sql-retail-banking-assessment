# SQL Practical Assessment: Retail Banking Database

A timed MySQL 8 practical from the Blossom Academy data analytics programme: 30 questions, 2 hours, 100 marks. It starts by building the `BankingDB` schema and loading the supplied data, then answers business questions about branches, customers, accounts, loans and transactions.

## Skills demonstrated

| Section | Questions | SQL skills |
| --- | --- | --- |
| A: Database setup | Q1-Q6 | `CREATE DATABASE`, `CREATE TABLE` with primary keys and `NOT NULL` for five tables |
| B: Filtering | Q8-Q13 | `WHERE`, `IN`, `BETWEEN`, `LIKE`, `ORDER BY`, `LIMIT`, `YEAR()` |
| B: Aggregation | Q14-Q19 | `COUNT`, `SUM`, `AVG`, `ROUND`, `GROUP BY`, `HAVING` |
| B: Joins | Q20-Q24 | `JOIN`, `LEFT JOIN`, multi-table joins, `CONCAT`, `UPPER` |
| B: Subqueries and derived tables | Q25-Q29 (the script labels Q27-Q29) | scalar subqueries, `IN`, `EXISTS` / `NOT EXISTS`, derived tables |

## Data model

Five tables, all supplied as CSV files with the assessment (synthetic data):

| Table | Rows | Columns |
| --- | --- | --- |
| `Branches` | 120 | Branch_ID, Branch_Name, Region, City, Manager_Name |
| `Customers` | 180 | Customer_ID, First_Name, Last_Name, Gender, Date_of_Birth, Location, Occupation, Registration_Date, Customer_Segment |
| `Accounts` | 220 | Account_ID, Customer_ID, Account_Type, Account_Balance, Account_Status, Date_Opened, Branch_ID |
| `Loans` | 160 | Loan_ID, Customer_ID, Loan_Type, Loan_Amount, Interest_Rate, Loan_Term, Loan_Status, Loan_Date |
| `Transactions` | 1,200 | Transaction_ID, Account_ID, Transaction_Date, Transaction_Type, Transaction_Amount, Transaction_Channel, Transaction_Status, Merchant_Category |

## How to run

1. Start MySQL 8 and make sure `local_infile` is enabled if you load the CSVs with `LOAD DATA`, or use your client's table import wizard.
2. Run the schema part of `JOHNBELOVED_KESSIE_SQL_ASSESMENT.sql` (Q1-Q6) to create `BankingDB` and its tables.
3. Import the five CSV files into the matching tables.
4. Run the remaining blocks; each block is labelled `-- Qn` so it can be run on its own.

## Files

| File | Purpose |
| --- | --- |
| `JOHNBELOVED_KESSIE_SQL_ASSESMENT.sql` | My answers, in blocks labelled `-- Qn` (Q1-Q6, Q8-Q24 and Q27-Q29 are labelled) |
| `JOHNBELOVED KESSIE.pdf` | Submission copy |
| `SQL Practical Assessment – Retail Banking Database.docx` | The assessment brief |
| `Branches.csv`, `Customers.csv`, `Accounts.csv`, `Loans.csv`, `Transactions.csv` | Data supplied with the assessment |
