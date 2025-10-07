# User Stories

## 5. Route

**What it is:**  
A route defines the path (URL) that the application responds to and maps it to a specific controller function.

**Example:**
```php
// routes/api.php
<?php

use App\Http\Controllers\RoomController;
use App\Http\Controllers\BookingController;
use Illuminate\Support\Facades\Route;

Route::get('rooms/available', [RoomController::class, 'getAvailable']);
Route::apiResource('bookings', BookingController::class);
```

## 6. Controller

**What it is:**  
A controller is responsible for handling incoming requests, processing data, and returning the appropriate response.

**Example:**
```php
// app/Http/Controllers/BookingController.php
<?php

namespace App\Http\Controllers;

use App\Models\Booking;
use App\Models\Room;
use Illuminate\Http\Request;

class BookingController extends Controller
{
    public function store(Request $request)
    {
        $validated = $request->validate([
            'guest_id' => 'required|exists:guests,id',
            'room_id' => 'required|exists:rooms,id',
            'check_in_date' => 'required|date',
            'check_out_date' => 'required|date|after:check_in_date',
        ]);
        
        $booking = Booking::create($validated);
        Room::where('id', $request->room_id)->update(['status' => 'booked']);
        
        return response()->json($booking, 201);
    }
}
```

## 7. View (Next.js)

**What it is:**  
A view is the presentation layer that displays data and results to the user in a readable and structured format.

**Example:**
```jsx
// app/bookings/page.js
'use client';

import { useState, useEffect } from 'react';
import Link from 'next/link';

export default function BookingsPage() {
  const [bookings, setBookings] = useState([]);
  const [loading, setLoading] = useState(true);

  useEffect(() => {
    // Fetch bookings from API
    fetch('/api/bookings')
      .then(res => res.json())
      .then(data => {
        setBookings(data);
        setLoading(false);
      })
      .catch(err => {
        console.error('Error fetching bookings:', err);
        setLoading(false);
      });
  }, []);

  return (
    <div className="container mx-auto p-4">
      <h1 className="text-2xl font-bold mb-4">Current Bookings</h1>
      
      {loading ? (
        <p>Loading bookings...</p>
      ) : (
        <div className="bg-white rounded-lg shadow">
          <table className="min-w-full divide-y divide-gray-200">
            <thead className="bg-gray-50">
              <tr>
                <th className="px-6 py-3 text-left text-xs font-medium text-gray-500 uppercase tracking-wider">
                  Booking #
                </th>
                <th className="px-6 py-3 text-left text-xs font-medium text-gray-500 uppercase tracking-wider">
                  Guest
                </th>
                <th className="px-6 py-3 text-left text-xs font-medium text-gray-500 uppercase tracking-wider">
                  Room
                </th>
                <th className="px-6 py-3 text-left text-xs font-medium text-gray-500 uppercase tracking-wider">
                  Check In
                </th>
                <th className="px-6 py-3 text-left text-xs font-medium text-gray-500 uppercase tracking-wider">
                  Check Out
                </th>
                <th className="px-6 py-3 text-left text-xs font-medium text-gray-500 uppercase tracking-wider">
                  Actions
                </th>
              </tr>
            </thead>
            <tbody className="bg-white divide-y divide-gray-200">
              {bookings.map((booking) => (
                <tr key={booking.id}>
                  <td className="px-6 py-4 whitespace-nowrap">{booking.booking_number}</td>
                  <td className="px-6 py-4 whitespace-nowrap">{booking.guest?.name}</td>
                  <td className="px-6 py-4 whitespace-nowrap">{booking.room?.room_number}</td>
                  <td className="px-6 py-4 whitespace-nowrap">{booking.check_in_date}</td>
                  <td className="px-6 py-4 whitespace-nowrap">{booking.check_out_date}</td>
                  <td className="px-6 py-4 whitespace-nowrap">
                    <Link href={`/bookings/${booking.id}`} className="text-blue-600 hover:text-blue-900">
                      View
                    </Link>
                  </td>
                </tr>
              ))}
            </tbody>
          </table>
        </div>
      )}
    </div>
  );
}
```