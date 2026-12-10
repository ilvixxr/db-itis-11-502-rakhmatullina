# HW10 

Для сбора логов работы триггеров таблица `trigger_logs`:
```sql
CREATE TABLE IF NOT EXISTS trigger_logs (
    log_id SERIAL PRIMARY KEY,
    event_time TIMESTAMP DEFAULT NOW(),
    table_name VARCHAR(50),
    action_type VARCHAR(20),
    details TEXT
);
```
---

## 1. Триггеры

### 1.1. Использование NEW
*Триггеры, которые работают с новыми данными (`NEW`).*

**Триггер 1 (NEW): Автоматическая установка email при вставке**
**Цель:** Если при добавлении клиента email пустой, подставить сгенерированный.
```sql
CREATE OR REPLACE FUNCTION set_default_email()
RETURNS TRIGGER AS $$
BEGIN
    IF NEW.email IS NULL THEN
        NEW.email := 'client_' || NEW.client_id || '@fitness.ru';
    END IF;
    RETURN NEW;
END;
$$ LANGUAGE plpgsql;

CREATE TRIGGER trg_before_insert_new_email
BEFORE INSERT ON client
FOR EACH ROW EXECUTE FUNCTION set_default_email();
```
<img width="415" height="69" alt="Снимок экрана — 2026-11-26 в 23 54 10" src="https://github.com/user-attachments/assets/8a284b0f-686e-4310-a16c-16340e8f91c8" />

**Триггер 2 (NEW): Ограничение длительности тренировки**
**Цель:** Не позволить создать тренировку длительностью более 180 минут.
```sql
CREATE OR REPLACE FUNCTION check_training_duration()
RETURNS TRIGGER AS $$
BEGIN
    IF NEW.duration_min > 180 THEN
        RAISE EXCEPTION 'Тренировка не может длиться дольше 180 минут!';
    END IF;
    RETURN NEW;
END;
$$ LANGUAGE plpgsql;

CREATE TRIGGER trg_before_insert_new_duration
BEFORE INSERT ON training
FOR EACH ROW EXECUTE FUNCTION check_training_duration();
```
<img width="685" height="586" alt="image" src="https://github.com/user-attachments/assets/d299a87f-aef7-4ae3-93e6-ad5440a55d3c" />

**Проверка:** `INSERT INTO training (trainer_id, name, training_date, duration_min, max_participants) VALUES (1, 'Марафон', '2024-06-01 10:00', 200, 20);` *(выдаст ошибку)*
<img width="551" height="78" alt="image" src="https://github.com/user-attachments/assets/bb7a2b47-b274-4b41-821a-2674f784636d" />

---

### 1.2. Использование OLD (2 шт.)
*Триггеры, которые работают со старыми данными (`OLD`).*

**Триггер 3 (OLD): Логирование удаления платежа**
**Цель:** Записать в лог, какой платеж и на какую сумму был удален.
```sql
CREATE OR REPLACE FUNCTION log_payment_deletion()
RETURNS TRIGGER AS $$
BEGIN
    INSERT INTO trigger_logs (table_name, action_type, details)
    VALUES ('payment', 'DELETE', 'Удален платеж на сумму ' || OLD.amount);
    RETURN OLD;
END;
$$ LANGUAGE plpgsql;

CREATE TRIGGER trg_after_delete_old_payment
AFTER DELETE ON payment
FOR EACH ROW EXECUTE FUNCTION log_payment_deletion();
```
<img width="719" height="342" alt="image" src="https://github.com/user-attachments/assets/59c2b28a-b9a1-498a-9a92-2c0007123afd" />

**Проверка:** `DELETE FROM payment WHERE payment_id = 1;` *(и посмотреть в trigger_logs)*
<img width="827" height="77" alt="image" src="https://github.com/user-attachments/assets/94bb8bcc-c17f-436c-9a95-103517fca34c" />

**Триггер 4 (OLD): Запрет изменения типа абонемента**
**Цель:** Если тип абонемента изменился (сравниваем `OLD.type` и `NEW.type`), выдать ошибку.
```sql
CREATE OR REPLACE FUNCTION prevent_type_change()
RETURNS TRIGGER AS $$
BEGIN
    IF OLD.type <> NEW.type THEN
        RAISE EXCEPTION 'Нельзя менять тип абонемента!';
    END IF;
    RETURN NEW;
END;
$$ LANGUAGE plpgsql;

CREATE TRIGGER trg_before_update_old_type
BEFORE UPDATE ON membership
FOR EACH ROW EXECUTE FUNCTION prevent_type_change();
```
<img width="540" height="388" alt="image" src="https://github.com/user-attachments/assets/debf4c7a-be50-4965-952c-d523d21146f5" />

**Проверка:** `UPDATE membership SET type = 'Годовой' WHERE membership_id = 1;` *(выдаст ошибку)*
<img width="547" height="85" alt="image" src="https://github.com/user-attachments/assets/70cafb8f-82ce-4e1c-931e-518899d1b77a" />

---

### 1.3. Событие BEFORE
*Триггеры, которые срабатывают до выполнения операции.*

**Триггер 5 (BEFORE): Установка даты создания**
**Цель:** При вставке тренировки автоматически проставить текущую дату и время.
```sql
CREATE OR REPLACE FUNCTION set_training_date()
RETURNS TRIGGER AS $$
BEGIN
    NEW.training_date := NOW();
    RETURN NEW;
END;
$$ LANGUAGE plpgsql;

CREATE TRIGGER trg_before_insert_training_date
BEFORE INSERT ON training
FOR EACH ROW EXECUTE FUNCTION set_training_date();
```
<img width="507" height="398" alt="image" src="https://github.com/user-attachments/assets/accd5fc6-ecf3-4d2f-8aa7-b2bf6074ccf3" />

**Проверка:** Вставить тренировку без даты и посмотреть, что дата появилась.

**Триггер 6 (BEFORE): Запрет удаления клиента с абонементом**
**Цель:** Запрет `DELETE`, если у клиента есть записи в `membership`.
```sql
CREATE OR REPLACE FUNCTION prevent_client_delete_before()
RETURNS TRIGGER AS $$
BEGIN
    IF EXISTS (SELECT 1 FROM membership WHERE client_id = OLD.client_id) THEN
        RAISE EXCEPTION 'У клиента есть абонементы! Удаление запрещено.';
    END IF;
    RETURN OLD;
END;
$$ LANGUAGE plpgsql;

CREATE TRIGGER trg_before_delete_client
BEFORE DELETE ON client
FOR EACH ROW EXECUTE FUNCTION prevent_client_delete_before();
```
<img width="746" height="400" alt="image" src="https://github.com/user-attachments/assets/95dbc12c-b36e-4e37-8c93-b9dc1f007aad" />

**Проверка:** `DELETE FROM client WHERE client_id = 1;` *(выдаст ошибку)*
<img width="578" height="95" alt="image" src="https://github.com/user-attachments/assets/e96bd622-c060-4796-afc6-2a1ad9798cba" />

---

### 1.4. Событие AFTER
*Триггеры, которые срабатывают после выполнения операции.*

**Триггер 7 (AFTER): Логирование добавления клиента**
**Цель:** Запись в лог факта добавления нового клиента.
```sql
CREATE OR REPLACE FUNCTION log_new_client_after()
RETURNS TRIGGER AS $$
BEGIN
    INSERT INTO trigger_logs (table_name, action_type, details)
    VALUES ('client', 'INSERT', 'Добавлен клиент ID ' || NEW.client_id);
    RETURN NEW;
END;
$$ LANGUAGE plpgsql;

CREATE TRIGGER trg_after_insert_client
AFTER INSERT ON client
FOR EACH ROW EXECUTE FUNCTION log_new_client_after();
```
<img width="681" height="408" alt="image" src="https://github.com/user-attachments/assets/da45bf0b-4c68-4302-92f4-f679f97f2cb8" />

**Проверка:** Вставить клиента и проверить `trigger_logs`.
<img width="782" height="78" alt="image" src="https://github.com/user-attachments/assets/36f6d553-78f2-40cb-92d2-3d19d7a8b980" />


**Триггер 8 (AFTER): Логирование изменения цены**
**Цель:** Запись в лог изменения цены абонемента.
```sql
CREATE OR REPLACE FUNCTION log_price_update_after()
RETURNS TRIGGER AS $$
BEGIN
    IF OLD.price <> NEW.price THEN
        INSERT INTO trigger_logs (table_name, action_type, details)
        VALUES ('membership', 'UPDATE', 'Цена изменена с ' || OLD.price || ' на ' || NEW.price);
    END IF;
    RETURN NEW;
END;
$$ LANGUAGE plpgsql;

CREATE TRIGGER trg_after_update_price
AFTER UPDATE ON membership
FOR EACH ROW EXECUTE FUNCTION log_price_update_after();
<img width="746" height="420" alt="image" src="https://github.com/user-attachments/assets/283d231e-6909-4e88-b343-43fe70507a5d" />

```
**Проверка:** `UPDATE membership SET price = 4000 WHERE membership_id = 1;`
<img width="836" height="86" alt="image" src="https://github.com/user-attachments/assets/2360cb2b-0ad6-44d9-a227-dd25ec9165f2" />

---

### 1.5. Row level (Строчные триггеры)
*Триггеры `FOR EACH ROW` срабатывают для каждой строки. Примеры выше (Триггеры 1, 3, 5, 7) уже являются строчными. Но сделаем еще два специфичных.*

**Триггер 9 (ROW): Защита от отрицательной цены**
**Цель:** Не дать установить отрицательную цену абонемента.
```sql
CREATE OR REPLACE FUNCTION check_positive_price()
RETURNS TRIGGER AS $$
BEGIN
    IF NEW.price < 0 THEN
        RAISE EXCEPTION 'Цена не может быть отрицательной!';
    END IF;
    RETURN NEW;
END;
$$ LANGUAGE plpgsql;

CREATE TRIGGER trg_row_check_price
BEFORE UPDATE ON membership
FOR EACH ROW EXECUTE FUNCTION check_positive_price();
```
<img width="318" height="71" alt="image" src="https://github.com/user-attachments/assets/c37a272d-f2ac-4945-9b0b-b3214dc7c9f6" />

**Проверка:** `UPDATE membership SET price = -100 WHERE membership_id = 1;` *(ошибка)*
<img width="519" height="48" alt="image" src="https://github.com/user-attachments/assets/1b428cfb-2df1-41fe-9504-3b0340082a91" />


**Триггер 10 (ROW): Логирование посещения**
**Цель:** Если клиент пришел (attended = TRUE), записать это в лог.
```sql
CREATE OR REPLACE FUNCTION log_visit_attended()
RETURNS TRIGGER AS $$
BEGIN
    IF NEW.attended = TRUE THEN
        INSERT INTO trigger_logs (table_name, action_type, details)
        VALUES ('visit', 'INSERT', 'Клиент ' || NEW.client_id || ' посетил тренировку ' || NEW.training_id);
    END IF;
    RETURN NEW;
END;
$$ LANGUAGE plpgsql;

CREATE TRIGGER trg_row_log_visit
AFTER INSERT ON visit
FOR EACH ROW EXECUTE FUNCTION log_visit_attended();
```
<img width="315" height="56" alt="image" src="https://github.com/user-attachments/assets/06e9dfea-928e-4a1f-9fef-80beae548019" />

**Проверка:** Вставить запись в `visit` с `attended = true`.
<img width="823" height="75" alt="image" src="https://github.com/user-attachments/assets/4e52abcb-f28b-438b-8e38-c58d7e72dacb" />

---

### 1.6. Statement level (Операторные триггеры)
*Триггеры `FOR EACH STATEMENT` срабатывают один раз на весь запрос.*

**Триггер 11 (STATEMENT): Очистка кэша**
**Цель:** При любом обновлении таблицы тренировок делать пометку в логе.
```sql
CREATE OR REPLACE FUNCTION log_training_stmt()
RETURNS TRIGGER AS $$
BEGIN
    INSERT INTO trigger_logs (table_name, action_type, details)
    VALUES ('training', 'UPDATE STATEMENT', 'Массовое обновление тренировок');
    RETURN NULL; -- Для STATEMENT всегда NULL
END;
$$ LANGUAGE plpgsql;

CREATE TRIGGER trg_stmt_update_training
AFTER UPDATE ON training
FOR EACH STATEMENT EXECUTE FUNCTION log_training_stmt();
```
<img width="372" height="65" alt="image" src="https://github.com/user-attachments/assets/ff41e978-071e-40b5-a52d-cd0db14d7212" />

**Проверка:** Обновить все строки: `UPDATE training SET duration_min = 60;` (в лог добавится 1 запись).
<img width="843" height="74" alt="image" src="https://github.com/user-attachments/assets/80f27250-7f31-40b1-bc87-70869c0cea90" />


**Триггер 12 (STATEMENT): Логирование массовой вставки**
**Цель:** Отметить в логе факт массового добавления платежей.
```sql
CREATE OR REPLACE FUNCTION log_payment_stmt()
RETURNS TRIGGER AS $$
BEGIN
    INSERT INTO trigger_logs (table_name, action_type, details)
    VALUES ('payment', 'INSERT STATEMENT', 'Массовая вставка платежей');
    RETURN NULL;
END;
$$ LANGUAGE plpgsql;

CREATE TRIGGER trg_stmt_insert_payment
BEFORE INSERT ON payment
FOR EACH STATEMENT EXECUTE FUNCTION log_payment_stmt();
```
<img width="399" height="75" alt="image" src="https://github.com/user-attachments/assets/7bd3ad3b-3b0d-4b76-b928-969e22387850" />

**Проверка:** Вставить несколько строк одним `INSERT`.
<img width="810" height="75" alt="image" src="https://github.com/user-attachments/assets/e91c8844-fa88-49c3-b6a7-a38d5584a57b" />

---

## 2. Отображение списка триггеров

```sql
SELECT 
    event_object_table AS table_name,
    trigger_name,
    event_manipulation AS event,
    action_timing AS timing,
    action_orientation AS level
FROM information_schema.triggers
WHERE trigger_schema = 'public'
ORDER BY table_name;
```
<img width="694" height="345" alt="image" src="https://github.com/user-attachments/assets/9c2da615-eced-402c-af90-6ca55a003c40" />

---

## 3. Cron

```sql
CREATE EXTENSION IF NOT EXISTS pg_cron;
```

### 3.1. Крон 1: Очистка старых логов
**Цель:** Каждый день в полночь удалять логи старше 30 дней.
```sql
SELECT cron.schedule(
    'clean_old_logs',
    '0 0 * * *',
    $$DELETE FROM trigger_logs WHERE event_time < NOW() - INTERVAL '30 days'$$
);
```

### 3.2. Крон 2: Проверка абонементов
**Цель:** Каждое утро проверять, не истек ли срок абонемента.
```sql
SELECT cron.schedule(
    'check_expired_memberships',
    '0 8 * * *',
    $$INSERT INTO trigger_logs (table_name, action_type, details) 
      SELECT 'membership', 'CRON', 'Проверка истекших абонементов'$$
);
```

### 3.3. Крон 3: Бэкап
**Цель:** Каждое воскресенье делать отметку о бэкапе.
```sql
SELECT cron.schedule(
    'weekly_backup',
    '0 3 * * 0',
    $$INSERT INTO trigger_logs (table_name, action_type, details) 
      VALUES ('system', 'BACKUP', 'Запущен бэкап')$$
);
```

### 3.4. Запрос на просмотр истории кронов
```sql
SELECT
    r.jobid,
    j.jobname,
    j.schedule,
    r.status,
    r.return_message,
    r.start_time
FROM cron.job_run_details r
JOIN cron.job j ON r.jobid = j.jobid
ORDER BY r.start_time DESC;
```
<img width="748" height="500" alt="image" src="https://github.com/user-attachments/assets/daad92c4-59a1-44b5-9f7f-c456f743a52c" />


### 3.5. Запрос на просмотр активных кронов
```sql
SELECT * FROM cron.job;
```
<img width="623" height="326" alt="image" src="https://github.com/user-attachments/assets/9cefaace-7e5d-4bd9-b444-5a4c49722f6f" />

