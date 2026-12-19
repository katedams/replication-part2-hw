# Домашнее задание к занятию «Репликация и масштабирование. Часть 2» — Дамс Екатерина

## Задание 1

### 1. Активный master-сервер и пассивный репликационный slave-сервер

В этой схеме все запросы на запись и чтение обслуживает основной сервер (`master`), а резервный (`slave`) получает поток изменений (например, через WAL в PostgreSQL) и держит актуальную копию данных в режиме ожидания (`hot standby` или `warm standby`).

Основные преимущества:
* **Отказоустойчивость и быстрое восстановление.** Если `master` выйдет из строя, `slave` можно повысить до нового `master` (failover) и вернуть сервис в работу без долгого восстановления из старого бэкапа.
* **Безопасное снятие резервных копий и обслуживание.** Тяжёлые бэкапы (`pg_dump`, `pg_basebackup`), проверки целостности и аналитические выгрузки можно запускать на `slave`, не нагружая основной сервер.
* **Предсказуемость данных.** Пока приложение читает только с `master`, нет риска столкнуться с задержкой репликации (replication lag) и увидеть устаревшие данные сразу после записи.
* **Простота архитектуры и эксплуатации.** Не нужно разделять запросы на чтение и запись на уровне приложения или прокси, а также проще следить за состоянием всего двух узлов.

### 2. Master-сервер и несколько slave-серверов

В этой схеме `master` принимает операции записи (`INSERT`, `UPDATE`, `DELETE`), а операции чтения (`SELECT`) распределяются между несколькими репликами (`slave`).

Основные преимущества:
* **Горизонтальное масштабирование чтения.** Если у сервиса сильно преобладает чтение над записью, добавление новых `slave`-узлов позволяет линейно увеличивать пропускную способность.
* **Изоляция разных типов нагрузки.** Одну реплику можно выделить под обычные пользовательские запросы приложения, вторую — под тяжёлые отчёты и BI-аналитику, третью — под регулярные бэкапы.
* **Повышенная отказоустойчивость.** Выход из строя одного `slave` не останавливает чтение (нагрузка уходит на оставшиеся реплики), а при падении `master` есть выбор, какую из наиболее актуальных реплик сделать новым `master`.
* **Географическое приближение данных.** Реплики можно размещать ближе к пользователям в разных регионах, чтобы уменьшить сетевую задержку при чтении.

---

## Задание 2

### Принцип разграничения (вертикальный + горизонтальный шардинг)

Исходная база состоит из трёх таблиц:
* `users` (`id`, `email`, `full_name`, `city`, `created_at`) — пользователи;
* `books` (`id`, `title`, `author`, `isbn`, `price`) — каталог книг;
* `stores` (`id`, `name`, `city`, `address`, `phone`) — магазины.

Комбинируем оба подхода:
1. **Вертикальный шардинг (разделение по доменам / таблицам).** Выносим независимые сущности в отдельные базы данных, чтобы их нагрузка, размер и частота изменений не мешали друг другу:
   * **БД каталога и магазинов (`catalog_db`)** хранит таблицы `books` и `stores` — они обновляются относительно редко, но очень часто читаются.
   * **БД пользователей (`users_db`)** хранит быстро растущую таблицу `users`, которая получает основной поток регистраций и обновлений профиля.
2. **Горизонтальный шардинг (разделение строк внутри таблицы).** Таблицу `users` делим по ключу шардирования `id % 2` (хэш/остаток от деления `user_id`) на два шарда — это равномерно распределяет записи и чтения пользователей без перекоса по отдельным городам:
   * `users_shard_1`: пользователи с чётным `id` (`id % 2 = 0`);
   * `users_shard_2`: пользователи с нечётным `id` (`id % 2 = 1`).

Связи между базами (например, любимый магазин пользователя `favorite_store_id`) хранятся как логические идентификаторы без межсерверных `FOREIGN KEY` и объединяются на уровне приложения.

### Режимы работы серверов

* **Маршрутизатор запросов (приложение / прокси):** направляет запросы к `books` и `stores` в кластер каталога, а запросы к `users` — в нужный шард по правилу `id % 2`.
* **Кластер каталога (`catalog_db`):**
  * `catalog-master` — режим **read-write** (приём изменений каталога книг и списка магазинов);
  * `catalog-slave` — режим **read-only** (`hot standby`, потоковая репликация с `catalog-master`, обслуживает частые запросы чтения каталога).
* **Шарды пользователей (`users_shard_1` и `users_shard_2`):**
  * `users-shard-1-master` и `users-shard-2-master` — режим **read-write** (каждый обслуживает свою половину пользователей);
  * при росте нагрузки к каждому мастер-шарду добавляется реплика в режиме **read-only** для чтения профилей и снятия бэкапов.

### Блок-схема размещения

```mermaid
flowchart TB
    App["Приложение / Маршрутизатор запросов"]

    subgraph VerticalCatalog["Вертикальный шард: Каталог и магазины"]
        CM["catalog-master (read-write)<br/>таблицы: books, stores"]
        CS["catalog-slave (read-only)<br/>реплика: books, stores"]
        CM -->|потоковая репликация| CS
    end

    subgraph HorizontalUsers["Вертикальный шард: Пользователи (горизонтально по id % 2)"]
        U1["users-shard-1 (read-write)<br/>таблица: users (id % 2 = 0)"]
        U2["users-shard-2 (read-write)<br/>таблица: users (id % 2 = 1)"]
    end

    App -->|"запись books, stores"| CM
    App -->|"чтение books, stores"| CS
    App -->|"users: id % 2 = 0"| U1
    App -->|"users: id % 2 = 1"| U2
```

---

## Задание 3*

Ниже приведены конфигурация `docker-compose.yml` для запуска трёх узлов PostgreSQL (`catalog_db`, `users_shard_1`, `users_shard_2`) и SQL-скрипт инициализации таблиц и тестовых данных с распределением пользователей по шардам.

### Конфигурация `docker-compose.yml`

```yaml
services:
  catalog-db:
    image: postgres:16
    container_name: catalog-db
    environment:
      POSTGRES_DB: catalog_db
      POSTGRES_USER: postgres
      POSTGRES_PASSWORD: secret
    ports:
      - "5433:5432"
    volumes:
      - catalog_data:/var/lib/postgresql/data

  users-shard-1:
    image: postgres:16
    container_name: users-shard-1
    environment:
      POSTGRES_DB: users_db
      POSTGRES_USER: postgres
      POSTGRES_PASSWORD: secret
    ports:
      - "5434:5432"
    volumes:
      - users_shard_1_data:/var/lib/postgresql/data

  users-shard-2:
    image: postgres:16
    container_name: users-shard-2
    environment:
      POSTGRES_DB: users_db
      POSTGRES_USER: postgres
      POSTGRES_PASSWORD: secret
    ports:
      - "5435:5432"
    volumes:
      - users_shard_2_data:/var/lib/postgresql/data

volumes:
  catalog_data:
  users_shard_1_data:
  users_shard_2_data:
```

### SQL-скрипт (`init_shards.sql`)

```sql
-- 1. Выполняется на catalog-db (порт 5433): вертикальный шард для книг и магазинов
CREATE TABLE IF NOT EXISTS books (
    id BIGSERIAL PRIMARY KEY,
    title TEXT NOT NULL,
    author TEXT NOT NULL,
    isbn VARCHAR(20) UNIQUE NOT NULL,
    price NUMERIC(10, 2) NOT NULL CHECK (price >= 0)
);

CREATE TABLE IF NOT EXISTS stores (
    id BIGSERIAL PRIMARY KEY,
    name TEXT NOT NULL,
    city TEXT NOT NULL,
    address TEXT NOT NULL,
    phone VARCHAR(30)
);

INSERT INTO books (title, author, isbn, price) VALUES
    ('Преступление и наказание', 'Ф. М. Достоевский', '978-5-17-090123-1', 650.00),
    ('Мастер и Маргарита', 'М. А. Булгаков', '978-5-17-090456-0', 720.00);

INSERT INTO stores (name, city, address, phone) VALUES
    ('Книжный дом', 'Москва', 'ул. Тверская, 10', '+7-495-000-01-01'),
    ('Невский том', 'Санкт-Петербург', 'Невский пр., 28', '+7-812-000-02-02');

-- 2. Выполняется на users-shard-1 (порт 5434): только чётные id (id % 2 = 0)
CREATE TABLE IF NOT EXISTS users (
    id BIGINT PRIMARY KEY CHECK (id % 2 = 0),
    email TEXT UNIQUE NOT NULL,
    full_name TEXT NOT NULL,
    city TEXT,
    created_at TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

INSERT INTO users (id, email, full_name, city) VALUES
    (2, 'anna@example.com', 'Анна Смирнова', 'Москва'),
    (4, 'dmitry@example.com', 'Дмитрий Волков', 'Казань');

-- 3. Выполняется на users-shard-2 (порт 5435): только нечётные id (id % 2 = 1)
CREATE TABLE IF NOT EXISTS users (
    id BIGINT PRIMARY KEY CHECK (id % 2 = 1),
    email TEXT UNIQUE NOT NULL,
    full_name TEXT NOT NULL,
    city TEXT,
    created_at TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

INSERT INTO users (id, email, full_name, city) VALUES
    (1, 'ivan@example.com', 'Иван Петров', 'Москва'),
    (3, 'olga@example.com', 'Ольга Соколова', 'Санкт-Петербург');
```
