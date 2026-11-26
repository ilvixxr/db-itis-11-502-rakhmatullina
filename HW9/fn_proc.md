# HW9 — Процедуры, функции и PL/pgSQL

## 1. Процедуры (3 шт.) + запрос просмотра всех процедур

### 1.1. Процедура добавления нового клиента
**Что делает:** Принимает имя, фамилию и телефон, автоматически подставляет текущую дату регистрации.

```sql
CREATE OR REPLACE PROCEDURE add_new_client(
    p_first_name VARCHAR,
    p_last_name VARCHAR,
    p_phone VARCHAR
)
LANGUAGE plpgsql
AS $$
BEGIN
    INSERT INTO client (first_name, last_name, phone, registration_date)
    VALUES (p_first_name, p_last_name, p_phone, CURRENT_DATE);
    
    RAISE NOTICE 'Клиент % % успешно добавлен', p_first_name, p_last_name;
END;
$$;

-- вызов процедуры
CALL add_new_client('Новый', 'Клиент', '+7-999-888-77-66');
```

### 1.2. Процедура изменения цены абонемента
**Что делает:** Принимает ID абонемента и новую цену, обновляет запись.

```sql
CREATE OR REPLACE PROCEDURE update_membership_price(
    p_membership_id INT,
    p_new_price NUMERIC
)
LANGUAGE plpgsql
AS $$
BEGIN
    UPDATE membership 
    SET price = p_new_price 
    WHERE membership_id = p_membership_id;
    
    RAISE NOTICE 'Цена абонемента ID=% изменена на %', p_membership_id, p_new_price;
END;
$$;

-- вызов процедуры
CALL update_membership_price(1, 4500.00);
```

### 1.3. Процедура удаления клиента (с проверкой)
**Что делает:** Удаляет клиента по ID, но только если у него нет активных абонементов.

```sql
CREATE OR REPLACE PROCEDURE delete_client_safe(p_client_id INT)
LANGUAGE plpgsql
AS $$
DECLARE
    v_membership_count INT;
BEGIN
    SELECT COUNT(*) INTO v_membership_count 
    FROM membership WHERE client_id = p_client_id;
    
    IF v_membership_count > 0 THEN
        RAISE EXCEPTION 'Нельзя удалить клиента ID=%. У него есть % абонемент(ов).', p_client_id, v_membership_count;
    ELSE
        DELETE FROM client WHERE client_id = p_client_id;
        RAISE NOTICE 'Клиент ID=% удален.', p_client_id;
    END IF;
END;
$$;

-- вызов процедуры
CALL delete_client_safe(999); -- выдаст ошибку, если есть абонементы
```

### 1.4. Запрос просмотра всех процедур
**Что хотим получить:** Вывести список всех созданных пользовательских процедур в базе.

```sql
SELECT routine_name, routine_type 
FROM information_schema.routines 
WHERE routine_type = 'PROCEDURE' 
  AND routine_schema = 'public';
```

---

## 2. Функции (3 шт.) + Функции с переменными (3 шт.) + Запрос просмотра всех функций

### 2.1. Обычные функции (3 шт.)

**Функция 1: Получить полное имя тренера**
```sql
CREATE OR REPLACE FUNCTION get_trainer_full_name(p_trainer_id INT)
RETURNS VARCHAR AS $$
DECLARE
    v_full_name VARCHAR;
BEGIN
    SELECT first_name || ' ' || last_name INTO v_full_name
    FROM trainer WHERE trainer_id = p_trainer_id;
    RETURN v_full_name;
END;
$$ LANGUAGE plpgsql;

-- вызов
SELECT get_trainer_full_name(1);
```

**Функция 2: Посчитать количество тренировок тренера**
```sql
CREATE OR REPLACE FUNCTION count_trainings_by_trainer(p_trainer_id INT)
RETURNS INT AS $$
DECLARE
    v_count INT;
BEGIN
    SELECT COUNT(*) INTO v_count FROM training WHERE trainer_id = p_trainer_id;
    RETURN v_count;
END;
$$ LANGUAGE plpgsql;

-- вызов 
SELECT count_trainings_by_trainer(1);
```

**Функция 3: Получить суммарную стоимость всех абонементов клиента**
```sql
CREATE OR REPLACE FUNCTION get_client_total_spent(p_client_id INT)
RETURNS NUMERIC AS $$
DECLARE
    v_total NUMERIC;
BEGIN
    SELECT COALESCE(SUM(price), 0) INTO v_total FROM membership WHERE client_id = p_client_id;
    RETURN v_total;
END;
$$ LANGUAGE plpgsql;

-- вызов 
SELECT get_client_total_spent(1);
```

### 2.2. Функции с переменными

**Функция 4: Рассчитать возраст клиента**
```sql
CREATE OR REPLACE FUNCTION calculate_client_age(p_client_id INT)
RETURNS INT AS $$
DECLARE
    v_birth_date DATE;
    v_age INT;
BEGIN
    SELECT birth_date INTO v_birth_date FROM client WHERE client_id = p_client_id;
    
    IF v_birth_date IS NULL THEN
        RETURN NULL;
    END IF;
    
    v_age := EXTRACT(YEAR FROM AGE(CURRENT_DATE, v_birth_date));
    RETURN v_age;
END;
$$ LANGUAGE plpgsql;
--вызов
SELECT calculate_client_age(1) AS client_age;
```

**Функция 5: Определить категорию клиента по сумме покупок**
```sql
CREATE OR REPLACE FUNCTION get_client_category(p_client_id INT)
RETURNS VARCHAR AS $$
DECLARE
    v_total NUMERIC;
    v_category VARCHAR;
BEGIN
    SELECT COALESCE(SUM(price), 0) INTO v_total FROM membership WHERE client_id = p_client_id;
    
    IF v_total > 20000 THEN
        v_category := 'VIP';
    ELSIF v_total > 5000 THEN
        v_category := 'Постоянный';
    ELSE
        v_category := 'Новичок';
    END IF;
    
    RETURN v_category;
END;
$$ LANGUAGE plpgsql;
--вызов
SELECT get_client_category(1) AS category;
```

**Функция 6: Получить имя клиента по его email**
```sql
CREATE OR REPLACE FUNCTION get_client_name_by_email(p_email VARCHAR)
RETURNS VARCHAR
LANGUAGE plpgsql
AS $$
DECLARE
    client_full_name VARCHAR;
BEGIN
    SELECT first_name || ' ' || last_name INTO client_full_name
    FROM client
    WHERE email = p_email;
    
    RETURN client_full_name;
END;
$$;

-- вызов
SELECT get_client_name_by_email('ivanov@mail.ru');
```

### 2.3. Запрос просмотра всех функций
**Что хотим получить:** Вывести список всех пользовательских функций.

```sql
SELECT routine_name, data_type AS return_type 
FROM information_schema.routines 
WHERE routine_type = 'FUNCTION' 
  AND routine_schema = 'public';
```

---

## 3. Блок DO (1 шт.)

**Блок DO** — это анонимный блок кода, который выполняется один раз и не сохраняется в базе как процедура или функция. Подходит для разовых операций.

**Что делает:** Выводит приветствие и текущую дату.

```sql
DO $$
DECLARE
    v_today DATE := CURRENT_DATE;
    v_client_count INT;
BEGIN
    SELECT COUNT(*) INTO v_client_count FROM client;
    
    RAISE NOTICE 'Сегодня: %', v_today;
    RAISE NOTICE 'В базе зарегистрировано клиентов: %', v_client_count;
END;
$$;
```

---

## 4. Оператор IF (1 шт.)

**Что делает:** Проверяет стаж тренера и выводит сообщение.

```sql
DO $$
DECLARE
    v_hire_date DATE;
    v_experience INT;
BEGIN
    SELECT hire_date INTO v_hire_date FROM trainer WHERE trainer_id = 1;
    
    IF v_hire_date IS NOT NULL THEN
        v_experience := EXTRACT(YEAR FROM AGE(CURRENT_DATE, v_hire_date));
        
        IF v_experience > 5 THEN
            RAISE NOTICE 'Тренер опытный. Стаж: % лет', v_experience;
        ELSE
            RAISE NOTICE 'Тренер относительно новый. Стаж: % лет', v_experience;
        END IF;
    END IF;
END;
$$;
```

---

## 5. Оператор CASE (1 шт.)

**Что делает:** В зависимости от типа абонемента выводит его описание.

```sql
DO $$
DECLARE
    v_type VARCHAR;
    v_description VARCHAR;
BEGIN
    SELECT type INTO v_type FROM membership WHERE membership_id = 1;
    
    CASE v_type
        WHEN 'Месячный' THEN
            v_description := 'Стандартный абонемент на 1 месяц.';
        WHEN 'Годовой' THEN
            v_description := 'Выгодный абонемент на 1 год.';
        WHEN 'Полугодовой' THEN
            v_description := 'Абонемент на 6 месяцев.';
        ELSE
            v_description := 'Неизвестный тип абонемента.';
    END CASE;
    
    RAISE NOTICE 'Абонемент "%": %', v_type, v_description;
END;
$$;
```

---

## 6. Цикл WHILE (1 шт.)

**Что делает:** Создает несколько тестовых записей в цикле (например, добавляет 3-х новых клиентов с порядковыми номерами).

```sql
DO $$
DECLARE
    i INT := 1;
BEGIN
    WHILE i <= 3 LOOP
        INSERT INTO client (first_name, last_name, phone)
        VALUES ('Тест', 'Клиент_' || i, '+7-000-000-00-0' || i);
        
        RAISE NOTICE 'Добавлен Тест Клиент_%', i;
        i := i + 1;
    END LOOP;
END;
$$;
```

---

## 7. Обработка исключений EXCEPTION (1 шт.)

**Что делает:** Пытается обновить цену абонемента. Если возникает ошибка , блок `EXCEPTION` перехватывает ее и выводит понятное сообщение, не прерывая выполнение всей программы.

```sql
DO $$
BEGIN
    -- Пытаемся обновить несуществующий ID или допустить другую ошибку
    UPDATE membership SET price = -100 WHERE membership_id = 9999;
    
    RAISE NOTICE 'Обновление прошло успешно.';
    
EXCEPTION
    WHEN OTHERS THEN
        RAISE NOTICE 'Произошла ошибка при обновлении: %', SQLERRM;
END;
$$;
```

---

## 8. Генерация исключений RAISE (1 шт.)

**Что делает:** Проверяет, что цена абонемента не может быть отрицательной. Если она отрицательная, генерирует исключение (выбрасывает ошибку).

```sql
DO $$
DECLARE
    v_price NUMERIC := -500;
BEGIN
    IF v_price < 0 THEN
        RAISE EXCEPTION 'Недопустимая цена абонемента: %. Цена не может быть отрицательной!', v_price;
    END IF;
END;
$$;
```
