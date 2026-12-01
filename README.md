
---
# Podstawy baz danych


dzień i godz zajęć: czw 18:30

nr zespołu: (np. 1)

**Autorzy:**
Karol Niedziela,
Jakub Strzałkowski,
Karol Zwyrtek

--- 

# 1.	Wymagania i funkcje systemu

(np. lista wymagań, doprecyzowanie wymagań, ,np. historyjki użytkownika, np. przypadki użycia itp.,)

# 2.	Baza danych

## Schemat bazy danych

<img width="800" height="582" alt="image" src="https://github.com/user-attachments/assets/3fbf3661-0483-40ff-bfe7-805b70a9edd6" />


## Opis poszczególnych tabel

**Customers**

```sql
CREATE TABLE Customers (
    CustomerID int  NOT NULL,
    Address varchar(128)  NOT NULL,
    City varchar(128)  NOT NULL,
    PostalCode varchar(16)  NOT NULL,
    Country varchar(128)  NOT NULL,
    Phone varchar(16)  NOT NULL,
    CONSTRAINT Customers_pk PRIMARY KEY  (CustomerID)
);
```

**Clients**

```sql
CREATE TABLE Clients (
    CustomerID int  NOT NULL,
    FirstName varchar(128)  NOT NULL,
    LastName varchar(128)  NOT NULL,
    CONSTRAINT Clients_pk PRIMARY KEY  (CustomerID)
);
```

**Companies**

```sql
CREATE TABLE Companies (
    CustomerID int  NOT NULL,
    CompanyName varchar(128)  NOT NULL,
    CONSTRAINT Companies_pk PRIMARY KEY  (CustomerID)
);
```

**Orders**

```sql
CREATE TABLE Orders (
    OrderID int  NOT NULL,
    CustomerID int  NOT NULL,
    OrderDate date  NOT NULL,
    RequiredDate date  NOT NULL,
    ShippedDate date  NULL,
    Freight money  NOT NULL,
    CONSTRAINT check1 CHECK (Freight >= 0),
    CONSTRAINT check2 CHECK (RequiredDate >= OrderDate),
    CONSTRAINT check3 CHECK (ShippedDate is Null or ShippedDate >= OrderDate),
    CONSTRAINT Orders_pk PRIMARY KEY  (OrderID)
);
```

**OrderDetails**

```sql
CREATE TABLE OrderDetails (
    OrderDetailID int  NOT NULL,
    OrderID int  NOT NULL,
    ProductID int  NOT NULL,
    FromStockQuantity int  NOT NULL,
    FromDemandsQuantity int  NOT NULL,
    UnitPrice money  NOT NULL,
    Discount decimal(3,2)  NOT NULL,
    CONSTRAINT OrderDetails_ak_1 UNIQUE (OrderID, ProductID),
    CONSTRAINT check12 CHECK (FromStockQuantity >= 0),
    CONSTRAINT check13 CHECK (FromDemandsQuantity >= 0),
    CONSTRAINT check14 CHECK (FromStockQuantity > 0 or FromDemandsQuantity > 0),
    CONSTRAINT check15 CHECK (UnitPrice > 0),
    CONSTRAINT check16 CHECK (Discount >= 0 and Discount <= 1),
    CONSTRAINT OrderDetails_pk PRIMARY KEY  (OrderDetailID)
);
```

**Products**

```sql
CREATE TABLE Products (
    ProductID int  NOT NULL,
    ProductName varchar(128)  NOT NULL,
    CategoryID int  NOT NULL,
    UnitsInStock int  NOT NULL,
    UnitPrice money  NOT NULL,
    TimePerUnit bigint  NOT NULL,
    CostPerUnit money  NOT NULL,
    CONSTRAINT check8 CHECK (UnitsInStock >= 0),
    CONSTRAINT check9 CHECK (UnitPrice > 0),
    CONSTRAINT check10 CHECK (TimePerUnit > 0),
    CONSTRAINT check11 CHECK (CostPerUnit > 0),
    CONSTRAINT Products_pk PRIMARY KEY  (ProductID)
);
```

**Categories**

```sql
CREATE TABLE Categories (
    CategoryID int  NOT NULL,
    CategoryName varchar(128)  NOT NULL,
    CONSTRAINT Categories_pk PRIMARY KEY  (CategoryID)
);
```

**Parts**

```sql
CREATE TABLE Parts (
    PartID int  NOT NULL,
    PartName varchar(128)  NOT NULL,
    CONSTRAINT Parts_pk PRIMARY KEY  (PartID)
);
```

**ProductDetails**

```sql
CREATE TABLE ProductDetails (
    ProductDetailID int  NOT NULL,
    ProductID int  NOT NULL,
    PartID int  NOT NULL,
    Quantity int  NOT NULL,
    CONSTRAINT ProductDetails_ak_1 UNIQUE (ProductID, PartID),
    CONSTRAINT check7 CHECK (Quantity > 0),
    CONSTRAINT ProductDetails_pk PRIMARY KEY  (ProductDetailID)
);
```

**Factories**

```sql
CREATE TABLE Factories (
    FactoryID int  NOT NULL,
    FactoryName varchar(128)  NOT NULL,
    ProductionTimePerWeek bigint  NOT NULL,
    CONSTRAINT check4 CHECK (ProductionTimePerWeek > 0),
    CONSTRAINT Factories_pk PRIMARY KEY  (FactoryID)
);
```

**Productions**

```sql
CREATE TABLE Productions (
    ProductionID int  NOT NULL,
    ProductID int  NOT NULL,
    Quantity int  NOT NULL,
    ProductionDate date  NOT NULL,
    FactoryID int  NOT NULL,
    CONSTRAINT check5 CHECK (Quantity > 0),
    CONSTRAINT Productions_pk PRIMARY KEY  (ProductionID)
);
```

**Demands**

```sql
CREATE TABLE Demands (
    DemandID int  NOT NULL,
    OrderDetailID int  NOT NULL,
    ProductID int  NOT NULL,
    Quantity int  NOT NULL,
    ProductionDate date  NOT NULL,
    FactoryID int  NOT NULL,
    CONSTRAINT Demands_ak_1 UNIQUE (OrderDetailID),
    CONSTRAINT check6 CHECK (Quantity > 0),
    CONSTRAINT Demands_pk PRIMARY KEY  (DemandID)
);
```

# 3.  Widoki, procedury/funkcje, triggery 


## Widoki

(dla każdego widoku należy wkleić kod polecenia definiującego widok wraz z komentarzem)

```sql
crete or alter view vw_abc 
as
select a from tab1
```


## Procedury/funkcje

(dla każdej procedury/funkcji należy wkleić kod polecenia definiującego procedurę wraz z komentarzem)

```sql
-- ...
```

## Triggery

(dla każdego triggera należy wkleić kod polecenia definiującego trigger wraz z komentarzem)

```sql
-- ...
```


# 4. Inne

(informacja o sposobie wygenerowania danych, uprawnienia …)
