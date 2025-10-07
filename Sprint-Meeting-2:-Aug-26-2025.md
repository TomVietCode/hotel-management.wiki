# PHP Programming

## 1. Getting Familiar with PHP Language – Basic Syntax, Variables, Functions, Loops, Control Structures

### Variables
Variables are declared using the `$` symbol:

```php
$name = "Cuong";
$age = 21;
$isStudent = true;
```

**Variable Rules:**
- Must start with `$` followed by a letter or underscore
- Case-sensitive (`$name` and `$Name` are different)
- Can contain letters, numbers, and underscores
- Cannot start with a number

### Operators

**Arithmetic Operators:**
```php
$a = 10;
$b = 3;

echo $a + $b;  // Addition: 13
echo $a - $b;  // Subtraction: 7
echo $a * $b;  // Multiplication: 30
echo $a / $b;  // Division: 3.33...
echo $a % $b;  // Modulus: 1
```

**Comparison Operators:**
```php
$x = 5;
$y = "5";

var_dump($x == $y);   // true (loose comparison)
var_dump($x === $y);  // false (strict comparison)
var_dump($x != $y);   // false
var_dump($x !== $y);  // true
var_dump($x > 3);     // true
var_dump($x < 10);    // true
```

**Logical Operators:**
```php
$age = 25;
$hasLicense = true;

if ($age >= 18 && $hasLicense) {  // AND operator
    echo "Can drive";
}

if ($age < 18 || !$hasLicense) {  // OR and NOT operators
    echo "Cannot drive";
}
```

### Control Structures

**If...Else Statements:**
```php
$score = 85;

if ($score >= 90) {
    echo "Grade A";
} elseif ($score >= 80) {
    echo "Grade B";
} elseif ($score >= 70) {
    echo "Grade C";
} else {
    echo "Grade F";
}
```

**Switch...Case:**
```php
$day = "Monday";

switch ($day) {
    case "Monday":
        echo "Start of work week";
        break;
    case "Friday":
        echo "TGIF!";
        break;
    case "Saturday":
    case "Sunday":
        echo "Weekend!";
        break;
    default:
        echo "Regular weekday";
}
```

### Loops

**For Loop:**
```php
// Print numbers 1 to 5
for ($i = 1; $i <= 5; $i++) {
    echo "Number: " . $i . "\n";
}
```

**While Loop:**
```php
$count = 1;
while ($count <= 3) {
    echo "Count: " . $count . "\n";
    $count++;
}
```

**Do...While Loop:**
```php
$number = 1;
do {
    echo "Number: " . $number . "\n";
    $number++;
} while ($number <= 3);
```

**Foreach Loop (for arrays):**
```php
$fruits = ["apple", "banana", "orange"];

// Simple foreach
foreach ($fruits as $fruit) {
    echo "Fruit: " . $fruit . "\n";
}

// Foreach with key and value
$person = ["name" => "John", "age" => 30, "city" => "New York"];
foreach ($person as $key => $value) {
    echo "$key: $value\n";
}
```

### Functions

**Basic Function Definition:**
```php
function sum($a, $b) {
    return $a + $b;
}

echo sum(5, 7);  // Output: 12
```

**Function with Default Parameters:**
```php
function greet($name, $greeting = "Hello") {
    return "$greeting, $name!";
}

echo greet("Alice");           // Output: Hello, Alice!
echo greet("Bob", "Hi");       // Output: Hi, Bob!
```

**Function with Type Declarations (PHP 7+):**
```php
function calculateArea(float $width, float $height): float {
    return $width * $height;
}

function isAdult(int $age): bool {
    return $age >= 18;
}
```

**Anonymous Functions (Closures):**
```php
$multiply = function($a, $b) {
    return $a * $b;
};

echo $multiply(4, 5);  // Output: 20

// Arrow functions (PHP 7.4+)
$square = fn($x) => $x * $x;
echo $square(4);  // Output: 16
```

---

## 2. Installing and Setting Up Laravel Environment

### Installation Requirements

**System Requirements:**
- **PHP >= 8.1** (with required extensions)
- **Composer** (PHP dependency manager)
- **MySQL/MariaDB** (database server)
- **Node.js & npm** (for frontend asset compilation)

**Required PHP Extensions:**
```bash
# Check if extensions are installed
php -m | grep -E "(bcmath|ctype|fileinfo|json|mbstring|openssl|pdo|tokenizer|xml)"
```

### Basic Setup Steps

**Step 1: Install Composer**
```bash
# Download and install Composer globally
curl -sS https://getcomposer.org/installer | php
sudo mv composer.phar /usr/local/bin/composer

# Verify installation
composer --version
```

**Step 2: Create New Laravel Project**
```bash
# Create project using Composer
composer create-project laravel/laravel myApp

# Navigate to project directory
cd myApp

# Generate application key
php artisan key:generate

# Start development server
php artisan serve
```

**Step 3: Database Configuration**
```bash
# Copy environment file
cp .env.example .env

# Edit .env file with database credentials
DB_CONNECTION=mysql
DB_HOST=127.0.0.1
DB_PORT=3306
DB_DATABASE=myapp_database
DB_USERNAME=your_username
DB_PASSWORD=your_password
```

**Step 4: Run Initial Migration**
```bash
# Create database tables
php artisan migrate

# Optional: Seed with sample data
php artisan db:seed
```

### Alternative Installation Methods

**Using Laravel Installer:**
```bash
# Install Laravel installer globally
composer global require laravel/installer

# Create new project
laravel new myApp
```

**Using Laravel Sail (Docker):**
```bash
# Create project with Sail
curl -s "https://laravel.build/myApp" | bash

# Start Docker containers
cd myApp
./vendor/bin/sail up -d
```

---

## 3. Understanding Laravel Project Structure

### Main Directories and Their Purposes

**`app/` Directory:**
```
app/
├── Console/           # Artisan commands
├── Exceptions/        # Exception handling
├── Http/
│   ├── Controllers/   # Application controllers
│   ├── Middleware/    # HTTP middleware
│   └── Requests/      # Form request validation
├── Models/            # Eloquent models
├── Providers/         # Service providers
└── Services/          # Business logic services
```

**`routes/` Directory:**
```
routes/
├── web.php           # Web routes (session state, CSRF protection)
├── api.php           # API routes (stateless, token authentication)
├── console.php       # Artisan commands
└── channels.php      # Broadcasting channels
```

**`resources/` Directory:**
```
resources/
├── views/            # Blade templates
│   ├── layouts/      # Layout templates
│   ├── components/   # Blade components
│   └── pages/        # Page templates
├── css/              # CSS source files
├── js/               # JavaScript source files
└── lang/             # Language files for localization
```

**`database/` Directory:**
```
database/
├── migrations/       # Database migrations
├── seeders/         # Database seeders
└── factories/       # Model factories for testing
```

**`public/` Directory:**
```
public/
├── index.php        # Application entry point
├── css/             # Compiled CSS files
├── js/              # Compiled JavaScript files
└── images/          # Public images and assets
```

**`config/` Directory:**
```
config/
├── app.php          # Application configuration
├── database.php     # Database configuration
├── auth.php         # Authentication configuration
├── mail.php         # Email configuration
└── services.php     # Third-party services
```

### Key Files and Their Functions

**Root Directory Files:**
```
├── .env                 # Environment variables (DO NOT commit)
├── .env.example         # Environment template
├── artisan              # Laravel CLI tool
├── composer.json        # PHP dependencies
├── composer.lock        # Locked dependency versions
├── package.json         # Node.js dependencies
└── webpack.mix.js       # Asset compilation configuration
```

### Laravel Artisan CLI Tool

**Common Artisan Commands:**
```bash
# View all available commands
php artisan list

# Application commands
php artisan serve              # Start development server
php artisan key:generate       # Generate application key
php artisan config:cache       # Cache configuration files

# Database commands
php artisan migrate            # Run migrations
php artisan migrate:rollback   # Rollback migrations
php artisan db:seed           # Run database seeders

# Generate code
php artisan make:controller UserController
php artisan make:model User -m              # Create model with migration
php artisan make:request StoreUserRequest   # Create form request
php artisan make:middleware CheckAge         # Create middleware

# Cache management
php artisan cache:clear        # Clear application cache
php artisan route:cache        # Cache routes for performance
php artisan view:clear         # Clear compiled views
```

### MVC Architecture in Laravel

**Model (app/Models/):**
```php
// User.php - Represents data and business logic
class User extends Model
{
    protected $fillable = ['name', 'email', 'password'];
    
    public function posts()
    {
        return $this->hasMany(Post::class);
    }
}
```

**View (resources/views/):**
```php
<!-- users/index.blade.php - Presentation layer -->
@extends('layouts.app')

@section('content')
<div class="container">
    <h1>Users</h1>
    @foreach($users as $user)
        <div class="user">
            <h3>{{ $user->name }}</h3>
            <p>{{ $user->email }}</p>
        </div>
    @endforeach
</div>
@endsection
```

**Controller (app/Http/Controllers/):**
```php
// UserController.php - Handles requests and coordinates Model/View
class UserController extends Controller
{
    public function index()
    {
        $users = User::all();
        return view('users.index', compact('users'));
    }
    
    public function store(Request $request)
    {
        $validated = $request->validate([
            'name' => 'required|string|max:255',
            'email' => 'required|email|unique:users'
        ]);
        
        User::create($validated);
        return redirect()->route('users.index');
    }
}
```

### Request Lifecycle

**Laravel Request Flow:**
```
1. public/index.php          # Entry point
2. bootstrap/app.php         # Bootstrap application
3. Kernel handles request    # HTTP/Console kernel
4. Route resolution          # Match URL to route
5. Middleware execution      # Before request processing
6. Controller action         # Execute business logic
7. Response generation       # Return response
8. Middleware execution      # After request processing
9. Send response to browser  # Final output
```

### Environment Configuration

**`.env` File Structure:**
```env
APP_NAME=Laravel
APP_ENV=local
APP_KEY=base64:your-app-key-here
APP_DEBUG=true
APP_URL=http://localhost

LOG_CHANNEL=stack

DB_CONNECTION=mysql
DB_HOST=127.0.0.1
DB_PORT=3306
DB_DATABASE=laravel
DB_USERNAME=root
DB_PASSWORD=

BROADCAST_DRIVER=log
CACHE_DRIVER=file
FILESYSTEM_DRIVER=local
QUEUE_CONNECTION=sync
SESSION_DRIVER=file
SESSION_LIFETIME=120
```

### Best Practices for Project Organization

**Naming Conventions:**
- Models: Singular, PascalCase (`User`, `BlogPost`)
- Controllers: Plural + Controller (`UsersController`, `BlogPostsController`)
- Database tables: Plural, snake_case (`users`, `blog_posts`)
- Routes: Kebab-case (`/blog-posts`, `/user-profile`)

**File Organization:**
- Keep controllers thin, move logic to services
- Use Form Requests for validation
- Organize views in subdirectories by feature
- Use resource controllers for CRUD operations

---

## Module 1 Summary

1. **PHP Fundamentals:**
   - Variable declaration and types
   - Operators and expressions
   - Control structures and loops
   - Function definition and usage

2. **Laravel Environment:**
   - Installation requirements and process
   - Project creation and configuration
   - Development server setup

3. **Laravel Structure:**
   - Directory organization and purpose
   - MVC architecture implementation
   - Artisan CLI usage
   - Request lifecycle understanding
---
