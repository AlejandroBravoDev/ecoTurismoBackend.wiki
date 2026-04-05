## Arquitectura del sistema

### Estilo arquitectónico

El backend sigue el patrón **MVC (Modelo - Vista - Controlador)** propio de Laravel, adaptado para funcionar como una **API REST** sin vistas (headless). La comunicación con el frontend se realiza exclusivamente mediante respuestas en formato **JSON** sobre **HTTP/HTTPS**.

### Componentes principales

#### Modelos

Representan las entidades del sistema y se comunican con la base de datos mediante **Eloquent ORM**:

- `User` — Usuarios del sistema (turistas y administradores).
- `Lugar` — Lugares ecoturísticos registrados.
- `Hospedaje` — Hospedajes ecoturísticos disponibles.
- `Review` — Comentarios y reseñas de los usuarios.
- `Favorite` — Lugares guardados como favoritos por los usuarios.

#### Controladores

Gestionan las solicitudes HTTP y aplican la lógica de negocio:

```
app/Http/Controllers/Api/
├── AuthController.php       # Registro, login y logout
├── LugarController.php      # CRUD de lugares ecoturísticos
├── HospedajeController.php  # CRUD de hospedajes
├── ReviewController.php     # Comentarios y reseñas
├── FavoriteController.php   # Favoritos de usuario
└── AdminController.php      # Gestión administrativa
```

#### Middleware

```
app/Http/Middleware/
└── RoleMiddleware.php       # Verificación de roles (admin / user)
```

#### Rutas

```
routes/
└── api.php                  # Definición de todos los endpoints REST
```

### Tecnologías utilizadas

| Tecnología | Uso |
|-----------|-----|
| PHP >= 8.2 | Lenguaje principal |
| Laravel | Framework backend |
| Laravel Sanctum | Autenticación por tokens |
| MySQL | Base de datos relacional |
| Eloquent ORM | Mapeo objeto-relacional |
| Composer | Gestión de dependencias |

### Diagramas del sistema

### Diagrama de arquitectura del sistema

El diagrama de arquitectura del sistema muestra la estructura general de la plataforma EcoTurismoRisaralda, evidenciando la comunicación entre el frontend desarrollado en React, el backend basado en una API REST y la base de datos relacional.

<img width="512" height="603" alt="Diagrama de Arquitectura del Sistema" src="https://github.com/user-attachments/assets/391fa364-36f8-4f5a-b491-0a4f3a0ff942" />

### Diagrama de clases

El diagrama de clases representa la estructura lógica del sistema EcoTurismoRisaralda, mostrando las clases principales, sus atributos, métodos básicos y las relaciones existentes entre ellas.

![WhatsApp Image 2026-02-17 at 10 41 41 AM](https://github.com/user-attachments/assets/e7197503-9d2f-4e72-b070-8ca2c282ab9d)

### Diagrama de despliegue

El diagrama de despliegue muestra la distribución física de la plataforma EcoTurismoRisaralda, indicando cómo los usuarios acceden al sistema a través de un navegador web, la ejecución del frontend y backend en un servidor de aplicaciones y la conexión con el servidor de base de datos.

<img width="842" height="281" alt="Diagrama de Despliegue" src="https://github.com/user-attachments/assets/928d2593-d109-4fa6-bb7b-9fed926590d2" />

### Diagrama de secuencia

El diagrama de secuencia representa el flujo de interacción entre el usuario, el frontend, el backend y la base de datos durante la consulta de información en la plataforma EcoTurismoRisaralda.

<img width="837" height="425" alt="Diagrama de Secuencia" src="https://github.com/user-attachments/assets/0366d705-a6c3-4670-a6f4-0cb7a34b04d5" />