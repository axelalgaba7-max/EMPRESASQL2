# EMPRESASQL2}

CREATE DATABASE EmpresaSQL;
GO

USE EmpresaSQL;
GO

CREATE TABLE TDepartamento (
    nDepartamentoID INT IDENTITY(1,1) PRIMARY KEY,
    cNombreDepartamento VARCHAR(100) NOT NULL UNIQUE
);


CREATE TABLE TCargo (
    nCargoID INT IDENTITY(1,1) PRIMARY KEY,
    cNombreCargo VARCHAR(100) NOT NULL UNIQUE
);


CREATE TABLE TEmpleado (
    nEmpleadoID INT IDENTITY(1,1) PRIMARY KEY,
    cNIF VARCHAR(20) UNIQUE,
    cNombre VARCHAR(50),
    cApellido VARCHAR(50),
    nDepartamentoID INT,
    nCargoID INT,
    dFechaContratacion DATE,
    nSalario DECIMAL(10,2)
);


ALTER TABLE TEmpleado 
ADD CONSTRAINT CHK_Salario CHECK (nSalario > 300);


ALTER TABLE TEmpleado 
ADD CONSTRAINT DF_FechaContratacion DEFAULT GETDATE() FOR dFechaContratacion;

ALTER TABLE TEmpleado 
ADD CONSTRAINT FK_Empleado_Departamento FOREIGN KEY (nDepartamentoID) REFERENCES TDepartamento(nDepartamentoID);


ALTER TABLE TEmpleado 
ADD CONSTRAINT FK_Empleado_Cargo FOREIGN KEY (nCargoID) REFERENCES TCargo(nCargoID);


CREATE TABLE TProyecto (
    nProyectoID INT IDENTITY(1,1) PRIMARY KEY,
    cNombreProyecto VARCHAR(100) NOT NULL,
    dFechaInicio DATE NOT NULL,
    dFechaFinalizacion DATE
);


CREATE TABLE TEmpleadoProyecto (
    nEmpleadoID INT,
    nProyectoID INT,
    PRIMARY KEY (nEmpleadoID, nProyectoID),
    FOREIGN KEY (nEmpleadoID) REFERENCES TEmpleado(nEmpleadoID),
    FOREIGN KEY (nProyectoID) REFERENCES TProyecto(nProyectoID)
);
GO

-- PARTE 2 

ALTER TABLE TEmpleado ADD cEmail VARCHAR(100);

ALTER TABLE TEmpleado ADD cTelefono VARCHAR(15);


ALTER TABLE TEmpleado ALTER COLUMN cNombre VARCHAR(100);

ALTER TABLE TEmpleado ALTER COLUMN cApellido VARCHAR(100);


ALTER TABLE TEmpleado ADD cDireccion VARCHAR(200);


ALTER TABLE TEmpleado ADD nEdad INT;


ALTER TABLE TEmpleado ADD CONSTRAINT CHK_Edad CHECK (nEdad BETWEEN 18 AND 65);


ALTER TABLE TEmpleado ADD CONSTRAINT UQ_Email UNIQUE (cEmail);


ALTER TABLE TEmpleado ADD bActivo BIT CONSTRAINT DF_Activo DEFAULT 1;


ALTER TABLE TEmpleado DROP COLUMN cDireccion;


ALTER TABLE TEmpleado ALTER COLUMN cTelefono VARCHAR(20);


ALTER TABLE TEmpleado ADD cGenero CHAR(1);

ALTER TABLE TEmpleado ADD CONSTRAINT CHK_Genero CHECK (cGenero IN ('M', 'F'));

ALTER TABLE TEmpleado ADD dFechaNacimiento DATE;

CREATE TABLE TSucursal (
    nSucursalID INT IDENTITY(1,1) PRIMARY KEY,
    cNombreSucursal VARCHAR(100)
);
GO


-- PARTE 3



INSERT INTO TDepartamento (cNombreDepartamento) 
VALUES ('Recursos Humanos'), ('Desarrollo'), ('Ventas'), ('Marketing'), ('Finanzas');


INSERT INTO TCargo (cNombreCargo) 
VALUES ('Gerente'), ('Desarrollador Senior'), ('Analista'), ('Asistente'), ('Director');


INSERT INTO TEmpleado (cNIF, cNombre, cApellido, nDepartamentoID, nCargoID, nSalario, nEdad, cGenero) VALUES 
('001A', 'Carlos', 'Gomez', 1, 1, 1500, 35, 'M'),
('002B', 'Ana', 'Lopez', 2, 2, 1200, 28, 'F'),
('003C', 'Luis', 'Martinez', 3, 3, 900, 40, 'M'),
('004D', 'Marta', 'Garcia', 4, 4, 800, 25, 'F'),
('005E', 'Jorge', 'Hernandez', 5, 5, 2000, 50, 'M'),
('006F', 'Elena', 'Diaz', 2, 2, 1300, 30, 'F'),
('007G', 'Raul', 'Torres', 3, 3, 950, 32, 'M'),
('008H', 'Lucia', 'Ramirez', 1, 4, 750, 22, 'F'),
('009I', 'Miguel', 'Guti', 2, 2, 1250, 29, 'M'),
('010J', 'Sofia', 'Vargas', 5, 3, 1100, 38, 'F');


INSERT INTO TProyecto (cNombreProyecto, dFechaInicio, dFechaFinalizacion) VALUES 
('Migración Cloud', '2025-01-01', '2025-12-31'),
('App Móvil V2', '2025-03-15', '2026-06-30'),
('Auditoría Interna', '2025-06-01', '2025-09-30');


INSERT INTO TEmpleadoProyecto (nEmpleadoID, nProyectoID) VALUES 
(2, 1), (6, 1), (9, 1), (2, 2), (7, 3);


INSERT INTO TEmpleado (cNIF, cNombre, cApellido, nSalario, nEdad, cGenero) 
VALUES ('011K', 'Pedro', 'Ruiz', 850, 26, 'M');

INSERT INTO TEmpleado (cNIF, cNombre, cApellido, cEmail, nSalario, nEdad, cGenero) 
VALUES ('012L', 'Laura', 'Castro', 'laura.castro@test.com', 920, 27, 'F');


INSERT INTO TEmpleado (cNIF, cNombre, cApellido, nSalario, nEdad, cGenero) 
VALUES ('013M', 'Oscar', 'Mendez', 780, 33, 'M');


INSERT INTO TEmpleado (cNIF, cNombre, cApellido, nSalario, nEdad, cGenero) VALUES 
('014N', 'Carmen', 'Rios', 800, 41, 'F'),
('015O', 'Diego', 'Pena', 900, 36, 'M');


BEGIN TRY
    INSERT INTO TEmpleado (cNIF, cNombre, cApellido, nSalario) 
    VALUES ('016P', 'Error', 'Test', -100);
END TRY
BEGIN CATCH
    PRINT 'Error esperado en inciso 40: ' + ERROR_MESSAGE();

END CATCH;
GO



--PARTE 4


UPDATE TEmpleado SET nSalario = nSalario * 1.10;


UPDATE TEmpleado SET nSalario = nSalario * 1.20 WHERE nDepartamentoID = 2;

UPDATE TEmpleado SET cEmail = 'carlos.gomez@empresa.com' WHERE nEmpleadoID = 1;

UPDATE TEmpleado SET nCargoID = 1 WHERE nEmpleadoID = 2; -- Promover a gerente

UPDATE TEmpleado SET nDepartamentoID = 4 WHERE nEmpleadoID IN (3, 4);


UPDATE TEmpleado SET bActivo = 0 WHERE nSalario < 500;


UPDATE TProyecto SET dFechaFinalizacion = '2026-12-31' WHERE nProyectoID = 1;


INSERT INTO TEmpleadoProyecto (nEmpleadoID, nProyectoID) VALUES (1, 2);
GO


--PARTE 5

DELETE FROM TEmpleado WHERE cNIF = '015O';



DELETE FROM TEmpleado WHERE bActivo = 0;



DELETE FROM TEmpleadoProyecto WHERE nProyectoID = 3; 
DELETE FROM TProyecto WHERE nProyectoID = 3;

DELETE FROM TEmpleadoProyecto WHERE nEmpleadoID = 6;


DELETE FROM TDepartamento 
WHERE nDepartamentoID NOT IN (SELECT DISTINCT ISNULL(nDepartamentoID, 0) FROM TEmpleado);
GO



--PARTE 6



SELECT * FROM TEmpleado ORDER BY cApellido;


SELECT * FROM TEmpleado WHERE nSalario > 1000;


SELECT * FROM TEmpleado WHERE bActivo = 1;


SELECT * FROM TEmpleado WHERE YEAR(dFechaContratacion) = YEAR(GETDATE());

SELECT E.cNombre, E.cApellido, D.cNombreDepartamento 
FROM TEmpleado E
INNER JOIN TDepartamento D ON E.nDepartamentoID = D.nDepartamentoID;


SELECT E.cNombre, E.cApellido, C.cNombreCargo 
FROM TEmpleado E
INNER JOIN TCargo C ON E.nCargoID = C.nCargoID;


SELECT E.cNombre, E.cApellido, P.cNombreProyecto 
FROM TEmpleado E
INNER JOIN TEmpleadoProyecto EP ON E.nEmpleadoID = EP.nEmpleadoID
INNER JOIN TProyecto P ON EP.nProyectoID = P.nProyectoID;


SELECT nDepartamentoID, COUNT(nEmpleadoID) AS CantidadEmpleados 
FROM TEmpleado 
WHERE nDepartamentoID IS NOT NULL
GROUP BY nDepartamentoID;


SELECT nDepartamentoID, AVG(nSalario) AS SalarioPromedio 
FROM TEmpleado 
WHERE nDepartamentoID IS NOT NULL
GROUP BY nDepartamentoID;


SELECT nDepartamentoID, MAX(nSalario) AS SalarioMaximo, MIN(nSalario) AS SalarioMinimo 
FROM TEmpleado 
WHERE nDepartamentoID IS NOT NULL
GROUP BY nDepartamentoID;


SELECT nProyectoID, COUNT(nEmpleadoID) AS CantidadEmpleados 
FROM TEmpleadoProyecto 
GROUP BY nProyectoID 
HAVING COUNT(nEmpleadoID) > 2;


SELECT * FROM TEmpleado WHERE cApellido LIKE 'G%';


SELECT * FROM TEmpleado ORDER BY nSalario DESC;


SELECT TOP 3 * FROM TEmpleado ORDER BY nSalario DESC;


SELECT * FROM TEmpleado WHERE nEdad BETWEEN 25 AND 40;

SELECT COUNT(*) AS TotalActivos FROM TEmpleado WHERE bActivo = 1;


SELECT COUNT(*) AS TotalProyectos FROM TProyecto;
GO



--PARTE 7



ALTER TABLE TEmpleado DROP CONSTRAINT CHK_Edad;


ALTER TABLE TEmpleado DROP CONSTRAINT UQ_Email;


ALTER TABLE TEmpleado ADD CONSTRAINT CHK_Edad CHECK (nEdad BETWEEN 18 AND 65);
ALTER TABLE TEmpleado ADD CONSTRAINT UQ_Email UNIQUE (cEmail);


DROP TABLE TEmpleadoProyecto;


DROP TABLE TProyecto;


DROP TABLE TEmpleado;


DROP TABLE TCargo;


DROP TABLE TDepartamento;


DROP TABLE TSucursal;


USE master;
GO
DROP DATABASE EmpresaSQL;
GO





--DESAFIOS ADICIONALES :/
--NO EJECUTAR 


CREATE DATABASE DesafiosSQL;
GO
USE DesafiosSQL;
GO


CREATE TABLE TCliente (
    nClienteID INT IDENTITY(1,1) PRIMARY KEY,
    cNIF VARCHAR(20) UNIQUE NOT NULL,
    cNombre VARCHAR(100) NOT NULL,
    cApellido VARCHAR(100) NOT NULL,
    cEmail VARCHAR(100) UNIQUE,
    cTelefono VARCHAR(20),
    dFechaRegistro DATE DEFAULT GETDATE(),
    bActivo BIT DEFAULT 1
);


CREATE TABLE TVenta (
    nVentaID INT IDENTITY(1,1) PRIMARY KEY,
    nClienteID INT NOT NULL,
    dFechaVenta DATE DEFAULT GETDATE(),
    nMonto DECIMAL(10,2) CHECK (nMonto > 0),
    cMetodoPago VARCHAR(50),
    FOREIGN KEY (nClienteID) REFERENCES TCliente(nClienteID)
);
GO


DECLARE @i INT = 1;
WHILE @i <= 20
BEGIN
    INSERT INTO TCliente (cNIF, cNombre, cApellido, cEmail)
    VALUES ('NIF' + CAST(@i AS VARCHAR), 'Nombre' + CAST(@i AS VARCHAR), 'Apellido', 'cliente' + CAST(@i AS VARCHAR) + '@test.com');
    SET @i = @i + 1;
END
GO


DECLARE @j INT = 1;
WHILE @j <= 50
BEGIN
    INSERT INTO TVenta (nClienteID, nMonto, cMetodoPago)
    VALUES ((@j % 20) + 1, RAND() * 1500 + 100, 'Tarjeta');
    SET @j = @j + 1;
END
GO

UPDATE TVenta SET nMonto = nMonto * 0.90 WHERE nMonto > 1000;


DELETE FROM TCliente 
WHERE nClienteID NOT IN (SELECT DISTINCT nClienteID FROM TVenta);


SELECT TOP 5 C.cNombre, C.cApellido, SUM(V.nMonto) AS TotalComprado
FROM TCliente C
JOIN TVenta V ON C.nClienteID = V.nClienteID
GROUP BY C.nClienteID, C.cNombre, C.cApellido
ORDER BY TotalComprado DESC;


SELECT MONTH(dFechaVenta) AS Mes, YEAR(dFechaVenta) AS Anio, SUM(nMonto) AS TotalVendido, COUNT(nVentaID) AS CantidadVentas
FROM TVenta
GROUP BY YEAR(dFechaVenta), MONTH(dFechaVenta)
ORDER BY Anio DESC, Mes DESC;


SELECT C.cNombre, C.cApellido, AVG(V.nMonto) AS PromedioPorVenta
FROM TCliente C
JOIN TVenta V ON C.nClienteID = V.nClienteID
GROUP BY C.nClienteID, C.cNombre, C.cApellido;

CREATE TABLE TProducto (
    nProductoID INT IDENTITY(1,1) PRIMARY KEY,
    cNombreProducto VARCHAR(100)
);

ALTER TABLE TVenta ADD nProductoID INT;

INSERT INTO TProducto (cNombreProducto) VALUES ('Laptop Empresarial');
UPDATE TVenta SET nProductoID = 1;
ALTER TABLE TVenta ADD CONSTRAINT FK_Venta_Producto FOREIGN KEY (nProductoID) REFERENCES TProducto(nProductoID);


SELECT V.nVentaID, C.cNombre AS Cliente, P.cNombreProducto AS Producto, V.nMonto, V.dFechaVenta
FROM TVenta V
JOIN TCliente C ON V.nClienteID = C.nClienteID
JOIN TProducto P ON V.nProductoID = P.nProductoID;
GO

