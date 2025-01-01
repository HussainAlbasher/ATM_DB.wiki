# ATM_DB Database

## Overview
The `ATM_DB` database is designed to manage banking operations related to ATM (Automated Teller Machine) systems.  
It includes information about banks, machines, customers, accounts, and transactions.  
This database was designed and implemented by **Hussain Albasher** using best practices in database design.  
## ERD
![ERD](https://github.com/HussainAlbasher/ATM_DB/blob/main/Screenshot%202025-01-01%20103235.png)

---

## Tables

### 1. **Banks**
This table stores data about the banks associated with the ATM system.

| Column Name        | Data Type         | Constraints               | Description                   |
|--------------------|-------------------|---------------------------|-------------------------------|
| `Bank_ID`          | `int`            | Primary Key, Auto Increment | Unique identifier for the bank |
| `Bank_Name`        | `nvarchar(50)`   | Unique, Not Null          | Name of the bank              |
| `Bank_Address`     | `nvarchar(50)`   | Nullable                  | Address of the bank           |
| `Bank_Contact`     | `nvarchar(20)`   | Nullable                  | Contact details of the bank   |

---

### 2. **Machines**
This table represents ATM machines associated with banks.

| Column Name        | Data Type         | Constraints                   | Description                       |
|--------------------|-------------------|-------------------------------|-----------------------------------|
| `Machine_ID`       | `int`            | Primary Key, Auto Increment   | Unique identifier for the machine |
| `Machine_Name`     | `nvarchar(50)`   | Unique, Not Null              | Name of the machine               |
| `Machine_Address`  | `nvarchar(50)`   | Nullable                      | Address of the machine            |
| `Machine_ManufDate`| `Date`           | Nullable                      | Manufacturing date of the machine |
| `Bank_ID_F`        | `int`            | Foreign Key (`Banks.Bank_ID`) | Reference to the associated bank  |

---

### 3. **Customers**
This table stores information about customers.

| Column Name        | Data Type         | Constraints                   | Description                       |
|--------------------|-------------------|-------------------------------|-----------------------------------|
| `Cust_ID`          | `int`            | Primary Key, Auto Increment   | Unique identifier for the customer |
| `Cust_Name`        | `nvarchar(50)`   | Unique, Not Null              | Name of the customer              |
| `Cust_Address`     | `nvarchar(50)`   | Nullable                      | Address of the customer           |
| `Cust_Contact`     | `nvarchar(30)`   | Nullable                      | Contact details of the customer   |

---

### 4. **Accounts**
This table contains information about accounts linked to customers and banks.

| Column Name        | Data Type         | Constraints                   | Description                       |
|--------------------|-------------------|-------------------------------|-----------------------------------|
| `Account_ID`       | `int`            | Primary Key, Auto Increment   | Unique identifier for the account |
| `Account_Number`   | `nvarchar(50)`   | Unique, Not Null              | Account number                    |
| `Account_Type`     | `nvarchar(10)`   | Not Null                      | Type of account (e.g., Savings, Checking) |
| `Bank_ID_F`        | `int`            | Foreign Key (`Banks.Bank_ID`) | Reference to the associated bank  |
| `Customer_ID_F`    | `int`            | Foreign Key (`Customers.Cust_ID`) | Reference to the associated customer |

---

### 5. **Transactions**
This table records all transactions performed through the system.

| Column Name        | Data Type         | Constraints                   | Description                       |
|--------------------|-------------------|-------------------------------|-----------------------------------|
| `Tran_ID`          | `int`            | Primary Key, Auto Increment   | Unique identifier for the transaction |
| `Tran_Type`        | `bit`            | Not Null                      | Transaction type (1 = Deposit, 0 = Withdrawal) |
| `Tran_Amount`      | `decimal`        | Not Null                      | Amount of the transaction         |
| `Tran_Date`        | `Date`           | Nullable                      | Date of the transaction           |
| `Machine_ID_F`     | `int`            | Foreign Key (`Machines.Machine_ID`) | Reference to the associated machine |
| `Account_ID_F`     | `int`            | Foreign Key (`Accounts.Account_ID`) | Reference to the associated account |

---

## Relationships Between Tables
- **Banks → Machines:** One-to-Many relationship.
- **Banks → Accounts:** One-to-Many relationship.
- **Customers → Accounts:** One-to-Many relationship.
- **Machines → Transactions:** One-to-Many relationship.
- **Accounts → Transactions:** One-to-Many relationship.

---

## SQL Script

```sql
USE ATM_DB;
GO

CREATE TABLE Banks (
    Bank_ID INT IDENTITY(1,1) PRIMARY KEY,
    Bank_Name NVARCHAR(50) NOT NULL UNIQUE,
    Bank_Address NVARCHAR(50) NULL,
    Bank_Contact NVARCHAR(20) NULL
);

CREATE TABLE Machines (
    Machine_ID INT IDENTITY(1,1) PRIMARY KEY,
    Machine_Name NVARCHAR(50) NOT NULL UNIQUE,
    Machine_Address NVARCHAR(50) NULL,
    Machine_ManufDate DATE NULL,
    Bank_ID_F INT,
    FOREIGN KEY (Bank_ID_F) REFERENCES Banks(Bank_ID)
);

CREATE TABLE Customers (
    Cust_ID INT IDENTITY(1,1) PRIMARY KEY,
    Cust_Name NVARCHAR(50) NOT NULL UNIQUE,
    Cust_Address NVARCHAR(50) NULL,
    Cust_Contact NVARCHAR(30) NULL
);

CREATE TABLE Accounts (
    Account_ID INT IDENTITY(1,1) PRIMARY KEY,
    Account_Number NVARCHAR(50) NOT NULL UNIQUE,
    Account_Type NVARCHAR(10) NOT NULL,
    Bank_ID_F INT,
    Customer_ID_F INT,
    FOREIGN KEY (Bank_ID_F) REFERENCES Banks(Bank_ID),
    FOREIGN KEY (Customer_ID_F) REFERENCES Customers(Cust_ID)
);

CREATE TABLE Transactions (
    Tran_ID INT IDENTITY(1,1) PRIMARY KEY,
    Tran_Type BIT NOT NULL,
    Tran_Amount DECIMAL NOT NULL,
    Tran_Date DATE NULL,
    Machine_ID_F INT,
    Account_ID_F INT,
    FOREIGN KEY (Machine_ID_F) REFERENCES Machines(Machine_ID),
    FOREIGN KEY (Account_ID_F) REFERENCES Accounts(Account_ID)
);
