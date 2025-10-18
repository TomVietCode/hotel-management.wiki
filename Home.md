# Hotel Management

## Key features
- Room and rate CRUD 
- Booking management with calendar view 
- Guest profiles
- Authentication and session management 
- Inertia.js integration for a SPA-like experience with server-side routing

## Tech stack
- Backend: PHP, Laravel (Eloquent ORM, Migrations, Artisan)
- Frontend: TypeScript, React, Inertia.js, Vite, Tailwind CSS
- Package managers & tooling: Composer (PHP), npm / pnpm (JS)
- Database: MySQL(Aiven) for production. Sqlite for development

---

# Installation & Setup 

> These steps assume you have PHP (>= 8.1), Composer, Node.js (>= 16), and a database (MySQL/MariaDB or Postgres) installed. Adjust commands for pnpm if you prefer.

1. Clone repository
```bash
git clone https://github.com/TomVietCode/hotel-management.git
cd hotel-management
```

2. Install PHP dependencies
```bash
composer install
```

3. Install JS dependencies
Using npm:
```bash
npm install
npm run dev
```
Or using pnpm:
```bash
pnpm install
pnpm run dev
```

4. Environment configuration
Create your environment file from the example and set secrets / DB credentials:
```bash
cp .env.example .env
# then edit .env to add DB credentials and other values
```
Important env items:
- APP_NAME, APP_URL, APP_ENV
- DB_CONNECTION, DB_HOST, DB_PORT, DB_DATABASE, DB_USERNAME, DB_PASSWORD
- SESSION_DRIVER (file / redis) and SESSION_SECURE_COOKIE (true in production)
- If using Aiven or another managed DB that requires SSL, configure DB SSL variables (see Database / Aiven section).

5. Generate application key
```bash
php artisan key:generate
```

6. Database: migrations & seeders
Run migrations to create tables:
```bash
php artisan migrate
```

7. Build / run the application
- Local dev server (Laravel):
```bash
php artisan serve
# opens at http://127.0.0.1:8000
```
- Frontend with Vite (HMR):
```bash
npm run dev
# or pnpm run dev
```
---

# Developer workflow

- Routes are in `routes/web.php` (and API routes in `routes/api.php` if present).
- Controllers live in `app/Http/Controllers`.
- Models live in `app/Models` and use Eloquent ORM.
- Views / front-end components (React + TypeScript) are in `resources/js` (or `resources/ts` depending on structure).
- Migrations are in `database/migrations`.
- Factories / seeders are in `database/factories` and `database/seeders`.

---

