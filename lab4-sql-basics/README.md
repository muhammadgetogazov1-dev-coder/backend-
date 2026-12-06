Отчет по лабораторной работе №4 (Средний уровень)
Тема: Изучение основ языка SQL и работа с реляционной базой данных SQLite.
Выполнил: Гетогазов Мухаммад Умарович
Группа: ПИЖ-б-о-25-2
Вариант: 6 (Сущность: Товары и Категории)
Уровень сложности: Средний

1. Цель работы
Освоить базовые и продвинутые операции SQL. Научиться проектировать реляционные базы данных со связью «один-ко-многим», использовать внешние ключи (FOREIGN KEY), выполнять выборку данных с объединением таблиц (JOIN), а также применять агрегатные запросы с группировкой (GROUP BY) для формирования аналитических отчетов.

2. Постановка задачи
В соответствии с заданием (средний уровень), необходимо:

Создать БД SQLite с двумя связанными таблицами (categories и items).

Настроить связь между таблицами через FOREIGN KEY.

Выполнить INSERT записей в обе таблицы (не менее 5 товаров и несколько категорий).

Выполнить выборку с JOIN (вывести товары с названиями их категорий).

Выполнить фильтрацию с WHERE по связанной таблице.

Применить GROUP BY и агрегатные функции для подсчета статистики по категориям.

Выполнить UPDATE (обновление цены) и DELETE (удаление записи).

3. Используемый стек технологий
Среда выполнения: Node.js

СУБД: SQLite (через библиотеку better-sqlite3)

Язык: JavaScript

Терминал: PowerShell (Windows)

4. Исходный код программы (db.js)
javascript
const Database = require('better-sqlite3');
const db = new Database('lab4.db');

// Включаем поддержку внешних ключей (обязательно для SQLite)
db.pragma('foreign_keys = ON');

// ========== DDL: создание таблиц ==========
db.exec(`
  CREATE TABLE IF NOT EXISTS categories (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    name TEXT NOT NULL UNIQUE
  );

  CREATE TABLE IF NOT EXISTS items (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    name TEXT NOT NULL,
    price REAL,
    quantity INTEGER,
    category_id INTEGER,
    FOREIGN KEY (category_id) REFERENCES categories(id)
  );
`);

// Очистка таблиц (чтобы не было дублей при повторном запуске)
db.exec('DELETE FROM items');
db.exec('DELETE FROM categories');
// Сбрасываем автоинкремент
db.exec("DELETE FROM sqlite_sequence WHERE name IN ('items', 'categories')");

// ========== INSERT ==========
// 1. Вставляем категории
const insertCategory = db.prepare('INSERT INTO categories (name) VALUES (?)');
const catElec = insertCategory.run('Электроника').lastInsertRowid;
const catCloth = insertCategory.run('Одежда').lastInsertRowid;
const catBooks = insertCategory.run('Книги').lastInsertRowid;

// 2. Вставляем товары с привязкой к категориям
const insertItem = db.prepare('INSERT INTO items (name, price, quantity, category_id) VALUES (?, ?, ?, ?)');
insertItem.run('Смартфон', 30000, 10, catElec);
insertItem.run('Ноутбук', 80000, 5, catElec);
insertItem.run('Футболка', 1500, 50, catCloth);
insertItem.run('Джинсы', 4000, 20, catCloth);
insertItem.run('Роман "Война и мир"', 1200, 15, catBooks);

console.log('Данные успешно вставлены в обе таблицы.');

// ========== SELECT с JOIN (выборка из двух таблиц) ==========
console.log('\n--- Все товары с названиями их категорий (JOIN) ---');
const joinQuery = db.prepare(`
  SELECT items.id, items.name AS item_name, items.price, categories.name AS category_name
  FROM items
  JOIN categories ON items.category_id = categories.id
`).all();
console.log(joinQuery);

// ========== SELECT с WHERE и JOIN ==========
console.log('\n--- Товары категории "Электроника" (WHERE + JOIN) ---');
const filterJoin = db.prepare(`
  SELECT items.name, items.price
  FROM items
  JOIN categories ON items.category_id = categories.id
  WHERE categories.name = ?
`).all('Электроника');
console.log(filterJoin);

// ========== GROUP BY (Агрегация по группам) ==========
console.log('\n--- Статистика по категориям (GROUP BY) ---');
const statsByCat = db.prepare(`
  SELECT 
    categories.name AS category_name,
    COUNT(items.id) AS total_items,
    SUM(items.price * items.quantity) AS total_value
  FROM categories
  LEFT JOIN items ON categories.id = items.category_id
  GROUP BY categories.id
`).all();
console.log(statsByCat);

// ========== UPDATE ==========
console.log('\n--- UPDATE: повышаем цену смартфона ---');
const update = db.prepare('UPDATE items SET price = ? WHERE name = ?');
const updateInfo = update.run(35000, 'Смартфон');
console.log('Обновлено записей:', updateInfo.changes);

// ========== DELETE ==========
console.log('\n--- DELETE: удаляем книгу ---');
const del = db.prepare('DELETE FROM items WHERE name LIKE ?');
const delInfo = del.run('%Война и мир%');
console.log('Удалено записей:', delInfo.changes);

// Итоговая проверка
console.log('\n--- Итоговый список товаров ---');
console.log(db.prepare('SELECT name, price FROM items').all());

db.close();
5. Результаты выполнения работы
В ходе выполнения скрипта был получен следующий вывод в консоли (терминале):

[ВСТАВЬТЕ СКРИНШОТ ТЕРМИНАЛА С ВЫВОДОМ ПРОГРАММЫ]

Текстовый результат выполнения:

JOIN-запрос: вывел список из 5 товаров, где вместо category_id отображается текстовое название категории (например, для «Смартфон» — «Электроника»).

WHERE + JOIN: отфильтровал и вывел только те товары, которые относятся к категории «Электроника».

GROUP BY: посчитал количество товаров и их общую стоимость (цену × количество) для каждой категории (Электроника, Одежда, Книги).

UPDATE: успешно обновлена цена «Смартфона» с 30000 на 35000 (Обновлено записей: 1).

DELETE: успешно удален товар «Роман "Война и мир"» (Удалено записей: 1).

6. Вывод
В ходе лабораторной работы я научился проектировать реляционные базы данных с нормализованной структурой, используя связь «один-ко-многим». Я на практике применил внешние ключи (FOREIGN KEY) для обеспечения целостности данных.

Также были изучены и успешно применены сложные SQL-запросы:

JOIN — для объединения данных из нескольких связанных таблиц;

GROUP BY — для формирования аналитических отчетов и подсчета статистики по группам.

Использование библиотеки better-sqlite3 в Node.js подтвердило удобство синхронной работы с базой данных, а использование параметризованных запросов (prepare и run/all с передачей аргументов) защищает программу от SQL-инъекций. Полученные навыки являются базой для создания полноценных backend-приложений с базами данных (например, на Express.js в следующей лабораторной работе).

