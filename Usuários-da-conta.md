## Listar

#### Request:

```[GET] /users```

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

## Detalhar usuário

#### Request:

```[GET] /users/{id}```

#### Response:

```json
{
    "id": 3,
    "name": "Esdras Mayrink",
    "email": "falecom@email.com.br",
    "role": "admin"
}
```