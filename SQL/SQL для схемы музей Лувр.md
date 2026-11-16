```SQL
DROP TABLE IF EXISTS Материал
DROP TABLE IF EXISTS Информация_об_экспонате
DROP TABLE IF EXISTS Экспонат
DROP TABLE IF EXISTS Тип_экспоната
DROP TABLE IF EXISTS Статус
DROP TABLE IF EXISTS Сотрудник
DROP TABLE IF EXISTS Местонахождение
DROP TABLE IF EXISTS Коллекция
DROP TABLE IF EXISTS Автор
DROP TABLE IF EXISTS Стиль
DROP TABLE IF EXISTS Век
GO


CREATE TABLE Тип_экспоната (
    ID SMALLINT IDENTITY(1, 1) PRIMARY KEY NOT NULL,
    Название NVARCHAR(50) NOT NULL UNIQUE
);

CREATE TABLE Статус (
    ID SMALLINT IDENTITY(1, 1) PRIMARY KEY NOT NULL,
    Название NVARCHAR(50) NOT NULL UNIQUE
);

CREATE TABLE Сотрудник (
    ID SMALLINT IDENTITY(1, 1) PRIMARY KEY NOT NULL,
    ФИО NVARCHAR(100) NOT NULL,
    Должность NVARCHAR(100) NOT NULL
);

CREATE TABLE Местонахождение (
    ID SMALLINT IDENTITY(1, 1) PRIMARY KEY NOT NULL,
    Код NVARCHAR(20) NOT NULL UNIQUE,
    Этаж INT NOT NULL,
    Крыло NVARCHAR(50) NOT NULL,
    CHECK (Этаж >= 0)
);

CREATE TABLE Коллекция (
    ID SMALLINT IDENTITY(1, 1) PRIMARY KEY NOT NULL,
    Название NVARCHAR(100) NOT NULL UNIQUE,
    Описание NVARCHAR(255) NULL
);

CREATE TABLE Автор (
    ID SMALLINT IDENTITY(1, 1) PRIMARY KEY NOT NULL,
    ФИО NVARCHAR(100) NOT NULL,
    Псевдоним NVARCHAR(100) NULL,
    Год_рождения INT NOT NULL,
    Год_смерти INT NULL,
    Биография NVARCHAR(500) NULL,
    CHECK (Год_рождения <> 0),
    CHECK (Год_смерти IS NULL OR Год_смерти >= Год_рождения)
);

CREATE TABLE Стиль (
    ID SMALLINT IDENTITY(1, 1) PRIMARY KEY NOT NULL,
    Название NVARCHAR(50) NOT NULL UNIQUE
);

CREATE TABLE Век (
    ID SMALLINT IDENTITY(1, 1) PRIMARY KEY NOT NULL,
    Номер_века SMALLINT NOT NULL UNIQUE,
    Название NVARCHAR(50) NOT NULL,
    CHECK (Номер_века BETWEEN -21 AND 21 AND Номер_века <> 0)
);

CREATE TABLE Экспонат (
    ID INT IDENTITY(1, 1) PRIMARY KEY NOT NULL,
    Инвентарный_номер NVARCHAR(30) NOT NULL UNIQUE,
    Название NVARCHAR(150) NOT NULL,
    Год_создания INT NOT NULL,
    Стоимость DECIMAL(15, 2) NOT NULL,
    ID_Типа SMALLINT NOT NULL,
    ID_Статуса SMALLINT NOT NULL,
    ID_Сотрудника SMALLINT NOT NULL,
    ID_Местонахождения SMALLINT NOT NULL,
    ID_Коллекции SMALLINT NULL,
    ID_Автора SMALLINT NOT NULL,
    ID_Стиля SMALLINT NOT NULL,
    ID_Века SMALLINT NOT NULL,
    Дата_изменения_статуса DATE NOT NULL,
    Комментарий NVARCHAR(255) NULL,

    FOREIGN KEY (ID_Типа) REFERENCES Тип_экспоната(ID),
    FOREIGN KEY (ID_Статуса) REFERENCES Статус(ID),
    FOREIGN KEY (ID_Сотрудника) REFERENCES Сотрудник(ID),
    FOREIGN KEY (ID_Местонахождения) REFERENCES Местонахождение(ID),
    FOREIGN KEY (ID_Коллекции) REFERENCES Коллекция(ID),
    FOREIGN KEY (ID_Автора) REFERENCES Автор(ID),
    FOREIGN KEY (ID_Стиля) REFERENCES Стиль(ID),
    FOREIGN KEY (ID_Века) REFERENCES Век(ID),

    CHECK (Год_создания <> 0),
    CHECK (Стоимость >= 0)
);

CREATE TABLE Информация_об_экспонате (
    ID INT IDENTITY(1, 1) PRIMARY KEY NOT NULL,
    ID_Экспоната INT NOT NULL UNIQUE,
    Фото NVARCHAR(255) NULL,
    Описание NVARCHAR(500) NULL,
    Ширина DECIMAL(8, 2) NULL,
    Высота DECIMAL(8, 2) NULL,
    Глубина DECIMAL(8, 2) NULL,

    FOREIGN KEY (ID_Экспоната) REFERENCES Экспонат(ID),

    CHECK (Ширина IS NULL OR Ширина > 0),
    CHECK (Высота IS NULL OR Высота > 0),
    CHECK (Глубина IS NULL OR Глубина > 0)
);

CREATE TABLE Материал (
    ID INT IDENTITY(1, 1) PRIMARY KEY NOT NULL,
    Название NVARCHAR(100) NOT NULL,
    ID_Информации INT NOT NULL,

    FOREIGN KEY (ID_Информации)
        REFERENCES Информация_об_экспонате(ID)
);
GO

-- 1. экспоната

INSERT INTO Тип_экспоната (Название) VALUES
(N'Картина'),
(N'Скульптура'),
(N'Декоративное искусство');

SELECT * FROM Тип_экспоната;
GO


-- 2. статус

INSERT INTO Статус (Название) VALUES
(N'В зале'),
(N'На реставрации'),
(N'На хранении');

SELECT * FROM Статус;
GO


-- 3. сотрудник

INSERT INTO Сотрудник (ФИО, Должность) VALUES
(N'Александр Иванов', N'Хранитель музея'),
(N'Мария Петрова', N'Реставратор'),
(N'Дмитрий Смирнов', N'Научный сотрудник');

SELECT * FROM Сотрудник;
GO


-- 4. местонахождение

INSERT INTO Местонахождение (Код, Этаж, Крыло) VALUES
(N'A-101', 1, N'Денон'),
(N'B-205', 2, N'Сюлли'),
(N'C-310', 3, N'Ришелье');

SELECT * FROM Местонахождение;
GO


-- 5. коллекция

INSERT INTO Коллекция (Название, Описание) VALUES
(N'Живопись Италии', N'Коллекция итальянской живописи'),
(N'Античная скульптура', N'Коллекция античных скульптур'),
(N'Живопись Франции', N'Коллекция французской живописи');

SELECT * FROM Коллекция;
GO


-- 6. автор

INSERT INTO Автор
(ФИО, Псевдоним, Год_рождения, Год_смерти, Биография) VALUES

(N'Леонардо да Винчи', NULL, 1452, 1519,
 N'Итальянский художник и ученый'),

(N'Александрос Антиохийский', NULL, -100, NULL,
 N'Древнегреческий скульптор'),

(N'Эжен Делакруа', NULL, 1798, 1863,
 N'Французский художник-романтик');

SELECT * FROM Автор;
GO


-- 7. стиль

INSERT INTO Стиль (Название) VALUES
(N'Возрождение'),
(N'Античное искусство'),
(N'Романтизм');

SELECT * FROM Стиль;
GO


-- 8. век

INSERT INTO Век (Номер_века, Название) VALUES
(-2, N'II век до н. э.'),
(16, N'XVI век'),
(19, N'XIX век');

SELECT * FROM Век;
GO



INSERT INTO Экспонат
(Инвентарный_номер, Название, Год_создания, Стоимость,
 ID_Типа, ID_Статуса, ID_Сотрудника, ID_Местонахождения,
 ID_Коллекции, ID_Автора, ID_Стиля, ID_Века,
 Дата_изменения_статуса, Комментарий)
VALUES

(N'L-001', N'Мона Лиза', 1503, 850000000,
 1, 1, 1, 1, 1, 1, 1, 2,
 '2026-10-01', N'Находится в выставочном зале'),

(N'L-002', N'Венера Милосская', -100, 50000000,
 2, 1, 2, 2, 2, 2, 2, 1,
 '2026-10-05', N'Находится в выставочном зале'),

(N'L-003', N'Свобода, ведущая народ', 1830, 120000000,
 1, 3, 3, 3, 3, 3, 3, 3,
 '2026-10-10', N'Находится на хранении');

SELECT * FROM Экспонат;
GO


INSERT INTO Информация_об_экспонате
(ID_Экспоната, Фото, Описание, Ширина, Высота, Глубина)
VALUES

(1, N'mona_lisa.jpg',
 N'Портрет женщины, написанный Леонардо да Винчи',
 53, 77, NULL),

(2, N'venus.jpg',
 N'Античная мраморная скульптура богини Афродиты',
 90, 203, 50),

(3, N'liberty.jpg',
 N'Картина, посвященная Июльской революции',
 260, 325, NULL);

SELECT * FROM Информация_об_экспонате;
GO


INSERT INTO Материал (Название, ID_Информации) VALUES
(N'Деревянная доска', 1),
(N'Мрамор', 2),
(N'Холст и масло', 3);

SELECT * FROM Материал;
GO

```
![[Pasted image 20261112140113.png]]
![[Pasted image 20261112140130.png]]
![[Pasted image 20261112140145.png]]
![[Pasted image 20261112140202.png]]
![[Pasted image 20261112140221.png]]
![[Pasted image 20261112140233.png]]