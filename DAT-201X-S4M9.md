Create Table
--Create a table for the demo
CREATE TABLE SalesLT.CallLog
(
    CALLID int IDENTITY PRIMARY KEY NOT NULL,
    CALLTIME datetime NOT NULL Default GetDate(),
    SalesPerson nvarchar(356) NOT NULL,
    CustomerID int NOT NULL REFERENCES SalesLT.Customer(CustomerID),
    PhoneNumber nvarchar(25) NOT NULL,
    Notes nvarchar(max) NULL
);
GO
--Insert a row
INSERT INTO SalesLT.CallLog
VALUES
('2015-01-01T12:30:00', 'adventure-works\pamela0', 1, '245-555-0173', 'Returning call re: enquiry about delivery') 
SELECT * FROM SalesLT.CallLog;

--Insert defaults and nulls
INSERT INTO SalesLT.CallLog
VALUES
(DEFAULT, 'adventure-works\david8', 2, '170-555-0127', NULL);
SELECT * FROM SalesLT.CallLog

--Insert a row with explicit columns
INSERT INTO SalesLT.CallLog (SalesPerson, CustomerID, PhoneNumber)
VALUES('adventure-works\jillian0', 3, '279-555-0130');
SELECT * FROM SalesLT.CallLog

--Insert multiple rows
INSERT INTO SalesLT.CallLog
VALUES
(DATEADD(mi, 2, GETDATE()), 'adventure-works\jillian0', 4, '710-555-0173', NULL),
(DEFAULT, 'adventure-works\shu0', 5, '828-555-0186', 'Called to arrange delivery of order 10987');
SELECT * FROM SalesLT.CallLog

--Insert results of a query
INSERT INTO SalesLT.CallLog (SalesPErson, CustomerID, PhoneNumber, Notes)
SELECT SalesPerson, CustomerID, Phone, 'Sales promotion call'
FROM SalesLT.Customer 
WHERE CompanyName = 'Big-Time Bike Store';
SELECT * FROM SalesLT.CallLog

--Retreiving inserted IDENTITY
INSERT INTO SalesLT.CallLog (SalesPerson, CustomerID, PhoneNumber)
VALUES('adventure-works\jose1', 11, '926-555-0159');
SELECT SCOPE_IDENTITY();
SELECT * FROM SalesLT.CallLog

--Overriding IDENTITY
SET IDENTITY_INSERT SalesLT.CallLog ON;
INSERT INTO SalesLT.CallLog(CALLID, SalesPerson, CustomerID, PhoneNumber)
VALUES
(11, 'adventure-works\jose1', 11, '926-555-0159');
SET IDENTITY_INSERT SalesLT.CallLog OFF;
SELECT * FROM SalesLT.CallLog;

--Update a table
UPDATE SalesLT.CallLog
SET Notes = 'No notes'
WHERE Notes is NULL;
SELECT * FROM SalesLT.CallLog;

--Update multiple columns
UPDATE SalesLT.CallLog
SET SalesPerson = '', PhoneNumber = ''
Select * FROM SalesLT.CallLog;

--Update from results of a query
UPDATE SalesLT.CallLog
Set SalesPerson = c.SalesPerson, PhoneNumber = c.Phone
FROM SalesLT.Customer AS c
WHERE c.CustomerID = SalesLT.CallLog.CustomerID;
Select * FROM SalesLT.CallLog;

--Delete rows
DELETE FROM SalesLT.CallLog
WHERE CallTime < DATEADD(dd, 7, GETDATE());
Select * FROM SalesLT.CallLog;

--Truncate the table
TRUNCATE TABLE SalesLT.CallLog;