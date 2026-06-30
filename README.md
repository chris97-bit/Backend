# Ticket Support Platform — Laravel Backend

This is the API backend for the Vue ticket support frontend. It handles user
registration/login (via Laravel Sanctum tokens) and per-user ticket CRUD.

## What's in this zip

```
database/migrations/
└── 2025_01_01_000001_create_tickets_table.php   → creates the `tickets` table

app/Models/
├── User.php       → overwrites Laravel's default User model (adds Sanctum)
└── Ticket.php      → new Eloquent model for tickets

app/Http/Controllers/
├── AuthController.php     → register, login, logout, get current user
└── TicketController.php   → list, create, update, delete tickets

routes/
└── api.php          → overwrites Laravel's default API routes

config/
└── cors.php         → overwrites Laravel's default CORS config (allows Vue dev server)

.env.example-snippet → DB + Sanctum lines to paste into your real .env
vue-src-api.js        → goes in your VUE project, not this one (see below)
```

## Setup steps

### 1. Create the Laravel project (skip if you already did this)

```bash
composer create-project laravel/laravel ticket-backend
cd ticket-backend
```

### 2. Copy these files into place

Copy each file/folder from this zip into the matching path inside
`ticket-backend/`, overwriting where noted above. `vue-src-api.js` does
**not** go here — see step 7.

### 3. Install Sanctum (token-based auth for SPAs)

```bash
composer require laravel/sanctum
php artisan vendor:publish --provider="Laravel\Sanctum\SanctumServiceProvider"
```

### 4. Configure your database

Make sure MySQL is running in DBngin, then create the database:

```bash
mysql -u root -h 127.0.0.1 -P 3306 -e "CREATE DATABASE ticket_support;"
```

Open `.env` and paste in the lines from `.env.example-snippet` (adjust
`DB_USERNAME` / `DB_PASSWORD` to match your DBngin MySQL setup — `root` with
no password is the typical DBngin default).

### 5. Run migrations

```bash
php artisan migrate
```

This creates `users`, `personal_access_tokens` (from Sanctum), and `tickets`.

### 6. Start the server

```bash
php artisan serve
```

API will be live at `http://127.0.0.1:8000`.

### 7. Connect the Vue frontend

In your **vue-project** (not this backend):

```bash
npm install axios
```

Copy `vue-src-api.js` from this zip into `vue-project/src/api.js`.

Then in `LoginView.vue` and `DashboardView.vue`, replace the fake
`useAuth.js` logic / hardcoded tickets array with real calls to this API
(`api.post('/login', ...)`, `api.get('/tickets')`, etc. — ask if you want
these files fully rewritten for you).

## API Reference

| Method | Endpoint | Auth required | Body |
|---|---|---|---|
| POST | `/api/register` | No | `name, email, password` |
| POST | `/api/login` | No | `email, password` |
| POST | `/api/logout` | Yes | — |
| GET | `/api/user` | Yes | — |
| GET | `/api/tickets` | Yes | — |
| POST | `/api/tickets` | Yes | `subject, priority` |
| PATCH | `/api/tickets/{id}` | Yes | `status` / `priority` / `subject` (any subset) |
| DELETE | `/api/tickets/{id}` | Yes | — |

Authenticated requests need this header:
```
Authorization: Bearer <token-from-login-response>
```

## Troubleshooting

- **CORS errors in browser console** → confirm `vue-project` is running on
  `localhost:5173` (matches `config/cors.php`); if you used a different port,
  update `allowed_origins` there.
- **419 / 401 errors** → token missing or expired; check `localStorage` has
  `auth_token` set after login, and that `api.js` interceptor is attaching it.
- **Connection refused to MySQL** → check DBngin shows MySQL 8.0 as running,
  and the port in `.env` matches DBngin's configured port.
