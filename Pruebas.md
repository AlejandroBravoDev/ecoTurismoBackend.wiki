## Pruebas

### Tipos de pruebas realizadas

#### Pruebas funcionales

Se verificó que cada endpoint de la API respondiera correctamente según los criterios definidos:

- Registro e inicio de sesión de usuarios.
- Consulta de lugares y hospedajes (rutas públicas).
- Publicación y eliminación de reseñas.
- Gestión de favoritos.
- CRUD completo de lugares y hospedajes (rutas de administrador).

#### Pruebas manuales

Las pruebas se ejecutaron de forma manual usando **Postman** y **Thunder Client**, simulando solicitudes reales desde el frontend.

### Casos de prueba

| ID | Endpoint | Método | Entrada | Resultado esperado | Resultado |
|----|----------|--------|---------|---------------------|-----------|
| CP-01 | `/api/register` | POST | Datos válidos | Usuario creado, token retornado | Correcto |
| CP-02 | `/api/login` | POST | Credenciales válidas | Token de acceso retornado | Correcto |
| CP-03 | `/api/login` | POST | Credenciales incorrectas | Error 401 | Correcto |
| CP-04 | `/api/lugares` | GET | — | Listado de lugares en JSON | Correcto |
| CP-05 | `/api/lugares/{id}` | GET | ID válido | Detalle del lugar en JSON | Correcto |
| CP-06 | `/api/admin/lugares` | POST | Datos válidos + token admin | Lugar creado | Correcto |
| CP-07 | `/api/admin/lugares/{id}` | DELETE | ID válido + token admin | Lugar eliminado | Correcto |
| CP-08 | `/api/lugares/{id}/reviews` | POST | Texto + token usuario | Reseña publicada | Correcto |
| CP-09 | `/api/favoritos/{id}` | POST | Token usuario | Lugar agregado a favoritos | Correcto |
| CP-10 | `/api/logout` | POST | Token válido | Sesión cerrada, token invalidado | Correcto |

### Resultados generales

- Todos los endpoints principales respondieron correctamente.
- Se identificaron y corrigieron errores durante el desarrollo antes de la entrega final.
- La API cumple con los requisitos definidos en las historias de usuario.

### Tipos de pruebas realizadas

#### Pruebas funcionales

Se verificó que cada endpoint de la API respondiera correctamente según los criterios definidos:

- Registro e inicio de sesión de usuarios.
- Consulta de lugares y hospedajes (rutas públicas).
- Publicación y eliminación de reseñas.
- Gestión de favoritos.
- CRUD completo de lugares y hospedajes (rutas de administrador).

#### Pruebas manuales

Las pruebas se ejecutaron de forma manual usando **Postman** y **Thunder Client**, simulando solicitudes reales desde el frontend.

### Casos de prueba

| ID | Endpoint | Método | Entrada | Resultado esperado | Resultado |
|----|----------|--------|---------|---------------------|-----------|
| CP-01 | `/api/register` | POST | Datos válidos | Usuario creado, token retornado | Correcto |
| CP-02 | `/api/login` | POST | Credenciales válidas | Token de acceso retornado | Correcto |
| CP-03 | `/api/login` | POST | Credenciales incorrectas | Error 401 | Correcto |
| CP-04 | `/api/lugares` | GET | — | Listado de lugares en JSON | Correcto |
| CP-05 | `/api/lugares/{id}` | GET | ID válido | Detalle del lugar en JSON | Correcto |
| CP-06 | `/api/admin/lugares` | POST | Datos válidos + token admin | Lugar creado | Correcto |
| CP-07 | `/api/admin/lugares/{id}` | DELETE | ID válido + token admin | Lugar eliminado | Correcto |
| CP-08 | `/api/lugares/{id}/reviews` | POST | Texto + token usuario | Reseña publicada | Correcto |
| CP-09 | `/api/favoritos/{id}` | POST | Token usuario | Lugar agregado a favoritos | Correcto |
| CP-10 | `/api/logout` | POST | Token válido | Sesión cerrada, token invalidado | Correcto |

### Resultados generales

- Todos los endpoints principales respondieron correctamente.
- Se identificaron y corrigieron errores durante el desarrollo antes de la entrega final.
- La API cumple con los requisitos definidos en las historias de usuario.