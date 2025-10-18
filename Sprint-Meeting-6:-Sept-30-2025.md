# User Stories

## 13: Aiven Database

### Concept:

Aiven is a fully managed cloud database platform that simplifies the setup, maintenance, and scaling of open-source databases like MySQL, PostgreSQL, and Redis. Instead of installing and managing the database server yourself, Aiven provides a ready-to-use, reliable, and secure database in the cloud.

For a Laravel application like the `hotel-management` project, connecting to an Aiven database is similar to connecting to any remote database. You configure the connection details (host, port, username, password) provided by Aiven in your application's environment file (`.env`). This allows your application to benefit from a production-grade database without the operational overhead.

### Code:
**1. Update `.env` file:**

Replace the default local database configuration with the credentials from Aiven service.

```env
# .env

# --- Aiven Database Configuration ---
DB_CONNECTION=mysql
DB_HOST=[[AIVEN_SERVICE_HOST]]
DB_PORT=[[AIVEN_SERVICE_PORT]]
DB_DATABASE=[[DATABASE_NAME]]
DB_USERNAME=[[USERNAME]]
DB_PASSWORD=[[PASSWORD]]

DB_SSL_MODE=REQUIRED
MYSQL_ATTR_SSL_CA=/path/to/your/ca.pem
```

**2. Configure `config/database.php` for SSL:**
```php
// config/database.php

'mysql' => [
    'driver' => 'mysql',
    'url' => env('DATABASE_URL'),
    'host' => env('DB_HOST', '127.0.0.1'),
    'port' => env('DB_PORT', '3306'),
    'database' => env('DB_DATABASE', 'forge'),
    'username' => env('DB_USERNAME', 'forge'),
    'password' => env('DB_PASSWORD', ''),
    'unix_socket' => env('DB_SOCKET', ''),
    'charset' => 'utf8mb4',
    'collation' => 'utf8mb4_unicode_ci',
    'prefix' => '',
    'prefix_indexes' => true,
    'strict' => true,
    'engine' => null,
    'options' => extension_loaded('pdo_mysql') ? array_filter([
        // Add SSL options for Aiven connection
        PDO::MYSQL_ATTR_SSL_CA => env('MYSQL_ATTR_SSL_CA'),
    ]) : [],
],
```

**3. Running Migrations:**
```bash
# Terminal

# Test the database connection
php artisan db:show

# Run migrations on the Aiven database
php artisan migrate

# Seed the database with initial data
php artisan db:seed
```

### Review

`Connection information`
<img src="https://github.com/TomVietCode/hotel-management/blob/review-images/images/u13.png?raw=true"/>