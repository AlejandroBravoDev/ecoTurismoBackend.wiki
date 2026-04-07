## API

### Overview

The EcoTurismoRisaralda REST API handles all communication between the frontend and the backend.

- **Type:** REST API
- **Protocol:** HTTP / HTTPS
- **Data format:** JSON
- **Base URL (local):** `http://localhost:8000/api`
- **Base URL (production):** `https://ecoturismorisaralda.alejandrobravo.xyz/api`

### Authentication

Protected routes require a Bearer token in the request header:

```http
Authorization: Bearer {token}
```

### Main Endpoints

#### Authentication

| Method | Endpoint | Description | Auth |
|--------|----------|-------------|------|
| `POST` | `/api/register` | Register user | No |
| `POST` | `/api/login` | Log in | No |
| `GET` | `/api/me` | Authenticated user | Yes |
| `POST` | `/api/logout` | Log out | Yes |

**Example — Login:**

```http
POST /api/login
Content-Type: application/json

{
  "email": "user@mail.com",
  "password": "password123"
}
```

**Successful response:**

```json
{
  "message": "Login successful",
  "token": "1|abc123def456...",
  "user": {
    "id": 1,
    "name": "John Doe",
    "email": "user@mail.com",
    "role": "user"
  }
}
```

#### Ecotourism Locations

| Method | Endpoint | Description | Auth |
|--------|----------|-------------|------|
| `GET` | `/api/lugares` | List locations | No |
| `GET` | `/api/lugares/{id}` | Location detail | No |
| `POST` | `/api/admin/lugares` | Create location | Admin |
| `PUT` | `/api/admin/lugares/{id}` | Update location | Admin |
| `DELETE` | `/api/admin/lugares/{id}` | Delete location | Admin |

**Example — List locations:**

```http
GET /api/lugares?municipio=Pereira&per_page=12
```

**Response:**

```json
{
  "data": [
    {
      "id": 1,
      "nombre": "Santuario Otún Quimbaya",
      "municipio": "Pereira",
      "descripcion": "Natural reserve with great biodiversity...",
      "imagen": "otun.jpg"
    }
  ]
}
```

#### Ecotourism Lodgings

| Method | Endpoint | Description | Auth |
|--------|----------|-------------|------|
| `GET` | `/api/hospedajes` | List lodgings | No |
| `GET` | `/api/hospedajes/{id}` | Lodging detail | No |
| `POST` | `/api/admin/hospedajes` | Create lodging | Admin |
| `PUT` | `/api/admin/hospedajes/{id}` | Update lodging | Admin |
| `DELETE` | `/api/admin/hospedajes/{id}` | Delete lodging | Admin |

#### Reviews

| Method | Endpoint | Description | Auth |
|--------|----------|-------------|------|
| `GET` | `/api/lugares/{id}/reviews` | Get reviews for a location | No |
| `POST` | `/api/lugares/{id}/reviews` | Submit a review | Yes |
| `DELETE` | `/api/reviews/{id}` | Delete own review | Yes |

#### Favorites

| Method | Endpoint | Description | Auth |
|--------|----------|-------------|------|
| `GET` | `/api/favoritos` | Get my favorites | Yes |
| `POST` | `/api/favoritos/{lugar_id}` | Add to favorites | Yes |
| `DELETE` | `/api/favoritos/{lugar_id}` | Remove from favorites | Yes |

#### Users (Admin)

| Method | Endpoint | Description | Auth |
|--------|----------|-------------|------|
| `GET` | `/api/admin/usuarios` | List users | Admin |
| `PUT` | `/api/admin/usuarios/{id}` | Update user | Admin |
| `DELETE` | `/api/admin/usuarios/{id}` | Delete user | Admin |

### API Security

Administrative routes are protected by role-based middleware:

```php
Route::middleware(['auth:sanctum', 'role:admin'])->group(function () {
    Route::post('/admin/lugares', [LugarController::class, 'store']);
    Route::put('/admin/lugares/{id}', [LugarController::class, 'update']);
    Route::delete('/admin/lugares/{id}', [LugarController::class, 'destroy']);
});
```

### HTTP Response Codes

| Code | Meaning |
|------|---------|
| `200` | Request successful |
| `201` | Resource created successfully |
| `400` | Invalid data or malformed request |
| `401` | Unauthenticated |
| `403` | Unauthorized (insufficient permissions) |
| `404` | Resource not found |
| `500` | Internal server error |

---