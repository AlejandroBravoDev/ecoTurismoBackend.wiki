## Instalación y configuración

> Esta guía es para ejecución **local** en ambiente de desarrollo. El proyecto ya se encuentra desplegado en producción.

### Requisitos previos

| Herramienta | Versión recomendada |
|-------------|---------------------|
| PHP | >= 8.2 |
| Composer | >= 2.x |
| MySQL | >= 8.x |

### 1. Clonar el repositorio

```bash
git clone <https://github.com/AlejandroBravoDev/ecoTurismoBackend.git>
cd ecoturismorisaralda-backend
```

### 2. Configuración del Backend (Laravel)

#### 2.1 Instalar dependencias

```bash
composer install
```

#### 2.2 Configurar el entorno

```bash
cp .env.example .env
php artisan key:generate
```

#### 2.3 Configurar el archivo `.env`

```env
DB_CONNECTION=mysql
DB_HOST=127.0.0.1
DB_PORT=3306
DB_DATABASE=ecoturismo_risaralda
DB_USERNAME=root
DB_PASSWORD=su_contraseña

# URL del frontend (para CORS)
FRONTEND_URL=http://localhost:5173
```

#### 2.4 Ejecutar las migraciones

```bash
php artisan migrate
```

Si el proyecto incluye datos de ejemplo:

```bash
php artisan db:seed
```

#### 2.5 Iniciar el servidor backend

```bash
php artisan serve
```

Backend disponible en: `http://localhost:8000`

### 4. Flujo de ejecución correcto

El backend debe estar corriendo **antes** de iniciar el frontend para que la API esté disponible:

```
Terminal 1 — Backend
──────────────────────
cd ecoturismorisaralda-backend
php artisan serve

→ http://localhost:8000
```

### 5. Consideraciones importantes

- Si la base de datos no conecta, revise las variables `DB_*` en el archivo `.env`.
- Si hay errores de dependencias, verifique que ejecutó `composer install` correctamente.
- Para revisar los logs en tiempo real:

```bash
tail -f storage/logs/laravel.log
```

- Para ver todas las rutas registradas de la API:

```bash
php artisan route:list --path=api
```

---