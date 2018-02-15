Subquery & Apply
--Using subqueries
SELECT * FROM SalesLT.Product
WHERE ListPrice >
(SELECT MAX(UnitPrice) FROM SalesLT.SalesOrderDetail)
/
--Simple Query
SELECT CustomerID, SalesOrderID, OrderDate
FROM SalesLT.SalesOrder AS SO1
ORDER BY CustomerID, OrderDate

--Correlated Subquery
SELECT CustomerID, SalesOrderID, OrderDate
FROM SalesLT.SalesOrder AS SO1
WHERE OrderDate =
    (SELECT MAX(orderdate)
    FROM SalesLT.SalesORder)

--Complex Correlated Subquery
SELECT CustomerID, SalesOrderID, OrderDate
FROM SalesLT.SalesOrder AS SO1
WHERE OrderDate =
    (SELECT MAX(orderdate)
    FROM SalesLT.SalesORDER AS SO2
    WHERE SO2.CustomerID = SO1.CustomerID)
ORDER BY CustomerID

--APPLY Function
SELECT SOH.SalesORderID, MUP.MaxUnitPrice
FROM SalesLT.SalesOrderHeader AS SOH
    CROSS APPLY SalesLT.udfMaxUnitPrice(SOH.SalesORDERID) AS MUP
ORDER By SOH.SalesOrderID;
---udfMaxUnitPrice is a function created in demo to return most expensive item in an individual order