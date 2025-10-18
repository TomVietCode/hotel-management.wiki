# User Stories

## 11: CRUD

**Concept:**  
CRUD stands for Create, Read, Update, and Delete, which are the four fundamental operations for managing data in any application. In a hotel management system, CRUD is used for managing resources like rooms, rates, bookings, and guests. Laravel simplifies CRUD implementation through "Resource Controllers" and "Resource Routes," which automatically map these operations to standard controller methods and URL endpoints, promoting a consistent and RESTful API design.

**Code:**  
```php
<?php
// routes/web.php - Defining a resource route
use App\Http\Controllers\RateController;

Route::middleware('auth')->group(function () {
    // This single line creates all the necessary routes for CRUD operations
    // GET /rates, GET /rates/create, POST /rates, GET /rates/{rate},
    // GET /rates/{rate}/edit, PUT/PATCH /rates/{rate}, DELETE /rates/{rate}
    Route::resource('rates', RateController::class);
});


// app/Http/Controllers/RateController.php - Implementing CRUD methods
namespace App\Http\Controllers;

use App\Models\Rate;
use Illuminate\Http\RedirectResponse;
use Illuminate\Http\Request;
use Inertia\Inertia;
use Inertia\Response;

class RateController extends Controller
{
    /**
     * READ: Display a listing of the rates.
     */
    public function index(): Response
    {
        $rates = Rate::orderBy('created_at', 'desc')->get();
        return Inertia::render('Rate/Index', ['rates' => $rates]);
    }

    /**
     * CREATE: Store a newly created rate in storage.
     */
    public function store(Request $request): RedirectResponse
    {
        $validated = $request->validate([
            'rate_name' => 'required|string|max:255',
            'base_price' => 'required|numeric|min:0',
            'total_rooms' => 'required|integer|min:0',
        ]);

        Rate::create($validated);

        return redirect()->route('rates.index')->with('success', 'Rate created successfully!');
    }

    /**
     * READ: Display a single rate.
     */
    public function show(Rate $rate): Response
    {
        return Inertia::render('Rate/Show', ['rate' => $rate]);
    }

    /**
     * UPDATE: Update the specified rate in storage.
     */
    public function update(Request $request, Rate $rate): RedirectResponse
    {
        $validated = $request->validate([
            'rate_name' => 'required|string|max:255',
            'base_price' => 'required|numeric|min:0',
            'total_rooms' => 'required|integer|min:0',
        ]);

        $rate->update($validated);

        return redirect()->route('rates.index')->with('success', 'Rate updated successfully!');
    }

    /**
     * DELETE: Remove the specified rate from storage.
     */
    public function destroy(Rate $rate): RedirectResponse
    {
        $rate->delete();
        
        return redirect()->route('rates.index')->with('success', 'Rate deleted successfully!');
    }
}
```

**Review:**  
Read `/rates`

<img src="https://github.com/TomVietCode/hotel-management/blob/review-images/images/u11-read.png?raw=true">

Create `/rates`

<img src="https://github.com/TomVietCode/hotel-management/blob/review-images/images/u11-create.png?raw=true">

Update `/rates`

<img src="https://github.com/TomVietCode/hotel-management/blob/review-images/images/u11-update.png?raw=true">

Delete`/rates`

<img src="https://github.com/TomVietCode/hotel-management/blob/review-images/images/u11-del.png?raw=true">

## 12: Authentication

**Concept:**  
Authentication is the process of verifying a user's identity to grant them access to protected areas of an application. In Laravel, this is handled by starter kits like Laravel Breeze, which provide pre-built registration, login, and password reset functionality. Key components include the `auth` middleware, which protects routes from unauthenticated access, and the `Auth` facade, which provides methods for accessing the currently logged-in user's information and managing their session.

**Code:**  
```php
<?php
// routes/web.php - Protecting routes with the 'auth' middleware
use App\Http\Controllers\ProfileController;
use App\Http\Controllers\RoomController;
use Illuminate\Support\Facades\Route;

// All routes inside this group require the user to be logged in.
Route::middleware('auth')->group(function () {
    Route::get('/dashboard', function () {
        return Inertia::render('Dashboard');
    })->name('dashboard');

    Route::get('/profile', [ProfileController::class, 'edit'])->name('profile.edit');
    Route::resource('rooms', RoomController::class);
});

// This file contains all the routes for login, registration, password reset, etc.
require __DIR__.'/auth.php';


// app/Http/Controllers/Auth/AuthenticatedSessionController.php - Handling the login process
namespace App\Http\Controllers\Auth;

use App\Http\Controllers\Controller;
use App\Http\Requests\Auth\LoginRequest;
use Illuminate\Http\Request;
use Illuminate\Http\RedirectResponse;
use Illuminate\Support\Facades\Auth;
use Illuminate\Support\Facades\Route;
use Inertia\Inertia;
use Inertia\Response;

class AuthenticatedSessionController extends Controller
{
    /**
     * Handle an incoming authentication request.
     */
    public function store(LoginRequest $request): RedirectResponse
    {
        $request->authenticate(); // Verifies user credentials

        $request->session()->regenerate(); // Regenerates session to prevent session fixation

        return redirect()->intended(route('dashboard', [], false));
    }

    /**
     * Destroy an authenticated session (logout).
     */
    public function destroy(Request $request): RedirectResponse
    {
        Auth::guard('web')->logout();

        $request->session()->invalidate();

        $request->session()->regenerateToken();

        return redirect('/');
    }
}


// resources/js/Layouts/AuthenticatedLayout.tsx - A layout for authenticated users
import { PropsWithChildren, ReactNode } from 'react';
import { User } from '@/types';

// The layout receives the authenticated user object as a prop
export default function Authenticated({ user, header, children }: PropsWithChildren<{ user: User, header?: ReactNode }>) {
    // ... layout code ...
    // The user's name is displayed in the dropdown menu
    <span>{user.name}</span>
    // ...
    return (
        <div className="min-h-screen bg-gray-100">
            {/* ... Navigation, header, and main content ... */}
            <main>{children}</main>
        </div>
    );
}

// app/Http/Controllers/ProfileController.php - Accessing the authenticated user
class ProfileController extends Controller
{
    /**
     * Display the user's profile form.
     */
    public function edit(Request $request): Response
    {
        // The authenticated user is accessed via the request object
        return Inertia::render('Profile/Edit', [
            'mustVerifyEmail' => $request->user() instanceof MustVerifyEmail,
            'status' => session('status'),
        ]);
    }
}
```

**Review:**  
`/login`

<img src="https://github.com/TomVietCode/hotel-management/blob/review-images/images/u12.png?raw=true">