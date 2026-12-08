# Лабораторная работа №4 (Средний уровень)

**Тема:** Изучение основ языка SQL и работа с реляционной базой данных SQLite.

**Выполнил:** Гетогазов Мухаммад Умарович
**Группа:** ПИЖ-б-о-25-2
**Вариант:** 6 (Сущность: Товары и Категории)

## Цель работы
Освоить базовые и продвинутые операции SQL. Научиться проектировать реляционные базы данных со связью «один-ко-многим», использовать внешние ключи (`FOREIGN KEY`), выполнять выборку данных с объединением таблиц (`JOIN`), а также применять агрегатные запросы с группировкой (`GROUP BY`).

## Команды для запуска

```bash
mkdir lab4-sql-basics
cd lab4-sql-basics
npm init -y
npm install better-sqlite3
node db.js

## Код 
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
```
вывод кода
```cpp
--- Все товары с названиями их категорий (JOIN) ---
[
  {
    id: 1,
    item_name: 'Смартфон',
    price: 30000,
    category_name: 'Электроника'
  },
  {
    id: 2,
    item_name: 'Ноутбук',
    price: 80000,
    category_name: 'Электроника'
  },
  {
    id: 3,
    item_name: 'Футболка',
    price: 1500,
    category_name: 'Одежда'
  },
  { id: 4, item_name: 'Джинсы', price: 4000, category_name: 'Одежда' },
  {
    id: 5,
    item_name: 'Роман "Война и мир"',
    price: 1200,
    category_name: 'Книги'
  }
]

--- Товары категории "Электроника" (WHERE + JOIN) ---
[
  { name: 'Смартфон', price: 30000 },
  { name: 'Ноутбук', price: 80000 }
]

--- Статистика по категориям (GROUP BY) ---
[
  { category_name: 'Электроника', total_items: 2, total_value: 700000 },
  { category_name: 'Одежда', total_items: 2, total_value: 155000 },
  { category_name: 'Книги', total_items: 1, total_value: 18000 }
]

--- UPDATE: повышаем цену смартфона ---
Обновлено записей: 1

--- DELETE: удаляем книгу ---
Удалено записей: 1

--- Итоговый список товаров ---
[
  { name: 'Смартфон', price: 35000 },
  { name: 'Ноутбук', price: 80000 },
  { name: 'Футболка', price: 1500 },
  { name: 'Джинсы', price: 4000 }
]
```


Вывод:
Успешно созданы две связанные таблицы categories и items с внешним ключом.

Выполнен JOIN для вывода товаров с их категориями.

Применен WHERE для фильтрации по названию категории.

Использован GROUP BY для подсчета количества и общей стоимости товаров в каждой категории.

Выполнены операции UPDATE (изменена цена) и DELETE (удален товар).