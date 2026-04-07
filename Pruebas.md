## Testing

### Types of Tests Performed

#### Functional Tests

Each API endpoint was verified to respond correctly according to defined acceptance criteria:

- User registration and login.
- Browsing locations and lodgings (public routes).
- Submitting and deleting reviews.
- Managing favorites.
- Full CRUD for locations and lodgings (admin routes).

#### Manual Tests

Tests were executed manually using **Postman** and **Thunder Client**, simulating real requests from the frontend.

### Test Cases

| ID | Endpoint | Method | Input | Expected Result | Result |
|----|----------|--------|-------|-----------------|--------|
| TC-01 | `/api/register` | POST | Valid data | User created, token returned | Pass |
| TC-02 | `/api/login` | POST | Valid credentials | Access token returned | Pass |
| TC-03 | `/api/login` | POST | Invalid credentials | 401 error | Pass |
| TC-04 | `/api/lugares` | GET | — | JSON list of locations | Pass |
| TC-05 | `/api/lugares/{id}` | GET | Valid ID | JSON location detail | Pass |
| TC-06 | `/api/admin/lugares` | POST | Valid data + admin token | Location created | Pass |
| TC-07 | `/api/admin/lugares/{id}` | DELETE | Valid ID + admin token | Location deleted | Pass |
| TC-08 | `/api/lugares/{id}/reviews` | POST | Text + user token | Review published | Pass |
| TC-09 | `/api/favoritos/{id}` | POST | User token | Location added to favorites | Pass |
| TC-10 | `/api/logout` | POST | Valid token | Session closed, token invalidated | Pass |

### Overall Results

- All main endpoints responded correctly.
- Bugs were identified and fixed during development prior to final delivery.
- The API fulfills the requirements defined in the user stories.

---