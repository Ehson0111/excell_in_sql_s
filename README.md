--EXECUTE sp_configure 'show advanced options', 1;
--RECONFIGURE;
--GO

--EXECUTE sp_configure 'Ad Hoc Distributed Queries', 1;
--RECONFIGURE;
--GO 
--Material_type_import название листа 
USE pr2_vnederenie;
GO

-- Для Excel 2007+ (.xlsx) используем ACE.OLEDB.12.0
SELECT * INTO Data_dq
FROM OPENDATASOURCE('Microsoft.ACE.OLEDB.12.0',
    'Data Source=D:\4 курс\внедр\Вторая пр\Прил_В2_КОД 09.02.07-2-2025-ПУ\Ресурсы\Книга1.xlsx;Extended Properties=Excel 12.0 Xml')...[Material_type_import$];
GO
