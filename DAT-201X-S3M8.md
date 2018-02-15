Group & Pivot
--Grouping Sets
SELECT cat.ParentProductCategoryName, cat.ProductCategoryName, count(prd.ProductID) AS Products
FROM SalesLT.vGetAllCategories as cat
LEFT JOIN SalesLT.Product AS prd
ON prd.ProductCategoryID=cat.ProductCategoryID
GROUP BY cat.ParentProductCategoryName, cat.ProductCategoryName
--GROUP BY GROUPING SETS (cat.ParentProductCategoryName, cat.ProductCategoryName, ())
--GROUP BY ROLLUP (cat.ParentProductCategoryname, cat.ProductCategoryName)
--GROUP BY CUBE (cat.ParentProductCategoryName, cat.ProductCategoryName)
ORDER BY cat.ParentProductCategoryName, cat.ProductCategoryName;

--Pivoting data
SELECT * FROM
(SELECT P.ProductID, PC.Name, ISNULL(P.Color, 'Uncolored') AS Color
FROM saleslt.productcategory AS PC
JOIN SalesLT.Product AS P
ON PC.ProductCategoryID=P.ProductCategoryID
) AS PPC 
PIVOT(COUNT(ProductID) FOR Color IN([Red],[Blue],[Black],[Silver],[Yellow],[Grey],[Multi],[Uncolored]))
ORDER BY Name;