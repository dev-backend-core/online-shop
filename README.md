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

## 🚀 Getting Started

> **Note:** Only the **backend** (Laravel, MySQL, Redis, Queue Worker) runs inside Docker. The **frontend** (React/Vite) runs locally on your machine using **Node.js**. Make sure to start the **backend first** so Docker binds the required ports before launching the frontend.

### Prerequisites
- Docker & Docker Compose
- Node.js (v18+) & npm

---

### Part 1: Backend Setup (Docker)
```bash
1. Clone the repository
git clone https://github.com/dev-backend-core/online-shop.git 
cd online-shop

2. Configure environment variables
cp .env.example .env

Update .env with your test credentials for Google OAuth, Stripe, and Kinopoisk API:
# GOOGLE AUTH
GOOGLE_CLIENT_ID=your_google_client_id
GOOGLE_CLIENT_SECRET=your_google_client_secret
GOOGLE_REDIRECT_URL=http://localhost/api/auth/callback

# Stateful domains allowed for cookie-based auth
SANCTUM_STATEFUL_DOMAINS=localhost:5174,127.0.0.1:5174
SESSION_DOMAIN=localhost

# API MOVIE
KINOPOISK_API_KEY=

# API KEY STRIPE
SECRET_KEY=sk_test_...
PUBLISHABLE_KEY=pk_test_...
WEBHOOK_SECRET=whsec_...

3. Install Composer dependencies & start containers

# Install PHP dependencies via Sail Composer container
docker run --rm \
    -u "$(id -u):$(id -g)" \
    -v "$(pwd):/var/www/html" \
    -w /var/www/html \
    laravelsail/php83-composer:latest \
    composer install --ignore-platform-reqs

# Start Docker containers in detached mode
./vendor/bin/sail up -d

4. Generate app key, run migrations & build frontend
./vendor/bin/sail artisan key:generate
./vendor/bin/sail artisan migrate --seed

5. Start the queue worker & scheduler (in separate terminal tabs)
# Queue worker (handles auto-cancellations & emails)
./vendor/bin/sail artisan queue:work

# Task scheduler (daily movie sync & reminders)
./vendor/bin/sail artisan schedule:work
```
### Part 1: Backend Setup (Docker)
```bash
Part 2: Frontend Setup (Local Node.js)
Once the backend Docker containers are up and running, open a new terminal on your host machine:

cd QuickShow/client   
npm install
npm run dev

The frontend dev server will start locally (check the terminal output for the exact URL, e.g., http://localhost:5174).

```markdown
## ⚠️ Known Limitations & Roadmap

- **Simplified Email Login (Demo Only):** The current email-based sign-in flow allows users to authenticate by entering an email address without password verification or a one-time confirmation code (OTP). This was left simplified for quick local testing and demo purposes. **Google OAuth2** is the recommended, fully verified authentication method.  
  *Planned fix:* Implement proper password hashing (`Hash::make()`), registration/login validation, email verification, and password reset flows.
