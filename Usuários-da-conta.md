### Listar
---
#### Request:

```GET /users```

#### Response:

```json
[
    {
        "id": 3,
        "name": "Esdras Mayrink",
        "email": "falecom@email.com.br",
        "role": "admin"
    }
]
```

### Detalhar usuário

#### Request:

```GET /users/3```

#### Response:

```json
{
    "id": 3,
    "name": "Esdras Mayrink",
    "email": "falecom@email.com.br",
    "role": "admin"
}
```