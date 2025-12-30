# Лабораторна робота 5. Керування БД, оптимізація продуктивності та автоматизація

## Загальна інформація

**Здобувач освіти:** [Грушка Андрій Володимирович]
**Група:** [ІПЗ-32]
**Обраний рівень складності:** [3]

## Виконання завдань

### Рівень 1

#### 1. Проаналізувати продуктивність трьох складних запитів за допомогою команди EXPLAIN ANALYZE.

##### 1.1 Вибірка активних клієнтів із замовленнями за останній місяць.

```sql
EXPLAIN ANALYZE
SELECT 
    c.contact_name, 
    c.email, 
    COUNT(o.order_id) as order_count,
    SUM(oi.quantity) as total_items
FROM customers c
LEFT JOIN orders o ON c.customer_id = o.customer_id
LEFT JOIN order_items oi ON o.order_id = oi.order_id
WHERE o.order_date >= CURRENT_DATE - INTERVAL '30 days'
GROUP BY c.customer_id;
```

Результат : ![alt text](skrin/1-1.png)

##### 1.2 Пошук товарів з низьким запасом і високою ціною.

```sql
EXPLAIN ANALYZE
SELECT 
    p.product_name, 
    c.category_name, 
    p.units_in_stock, 
    p.unit_price
FROM products p
JOIN categories c ON p.category_id = c.category_id
WHERE p.units_in_stock < p.reorder_level
    AND p.unit_price > 20000;
```

Результат : ![alt text](skrin/1-2.png)

##### 1.3 Аналіз середньої вартості замовлення по регіонах.

```sql
EXPLAIN ANALYZE
SELECT 
    r.region_name,
    AVG(oi.unit_price * oi.quantity * (1 - oi.discount)) as avg_order_value
FROM orders o
JOIN order_items oi ON o.order_id = oi.order_id
JOIN customers c ON o.customer_id = c.customer_id
JOIN regions r ON c.region_id = r.region_id
WHERE o.order_status = 'delivered'
GROUP BY r.region_name;
```

Результат :![alt text](skrin/1-3.png)

#### 2. Створити три індекси для оптимізації найбільш повільних запитів та перевірити покращення продуктивності.

```sql
-- Індекс для пошуку замовлень за датою
CREATE INDEX idx_orders_order_date ON orders(order_date);

-- Індекс для пошуку товарів за рівнем запасу та ціною
CREATE INDEX idx_products_stock_price ON products(units_in_stock, unit_price) 
WHERE units_in_stock < reorder_level;

-- Індекс для швидкого JOIN між orders та customers за регіоном
CREATE INDEX idx_customers_region ON customers(region_id);
```

Результат : ![alt text](skrin/1_2.png)

#### 3. Створити два представлення (VIEW) для спрощення доступу до часто використовуваних запитів.

```sql
-- VIEW для активних клієнтів з їх замовленнями
CREATE VIEW active_customers_with_orders AS
SELECT 
    c.contact_name, 
    c.email, 
    c.city,
    COUNT(o.order_id) as order_count,
    MAX(o.order_date) as last_order_date
FROM customers c
LEFT JOIN orders o ON c.customer_id = o.customer_id
WHERE o.order_date >= CURRENT_DATE - INTERVAL '90 days'
GROUP BY c.customer_id, c.contact_name, c.email, c.city;

-- VIEW для товарів, що потребують поповнення запасу
CREATE VIEW low_stock_products AS
SELECT 
    p.product_name,
    c.category_name,
    p.units_in_stock,
    p.reorder_level,
    s.company_name as supplier
FROM products p
JOIN categories c ON p.category_id = c.category_id
JOIN suppliers s ON p.supplier_id = s.supplier_id
WHERE p.units_in_stock < p.reorder_level;

```

Результат :![alt text](skrin/1_3.png)

#### 4. Розробити тригер для автоматичного логування операцій вставки або оновлення в одній з таблиць.

```sql
-- Таблиця для логу
CREATE TABLE audit_log (
    audit_id SERIAL PRIMARY KEY,
    table_name VARCHAR(50),
    operation VARCHAR(10),
    record_id INTEGER,
    old_data JSONB,
    new_data JSONB,
    changed_at TIMESTAMP DEFAULT NOW(),
    changed_by VARCHAR(100) DEFAULT CURRENT_USER
);

-- Функція тригера
CREATE OR REPLACE FUNCTION log_order_changes()
RETURNS TRIGGER AS $$
BEGIN
    IF TG_OP = 'INSERT' THEN
        INSERT INTO audit_log (table_name, operation, record_id, new_data)
        VALUES ('orders', 'INSERT', NEW.order_id, row_to_json(NEW));
    ELSIF TG_OP = 'UPDATE' THEN
        INSERT INTO audit_log (table_name, operation, record_id, old_data, new_data)
        VALUES ('orders', 'UPDATE', NEW.order_id, row_to_json(OLD), row_to_json(NEW));
    END IF;
    RETURN NEW;
END;
$$ LANGUAGE plpgsql;

-- Тригер на таблиці orders
CREATE TRIGGER trg_orders_audit
AFTER INSERT OR UPDATE ON orders
FOR EACH ROW
EXECUTE FUNCTION log_order_changes();
```

Результат :![alt text](skrin/1_4.png)

#### 5. Створити нового користувача з обмеженими правами доступу до певних таблиць.

```sql
-- Створення користувача
CREATE USER analyst WITH PASSWORD 'secure_pass123';

-- Надання прав
GRANT CONNECT ON DATABASE technomart TO analyst;
GRANT USAGE ON SCHEMA public TO analyst;
GRANT SELECT ON customers, orders, order_items TO analyst;
GRANT SELECT ON active_customers_with_orders, low_stock_products TO analyst;
GRANT EXECUTE ON FUNCTION log_order_changes() TO analyst;
```

Результат :![alt text](skrin/1_5.png)

### Рівень 2

#### 1. Створити складне представлення з можливістю оновлення через правила (RULES).

```sql
-- Створення VIEW для товарів з можливістю оновлення
CREATE VIEW updatable_products AS
SELECT product_id, product_name, unit_price, units_in_stock, discontinued
FROM products
WHERE discontinued = false;

-- Правило для оновлення через VIEW
CREATE RULE update_products AS
ON UPDATE TO updatable_products
DO INSTEAD
UPDATE products
SET unit_price = NEW.unit_price, units_in_stock = NEW.units_in_stock
WHERE product_id = OLD.product_id;
```

Результат :![alt text](skrin/2_1.png)

#### 2. Реалізувати тригер для валідації даних перед вставкою з відхиленням некоректних значень.

```sql
CREATE OR REPLACE FUNCTION validate_order_dates()
RETURNS TRIGGER AS $$
BEGIN
    IF NEW.required_date < NEW.order_date THEN
        RAISE EXCEPTION 'Дата завершення не може бути раніше дати замовлення';
    END IF;
    IF NEW.shipped_date IS NOT NULL AND NEW.shipped_date < NEW.order_date THEN
        RAISE EXCEPTION 'Дата відправлення не може бути раніше дати замовлення';
    END IF;
    RETURN NEW;
END;
$$ LANGUAGE plpgsql;

CREATE TRIGGER trg_validate_order_dates
BEFORE INSERT OR UPDATE ON orders
FOR EACH ROW
EXECUTE FUNCTION validate_order_dates();
```

Результат :![alt text](skrin/2_2.png)

#### 3. Розробити систему логування змін з окремою таблицею audit_log, яка зберігає: 1. тип операції (INSERT, UPDATE, DELETE) 2. назву таблиці 3. часову мітку користувача, який виконав операцію 4. старі та нові значення (для UPDATE)


```sql
CREATE OR REPLACE FUNCTION comprehensive_audit()
RETURNS TRIGGER AS $$
BEGIN
    IF TG_OP = 'INSERT' THEN
        INSERT INTO audit_log (table_name, operation, record_id, new_data, changed_by)
        VALUES (TG_TABLE_NAME, TG_OP, NEW.customer_id, row_to_json(NEW), current_user);
    ELSIF TG_OP = 'UPDATE' THEN
        INSERT INTO audit_log (table_name, operation, record_id, old_data, new_data, changed_by)
        VALUES (TG_TABLE_NAME, TG_OP, NEW.customer_id, row_to_json(OLD), row_to_json(NEW), current_user);
    ELSIF TG_OP = 'DELETE' THEN
        INSERT INTO audit_log (table_name, operation, record_id, old_data, changed_by)
        VALUES (TG_TABLE_NAME, TG_OP, OLD.customer_id, row_to_json(OLD), current_user);
    END IF;
    RETURN NEW;
END;
$$ LANGUAGE plpgsql;

CREATE TRIGGER trg_comprehensive_audit_customers
AFTER INSERT OR UPDATE OR DELETE ON customers
FOR EACH ROW
EXECUTE FUNCTION comprehensive_audit();
```

Результат :![alt text](skrin/2_3.png)

#### 4. Створити часткові індекси для оптимізації запитів з WHERE умовами

```sql
-- Індекс тільки для активних товарів
CREATE INDEX idx_active_products ON products(product_id, product_name, unit_price)
WHERE discontinued = false AND units_in_stock > 0;

-- Індекс тільки для доставлених замовлень
CREATE INDEX idx_delivered_orders ON orders(order_id, customer_id, order_date)
WHERE order_status = 'delivered';
```

Результат :![alt text](skrin/2_4.png)

#### 5. Виконати резервне копіювання бази даних командою pg_dump та відновлення з резервної копії.

```sql
# Створення резервної копії
pg_dump -U postgres -d technomart -F c -f backup_technomart.dump

# Відновлення з резервної копії
pg_restore -U postgres -d technomart_restored backup_technomart.dump
```

Результат :![alt text](skrin/2_5.png)

### Рівень 3

#### 1. Створити матеріалізоване представлення (MATERIALIZED VIEW) з агрегованими даними та налаштувати його автоматичне оновлення через тригери.

```sql
CREATE MATERIALIZED VIEW monthly_sales_summary AS
SELECT 
    DATE_TRUNC('month', order_date) as month,
    COUNT(*) as total_orders,
    SUM(oi.unit_price * oi.quantity * (1 - oi.discount)) as total_revenue,
    COUNT(DISTINCT customer_id) as unique_customers
FROM orders o
JOIN order_items oi ON o.order_id = oi.order_id
WHERE o.order_status = 'delivered'
GROUP BY DATE_TRUNC('month', order_date);

-- Тригер для автоматичного оновлення
CREATE OR REPLACE FUNCTION refresh_monthly_sales()
RETURNS TRIGGER AS $$
BEGIN
    REFRESH MATERIALIZED VIEW CONCURRENTLY monthly_sales_summary;
    RETURN NULL;
END;
$$ LANGUAGE plpgsql;

CREATE TRIGGER trg_refresh_sales
AFTER INSERT OR UPDATE OR DELETE ON orders
FOR EACH STATEMENT
EXECUTE FUNCTION refresh_monthly_sales();
```

Результат :![alt text](skrin/3_1.png)

#### 2. Реалізувати каскадні тригери для підтримки складної бізнес-логіки між таблицями.

```sql
CREATE OR REPLACE FUNCTION update_stock_after_order()
RETURNS TRIGGER AS $$
BEGIN
    UPDATE products
    SET units_in_stock = units_in_stock - NEW.quantity
    WHERE product_id = NEW.product_id;
    RETURN NEW;
END;
$$ LANGUAGE plpgsql;

CREATE TRIGGER trg_update_stock
AFTER INSERT ON order_items
FOR EACH ROW
EXECUTE FUNCTION update_stock_after_order();
```

Результат :![alt text](skrin/3_2.png)

#### 3. Розробити систему ролей з ієрархією прав доступу (адміністратор, модератор, звичайний користувач).

```sql
-- Ролі
CREATE ROLE admin NOLOGIN;
CREATE ROLE manager NOLOGIN;
CREATE ROLE support NOLOGIN;

-- Права для адміністратора
GRANT ALL PRIVILEGES ON ALL TABLES IN SCHEMA public TO admin;
GRANT ALL PRIVILEGES ON ALL SEQUENCES IN SCHEMA public TO admin;

-- Права для менеджера
GRANT SELECT, INSERT, UPDATE ON customers, orders, order_items TO manager;
GRANT SELECT ON products, suppliers, employees TO manager;

-- Права для підтримки
GRANT SELECT ON customers, orders TO support;

-- Призначення користувачів
CREATE USER admin_user WITH PASSWORD 'admin123';
CREATE USER manager_user WITH PASSWORD 'manager123';
CREATE USER support_user WITH PASSWORD 'support123';

GRANT admin TO admin_user;
GRANT manager TO manager_user;
GRANT support TO support_user;
```

Результат :![alt text](skrin/3_3.png)

#### 4. Створити збережену процедуру для автоматизованої оптимізації бази даних (оновлення статистики, перебудова індексів).

```sql
-- Процедура для базового обслуговування (без VACUUM/REINDEX)
CREATE OR REPLACE PROCEDURE db_maintenance_basic()
LANGUAGE plpgsql
AS $$
BEGIN
    -- Оновлення статистики для всіх таблиць
    ANALYZE VERBOSE;
    
    -- Оновлення статистики для конкретних таблиць
    ANALYZE VERBOSE orders;
    ANALYZE VERBOSE customers;
    ANALYZE VERBOSE products;
    ANALYZE VERBOSE order_items;
    
    -- Очищення кешу планувальника
    DISCARD PLANS;
    
    
    RAISE NOTICE 'Базове обслуговування БД завершено';
END;
$$;

-- Виклик процедури
CALL db_maintenance_basic();
```

Результат :![alt text](skrin/3_4.png)





**Час виконання:**
- Віконні функції: [нижчий]
- Корельований підзапит: [вищий]

**Висновок:** Індекси забезпечили підвищення продуктивності складних запитів. Тригери дали змогу автоматизувати процеси логування та перевірки коректності даних. Представлення спростили роботу з агрегованою інформацією. Використання ролей і прав доступу дозволило ефективно керувати користувацькими привілеями. Налаштовані механізми резервного копіювання та регламентні процедури обслуговування гарантували надійну й стабільну роботу бази даних.



## Висновки

**Самооцінка**: [5]

**Обгрунтування**: [Виконенно все крім 5 завдання рівня 3] 
