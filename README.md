# Transactions

A small **Laravel 10** web application for recording money transactions and generating a summary report. Each transaction stores the date, amount, receiver, and optional notes, with full CRUD screens built with Blade, Tailwind CSS, and Alpine.js.

## Features

- **Transaction management** — create, list, view, edit, and delete transactions (`Route::resource('transactions', ...)`).
- **Report** — a dedicated report page (`GET /transactions/report`) summarizing the recorded transactions.
- **Authentication scaffolding** — Laravel Breeze-style auth routes and a Sanctum-protected `/api/user` endpoint.
- **Docker support** — ships with a `Dockerfile` and `docker-compose.yml` for containerized runs.

## Data model

The `transactions` table contains:

| Column | Type | Description |
|---|---|---|
| `id` | bigint | Primary key |
| `date` | date | Transaction date |
| `amount` | decimal(10, 2) | Transaction amount |
| `receiver` | string | Who received the money |
| `notes` | text (nullable) | Optional notes |
| `created_at` / `updated_at` | timestamps | Record timestamps |

## Tech stack

| Layer | Technology |
|---|---|
| Backend | PHP 8.1+, Laravel 10 |
| Frontend | Blade, Tailwind CSS, Alpine.js, Vite |
| API auth | Laravel Sanctum |
| Database | MySQL (via Eloquent migrations) |
| Containers | Docker / Docker Compose |

## Getting started

### Requirements

- PHP 8.1 or higher
- Composer
- MySQL
- Node.js and npm

### Installation

```bash
git clone https://github.com/mohamedelfert/transactions.git
cd transactions

composer install
```

Create a `.env` file with your application and database settings, then run:

```bash
php artisan key:generate
```

```bash
php artisan migrate
npm install
npm run dev
php artisan serve
```

Open `http://127.0.0.1:8000/transactions` to manage transactions, and `http://127.0.0.1:8000/transactions/report` for the report.

### With Docker

```bash
docker compose up --build
```

## Testing

```bash
php artisan test
```
