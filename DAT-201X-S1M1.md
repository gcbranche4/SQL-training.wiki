SelectStateDemo
--View a system error
INSERT INTO SaleslT.SalesOrderDetail (SalesOrderID, OrderQty, ProductID, UnitPrice, UnitPriceDiscount)
VALUES
(1000000, 1,680, 1431.5, 0.00);

--Raise an error with RaiseError
UPDATE SalesLT.Product 
SET DiscontinuedDate = GETDATE()
WHERE ProductID = 0;
IF @@ROWCOUNT<1
    RAISERROR('The product was not found - no products have been updated', 16,0);

--Raise an error with THROW
UPDATE SalesLT.Product 
SET DiscontinuedDate = GETDATE()
WHERE ProductID = 0;
IF @@ROWCOUNT<1
    THROW 50001,'The product was not found - no products have been updated', 0;

--catch an error
BEGIN TRY
    UPDATE SalesLT.Product
    SET ProductNumber=ProductID / ISNULL(Weight, 0);
END TRY
BEGIN CATCH 
    PRINT 'The following error occurred:';
    PRINT ERROR_MESSAGE();
END CATCH;

--Catch and rethrow
BEGIN TRY   
    UPDATE SalesLT.Product 
    SET ProductNumber=ProductID / ISNULL(Weight, 0);
END TRY
BEGIN CATCH 
    PRINT 'The following error occurred;'
    PRINT ERROR_MESSAGE();
    THROW;
END CATCH;

--Catch, log and throw a custom error
BEGIN TRY
   UPDATE SalesLT.Product 
    SET ProductNumber=ProductID / ISNULL(Weight, 0);
END TRY
BEGIN CATCH 
    DECLARE @ErrorLogID as int, @ErrorMsg AS varchar(250);
    EXECUTE dbo.uspLogError @ErrorLogID OUTPUT;
    SET @ErrorMsg = 'The update failed because of an error, View error #'
                + CAST(@ErrorLogID AS varchar)
                + ' in the error log for details.';
    THROW 50001, @ErrorMsg, 0;        
END CATCH;

--view the error log
SELECT * FROM dbo.ErrorLog

--No transaction
BEGIN TRY
    INSERT INTO SalesLT.SalesOrderHeader (DueDate, CustomerID, ShipMethod)
    VALUES
        (DATEADD(dd, 7, GETDATE()), 1, 'STD DELIVERY');
    DECLARE @SalesOrderID int = SCOPE_IDENTITY();
    INSERT INTO SalesLT.SalesORderDetail (SalesOrderID, OrderQty, ProductID, UnitPrice, UnitPriceDiscount)
    VALUES
        (@SalesOrderID, 1, 99999, 1431.50, 0.00);
    END TRY
    BEGIN CATCH
        PRINT ERROR_MESSAGE();
    END CATCH;

--View orphaned orders
SELECT h.SalesOrderID, h.DueDate, h.CustomerID, h.ShipMethod, d.SalesOrderDetailID
FROM SalesLT.SalesOrderHeader AS h 
LEFT JOIN SalesLT.SalesOrderDetail AS d 
ON d.SalesOrderID=h.SalesOrderID
WHERE D.SalesorderDetailID IS NULL;

--Manually delete orphaned record
DELETE FROM SalesLT.SalesOrderHeader
WHERE SalesOrderID = SCOPE_IDENTITY();

--Use a transaction
BEGIN TRY
    BEGIN transaction
        INSERT INTO SalesLT.SalesOrderHeader (DueDate, CustomerID, ShipMethod)
        VALUES
        (DATEADD(dd, 7, GETDATE()), 1, 'STD DELIVERY');
        DECLARE @SalesOrderID int = SCOPE_IDENTITY();
        INSERT INTO SalesLT.SalesORderDetail (SalesOrderID, OrderQty, ProductID, UnitPrice, UnitPriceDiscount)
        VALUES
        (@SalesOrderID, 1, 99999, 1431.50, 0.00);
    COMMIT transaction
END TRY
BEGIN CATCH
    IF @@TRANCOUNT>0
    BEGIN
        PRINT XACT_STATE();
        ROLLBACK TRANSACTION;
    END
    PRINT ERROR_MESSAGE();
    THROW 50001, 'An insert failed. The transaction was cancelled.', 0;
END CATCH;

--Check for orphaned orders
SELECT h.SalesOrderID, h.DueDate, h.CustomerID, h.CustomerID, h.ShipMethod, d.SalesOrderDetailID
FROM SalesLT.SalesOrderHeader AS h 
LEFT JOIN SalesLT.SalesOrderDetail AS d 
ON d.SalesOrderID=h.SalesOrderID
WHERE D.SalesOrderDetailID IS NULL

--Use Xact_Abort
SET XACT_ABORT ON;
BEGIN TRY
    BEGIN TRANSACTION
        INSERT INTO SalesLT.SalesOrderHeader (DueDate, CustomerID, ShipMethod)
        VALUES
        (DATEADD(dd, 7, GETDATE()), 1,'STD DELIVERY');
        DECLARE @SalesOrderID int = SCOPE_IDENTITY();
        INSERT INTO SalesLT.SalesOrderDetail (SalesOrderID, OrderQty, ProductID, UnitPrice, UnitPriceDiscount)
        VALUES
        (@SalesOrderID, 1, 99999, 1431.50, 0.00);
    COMMIT TRANSACTION
END TRY
BEGIN CATCH

