#My code for create a database and tables below 
`use ATM_DB ;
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

);`
