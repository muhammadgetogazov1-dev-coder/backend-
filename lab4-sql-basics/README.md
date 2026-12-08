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

Контрольные вопросы
1. Что такое SQL? Для чего он используется?
Ответ: SQL (Structured Query Language) — это язык структурированных запросов. Используется для создания, изменения и управления данными в реляционных базах данных (БД).

2. Что такое SQLite? Чем он отличается от PostgreSQL/MySQL?
Ответ: SQLite — это встраиваемая СУБД, которая хранит всю базу в одном локальном файле. Отличие в том, что SQLite не требует установки и настройки сервера (в отличие от PostgreSQL/MySQL), он работает прямо внутри программы.

3. Какие основные типы данных в SQLite?
Ответ:

INTEGER — целые числа.

REAL — дробные числа (с плавающей точкой).

TEXT — строки.

BLOB — бинарные данные (файлы, картинки).

NULL — пустое значение.

4. Как создать таблицу? Что такое PRIMARY KEY?
Ответ: CREATE TABLE имя_таблицы (...);. PRIMARY KEY — это первичный ключ, уникальный идентификатор каждой строки (он не может быть пустым и не может повторяться).

5. Как вставить данные? Что делает INSERT?
Ответ: INSERT INTO таблица (колонки) VALUES (значения);. Команда INSERT добавляет новую строку с данными в таблицу.

6. Как выбрать все данные из таблицы?
Ответ: SELECT * FROM имя_таблицы;. Звездочка * означает «выбрать все колонки».

7. Как выбрать данные с условием? Что такое WHERE?
Ответ: SELECT * FROM таблица WHERE условие;. WHERE используется для фильтрации строк (например, WHERE price > 1000).

8. Как обновить данные? Что делает UPDATE?
Ответ: UPDATE таблица SET колонка = значение WHERE условие;. UPDATE изменяет существующие данные. Всегда пишите WHERE, иначе обновятся все строки!

9. Как удалить данные? Что делает DELETE?
Ответ: DELETE FROM таблица WHERE условие;. DELETE удаляет строки. Если не написать WHERE, удалится вся таблица.

10. Что такое AUTOINCREMENT?
Ответ: Это свойство колонки PRIMARY KEY, при котором база данных автоматически присваивает новой строке номер, увеличивая его на 1 (1, 2, 3...).

11. Как отсортировать данные? Что делает ORDER BY?
Ответ: ORDER BY колонка ASC (по возрастанию) или DESC (по убыванию). Сортирует вывод данных.

12. Как ограничить количество строк? Что такое LIMIT и OFFSET?
Ответ: LIMIT задает максимальное количество строк в ответе. OFFSET пропускает указанное количество строк. Пример: LIMIT 5 OFFSET 10 (пропустить 10, показать 5).

13. Как реализовать поиск по подстроке? Что такое LIKE?
Ответ: С помощью LIKE. Символ % заменяет любое количество символов. Пример: WHERE name LIKE '%фон%' найдет «Смартфон».

14. Как выбрать данные в диапазоне? Что такое BETWEEN?
Ответ: WHERE price BETWEEN 100 AND 500. Выбирает значения в диапазоне (включительно).

15. Как выбрать данные из списка? Что такое IN?
Ответ: WHERE id IN (1, 5, 10). Выбирает строки, где значение совпадает с одним из перечисленных в скобках.

16. Какие агрегатные функции вы знаете?
Ответ: COUNT() (считает количество), SUM() (сумма), AVG() (среднее), MIN() (минимум), MAX() (максимум).

17. Что такое GROUP BY? Для чего используется?
Ответ: Группирует строки с одинаковыми значениями в одну. Используется вместе с агрегатными функциями (например, посчитать количество товаров в каждой категории).

18. Чем отличается WHERE от HAVING?
Ответ: WHERE фильтрует строки до группировки. HAVING фильтрует уже сгруппированные данные после GROUP BY.

19. Как реализовать пагинацию через SQL?
Ответ: Используя LIMIT (размер страницы) и OFFSET (сдвиг). Например, 2-я страница по 10 записей: LIMIT 10 OFFSET 10.

20. Как избежать SQL-инъекций? Что такое параметризованные запросы?
Ответ: Использовать параметризованные запросы (знаки ?). В вашем коде: db.prepare('... WHERE name = ?').run(name). База отделяет SQL-код от данных, и хакер не сможет внедрить свой код.

21. Что такое FOREIGN KEY? Зачем нужен?
Ответ: Внешний ключ. Колонка, которая ссылается на PRIMARY KEY в другой таблице. Нужен для связи таблиц и защиты от добавления данных, которых не существует (например, нельзя добавить товар в несуществующую категорию).

22. Что такое JOIN? Какие виды JOIN вы знаете?
Ответ: Команда для объединения данных из двух и более таблиц. Виды: INNER JOIN, LEFT JOIN, RIGHT JOIN, FULL JOIN.

23. Чем отличается INNER JOIN от LEFT JOIN?
Ответ: INNER JOIN покажет только те строки, где есть совпадения в обеих таблицах. LEFT JOIN покажет все строки из левой таблицы, даже если в правой для них нет совпадений (тогда подставит NULL).

24. Что такое подзапрос? Приведите пример.
Ответ: Это SQL-запрос внутри другого запроса. Пример: SELECT * FROM items WHERE price > (SELECT AVG(price) FROM items); (найти товары дороже среднего).

25. Что такое транзакция? Что делают BEGIN, COMMIT, ROLLBACK?
Ответ: Транзакция — это группа операций, которые выполняются вместе (всё или ничего). BEGIN — начать, COMMIT — сохранить изменения, ROLLBACK — отменить их в случае ошибки.

26. Что такое индекс? Зачем нужен? Как создать?
Ответ: Это структура для ускорения поиска (как оглавление книги). Создается командой CREATE INDEX имя_индекса ON таблица (колонка);.

27. Как организовать миграции БД?
Ответ: Через специальные скрипты (или библиотеки, например, Knex.js). Каждая миграция имеет метод up (создать/изменить таблицу) и down (откатить изменения).

28. Что такое нормализация? Какие нормальные формы вы знаете?
Ответ: Это процесс организации данных для устранения дублей.

1НФ: данные атомарны (нет массивов в ячейках).

2НФ: 1НФ + нет частичных зависимостей.

3НФ: 2НФ + неключевые поля не зависят друг от друга.

29. Как оптимизировать SQL-запросы?
Ответ: Использовать индексы, не делать SELECT * (выбирать только нужные поля), не использовать сложные функции в WHERE, использовать LIMIT.

30. Что такое EXPLAIN? Как использовать для анализа запросов?
Ответ: Команда EXPLAIN QUERY PLAN перед запросом. Она показывает, как база данных будет выполнять запрос (какие индексы задействует). Помогает найти медленные места.

