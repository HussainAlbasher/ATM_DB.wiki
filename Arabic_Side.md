# ATM_DB Database

## نظرة عامة  
قاعدة البيانات `ATM_DB` تم تصميمها لإدارة العمليات البنكية المتعلقة بأنظمة الصراف الآلي (ATM).  
تتضمن القاعدة معلومات عن البنوك، الآلات، العملاء، الحسابات، والمعاملات.  
تم تصميم وتنفيذ هذه القاعدة بواسطة **حسين البشير** باستخدام أفضل الممارسات في تصميم قواعد البيانات.

---

## الجداول

### 1. البنوك (Banks)  
يخزن هذا الجدول بيانات البنوك المرتبطة بالنظام.

| اسم العمود       | نوع البيانات         | القيود                        | الوصف                          |
|------------------|----------------------|-------------------------------|--------------------------------|
| `Bank_ID`        | `int`               | المفتاح الأساسي، زيادة تلقائية | رقم تعريف فريد للبنك          |
| `Bank_Name`      | `nvarchar(50)`      | فريد، غير فارغ                | اسم البنك                     |
| `Bank_Address`   | `nvarchar(50)`      | قابل للإفراغ                  | عنوان البنك                   |
| `Bank_Contact`   | `nvarchar(20)`      | قابل للإفراغ                  | تفاصيل الاتصال بالبنك         |

---

### 2. الآلات (Machines)  
يمثل هذا الجدول آلات الصراف الآلي المرتبطة بالبنوك.

| اسم العمود       | نوع البيانات         | القيود                        | الوصف                          |
|------------------|----------------------|-------------------------------|--------------------------------|
| `Machine_ID`     | `int`               | المفتاح الأساسي، زيادة تلقائية | رقم تعريف فريد للآلة          |
| `Machine_Name`   | `nvarchar(50)`      | فريد، غير فارغ                | اسم الآلة                     |
| `Machine_Address`| `nvarchar(50)`      | قابل للإفراغ                  | عنوان الآلة                   |
| `Machine_ManufDate` | `Date`           | قابل للإفراغ                  | تاريخ تصنيع الآلة             |
| `Bank_ID_F`      | `int`               | مفتاح أجنبي (`Banks.Bank_ID`) | مرجع إلى البنك المرتبط         |

---

### 3. العملاء (Customers)  
يخزن هذا الجدول معلومات العملاء.

| اسم العمود       | نوع البيانات         | القيود                        | الوصف                          |
|------------------|----------------------|-------------------------------|--------------------------------|
| `Cust_ID`        | `int`               | المفتاح الأساسي، زيادة تلقائية | رقم تعريف فريد للعميل         |
| `Cust_Name`      | `nvarchar(50)`      | فريد، غير فارغ                | اسم العميل                    |
| `Cust_Address`   | `nvarchar(50)`      | قابل للإفراغ                  | عنوان العميل                  |
| `Cust_Contact`   | `nvarchar(30)`      | قابل للإفراغ                  | تفاصيل الاتصال بالعميل        |

---

### 4. الحسابات (Accounts)  
يتضمن هذا الجدول معلومات عن الحسابات المرتبطة بالعملاء والبنوك.

| اسم العمود       | نوع البيانات         | القيود                        | الوصف                          |
|------------------|----------------------|-------------------------------|--------------------------------|
| `Account_ID`     | `int`               | المفتاح الأساسي، زيادة تلقائية | رقم تعريف فريد للحساب         |
| `Account_Number` | `nvarchar(50)`      | فريد، غير فارغ                | رقم الحساب                    |
| `Account_Type`   | `nvarchar(10)`      | غير فارغ                      | نوع الحساب (مثل توفير أو جاري) |
| `Bank_ID_F`      | `int`               | مفتاح أجنبي (`Banks.Bank_ID`) | مرجع إلى البنك المرتبط         |
| `Customer_ID_F`  | `int`               | مفتاح أجنبي (`Customers.Cust_ID`) | مرجع إلى العميل المرتبط       |

---

### 5. المعاملات (Transactions)  
يسجل هذا الجدول جميع المعاملات التي يتم تنفيذها عبر النظام.

| اسم العمود       | نوع البيانات         | القيود                        | الوصف                          |
|------------------|----------------------|-------------------------------|--------------------------------|
| `Tran_ID`        | `int`               | المفتاح الأساسي، زيادة تلقائية | رقم تعريف فريد للمعاملة       |
| `Tran_Type`      | `bit`               | غير فارغ                      | نوع المعاملة (1 = إيداع، 0 = سحب) |
| `Tran_Amount`    | `decimal`           | غير فارغ                      | مبلغ المعاملة                 |
| `Tran_Date`      | `Date`              | قابل للإفراغ                  | تاريخ المعاملة                |
| `Machine_ID_F`   | `int`               | مفتاح أجنبي (`Machines.Machine_ID`) | مرجع إلى الآلة المرتبطة        |
| `Account_ID_F`   | `int`               | مفتاح أجنبي (`Accounts.Account_ID`) | مرجع إلى الحساب المرتبط       |

---

## العلاقات بين الجداول
- **البنوك → الآلات:** علاقة واحد إلى متعدد.  
- **البنوك → الحسابات:** علاقة واحد إلى متعدد.  
- **العملاء → الحسابات:** علاقة واحد إلى متعدد.  
- **الآلات → المعاملات:** علاقة واحد إلى متعدد.  
- **الحسابات → المعاملات:** علاقة واحد إلى متعدد.  

---

## نص SQL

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
