## Installation & Configuration

> This guide is for **local** execution in a development environment. The project is already deployed to production.

### Prerequisites

| Tool | Recommended Version |
|------|---------------------|
| PHP | >= 8.2 |
| Composer | >= 2.x |
| MySQL | >= 8.x |

### 1. Clone the Repository

```bash
git clone <https://github.com/AlejandroBravoDev/ecoTurismoBackend.git>
cd ecoturismorisaralda-backend
```

### 2. Backend Setup (Laravel)

#### 2.1 Install Dependencies

```bash
composer install
```

#### 2.2 Configure the Environment

```bash
cp .env.example .env
php artisan key:generate
```

#### 2.3 Configure the `.env` File

```env
DB_CONNECTION=mysql
DB_HOST=127.0.0.1
DB_PORT=3306
DB_DATABASE=ecoturismo_risaralda
DB_USERNAME=root
DB_PASSWORD=your_password

# Frontend URL (for CORS)
FRONTEND_URL=http://localhost:5173
```

#### 2.4 Run Migrations

```bash
php artisan migrate
```

If the project includes seed data:

```bash
php artisan db:seed
```

#### 2.5 Start the Backend Server

```bash
php artisan serve
```

Backend available at: `http://localhost:8000`

### 4. Correct Execution Order

The backend must be running **before** starting the frontend so that the API is available:

```
Terminal 1 — Backend
──────────────────────
cd ecoturismorisaralda-backend
php artisan serve

→ http://localhost:8000
```

### 5. Important Notes

- If the database fails to connect, review the `DB_*` variables in the `.env` file.
- If there are dependency errors, verify that `composer install` ran successfully.
- To monitor logs in real time:

```bash
tail -f storage/logs/laravel.log
```

- To list all registered API routes:

```bash
php artisan route:list --path=api
```

---