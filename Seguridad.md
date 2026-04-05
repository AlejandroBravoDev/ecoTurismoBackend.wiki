## Seguridad

### Autenticación y control de acceso

El sistema usa **Laravel Sanctum** para autenticación basada en tokens.

| Rol | Permisos |
|-----|----------|
| Administrador | Acceso completo: CRUD de lugares, hospedajes y usuarios |
| Usuario (Turista) | Reseñas, favoritos y consulta de contenido público |
| No autenticado | Solo lectura de información pública |

### Protección de rutas

```php
// Rutas públicas
Route::get('/lugares', [LugarController::class, 'index']);
Route::get('/lugares/{id}', [LugarController::class, 'show']);

// Rutas autenticadas
Route::middleware('auth:sanctum')->group(function () {
    Route::post('/logout', [AuthController::class, 'logout']);
    Route::post('/lugares/{id}/reviews', [ReviewController::class, 'store']);
    Route::post('/favoritos/{lugar_id}', [FavoriteController::class, 'store']);
});

// Rutas de administrador
Route::middleware(['auth:sanctum', 'role:admin'])->group(function () {
    Route::post('/admin/lugares', [LugarController::class, 'store']);
    Route::delete('/admin/lugares/{id}', [LugarController::class, 'destroy']);
});
```

### Buenas prácticas implementadas

- **Hashing de contraseñas** con bcrypt (implementado por defecto en Laravel).
- **Validación de datos** en el backend antes de procesar cualquier solicitud.
- **Variables de entorno** para credenciales y configuración sensible (`.env` no versionado).
- **Tokens de autenticación** con expiración definida.

**Ejemplo de validación en controlador:**

```php
$request->validate([
    'nombre'      => 'required|string|max:255',
    'municipio'   => 'required|string',
    'descripcion' => 'required|string',
]);
```

### Limitaciones de seguridad

Dado el carácter académico del proyecto, algunas medidas avanzadas no fueron implementadas en esta versión, como protección contra fuerza bruta, auditoría detallada de acciones y rate limiting avanzado.

---

## Monitoreo y métricas

### Monitoreo del sistema

Durante el desarrollo y pruebas se realizó monitoreo básico del comportamiento del backend:

- Verificación de respuestas correctas de la API mediante Postman y Thunder Client.
- Revisión de logs de Laravel para detección de errores.
- Validación del funcionamiento en el entorno de producción desplegado.

### Métricas evaluadas

| Métrica | Descripción |
|---------|-------------|
| Disponibilidad | La API responde correctamente a las solicitudes del frontend. |
| Tiempo de respuesta | Los endpoints responden en tiempos aceptables para uso académico. |
| Corrección funcional | Los endpoints funcionan según los criterios de aceptación definidos. |
| Estabilidad | El servidor no presenta caídas inesperadas durante su uso normal. |

### Herramientas utilizadas

- **Postman / Thunder Client** — pruebas manuales de endpoints.
- **Logs de Laravel** — seguimiento de errores en el backend.

```bash
# Ver logs en tiempo real
tail -f storage/logs/laravel.log

# Limpiar caché
php artisan cache:clear
php artisan config:clear
php artisan route:clear
```

### Alcance del monitoreo

El monitoreo se realizó de forma básica y manual acorde al alcance académico del proyecto. En un entorno profesional se recomienda implementar herramientas como **Laravel Telescope** o **Sentry**.

---