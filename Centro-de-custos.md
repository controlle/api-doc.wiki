## Listar

#### Request:

```[GET] /cost_centers```

#### Response:

```json
[
    {
        "id": 1,
        "name": "Marketing",
        "parent_id": null,
        "created_at": "2015-08-31T21:28:25-03:00",
        "updated_at": "2015-08-31T21:28:25-03:00"
    },
    {
        "id": 3,
        "name": "Vendas",
        "parent_id": null,
        "created_at": "2015-08-31T21:28:25-03:00",
        "updated_at": "2015-08-31T21:28:25-03:00"
    },
    {
        "id": 4,
        "name": "Desenvolvimento",
        "parent_id": null,
        "created_at": "2015-08-31T21:29:33-03:00",
        "updated_at": "2015-08-31T21:29:33-03:00"
    },
    {
        "id": 5,
        "name": "P&D",
        "parent_id": null,
        "created_at": "2015-08-31T21:30:10-03:00",
        "updated_at": "2015-08-31T21:30:10-03:00"
    }
]
```

## Detalhar

#### Request:

```[GET] /cost_centers/{id}```

#### Response:

```json
{
    "id": 1,
    "name": "Marketing",
    "parent_id": null,
    "created_at": null,
    "updated_at": null
}
```

## Criar

#### Request:

```[POST] /cost_centers```

#### Body:

```json
{
    "name": "Pesquisa e Desenvolvimento"
}
```

#### Response:

```json
{
    "id": 6,
    "name": "Pesquisa e Desenvolvimento",
    "parent_id": null,
    "created_at": "2015-09-15T21:20:44-03:00",
    "updated_at": "2015-09-15T21:20:44-03:00"
}
```

## Atualizar

#### Request:

```[PUT] /cost_centers/{id}```

#### Body:

```json
{
    "name": "Marketing",
}
```
#### Response:

```json
{
    "id": 6,
    "name": "Marketing",
    "parent_id": null,
    "created_at": "2015-09-15T21:20:44-03:00",
    "updated_at": "2015-09-15T21:21:43-03:00"
}
```

# Excluir

#### Request:

```[DELETE] /cost_centers/{id}```

#### Response:

```json
{
    "id": 6,
    "name": "Marketing",
    "parent_id": null,
    "created_at": "2015-09-15T21:20:44-03:00",
    "updated_at": "2015-09-15T21:21:43-03:00"
}
```