## Home

### EcoTurismoRisaralda — Backend

Este repositorio contiene el **backend** de la plataforma EcoTurismoRisaralda, desarrollado con **Laravel**. Se encarga de toda la lógica de negocio, autenticación, gestión de roles y exposición de la API REST que consume el frontend.

El proyecto es de carácter formativo académico y está orientado a la promoción del ecoturismo en los 14 municipios del departamento de Risaralda, Colombia.

> Repositorio frontend: `[https://github.com/AlejandroBravoDev/ecoTurismoFrontend.git]`

---

### Usuarios del sistema

| Rol | Descripción |
|-----|-------------|
| **Usuario** | Consulta lugares, hospedajes, deja reseñas y guarda favoritos. |
| **Administrador** | Gestiona todo el contenido del sistema desde el panel administrativo. |

### Autenticación

El sistema implementa autenticación basada en tokens con **Laravel Sanctum**:

- **Administrador** — acceso completo al panel de gestión.
- **Usuario** — acceso a funcionalidades de consulta e interacción.

### Repositorios

| Componente | Repositorio |
|------------|-------------|
| Backend (este repositorio) | `[https://github.com/AlejandroBravoDev/ecoTurismoBackend.git]` |
| Frontend | `[https://github.com/AlejandroBravoDev/ecoTurismoFrontend.git]` |

---
