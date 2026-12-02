
---
# Podstawy baz danych


Dzień i godz. zajęć: czw 18:30

Nr zespołu: 6

**Autorzy:** <br>
Karol Niedziela, <br>
Jakub Strzałkowski, <br>
Karol Zwyrtek <br>

<a href='https://github.com/ornitologkarol/Shop-Data-Base-Project'>Repozytorium na GitHub</a>

--- 

# 1.	Wymagania i funkcje systemu

Baza danych firmy produkującej i sprzedającej meble, stanowiące wyposażenie pomieszczeń ze sprzętem komputerowym. Produkty są produkowane przez firmę z części. Klient (zarówno firma, jak i klient indywidualny) może składać zamówienia na produkty dostępne w magazynie, a także na produkty aktualnie niedostępne, z oszacowanym czasem produkcji. Zakładamy, że liczba posiadanych części jest nieograniczona (sposób dostawy części leży poza problematyką rozważanej bazy danych). Produkcja, bardziej niż przez liczbę dostępnych części, uwarunkowana jest przez moc przerobową (ProductionTimePerWeek). Nowe produkty wytwarzane są na bieżąco. Gdy pojawia się zamówienie, sprawdzana jest dostępność produktów w magazynie. Jeżeli liczba danego produktu w zamówieniu przekracza stan magazynowy, sprawdzane są daty planowanej produkcji owego produktu i w ten sposób sprawdza się, na kiedy zamówienie byłoby gotowe. Jeżeli natomiast liczba zamówionego produktu jest większa nawet niż łączna liczba owego produktu zaplanowana do produkcji, wówczas do planu dodawana jest odpowiednia liczba sztuk produktu. Skutkuje to przeciążeniem produkcji, zatem odbywa się to kosztem przesunięcia części zaplanowanej produkcji innych artykułów. Szczegóły działania zawarte są w opisie tabeli Demands.

Klienci indywidualni i firmy rozdzieleni są na dwie tabele (Clients, Companies). Wspólne informacje dla obu grup znajdują się w tabeli Customers.

Koszt każdego produktu określony jest przez sumę kosztu wszystkich jego części, powiększoną o koszt produkcji. Dodatkowo każdy produkt ma określony czas produkcji. Suma czasów produkcji wszystkich produkowanych produktów (standardowo lub na zlecenie) w każdym tygodniu musi być mniejsza od tygodniowej mocy przerobowej zawartej w tabeli Factories.

# 2.	Baza danych

## Schemat bazy danych

<img width="870" height="651" alt="Schemat bazy danych" src="https://github.com/user-attachments/assets/27160615-caa7-47ed-a9fc-0a5561d05342" />

## Opis poszczególnych tabel

**Customers**

W tabeli Customers przechowywane są dane adresowe i kontaktowe wszystkich klientów.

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

Klienci mogą być klientami indywidualnymi albo firmami. Jeśli mamy do czynienia z klientem indywidualnym, to jego CustomerID pojawi się w tabeli Clients. 



 Klienci indywidualni dodatkowo posiadają imię i nazwisko.

```sql
CREATE TABLE Clients (
    CustomerID int  NOT NULL,
    FirstName varchar(128)  NOT NULL,
    LastName varchar(128)  NOT NULL,
    CONSTRAINT Clients_pk PRIMARY KEY  (CustomerID)
);
```

**Companies**

Jeśli klient nie jest klientem indywidualnym, tylko firmą, to jego CustomerID pojawi się w tabeli Companies. 



 Firmy dodatkowo posiadają nazwę firmy.
```sql
CREATE TABLE Companies (
    CustomerID int  NOT NULL,
    CompanyName varchar(128)  NOT NULL,
    CONSTRAINT Companies_pk PRIMARY KEY  (CustomerID)
);
```

**Orders**

Zamówienie może być składane przez klienta (Customers). Posiada pole RequiredDate, które określa ostateczny możliwy termin wysyłki. ShippedDate przyjmuje wartość NULL do momentu wysłania zamówienia.
Tabela zawiera następujące informacje: datę zamówienia (OrderDate), ostateczny możliwy termin wysyłki (RequiredDate), rzeczywistą datę wysyłki (ShippedDate), koszt wysyłki (Freight).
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

OrderDetails łączy zamówienia z produktami. Część zamawianego produktu może zostać pobrana bezpośrednio z magazynu. Pozostała część pobierana jest z tabeli Demands. 




Tabela zawiera informacje o liczbie sztuk produktu pobranego z magazynu (FromStockQuantity), liczbie sztuk produktu, który zlecono do produkcji (FromDemandsQuantity), cenie jednostkowej (UnitPrice) oraz wartości ewentualnego rabatu (Discount).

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


Tabela Products zawiera podstawowe informacje o produkcie – nazwę, informację o koszcie produkcji (ProductionCostPerUnit) i czasie produkcji (TimePerUnit) jednej sztuki oraz informację o liczbie sztuk w magazynie (UnitsInStock).

```sql
CREATE TABLE Products (
    ProductID int  NOT NULL,
    ProductName varchar(128)  NOT NULL,
    CategoryID int  NOT NULL,
    UnitsInStock int  NOT NULL,
    UnitPrice money  NOT NULL,
    TimePerUnit bigint  NOT NULL,
    ProductionCostPerUnit money  NOT NULL,
    CONSTRAINT check8 CHECK (UnitsInStock >= 0),
    CONSTRAINT check9 CHECK (UnitPrice > 0),
    CONSTRAINT check10 CHECK (TimePerUnit > 0),
    CONSTRAINT check11 CHECK (CostPerUnit > 0),
    CONSTRAINT Products_pk PRIMARY KEY  (ProductID)
);
```

**Categories**

Kategorie powiązane są z tabelą Products, dzięki czemu każdy produkt należy do jakiejś kategorii, np. biuro, szkoła, dom.


```sql
CREATE TABLE Categories (
    CategoryID int  NOT NULL,
    CategoryName varchar(128)  NOT NULL,
    CONSTRAINT Categories_pk PRIMARY KEY  (CategoryID)
);
```

**Parts**

Tabela Parts podaje informacje o części – na potrzeby tego projektu zakładamy, że mamy do nich nieograniczony dostęp.

```sql
CREATE TABLE Parts (
    PartID int  NOT NULL,
    PartName varchar(128)  NOT NULL,
    CostPerUnit money  NOT NULL,
    CONSTRAINT Parts_pk PRIMARY KEY  (PartID)
);
```

**ProductDetails**


Tabela ProductDetails łączy produkty z częściami, z których się składają. Dzięki temu rozwiązaniu możemy mieć jeden produkt składający się z wielu części.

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

Tabela Factories przetrzymuje informacje o dostępnych dla nas fabrykach, z których każda ma własną moc przerobową wyrażoną w czasie na tydzień. Będziemy używać tylko jednej fabryki.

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

W tabeli Productions zaplanowane jest, co, jakiego dnia będzie produkowane i w jakiej ilości.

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

Kiedy klient zamawia produkt, najpierw patrzymy na zapas w magazynie. Jeśli nie jesteśmy w stanie uzupełnić całego zamówienia z magazynu, patrząc do tabeli Productions, wyznaczamy datę, kiedy będziemy mieli je skompletowane, i przerzucamy te produkowane ilości z Productions do Demands. Problem pojawia się, kiedy nawet w Productions nie mamy wystarczającej liczby sztuk produktu – wtedy tworzymy nowy rekord w Demands z brakującą liczbą. Jest to problem, ponieważ mamy wtedy nadwyżkę produkcyjną (łączny czas produkcji w tygodniu jest większy od ProductionTimePerWeek), więc musimy przesunąć na późniejszy termin część produkcji w Productions. Demands zawiera te zarezerwowane do konkretnego zamówienia produkcje.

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

## Procedury/funkcje

## Triggery

# 4. Inne
