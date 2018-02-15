Scalar, Logical, & Aggregate Functions
--Scalar functions
SELECT YEAR(SellStartDate) SellStartYear, ProductID, Name
FROM SalesLT.Product
ORDER BY SellStartYear;

--More detailed return value
SELECT YEAR(SellStartDate) SellStartYear, DATENAME(mm, SellStartDate) SellStartMonth, DAY(SellStartDate) SellStartDay, DATENAME(dw, SellStartDate) SellstartWeekday, ProductID, Name
FROM SalesLT.Product
ORDER BY SellStartYear;

--Compare how many days are in-between date values
SELECT DATEDIFF(yy,SellStartDate, GETDATE()) YearsSold, ProductID, Name
FROM SalesLT.Product
ORDER BY ProductID;

--Make String variable all UPPERCASE
SELECT UPPER(Name) AS ProductName
FROM SalesLT.Product;

--Concatenate Data
SELECT CONCAT(FirstName +' ', LastName) AS FullName
FROM SalesLT.Customer;

--Return Left two characters from attribute
SELECT Name, ProductNumber, LEFT(ProductNumber, 2) AS ProductType
FROM SalesLT.Product;

--Strip out Values from a String
SELECT Name, ProductNumber, LEFT(ProductNumber, 2) AS ProductType,
    SUBSTRING(ProductNumber, CHARINDEX('-', ProductNumber) + 1, 4) AS ModelCode,
    SUBSTRING(ProductNumber, LEN(ProductNumber) - CHARINDEX('-', REVERSE(RIGHT(ProductNumber, 3))) + 2, 2) AS SizeCode
FROM SalesLT.Product;
/
--Logical functions
SELECT Name, Size AS NumericSize
FROM SalesLT.Product
WHERE ISNUMERIC(Size) = 1;

--Return Defined group and non-group members
SELECT Name, IIF(ProductCategoryID IN(5,6,7), 'Bike', 'Other') ProductType
FROM SalesLT.Product;

--Return whether Variable is numeric 
SELECT Name, IIF(ISNUMERIC(Size) = 1, 'Numeric', 'Non-Numeric') SizeType
FROM SalesLT.Product;

--Use CHOOSE function
SELECT prd.Name AS ProductName, cat.Name AS Category,
    CHOOSE(cat.ParentProductCategoryID, 'Bikes', 'Components', 'Clothing', 'Accessories') AS ProductType
FROM SalesLT.Product AS prd
JOIN SalesLT.ProductCategory AS cat
ON prd.ProductCategoryID = cat.ProductCategoryID;


--Concatenate Data
SELECT CONCAT(FirstName +' ', LastName) AS FullName
FROM SalesLT.Customer;

--Return Left two characters from attribute
SELECT Name, ProductNumber, LEFT(ProductNumber, 2) AS ProductType
FROM SalesLT.Product;

--Strip out Values from a String
SELECT Name, ProductNumber, LEFT(ProductNumber, 2) AS ProductType,
    SUBSTRING(ProductNumber, CHARINDEX('-', ProductNumber) + 1, 4) AS ModelCode,
    SUBSTRING(ProductNumber, LEN(ProductNumber) - CHARINDEX('-', REVERSE(RIGHT(ProductNumber, 3))) + 2, 2) AS SizeCode
FROM SalesLT.Product;
/
--Window Function
SELECT TOP(100) ProductID, Name, ListPrice,
    RANK() OVER(Order BY ListPrice DESC) As RankByPrice
FROM SalesLT.Product AS p
ORDER BY RankByPrice;

--Create groupings and rank within groupings 
SELECT c.Name AS Category, p.Name AS Product, ListPrice,
    RANK() OVER(Partition BY c.Name ORDER BY ListPrice DESC) AS RankByPrice
FROM SalesLT.Product AS p 
JOIN SalesLT.ProductCategory AS c 
ON p.ProductCategoryID = c.ProductCategoryID
ORDER BY Category, RankByPrice;

--Aggregate Function
SELECT COUNT(*) AS Products, COUNT(DISTINCT ProductCategoryID) AS Categories, AVG(ListPrice) AS AveragePrice
FROM SalesLT.Product;

--Filtered Aggregate Function
SELECT COUNT(p.ProductID) BikeModels, AVG(p.ListPrice) AveragePrice
FROM SalesLT.Product AS p 
JOIN SalesLT.ProductCategory AS c 
ON p.ProductCategoryID = c.ProductCategoryID
WHERE c.Name LIKE '%Bikes';

--Grouping Aggregated Data
SELECT c.Salesperson, ISNULL(SUM(oh.SubTotal), 0.00) SalesRevenue
FROM SalesLT.Customer c 
LEFT JOIN SalesLT.SalesOrderHeader oh
ON c.CustomerID = oh.CustomerID
GROUP BY c.Salesperson
ORDER BY SalesRevenue DESC;

--Mulitple Grouping criteria
SELECT c.Salesperson, CONCAT(c.FirstName +' ', c.LastName) AS Customer, ISNULL(SUM(oh.SubTotal), 0.00) SalesRevenue
FROM SalesLT.Customer c 
LEFT JOIN SalesLT.SalesOrderHeader oh 
ON c.CustomerID = oh.CustomerID
GROUP BY c.Salesperson, CONCAT(c.FirstName +' ', c.LastName)
ORDER BY SalesRevenue DESC, Customer;

--Filtering Groups
SELECT ProductID, SUM(sod.OrderQty) AS Quantity
FROM SalesLT.SalesOrderDetail AS sod
JOIN SalesLT.SalesOrderHeader AS soh 
ON sod.SalesOrderID = soh.SalesOrderID
WHERE YEAR(soh.OrderDate) = 2008
GROUP BY ProductID;

--Mulit Filtering using HAVING
SELECT ProductID, SUM(sod.OrderQty) AS Quantity
FROM SalesLT.SalesOrderDetail AS sod
JOIN SalesLT.SalesOrderHeader AS soh 
ON sod.SalesOrderID = soh.SalesOrderID
WHERE YEAR(soh.OrderDate) = 2008
GROUP BY ProductID
HAVING SUM(sod.OrderQty) > 50;