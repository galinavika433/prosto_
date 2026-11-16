```SQL
-- ============================================
-- Удаление таблиц (в порядке зависимостей)
-- ============================================

DROP TABLE IF EXISTS Laptop;
DROP TABLE IF EXISTS PC;
DROP TABLE IF EXISTS Printer;
DROP TABLE IF EXISTS Productt;

-- ============================================
-- Таблица Product
-- ============================================
CREATE TABLE Productt (
    maker  VARCHAR(50)  NOT NULL,
    model  VARCHAR(50)  NOT NULL,
    type   VARCHAR(20)  NOT NULL,
    CONSTRAINT PK_Product PRIMARY KEY (model),
    CONSTRAINT CK_Product_Type CHECK (type IN ('PC', 'Laptop', 'Printer'))
);
GO

-- ============================================
-- Таблица PC
-- ============================================
CREATE TABLE PC (
    code   INT           NOT NULL,
    model  VARCHAR(50)   NOT NULL,
    speed  INT           NULL,          -- МГц
    ram    INT           NULL,          -- МБ
    hd     DECIMAL(10,1) NULL,          -- ГБ
    cd     VARCHAR(10)   NULL,          -- например '4x'
    price  DECIMAL(10,2) NULL,          -- $
    CONSTRAINT PK_PC PRIMARY KEY (code),
    CONSTRAINT FK_PC_Product FOREIGN KEY (model)
        REFERENCES Productt(model)
);
GO

-- ============================================
-- Таблица Laptop
-- ============================================
CREATE TABLE Laptop (
    code   INT           NOT NULL,
    model  VARCHAR(50)   NOT NULL,
    speed  INT           NULL,
    ram    INT           NULL,
    hd     DECIMAL(10,1) NULL,
    price  DECIMAL(10,2) NULL,
    screen DECIMAL(4,1)  NULL,          -- дюймы
    CONSTRAINT PK_Laptop PRIMARY KEY (code),
    CONSTRAINT FK_Laptop_Product FOREIGN KEY (model)
        REFERENCES Productt(model)
);
GO

-- ============================================
-- Таблица Printer
-- ============================================
CREATE TABLE Printer (
    code  INT           NOT NULL,
    model VARCHAR(50)   NOT NULL,
    color CHAR(1)       NULL,
    type  VARCHAR(10)   NULL,
    price DECIMAL(10,2) NULL,
    CONSTRAINT PK_Printer PRIMARY KEY (code),
    CONSTRAINT FK_Printer_Product FOREIGN KEY (model)
        REFERENCES Productt(model),
    CONSTRAINT CK_Printer_Color CHECK (color IN ('y', 'n')),
    CONSTRAINT CK_Printer_Type  CHECK (type IN ('Laser', 'Jet', 'Matrix'))
);
GO

INSERT INTO Productt (maker, model, type) VALUES
('A', '1001', 'PC'),
('A', '1002', 'PC'),
('A', '1003', 'PC'),
('B', '2001', 'PC'),
('B', '2002', 'PC'),
('C', '3001', 'Laptop'),
('C', '3002', 'Laptop'),
('D', '4001', 'Laptop'),
('E', '5001', 'Printer'),
('F', '6001', 'Printer');
GO

INSERT INTO PC (code, model, speed, ram, hd, cd, price) VALUES
( 1, '1001', 2200,  512, 160.0, '24x',  899.00),
( 2, '1002', 2400, 1024, 250.0, '24x', 1099.00),
( 3, '1003', 2600, 2048, 500.0, '48x', 1499.00),
( 4, '2001', 2000,  256, 120.0, '16x',  599.00),
( 5, '2002', 2800, 4096, 750.0, '48x', 1899.00),
( 6, '1002', 3000, 2048, 500.0, '52x', 1299.00),
( 7, '2001', 1800,  512, 160.0, '12x',  549.00),
( 8, '1003', 3200, 4096, 1000.0,'52x', 2199.00),
( 9, '1001', 2600, 1024, 320.0, '32x', 1099.00),
(10, '2002', 3400, 8192, 2000.0,'52x', 2599.00);
GO

INSERT INTO Laptop (code, model, speed, ram, hd, price, screen) VALUES
(11, '3001', 1600,  512, 120.0,  899.00, 15.6),
(12, '3002', 2000, 1024, 250.0, 1199.00, 14.0),
(13, '3001', 2200, 2048, 500.0, 1499.00, 17.0),
(14, '3002', 1800, 1024, 320.0, 1099.00, 15.6),
(15, '3001', 2600, 4096, 750.0, 1899.00, 15.6),
(16, '3002', 2800, 8192, 1000.0,2399.00, 17.3),
(17, '4001', 1500,  512, 160.0,  749.00, 13.3),
(18, '4001', 1900, 1024, 250.0,  999.00, 14.0),
(19, '3001', 3000, 4096, 1000.0,2099.00, 17.0),
(20, '4001', 2100, 2048, 500.0, 1299.00, 15.6);
GO

INSERT INTO Printer (code, model, color, type, price) VALUES
(21, '5001', 'y', 'Jet',    199.00),
(22, '6001', 'n', 'Laser',  349.00),
(23, '5001', 'n', 'Laser',  449.00),
(24, '6001', 'y', 'Jet',    249.00),
(25, '5001', 'y', 'Matrix', 129.00),
(26, '6001', 'n', 'Laser',  399.00),
(27, '5001', 'n', 'Jet',    149.00),
(28, '6001', 'y', 'Laser',  599.00),
(29, '5001', 'n', 'Matrix',  99.00),
(30, '6001', 'y', 'Jet',    279.00);
GO



-- Задача 1
SELECT
    hd
FROM PC
GROUP BY hd
HAVING COUNT(*) >= 2
ORDER BY hd;
GO
-- Задача 2
SELECT
    Productt.maker,
    Printer.price
FROM Productt
INNER JOIN Printer
    ON Productt.model = Printer.model
WHERE Printer.color = 'y'
    AND Printer.price = (
        SELECT MIN(price)
        FROM Printer
        WHERE color = 'y'
    );
GO
-- Задача 3
SELECT
    Productt.maker,
    AVG(Laptop.screen) AS Средний_размер_экрана
FROM Productt
INNER JOIN Laptop
    ON Productt.model = Laptop.model
GROUP BY Productt.maker;
GO

-- Задача 4
SELECT
    Productt.maker,
    COUNT(DISTINCT Productt.model) AS Колво_моделей
FROM Productt
INNER JOIN PC
    ON Productt.model = PC.model
GROUP BY Productt.maker
HAVING COUNT(DISTINCT Productt.model) >= 3;
GO

-- Задача 5
SELECT
    Productt.maker,
    MAX(PC.price) AS Макс_цена
FROM Productt
INNER JOIN PC
    ON Productt.model = PC.model
GROUP BY Productt.maker;
GO

-- Задача 6
SELECT
    speed,
    AVG(price) AS Средняя_цена
FROM PC
WHERE speed > 600
GROUP BY speed
ORDER BY speed;
GO

-- Задача 7
SELECT Productt.maker
FROM Productt
INNER JOIN PC
    ON Productt.model = PC.model
WHERE PC.speed >= 750

INTERSECT

SELECT Productt.maker
FROM Productt
INNER JOIN Laptop
    ON Productt.model = Laptop.model
WHERE Laptop.speed >= 750;
GO

-- Задача 8
SELECT
    COUNT(*) AS Колво_производителей
FROM (
    SELECT
        maker
    FROM Productt
    GROUP BY maker
    HAVING COUNT(*) = 1
) AS Производители;
GO

```

![[Pasted image 20261116111704.png]]![[Pasted image 20261116111717.png]]![[Pasted image 20261116111726.png]]![[Pasted image 20261116111733.png]]