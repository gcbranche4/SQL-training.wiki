Inner & Outer Joins
--Standard Inner Join
SELECT SalesLT.Product.Name AS ProductName, SalesLT.ProductCategory.Name AS Category
FROM SalesLT.Product
INNER JOIN SalesLT.ProductCategory
ON SALESLT.Product.ProductCategoryID = SalesLT.ProductCategory.ProductCategoryID;

--Inner Join Aliases on Tables
SELECT p.Name AS ProductName, c.Name AS Category
FROM SalesLT.Product AS p 
JOIN SalesLT.ProductCategory AS c 
ON p.ProductCategoryID = c.ProductCategoryID;

--Inner Join with Multiple Tables
SELECT oh.OrderDate, oh.SalesOrderNumber, p.Name AS ProductName, od.OrderQty, od.UnitPrice, od.LineTotal
FROM SalesLT.SalesOrderHeader AS oh
JOIN SalesLT.SalesOrderDetail AS od 
ON od.SalesOrderID = oh.SalesOrderID
JOIN SalesLT.Product AS p 
ON od.ProductID = p.ProductID
ORDER BY oh.OrderDate, oh.SalesOrderID, od.SalesOrderDetailID;


--Inner Join Multiple Keys on Multiple Tables
SELECT oh.OrderDate, oh.SalesOrderNumber, p.Name AS ProductName, od.OrderQty, od.UnitPrice, od.LineTotal
FROM SalesLT.SalesOrderHeader AS oh
JOIN SalesLT.SalesOrderDetail AS od 
ON od.SalesOrderID = oh.SalesOrderID
JOIN SalesLT.Product AS p 
ON od.ProductID = p.ProductID AND od.UnitPrice < p.ListPrice
ORDER BY oh.OrderDate, oh.SalesOrderID, od.SalesOrderDetailID;
/
--Standard Outer Join
SELECT c.FirstName, c.LastName, oh.SalesOrderNumber
FROM SalesLT.Customer AS c 
LEFT OUTER JOIN SalesLT.SalesOrderHeader AS oh
ON c.CustomerID = oh.CustomerID
ORDER BY c.CustomerID;

--Outer Join check for NULL values
SELECT c.FirstName, c.LastName, oh.SalesOrderNumber
FROM SalesLT.Customer AS c 
LEFT OUTER JOIN SalesLT.SalesOrderHeader AS oh
ON c.CustomerID = oh.CustomerID
WHERE oh.SalesOrderNumber IS NULL
ORDER BY c.CustomerID;

--Outer Join with Multiple Tables
SELECT p.Name AS ProductName, oh.SalesOrderNumber
FROM SalesLT.Product AS p
LEFT JOIN SalesLT.SalesOrderDetail AS od 
ON p.ProductID = od.ProductID
LEFT JOIN SalesLT.SalesOrderHeader AS oh 
ON od.SalesOrderId = oh.SalesOrderID
ORDER BY p.ProductID;


--Outer Join Multiple Tables with Inner Join on last table
SELECT p.Name AS ProductName, c.Name AS Category, oh.SalesOrderNumber
FROM SalesLT.Product AS p 
LEFT OUTER JOIN SalesLT.SalesOrderDetail AS od 
ON p.ProductID = od.ProductID
LEFT OUTER JOIN SalesLT.SalesOrderHeader AS oh 
ON od.SalesOrderID = oh.SalesOrderID
INNER JOIN SalesLT.ProductCategory AS c 
ON p.ProductCategoryID = c.ProductCategoryID
ORDER BY p.ProductID;
