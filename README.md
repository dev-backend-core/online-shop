# 🎬 QuickShow — Production-Ready Backend RESTful API for Ticket Booking

A RESTful API service for an online cinema built with **Laravel** and **Docker**. The project focuses on clean architecture (Action Pattern), asynchronous background processing (Queues/Jobs), race condition prevention, and automated data synchronization.

The entire application stack is containerized and runs smoothly via Docker Compose (Laravel Sail).
---

## 🛠 Tech Stack

- **Backend:** PHP 8.3+, Laravel 11
- **Database:** MySQL 8.0 (relational schema design, pessimistic locking via `lockForUpdate()`)
- **Caching & Queues:** Redis (Atomic Locks, caching, session & queue driver)
- **Testing:** PHPUnit (Unit & Integration tests for Actions, HTTP client faking)
- **Authentication:** Laravel Socialite (Google OAuth2), HTTP-only Secure Cookies, Access Tokens, CSRF Protection
- **Integrations:** Kinopoisk API (HTTP Client Pools), Stripe API (Payments & Webhooks)
- **Frontend:** React (SPA) + Bootstrap

---

## 🏗 Architecture & Key Features

### 🐳 1. Dockerized Environment
- The full application stack (Laravel, MySQL, Redis, Queue Workers) is isolated in Docker containers, ensuring a consistent environment across development and deployment.

### 🧩 2. Clean Architecture (Action & Service Layers)
- **Thin Controllers:** Business logic is extracted from controllers into isolated, single-responsibility Action classes (`SyncMoviesAction`, `SearchMoviesAction`, etc.).
- **Data Mapper Pattern:** External API payloads (Kinopoisk) are normalized before being persisted to the database, decoupling the application from third-party schema changes.
- **Production-Safe Configuration:** Environment variables are mapped through `config/services.php` and accessed via `config()`, ensuring compatibility with production config caching (`config:cache`).

### ⏱ 3. Queue Management & Automatic Booking Expiration
- **Delayed Jobs:** When a ticket is booked, a delayed background job is dispatched for 10 minutes. If the payment status is not updated to `Paid`, the job automatically cancels the reservation and releases the seat.
- **Events, Listeners & Notifications:** A dedicated event-driven flow handles email confirmations and session reminders sent 2 hours before showtime.

### ⏰ 4. Task Scheduling (Laravel Scheduler)
- A scheduled cron task runs daily at `01:00` to sync new releases, showtime schedules, and movie ratings using asynchronous HTTP client pools.

### 🛡 5. Security & High-Concurrency Protection
- **Race Condition Prevention:** Combining MySQL pessimistic locking (`lockForUpdate()`) with Redis atomic locks (`Redis::lock`) eliminates double-booking of the same seat under concurrent requests.
- **Rate Limiting (`throttle`):** Sensitive endpoints (booking creation, payments) are limited to 3 requests per minute to prevent abuse.
- **HTTP-Only Cookies & CSRF:** Secure authentication flow without storing sensitive tokens in `localStorage`.

### 🧪 6. Automated Testing
- Automated PHPUnit tests cover core methods, services, and business logic.
- Uses `Http::fake()`, `Mockery`, and `Carbon::setTestNow()` for isolated, deterministic testing without hitting external APIs.

---

## 🔄 User Flow

1. **Sign Up / Log In:** Authenticate via Email or Google OAuth.
2. **Browse Movies:** View the catalog synced automatically from the Kinopoisk API.
3. **Select Showtime & Seat:** Choose an available seat in the cinema hall.
4. **Book:** The seat is temporarily locked and reserved for 10 minutes.
5. **Pay:** Complete checkout via Stripe.
   - *If paid:* A confirmation email is sent.
   - *If unpaid after 10 minutes:* A delayed queue job automatically cancels the reservation and frees the seat.

---

## 🚀 Getting Started (Docker)

### 1. Clone the repository
```bash
git clone [https://github.com/dev-backend-core/online-shop.git](https://github.com/dev-backend-core/online-shop.git)
cd online-shop








# 🎬 QuickShow — Production-Ready Backend RESTful API для бронирования билетов

REST API сервис для онлайн-кинотеатра на Laravel и Docker.Проект разработан с использованием чистой архитектуры (Action Pattern), асинхронной обработки задач (Queues/Jobs), защиты от Race Conditions и автоматической фоновой синхронизации данных.

Проект полностью разворачивается в контейнерах **Docker (Laravel Sail / Docker Compose)**.
---

🌐 **Демо-версия:** [http://80.87.193.245.nip.io](http://80.87.193.245.nip.io)  
*(Если страница долго грузится или не открывается, попробуйте отключить VPN)*

## 🛠 Технологический стек

* **Backend:** PHP 8.3+, Laravel 11
* **Database:** MySQL 8.0 (сложная реляционная схема, пессимистичные блокировки `lockForUpdate`)
* **Caching & Queue Driver:** Redis (Atomic Locks, Caching, Session/Queue storage)
* **Testing:** PHPUnit (Integration & Unit Tests для Actions, HTTP Fake API)
* **Authentication:** Laravel Socialite (Google OAuth2), HTTP-only Secure Cookies, Access Tokens, CSRF Protection
* **Integrations:** Kinopoisk API (HTTP Client Pools), Stripe API (Payments)
* **Frontend:** React (SPA) + Bootstrap

---

### 🐳 1. Docker-окружение
* Весь стек приложения (Laravel, MySQL, Redis, Workers) изолирован в Docker-контейнерах, что обеспечивает одинаковое окружение для разработки и запуска.

### 🧩 2. Вынос логики из контроллеров (Action & Static Classes & Services)
* **Thin Controllers:** Вся бизнес-логика вынесена из контроллеров в изолированные Single-Responsibility **Action-классы** (`SyncMoviesAction`, `SearchMoviesAction` и др.).
* **Data Mapper Pattern:** Данные из внешнего API (Кинопоиск) нормализуются через специальный метод перед сохранением в БД, что полностью изолирует приложение от изменений во внешних структурах данных.
* **Безопасная работа с конфигурацией:** Все переменные окружения проброшены через `config/services.php`. Использование `config()` гарантирует корректную работу при кешировании конфигураций на продакшене (`config:cache`).

### ⏱ 3. Управление очередями (Queues) и авто-отмена брони
* **Delayed Queues (Отложенные задачи):** При бронировании билета создается фоновая задача со сдвигом на 10 минут. Если статус оплаты не меняется на "Paid", задача автоматически отменяет бронь и возвращает место в свободную продажу.
* **Events, Listeners & Notifications:** Выделенная система событий для отправки Email-уведомлений и напоминаний о сеансе за 2 часа до начала.

### ⏰ 4. Планировщик задач (Laravel Scheduler)
* Настроен фоновый **Cron-планировщик**, который автоматически раз в сутки (в 01:00) обновляет список премьер, расписание сеансов и рейтинг фильмов через асинхронные HTTP-пулы.

### 🛡 5. Безопасность и защита от нагрузок
* **Защита от Race Conditions:** Использование пессимистичных блокировок в MySQL и атомарных блокировок Redis (`Redis::lock`) исключает двойное бронирование одного места при параллельных запросах.
* **Rate Limiting (`throttle`):** На чувствительные эндпоинты (например, создание брони или оплата) установлено ограничение (3 запроса в минуту) для защиты от спама.
* **HTTP-Only Cookies & CSRF:** Безопасный обмен токенами авторизации без хранения чувствительных данных в `localStorage`.

### 🧪 6. Тестирование
* Написаны автоматические тесты (PhpUnit) для проверки работы основных методов, сервисов и бизнес-логики.
* Использование `Http::fake()`, `Mockery` и `Carbon::setTestNow()` для изолированного тестирования без реальных запросов к сторонним сервисам.

---

## 🔄 Основной пользовательский сценарий (User Flow)

1. **Регистрация / Вход:** Через Email или аккаунт Google.
2. **Просмотр афиши:** Список фильмов запрашивается и обновляется через API Кинопоиска.
3. **Выбор сеанса и места:** Выбор свободного места в зале.
4. **Бронирование:** Место временно удерживается за пользователем на 10 минут.
5. **Оплата:** Переход к онлайн-оплате через Stripe. 
   * Если оплачено — отправляется подтверждение на почту.
   * Если не оплачено за 10 минут — отложенная задача в очереди снимает бронь.

---

## 🚀 Запуск проекта в Docker

### 1. Клонирование репозитория
```bash
git clone https://github.com/dev-backend-core/online-shop.git 
cd online-shop

2. Настройка файла окружения .env:
cp .env.example .env

Примечание: Укажите свои тестовые ключи для Google OAuth, Stripe и Kinopoisk API в созданном файле .env:
# GOOGLE AUTH
GOOGLE_CLIENT_ID=your_google_client_id
GOOGLE_CLIENT_SECRET=your_google_client_secret
GOOGLE_REDIRECT_URL=http://localhost/api/auth/callback

# Домены, с которых разрешены запросы с куками
SANCTUM_STATEFUL_DOMAINS=localhost:5174,127.0.0.1:5174
SESSION_DOMAIN=localhost

# API MOVIE
KINOPOISK_API_KEY=

# API KEY STRIPE
SECRET_KEY=sk_test_...
PUBLISHABLE_KEY=pk_test_...
WEBHOOK_SECRET=whsec_...

3. Установка зависимостей Composer и запуск контейнеров

# Инициализация Composer через контейнер Sail
docker run --rm \
    -u "$(id -u):$(id -g)" \
    -v "$(pwd):/var/www/html" \
    -w /var/www/html \
    laravelsail/php83-composer:latest \
    composer install --ignore-platform-reqs

# Запуск контейнеров в фоновом режиме: 
./vendor/bin/sail up -d

4. Генерация ключа, миграции и сборка фронтенда: 
./vendor/bin/sail artisan key:generate
./vendor/bin/sail artisan migrate --seed

# Установка и сборка React/CSS фронтенда
./vendor/bin/sail npm install
./vendor/bin/sail npm run build

5. Запуск воркера очередей и планировщика (для работы авто-отмены и сбора афиши) запустите в отдельных окнах терминала: 
# Очереди (обработка авто-отмен и писем)
./vendor/bin/sail artisan queue:work

# Планировщик задач (в отдельном терминале)
./vendor/bin/sail artisan schedule:work

6. Запуск тестов
./vendor/bin/sail artisan test

Приложение будет доступно по адресу: http://localhost
