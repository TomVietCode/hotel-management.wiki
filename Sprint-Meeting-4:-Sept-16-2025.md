# User Stories

## 8: Database

### Concept:   
A database is a structured collection of data that is organized, stored, and managed electronically. In web applications, databases store persistent information such as user data, application settings, and business records. Relational databases like MySQL use tables with rows and columns to organize data, and relationships between tables are established through foreign keys to maintain data integrity and enable complex queries.

### Code:  
```sql
CREATE TABLE rooms (
    id BIGINT UNSIGNED NOT NULL AUTO_INCREMENT PRIMARY KEY,
    room_number INT NOT NULL,
    bed_type ENUM('single','double','triple') NOT NULL,
    floor INT NOT NULL,
    facilities TEXT,
    status ENUM('available','booked','reserved','blocked') NOT NULL DEFAULT 'available',
    rate_id BIGINT UNSIGNED NOT NULL,
    created_at TIMESTAMP NULL,
    updated_at TIMESTAMP NULL,
);
```

### Review: 
`database schema`
<img src="https://github.com/TomVietCode/hotel-management/blob/review-images/images/u8-1.png?raw=true"/>


Table `rooms`

<img src="https://github.com/TomVietCode/hotel-management/blob/review-images/images/user-story-8.png?raw=true"/>

## 9: Migration

### Concept:   
Database migrations are version control systems for database schemas that allow developers to modify database structure in a controlled and reversible way. Migrations define changes to database tables, columns, indexes, and constraints using code rather than manual SQL commands. Laravel migrations use PHP classes with up() and down() methods to apply and rollback database changes, ensuring consistent database states across different environments.

### Code:   
```php
<?php

use Illuminate\Database\Migrations\Migration;
use Illuminate\Database\Schema\Blueprint;
use Illuminate\Support\Facades\Schema;

return new class extends Migration
{
    /**
     * Run the migrations.
     */
    public function up(): void
    {
        Schema::create('rates', function (Blueprint $table) {
            $table->id();
            $table->string('rate_name');
            $table->text('rate_description')->nullable();
            $table->decimal('base_price', 10, 2);
            $table->integer('total_rooms')->default(0);
            $table->timestamps();
        });

        Schema::create('rooms', function (Blueprint $table) {
            $table->id();
            $table->integer('room_number');
            $table->enum('bed_type', ['single', 'double', 'triple']);
            $table->integer('floor');
            $table->text('facilities')->nullable();
            $table->enum('status', ['available', 'booked', 'reserved', 'blocked'])->default('available');
            $table->foreignId('rate_id')->constrained()->onDelete('cascade');
            $table->timestamps();
        });
    }

    /**
     * Reverse the migrations.
     */
    public function down(): void
    {
        Schema::dropIfExists('rooms');
        Schema::dropIfExists('rates');
    }
};
```

### Review: 
Make new migration file:

<img src="https://github.com/TomVietCode/hotel-management/blob/review-images/images/9-1.png?raw=true"/>

Migrate changes:

<img src="https://github.com/TomVietCode/hotel-management/blob/review-images/images/9-2.png?raw=true"/>


## 10: Eloquent ORM

### Concept:  
Eloquent ORM (Object-Relational Mapping) is Laravel's built-in database abstraction layer that allows developers to interact with databases using PHP objects instead of writing raw SQL queries. Each database table corresponds to a Model class that provides methods for querying, inserting, updating, and deleting records. Eloquent handles relationships between models, data validation, and provides features like query scopes, accessors, mutators, and model events.

### Code:   

Command to generate new model: `php artisan make:model <ModelName>`

```php
<?php

namespace App\Models;

use Illuminate\Database\Eloquent\Factories\HasFactory;
use Illuminate\Database\Eloquent\Model;
use Illuminate\Database\Eloquent\Relations\BelongsTo;
use Illuminate\Database\Eloquent\Relations\HasMany;

class Room extends Model
{
    use HasFactory;

    protected $fillable = [
        'room_number',
        'bed_type',
        'floor',
        'facilities',
        'status',
        'rate_id',
    ];

    protected $casts = [
        'room_number' => 'integer',
        'floor' => 'integer',
    ];

    /**
     * Get the rate that owns the room.
     */
    public function rate(): BelongsTo
    {
        return $this->belongsTo(Rate::class);
    }

    /**
     * Get the bookings for the room.
     */
    public function bookings(): HasMany
    {
        return $this->hasMany(Booking::class);
    }

    /**
     * Scope a query to only include available rooms.
     */
    public function scopeAvailable($query)
    {
        return $query->where('status', 'available');
    }

    /**
     * Check if room is available for booking.
     */
    public function isAvailable(): bool
    {
        return $this->status === 'available';
    }
}

class Rate extends Model
{
    use HasFactory;

    protected $fillable = [
        'rate_name',
        'rate_description',
        'base_price',
        'total_rooms',
    ];

    protected $casts = [
        'base_price' => 'decimal:2',
        'total_rooms' => 'integer',
    ];

    /**
     * Get the rooms for the rate.
     */
    public function rooms(): HasMany
    {
        return $this->hasMany(Room::class);
    }
}
```