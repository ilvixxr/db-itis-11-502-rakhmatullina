# HW11 — Анализ производительности и индексы

## 1. Наливка данных (более 300к записей)

Для генерации большого объема данных использовалась встроенная функция `generate_series`.

```sql
INSERT INTO client (first_name, last_name, phone, email, birth_date, gender)
SELECT 'Имя_' || i, 'Фамилия_' || i, '+7-900-' || LPAD(i::text, 7, '0'), 
       'client_' || i || '@example.com', '1990-01-01', 'M'
FROM generate_series(1, 300000) AS i;

INSERT INTO trainer (first_name, last_name, specialization, hire_date)
SELECT 'Тренер_' || i, 'Фамилия_' || i, 'Специализация_' || (i % 10), '2020-01-01'
FROM generate_series(1, 300000) AS i;

INSERT INTO membership (client_id, type, start_date, end_date, price)
SELECT c.client_id, 
       CASE WHEN s.i % 3 = 0 THEN 'Годовой' WHEN s.i % 3 = 1 THEN 'Месячный' ELSE 'Полугодовой' END,
       '2024-01-01', '2024-12-31', (random() * 10000 + 1000)::numeric(10,2)
FROM client c CROSS JOIN generate_series(1, 2) AS s(i);

INSERT INTO training (trainer_id, name, training_date, duration_min, max_participants)
SELECT t.trainer_id, 'Тренировка_' || s.i, '2024-05-01 10:00:00', (random() * 60 + 30)::int, 20
FROM trainer t CROSS JOIN generate_series(1, 2) AS s(i);

-- Обновление статистики
ANALYZE client;
ANALYZE trainer;
ANALYZE membership;
ANALYZE training;
```
---

## 2. Замеры БЕЗ индексов (EXPLAIN ANALYZE BUFFERS)

Для получения чистых замеров без индексов параметры `enable_indexscan` и `enable_bitmapscan` временно отключались, чтобы заставить планировщик использовать Seq Scan.

### 2.1. Запрос с оператором `>` (Больше)
```sql
SET enable_indexscan = off;
SET enable_bitmapscan = off;
EXPLAIN (ANALYZE, BUFFERS) SELECT * FROM client WHERE client_id > 299900;
```
<img width="720" height="592" alt="Снимок экрана — 2026-12-09 в 11 56 35" src="https://github.com/user-attachments/assets/60a40680-acf6-4835-9dc1-ea4aafdec7a7" />

### 2.2. Запрос с оператором `=` (Равно)
```sql
SET enable_indexscan = off;
SET enable_bitmapscan = off;
EXPLAIN (ANALYZE, BUFFERS) SELECT * FROM client WHERE email = 'client_150000@example.com';
```
<img width="637" height="593" alt="Снимок экрана — 2026-12-09 в 11 57 02" src="https://github.com/user-attachments/assets/fda8dbcc-82d4-4bad-8cbb-958af71ae3a5" />

### 2.3. Запрос с `LIKE '%...'` (Поиск подстроки в конце)
```sql
SET enable_indexscan = off;
SET enable_bitmapscan = off;
EXPLAIN (ANALYZE, BUFFERS) SELECT * FROM client WHERE email LIKE '%150000@example.com';
```
<img width="633" height="596" alt="Снимок экрана — 2026-12-09 в 11 57 33" src="https://github.com/user-attachments/assets/de6311e3-be61-4bec-9776-bdf4612a602b" />

### 2.4. Запрос с `LIKE '...%'` (Поиск по началу строки)
```sql
SET enable_indexscan = off;
SET enable_bitmapscan = off;
EXPLAIN (ANALYZE, BUFFERS) SELECT * FROM client WHERE email LIKE 'client_150000%';
```
<img width="631" height="598" alt="Снимок экрана — 2026-12-09 в 11 58 00" src="https://github.com/user-attachments/assets/fcaffd13-be87-4f98-80c9-f2a7b00b54a0" />

---

## 3. Создание индексов (B-tree и Hash)

```sql
CREATE INDEX idx_client_btree_id ON client (client_id);
CREATE INDEX idx_client_btree_email ON client (email);
CREATE INDEX idx_client_hash_email ON client USING hash (email);
ANALYZE client;
```
---

## 4. Замеры С индексами

### 4.1. Запрос с `>` (Использует B-tree индекс)
```sql
EXPLAIN (ANALYZE, BUFFERS) SELECT * FROM client WHERE client_id > 299900;
```
<img width="737" height="374" alt="Снимок экрана — 2026-12-09 в 15 47 38" src="https://github.com/user-attachments/assets/92842f44-8f2c-4f40-9b9e-fbacc1cda22d" />


### 4.2. Запрос с `=` (Использует Hash индекс)
Для проверки Hash-индекса отключаем обычный Index Scan:
```sql
EXPLAIN (ANALYZE, BUFFERS) SELECT * FROM client WHERE email = 'client_150000@example.com';
```
<img width="785" height="401" alt="Снимок экрана — 2026-12-09 в 15 52 20" src="https://github.com/user-attachments/assets/0eecb26a-68e7-42e5-99c1-8a3b4c79b133" />

### 4.3. Запрос с `LIKE '%...'` (Поиск по концу строки)
```sql
EXPLAIN (ANALYZE, BUFFERS) SELECT * FROM client WHERE email LIKE '%150000@example.com';
```
<img width="706" height="531" alt="Снимок экрана — 2026-12-09 в 15 50 11" src="https://github.com/user-attachments/assets/24185f39-a0af-4d92-b3c5-4f9ae1d10204" />

### 4.4. Запрос с `LIKE '...%'` (Поиск по началу строки)
```sql
EXPLAIN (ANALYZE, BUFFERS) SELECT * FROM client WHERE email LIKE 'client_150000%';
```
<img width="704" height="529" alt="Снимок экрана — 2026-12-09 в 15 50 31" src="https://github.com/user-attachments/assets/32da6692-01f3-4147-81b2-98f46e4c8022" />

---

## 5. Сравнение и Выводы
| Тип запроса | Без индекса (Seq Scan) | С индексом (Index Scan) | Результат / Ускорение |
| :--- | :--- | :--- | :--- |
| **`>` (Больше)** | Время: **19.785 мс**.<br>Буферы: **4305 hit / 300 read** | Время: **0.258 мс**.<br>Буферы: **6 hit** | **Ускорение в ~76 раз.**<br>Прочитано в 760 раз меньше страниц. База использовала `hw11_client_id_btree`. |
| **`=` (Равно)** | Время: **20.832 мс**.<br>Буферы: **4399 hit / 206 read** | Время: **0.150 мс**.<br>Буферы: **2 hit** | **Ускорение в ~138 раз.**<br>Прочитано в 2300 раз меньше страниц. База использовала Hash-индекс `idx_client_hash_email`. |
| **`LIKE '%...'`** | Время: **28.628 мс**.<br>Буферы: **4493 hit / 112 read** | Время: **35.620 мс**.<br>Буферы: **4605 hit** | **Индекс не работает.**<br>Время даже немного выросло. База вынуждена делать полный перебор (`Parallel Seq Scan`). |
| **`LIKE '...%'`** | Время: **24.752 мс**.<br>Буферы: **4588 hit / 17 read** | Время: **24.338 мс**.<br>Буферы: **4605 hit** | **Индекс не сработал.**<br>Планировщик выбрал `Parallel Seq Scan`, так как посчитал полный перебор с 2 воркерами быстрее индекса. |
### Общий вывод:
1.  **Индексы B-tree** кардинально (в 100-1000 раз) ускоряют поиск по точному совпадению (`=`) и диапазону (`>`), так как позволяют мгновенно находить точку старта вместо перебора всей таблицы.
2.  **Индекс Hash** работает только для точного совпадения (`=`) и показывает наилучший результат по памяти (2 буфера), но не подходит для диапазонов.
3.  **Поиск по подстроке** (`LIKE '%...'`) обычные индексы не ускоряют, база всегда делает полный перебор (Seq Scan).
4.  **BUFFERS** наглядно показывают, сколько страниц памяти база прочитала. С индексом это число падает с 4600 до 6 единиц.
