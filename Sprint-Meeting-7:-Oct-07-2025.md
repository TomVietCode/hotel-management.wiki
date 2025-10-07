# User Stories
## 14: Develop Restful API in Laravel

### Concept:
RESTful API (Representational State Transfer) is an architectural style for web services that uses HTTP methods (GET, POST, PUT, DELETE) to perform operations on resources. It follows stateless communication principles where each request contains all necessary information. RESTful APIs use standard HTTP status codes and typically return data in JSON format, making them platform-independent and easily consumable by various clients.

### Code:  
```php
<?php

namespace App\Http\Controllers;

use App\Models\Room;
use Illuminate\Http\Request;
use Illuminate\Http\JsonResponse;

class RoomApiController extends Controller
{
    /**
     * Display a listing of rooms
     */
    public function index(): JsonResponse
    {
        $rooms = Room::with('rate')->get();
        
        return response()->json([
            'success' => true,
            'data' => $rooms
        ]);
    }
}
```

### Review: 
<img src="https://github.com/TomVietCode/hotel-management/blob/review-images/images/user-story-14.png?raw=true" alt="Alt text">

## 15: API Controller

### Concept:
API Controller is a specialized controller class in Laravel that handles HTTP requests for API endpoints. It extends the base Controller class and focuses on returning JSON responses rather than HTML views. API controllers typically implement resource controllers with methods like index(), store(), show(), update(), and destroy() that correspond to CRUD operations, following RESTful conventions.

### Code:  
```php
<?php

namespace App\Http\Controllers;

use App\Models\Room;
use Illuminate\Http\Request;
use Illuminate\Http\JsonResponse;
use Illuminate\Validation\Rule;

class RoomController extends Controller
{
    /**
     * Display a listing of the resource.
     */
    public function index(Request $request): JsonResponse
    {
        $filter = $request->get('filter', 'all');
        
        $query = Room::orderBy('floor', 'asc')->with('rate'); 
        
        if ($filter === 'available') {
            $query->where('status', 'available');
        } elseif ($filter === 'booked') {
            $query->whereIn('status', ['booked', 'reserved']);
        }
        
        $rooms = $query->paginate(6);

        return response()->json([
            'success' => true,
            'data' => $rooms,
            'filter' => $filter
        ]);
    }

    /**
     * Store a newly created resource in storage.
     */
    public function store(Request $request): JsonResponse
    {
        $validated = $request->validate([
            'room_number' => [
                'required',
                'integer',
                Rule::unique('rooms')->where(function ($query) use ($request) {
                    return $query->where('floor', $request->input('floor'));
                }),
            ],
            'bed_type' => 'required|string|in:single,double,triple',
            'floor' => 'required|integer',
            'facilities' => 'nullable|string',
            'rate_id' => 'required|exists:rates,id',
        ]);

        $validated['status'] = 'available';
        $room = Room::create($validated);

        return response()->json([
            'success' => true,
            'data' => $room,
            'message' => 'Room created successfully'
        ], 201);
    }

    /**
     * Update the specified resource in storage.
     */
    public function update(Request $request, Room $room): JsonResponse
    {
        $validated = $request->validate([
            'room_number' => 'required|integer|unique:rooms,room_number,' . $room->id,
            'bed_type' => 'required|string|in:single,double,triple',
            'floor' => 'required|integer',
            'facilities' => 'nullable|string',
            'rate_id' => 'required|exists:rates,id',
            'status' => 'required|string|in:available,booked,reserved,blocked',
        ]);

        $room->update($validated);

        return response()->json([
            'success' => true,
            'data' => $room,
            'message' => 'Room updated successfully'
        ]);
    }

    /**
     * Remove the specified resource from storage.
     */
    public function destroy(Room $room): JsonResponse
    {
        $room->delete();
        
        return response()->json([
            'success' => true,
            'message' => 'Room deleted successfully'
        ]);
    }
}
```

### Review: 
