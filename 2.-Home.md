## Home

### EcoTurismoRisaralda — Backend

This repository contains the **backend** of the EcoTurismoRisaralda platform, built with **Laravel**. It handles all business logic, authentication, role management, and exposes the REST API consumed by the frontend.

This is an academic training project aimed at promoting ecotourism across the 14 municipalities of the Risaralda department, Colombia.

> Frontend repository: `[https://github.com/AlejandroBravoDev/ecoTurismoFrontend.git]`

---

### System Users

| Role | Description |
|------|-------------|
| **User** | Browses locations and lodgings, submits reviews, and saves favorites. |
| **Administrator** | Manages all system content from the admin panel. |

### Authentication

The system implements token-based authentication via **Laravel Sanctum**:

- **Administrator** — full access to the management panel.
- **User** — access to browsing and interaction features.

### Repositories

| Component | Repository |
|-----------|------------|
| Backend (this repository) | `[https://github.com/AlejandroBravoDev/ecoTurismoBackend.git]` |
| Frontend | `[https://github.com/AlejandroBravoDev/ecoTurismoFrontend.git]` |

---