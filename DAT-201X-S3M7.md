Views
--Create a view
CREATE VIEW SalesLT.vCustomerAddress
AS
SELECT C.CustomerID, FirstName, LastName, AddressLine1, City, StateProvince
FROM
SalesLT.Customer C JOIN SalesLT.CustomerAddress CA
ON C.CustomerID=CA.CustomerID
JOIN SalesLT.Address A
ON CA.AddressID=A.AddressID;

--Query the view
SELECT CustomerID, City
FROM SalesLT.vCustomerAddress

--Join the view to a table
SELECT c.StateProvince, c.City, ISNULL(SUM(s.TotalDue), 0.00) AS Revenue
FROM SalesLT.vCustomerAddress AS c
LEFT JOIN SalesLT.SalesOrderHeader AS s 
ON s.CUstomerID=c.CustomerID
GROUP BY c.StateProvince, c.City
ORDER BY c.StateProvince, Revenue DESC;

--Temporary table
CREATE TABLE #Colors
(Color varchar(15));

INSERT INTO #Colors
SELECT DISTINCT Color FROM SalesLT.Product;

Select * FROM #Colors;

--Table variable
DECLARE @Colors AS TABLE (Color varchar(15));

INSERT INTO @Colors
SELECT DISTINCT Color FROM SalesLT.Product;
SELECT * FROM @Colors

--New batch
SELECT * FROm #Colors;

SELECT * FROM @Colors; --now out of scope

--Table Value Function
CREATE FUNCTION SalesLT.udfCustomersByCity
(@City AS VARCHAR(20))
RETURNS TABLE
AS
RETURN
(SELECT C.CustomerID, FIRSTNAME, LastName, AddressLine1, City, StateProvince
FROM SalesLT.Customer C JOIN SalesLT.CustomerAddress CA
ON C.CustomerID=CA.CustomerID
JOIN SalesLT.Address A ON CA.AddressID=A.AddressID
WHERE City=@City);

SELECT * FROM SalesLT.udfCustomersByCity('Bellevue')

--Derived Tables (Inner definition)
SELECT Category, COUNT(ProductID) AS Products
FROM
    (SELECT p.ProductID, p.Name AS Product, c.Name AS Category
    FROM SalesLT.Product AS p 
    JOIN SalesLT.ProductCategory AS c 
    ON p.ProductCategoryID = c.ProductCategoryID) AS ProdCats
GROUP BY Category
Order BY Category;

--Common Table Expressions
WITH ProductsByCategory (ProductID, ProductName, Category)
AS
(
    SELECT p.ProductID, p.Name, c.Name AS Category
    FROM SalesLT.Product AS p 
    JOIN SalesLT.ProductCategory AS c 
    ON p.ProductCategoryID = c.ProductCategoryID
)
SELECT Category, COUNT(ProductID) AS Products
FROM ProductsByCategory
GROUP BY Category
ORDER BY Category;

--Recursive CTE
WITH OrgReport (ManagerID, EmployeeID, EmployeeName, Level)
AS
(--Anchor Query
    SELECT e.ManagerID, e.EmployeeID, EmployeeName, 0
    FROM SalesLT.Employee AS Bellevue
    WHERE ManagerID IS NULL 

    UNION ALL
 --Recursive Query
    SELECT e.ManagerID, e.EmployeeID, emEmployeeName, Level + 1
    FROM SalesLT.Employee AS e 
    INNER JOIN OrgREport AS o ON e.ManagerID = o.EmployeeID
)
SELECT * FROM OrgREport
Option (MAXRECURSION 3);
