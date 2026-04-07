## System Architecture

### Architectural Style

The backend follows Laravel's **MVC (Model - View - Controller)** pattern, adapted to operate as a **headless REST API** (no views). All communication with the frontend is handled exclusively through **JSON** responses over **HTTP/HTTPS**.

### Main Components

#### Models

Represent system entities and interact with the database via **Eloquent ORM**:

- `User` — System users (tourists and administrators).
- `Lugar` — Registered ecotourism locations.
- `Hospedaje` — Available ecotourism lodgings.
- `Review` — User comments and reviews.
- `Favorite` — Locations saved as favorites by users.

#### Controllers

Handle HTTP requests and enforce business logic:

```
app/Http/Controllers/Api/
├── AuthController.php       # Registration, login, and logout
├── LugarController.php      # CRUD for ecotourism locations
├── HospedajeController.php  # CRUD for lodgings
├── ReviewController.php     # Comments and reviews
├── FavoriteController.php   # User favorites
└── AdminController.php      # Administrative management
```

#### Middleware

```
app/Http/Middleware/
└── RoleMiddleware.php       # Role verification (admin / user)
```

#### Routes

```
routes/
└── api.php                  # Definition of all REST endpoints
```

### Technology Stack

| Technology | Purpose |
|-----------|---------|
| PHP >= 8.2 | Primary language |
| Laravel | Backend framework |
| Laravel Sanctum | Token-based authentication |
| MySQL | Relational database |
| Eloquent ORM | Object-relational mapping |
| Composer | Dependency management |

### System Diagrams

### System Architecture Diagram

The system architecture diagram illustrates the overall structure of the EcoTurismoRisaralda platform, showing the communication between the React-based frontend, the REST API backend, and the relational database.

<img width="512" height="603" alt="System Architecture Diagram" src="https://github.com/user-attachments/assets/391fa364-36f8-4f5a-b491-0a4f3a0ff942" />

### Class Diagram

The class diagram represents the logical structure of the EcoTurismoRisaralda system, showing the main classes, their attributes, basic methods, and the relationships between them.

![WhatsApp Image 2026-02-17 at 10 41 41 AM](https://github.com/user-attachments/assets/e7197503-9d2f-4e72-b070-8ca2c282ab9d)

### Deployment Diagram

The deployment diagram shows the physical distribution of the EcoTurismoRisaralda platform, indicating how users access the system through a web browser, how the frontend and backend run on an application server, and how the system connects to the database server.

<img width="842" height="281" alt="Deployment Diagram" src="https://github.com/user-attachments/assets/928d2593-d109-4fa6-bb7b-9fed926590d2" />

### Sequence Diagram

The sequence diagram represents the interaction flow between the user, the frontend, the backend, and the database during an information query on the EcoTurismoRisaralda platform.

<img width="837" height="425" alt="Sequence Diagram" src="https://github.com/user-attachments/assets/0366d705-a6c3-4670-a6f4-0cb7a34b04d5" />

---

## Getting Started

### Introduction

This repository corresponds to the **backend** of EcoTurismoRisaralda, a web platform for promoting ecotourism in Risaralda. The backend is built with **Laravel** and exposes a **REST API** consumed by the React-based frontend.

### Overview

The backend is responsible for:

- Managing user authentication and role-based authorization.
- Exposing REST API endpoints.
- Processing system business logic.
- Communicating with the **MySQL** database.
- Serving images stored in the filesystem.

### General Objective

Provide a robust, secure, and well-structured REST API that supports all EcoTurismoRisaralda platform features.

### Specific Objectives

- Implement role-based authentication using Laravel.
- Expose REST endpoints for locations, lodgings, users, reviews, and favorites.
- Ensure proper validation and security of incoming data.
- Maintain a clear and scalable project structure.

### Project Status

The backend is **deployed and running** in production:

> [https://ecoturismorisaralda.alejandrobravo.xyz](https://ecoturismorisaralda.alejandrobravo.xyz)

---