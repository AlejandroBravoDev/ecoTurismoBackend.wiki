## API

### Descripción general

La API REST de EcoTurismoRisaralda gestiona toda la comunicación entre el frontend y el backend.

- **Tipo:** API REST
- **Protocolo:** HTTP / HTTPS
- **Formato de datos:** JSON
- **Base URL (local):** `http://localhost:8000/api`
- **Base URL (producción):** `https://ecoturismorisaralda.alejandrobravo.xyz/api`

### Autenticación

Las rutas protegidas requieren un token Bearer en el encabezado:

```http
Authorization: Bearer {token}
```

### Endpoints principales

#### Autenticación

| Método | Endpoint | Descripción | Auth |
|--------|----------|-------------|------|
| `POST` | `/api/register` | Registrar usuario | No |
| `POST` | `/api/login` | Iniciar sesión | No |
| `GET` | `/api/me` | Usuario autenticado | Sí |
| `POST` | `/api/logout` | Cerrar sesión | Sí |

**Ejemplo — Login:**

```http
POST /api/login
Content-Type: application/json

{
  "email": "usuario@correo.com",
  "password": "contraseña123"
}
```

**Respuesta exitosa:**

```json
{
  "message": "Login exitoso",
  "token": "1|abc123def456...",
  "user": {
    "id": 1,
    "name": "Juan Pérez",
    "email": "usuario@correo.com",
    "role": "user"
  }
}
```

#### Lugares ecoturísticos

| Método | Endpoint | Descripción | Auth |
|--------|----------|-------------|------|
| `GET` | `/api/lugares` | Listar lugares | No |
| `GET` | `/api/lugares/{id}` | Detalle de un lugar | No |
| `POST` | `/api/admin/lugares` | Crear lugar | Admin |
| `PUT` | `/api/admin/lugares/{id}` | Actualizar lugar | Admin |
| `DELETE` | `/api/admin/lugares/{id}` | Eliminar lugar | Admin |

**Ejemplo — Listar lugares:**

```http
GET /api/lugares?municipio=Pereira&per_page=12
```

**Respuesta:**

```json
{
  "data": [
    {
      "id": 1,
      "nombre": "Santuario Otún Quimbaya",
      "municipio": "Pereira",
      "descripcion": "Reserva natural con gran biodiversidad...",
      "imagen": "otun.jpg"
    }
  ]
}
```

#### Hospedajes ecoturísticos

| Método | Endpoint | Descripción | Auth |
|--------|----------|-------------|------|
| `GET` | `/api/hospedajes` | Listar hospedajes | No |
| `GET` | `/api/hospedajes/{id}` | Detalle de un hospedaje | No |
| `POST` | `/api/admin/hospedajes` | Crear hospedaje | Admin |
| `PUT` | `/api/admin/hospedajes/{id}` | Actualizar hospedaje | Admin |
| `DELETE` | `/api/admin/hospedajes/{id}` | Eliminar hospedaje | Admin |

#### Reseñas

| Método | Endpoint | Descripción | Auth |
|--------|----------|-------------|------|
| `GET` | `/api/lugares/{id}/reviews` | Ver reseñas de un lugar | No |
| `POST` | `/api/lugares/{id}/reviews` | Publicar reseña | Sí |
| `DELETE` | `/api/reviews/{id}` | Eliminar reseña propia | Sí |

#### Favoritos

| Método | Endpoint | Descripción | Auth |
|--------|----------|-------------|------|
| `GET` | `/api/favoritos` | Ver mis favoritos | Sí |
| `POST` | `/api/favoritos/{lugar_id}` | Agregar a favoritos | Sí |
| `DELETE` | `/api/favoritos/{lugar_id}` | Quitar de favoritos | Sí |

#### Usuarios (Admin)

| Método | Endpoint | Descripción | Auth |
|--------|----------|-------------|------|
| `GET` | `/api/admin/usuarios` | Listar usuarios | Admin |
| `PUT` | `/api/admin/usuarios/{id}` | Actualizar usuario | Admin |
| `DELETE` | `/api/admin/usuarios/{id}` | Eliminar usuario | Admin |

### Seguridad de la API

Las rutas administrativas están protegidas por middleware de rol:

```php
Route::middleware(['auth:sanctum', 'role:admin'])->group(function () {
    Route::post('/admin/lugares', [LugarController::class, 'store']);
    Route::put('/admin/lugares/{id}', [LugarController::class, 'update']);
    Route::delete('/admin/lugares/{id}', [LugarController::class, 'destroy']);
});
```

### Códigos de respuesta HTTP

| Código | Significado |
|--------|-------------|
| `200` | Solicitud exitosa |
| `201` | Recurso creado exitosamente |
| `400` | Datos inválidos o solicitud incorrecta |
| `401` | No autenticado |
| `403` | No autorizado (sin permisos) |
| `404` | Recurso no encontrado |
| `500` | Error interno del servidor |

---