## Security

### Authentication and Access Control

The system uses **Laravel Sanctum** for token-based authentication.

| Role | Permissions |
|------|-------------|
| Administrator | Full access: CRUD for locations, lodgings, and users |
| User (Tourist) | Reviews, favorites, and public content browsing |
| Unauthenticated | Read-only access to public information |

### Route Protection

```php
// Public routes
Route::get('/lugares', [LugarController::class, 'index']);
Route::get('/lugares/{id}', [LugarController::class, 'show']);

// Authenticated routes
Route::middleware('auth:sanctum')->group(function () {
    Route::post('/logout', [AuthController::class, 'logout']);
    Route::post('/lugares/{id}/reviews', [ReviewController::class, 'store']);
    Route::post('/favoritos/{lugar_id}', [FavoriteController::class, 'store']);
});

// Admin routes
Route::middleware(['auth:sanctum', 'role:admin'])->group(function () {
    Route::post('/admin/lugares', [LugarController::class, 'store']);
    Route::delete('/admin/lugares/{id}', [LugarController::class, 'destroy']);
});
```

### Security Best Practices Implemented

- **Password hashing** with bcrypt (Laravel default).
- **Server-side data validation** before processing any request.
- **Environment variables** for credentials and sensitive configuration (`.env` not version-controlled).
- **Authentication tokens** with a defined expiration policy.

**Controller validation example:**

```php
$request->validate([
    'nombre'      => 'required|string|max:255',
    'municipio'   => 'required|string',
    'descripcion' => 'required|string',
]);
```

### Security Limitations

Given the academic nature of the project, some advanced security measures were not implemented in this version, such as brute-force protection, detailed action auditing, and advanced rate limiting.

---