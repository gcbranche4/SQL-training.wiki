QuerTab
SELECT DISTINCT ISNULL(Color, 'None') AS Color
FROM SalesLT.Product
ORDER BY Color;

SELECT DISTINCT 
    ISNULL(Color, 'None') AS Color,
    ISNULL(Size, '-') AS Size
FROM SalesLT.Product
ORDER BY Color;
SELECT TOP 100 Name, ListPrice
FROM SalesLT.Product
ORDER BY ListPrice DESC;

SELECT Name, ListPrice
FROM SalesLT.Product
ORDER BY ProductNumber
    OFFSet 0 ROWS
    FETCH NEXT 10 ROWS ONLY;

SELECT Name, Color, Size
FROM SalesLT.Product
WHERE ProductModelID <> 6;

SELECT productnumber, Name, ListPrice
FROM SalesLT.Product
WHERE ProductNumber LIKE 'FR%';

SELECT ProductNumber, ListPrice
FROM SalesLT.Product
WHERE ProductNumber LIKE 'FR-_[0-9][0-9]_-[0-9][0-9]';

SELECT Name 
FROM SalesLT.Product
WHERE SellEndDate IS NOT NULL;

SELECT Name
FROM SalesLT.Product
WHERE SellEndDate BETWEEN '2006/1/1' AND '2006/12/31';

SELECT ProductCategoryID, Name, ListPrice
FROM SalesLT.Product 
WHERE ProductCategoryID IN (5,6,7);

SELECT ProductCategoryID, Name, ListPrice, SellEndDate
FROM SalesLT.Product 
WHERE ProductCategoryID IN (5,6,7) AND SellEndDate IS NULL;

SELECT Name, ProductCategoryID, ProductNumber
FROM SalesLT.Product
Where ProductNumber LIKE 'FR%' OR ProductCategoryID IN (5,6,7);