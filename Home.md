# قاعدة بيانات ATM_DB

## نظرة عامة
تم تصميم قاعدة البيانات `ATM_DB` لإدارة العمليات المصرفية المرتبطة بأجهزة الصراف الآلي (ATM).  
تتضمن القاعدة معلومات عن البنوك، الآلات، العملاء، الحسابات، والمعاملات.  
يوفر هذا التوثيق شرحًا تفصيليًا لكل جدول في قاعدة البيانات مع العلاقات بين الجداول.

---

## الجداول

### 1. **البنوك (Banks)**
يخزن هذا الجدول بيانات البنوك المرتبطة بنظام الـ ATM.

| اسم العمود         | نوع البيانات       | القيود                  | الوصف                       |
|--------------------|-------------------|-------------------------|-----------------------------|
| `Bank_ID`         | `int`            | مفتاح أساسي، ترقيم تلقائي | معرف فريد للبنك             |
| `Bank_Name`       | `nvarchar(50)`   | فريد، غير فارغ          | اسم البنك                   |
| `Bank_Address`    | `nvarchar(50)`   | يمكن أن يكون فارغًا     | عنوان البنك                 |
| `Bank_Contact`    | `nvarchar(20)`   | يمكن أن يكون فارغًا     | بيانات الاتصال بالبنك        |

---

### 2. **الآلات (Machines)**
يمثل هذا الجدول أجهزة الصراف الآلي المرتبطة بالبنوك.

| اسم العمود         | نوع البيانات       | القيود                      | الوصف                           |
|--------------------|-------------------|-----------------------------|---------------------------------|
| `Machine_ID`      | `int`            | مفتاح أساسي، ترقيم تلقائي   | معرف فريد للجهاز              |
| `Machine_Name`    | `nvarchar(50)`   | فريد، غير فارغ              | اسم الجهاز                     |
| `Machine_Address` | `nvarchar(50)`   | يمكن أن يكون فارغًا         | عنوان الجهاز                   |
| `Machine_ManufDate`| `Date`           | يمكن أن يكون فارغًا         | تاريخ تصنيع الجهاز             |
| `Bank_ID_F`       | `int`            | مفتاح أجنبي (`Banks.Bank_ID`)| مرجع للبنك المرتبط بالجهاز     |

---

### 3. **العملاء (Customers)**
يخزن هذا الجدول معلومات العملاء.

| اسم العمود         | نوع البيانات       | القيود                      | الوصف                           |
|--------------------|-------------------|-----------------------------|---------------------------------|
| `Cust_ID`         | `int`            | مفتاح أساسي، ترقيم تلقائي   | معرف فريد للعميل              |
| `Cust_Name`       | `nvarchar(50)`   | فريد، غير فارغ              | اسم العميل                    |
| `Cust_Address`    | `nvarchar(50)`   | يمكن أن يكون فارغًا         | عنوان العميل                  |
| `Cust_Contact`    | `nvarchar(30)`   | يمكن أن يكون فارغًا         | بيانات الاتصال بالعميل         |

---

### 4. **الحسابات (Accounts)**
يحتوي هذا الجدول على معلومات الحسابات المرتبطة بالعملاء والبنوك.

| اسم العمود         | نوع البيانات       | القيود                      | الوصف                           |
|--------------------|-------------------|-----------------------------|---------------------------------|
| `Account_ID`      | `int`            | مفتاح أساسي، ترقيم تلقائي   | معرف فريد للحساب               |
| `Account_Number`  | `nvarchar(50)`   | فريد، غير فارغ              | رقم الحساب                     |
| `Account_Type`    | `nvarchar(10)`   | غير فارغ                    | نوع الحساب (مدخرات/جارٍ)       |
| `Bank_ID_F`       | `int`            | مفتاح أجنبي (`Banks.Bank_ID`)| مرجع للبنك                     |
| `Customer_ID_F`   | `int`            | مفتاح أجنبي (`Customers.Cust_ID`)| مرجع للعميل                |

---

### 5. **المعاملات (Transactions)**
يسجل هذا الجدول جميع المعاملات التي تتم عبر النظام.

| اسم العمود         | نوع البيانات       | القيود                      | الوصف                           |
|--------------------|-------------------|-----------------------------|---------------------------------|
| `Tran_ID`         | `int`            | مفتاح أساسي، ترقيم تلقائي   | معرف فريد للمعاملة            |
| `Tran_Type`       | `bit`            | غير فارغ                    | نوع المعاملة (1=إيداع، 0=سحب)  |
| `Tran_Amount`     | `decimal`        | غير فارغ                    | مبلغ المعاملة                 |
| `Tran_Date`       | `Date`           | يمكن أن يكون فارغًا         | تاريخ المعاملة                |
| `Machine_ID_F`    | `int`            | مفتاح أجنبي (`Machines.Machine_ID`)| مرجع للجهاز                |
| `Account_ID_F`    | `int`            | مفتاح أجنبي (`Accounts.Account_ID`)| مرجع للحساب                |

---

## العلاقات بين الجداول
- **Banks → Machines:** علاقة واحد إلى متعدد.
- **Banks → Accounts:** علاقة واحد إلى متعدد.
- **Customers → Accounts:** علاقة واحد إلى متعدد.
- **Machines → Transactions:** علاقة واحد إلى متعدد.
- **Accounts → Transactions:** علاقة واحد إلى متعدد.

---

## كود إنشاء قاعدة البيانات

```sql
use ATM_DB ;
Go 

Create Table Banks(
	Bank_ID int identity (1,1) primary key ,
	Bank_Name nvarchar(50) not null unique ,
	Bank_Address nvarchar(50) null ,
	Bank_Contact nvarchar (20) null 
);

Create Table Machines (
	Machine_ID int identity(1,1) primary key ,
	Machine_Name nvarchar(50) not null unique ,
	Machine_Address nvarchar(50) null ,
	Machine_ManufDate Date null ,
	Bank_ID_F int ,
	foreign key (Bank_ID_F) references Banks(Bank_ID)
);

Create Table Customers (
	Cust_ID int identity (1,1) primary key , 
	Cust_Name nvarchar (50) not null unique , 
	Cust_Address nvarchar (50) null , 
	Cust_Contact nvarchar (30) null , 
);

Create Table Accounts (
	Account_ID int identity (1,1) primary key ,
	Account_Number nvarchar (50) not null unique ,
	Account_Type nvarchar (10) not null ,
	Bank_ID_F int ,
	Customer_ID_F int ,
	foreign key (Bank_ID_F) references Banks(Bank_ID) ,
	foreign key (Customer_ID_F) references Customers(Cust_ID) 
);

Create Table Transactions (
	Tran_ID int identity (1,1) primary key , 
	Tran_Type bit not null, 
	Tran_Amount decimal not null,
	Tran_Date Date ,
	Machine_ID_F int , 
	Account_ID_F int , 
	foreign key (Machine_ID_F) references Machines(Machine_ID) ,
	foreign key (Account_ID_F) references Accounts (Account_ID)
);
