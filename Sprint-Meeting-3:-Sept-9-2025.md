# User Stories

## 5: Route

### Concept: 
Routes in web applications define URL endpoints and map them to specific controller actions or handlers. In Laravel, routes are defined in route files and determine how the application responds to client requests for specific URLs. Routes can handle different HTTP methods (GET, POST, PUT, DELETE), accept parameters, apply middleware for authentication/authorization, and support route groups for organizing related endpoints.

### Code:
```php
<?php

Route::get('/', function () {
  if (Auth::check()) {
      return redirect()->route('dashboard');
  } else {
      return redirect()->route('login');
  }
});

Route::get('/dashboard', function () {
    return Inertia::render('Dashboard');
})->middleware(['auth', 'verified'])->name('dashboard');
```

### Review:
`php artisan route:list`

<img src="https://github.com/TomVietCode/hotel-management/blob/review-images/images/u5-1.png?raw=true" alt="Dashboard route">

## 6: Controller

### Concept:   
Controllers in MVC architecture handle the business logic and act as intermediaries between models and views. They receive HTTP requests from routes, process the data using models, and return appropriate responses (views, JSON, redirects). Laravel controllers extend the base Controller class and typically contain methods that correspond to different actions like index, create, store, show, edit, update, and destroy for resource management.

### Code:   
```php
<?php

namespace App\Http\Controllers;

use App\Models\Rate;
use Illuminate\Http\RedirectResponse;
use Illuminate\Http\Request;
use Inertia\Inertia;
use Inertia\Response;

class RateController extends Controller
{
    /**
     * Display a listing of the resource.
     */
    public function index(): Response
    {
        $rates = Rate::orderBy('created_at', 'desc')->get();
        
        return Inertia::render('Rate/Index', [
            'rates' => $rates
        ]);
    }

    /**
     * Show the form for creating a new resource.
     */
    public function create(): Response
    {
        return Inertia::render('Rate/Create');
    }

    /**
     * Store a newly created resource in storage.
     */
    public function store(Request $request): RedirectResponse
    {
        $validated = $request->validate([
            'rate_name' => 'required|string|max:255',
            'rate_description' => 'nullable|string',
            'base_price' => 'required|numeric|min:0',
            'total_rooms' => 'required|integer|min:0',
        ]);

        Rate::create($validated);

        return redirect()->route('rates.index')
            ->with('success', 'Rate created successfully!');
    }

    /**
     * Display the specified resource.
     */
    public function show(Rate $rate): Response
    {
        return Inertia::render('Rate/Show', [
            'rate' => $rate->load('rooms')
        ]);
    }

    /**
     * Update the specified resource in storage.
     */
    public function update(Request $request, Rate $rate): RedirectResponse
    {
        $validated = $request->validate([
            'rate_name' => 'required|string|max:255',
            'rate_description' => 'nullable|string',
            'base_price' => 'required|numeric|min:0',
            'total_rooms' => 'required|integer|min:0',
        ]);

        $rate->update($validated);

        return redirect()->route('rates.index')
            ->with('success', 'Rate updated successfully!');
    }

    /**
     * Remove the specified resource from storage.
     */
    public function destroy(Rate $rate): RedirectResponse
    {
        $rate->delete();
        
        return redirect()->route('rates.index')
            ->with('success', 'Rate deleted successfully!');
    }
}
```

## 7: View (React.js)

### Concept:   
Views in modern web applications are responsible for presenting data to users through user interfaces. React.js views are component-based, utilizing JSX syntax to create reusable UI elements. In Laravel with Inertia.js, React components serve as views that receive data from controllers as props. These components manage local state, handle user interactions, and provide dynamic, interactive user experiences while maintaining the benefits of server-side routing and data fetching.

### Code:   
```tsx
import FrontDeskHeader from "@/Components/FrontDesk/FrontDeskHeader";
import MonthCalendar from "@/Components/FrontDesk/MonthCalendar";
import MonthSelector from "@/Components/FrontDesk/MonthSelector";
import AuthenticatedLayout from "@/Layouts/AuthenticatedLayout";
import { CalendarMonth } from "@/types/front-desk";
import { Head } from "@inertiajs/react";
import { useState } from "react";

export default function FrontDeskIndex({ calendarData }: { calendarData: CalendarMonth[] }) {
  const [selectedMonth, setSelectedMonth] = useState(0); // Selected month index
  return (
    <AuthenticatedLayout>
      <Head title="Lịch đặt phòng" />
      <div className="py-6">
        <div className="max-w-full mx-auto px-4 sm:px-6 lg:px-8">
          {/* Header */}
          <FrontDeskHeader />

          {/* Month Selector */}
          <MonthSelector
            calendarData={calendarData}
            selectedMonth={selectedMonth}
            setSelectedMonth={setSelectedMonth}
          />

          {/* Calendar */}
          <div className="overflow-x-auto scrollbar-thin scrollbar-thumb-gray-300 scrollbar-track-gray-100">
            <MonthCalendar month={calendarData[selectedMonth]} />
          </div>
        </div>
      </div>
    </AuthenticatedLayout>
  );
}
```

### Reviews
UI for route : `/dashboard`

<img src="https://github.com/TomVietCode/hotel-management/blob/review-images/images/u7-1.png?raw=true" alt="Dashboard route">

UI for route `/front-desk`

<img src="https://github.com/TomVietCode/hotel-management/blob/review-images/images/7.png?raw=true"/>