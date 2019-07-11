## Listar

#### Request:

```[GET] /categories```

#### Response:

```json
[
    {
        "id": 1,
        "name": "Lazer",
        "color": "438b83",
        "parent_id": null,
        "created_at": "2015-08-31T21:28:25-03:00",
        "updated_at": "2015-08-31T21:28:25-03:00"
    },
    {
        "id": 3,
        "name": "Saúde",
        "color": "ffff00",
        "parent_id": null,
        "created_at": "2015-08-31T21:28:25-03:00",
        "updated_at": "2015-08-31T21:28:25-03:00"
    },
    {
        "id": 4,
        "name": "Salário",
        "color": "66ff99",
        "parent_id": null,
        "created_at": "2015-08-31T21:29:33-03:00",
        "updated_at": "2015-08-31T21:29:33-03:00"
    },
    {
        "id": 5,
        "name": "SEO",
        "color": "cc0000",
        "parent_id": null,
        "created_at": "2015-08-31T21:30:10-03:00",
        "updated_at": "2015-08-31T21:30:10-03:00"
    }
]
```

## Detalhar

#### Request:

```[GET] /categories/{id}```

#### Response:

```json
{
    "id": 1,
    "name": "Lazer",
    "color": "438b83",
    "parent_id": null,
    "created_at": "2015-08-31T21:30:10-03:00",
    "updated_at": "2015-08-31T21:30:10-03:00"
}
```

## Criar

#### Request

```[POST] /categories```

#### Body:

```json
{
    "name": "SEO"
}
```

#### Response:

```json
{
    "id": 6,
    "name": "SEO",
    "color": "8dd47f",
    "parent_id": null,
    "created_at": "2015-09-15T21:20:44-03:00",
    "updated_at": "2015-09-15T21:20:44-03:00"
}
```

## Atualizar

#### Request:

```[PUT] /categories/{id}```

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
    "color": "8dd47f",
    "parent_id": null,
    "created_at": "2015-09-15T21:20:44-03:00",
    "updated_at": "2015-09-15T21:20:44-03:00"
}
```

## Excluir

Ao excluir uma categoria, você pode informar uma outra categoria para substitui-la, todas as movimentações da categoria excluídas serão transferidas para a categoria substituta. Se a categoria substituta não for informada, a categoria padrão substituirá a categoria excluída.

#### Request:

```[DELETE] /categories/{id}```

#### Body:

```json
{
    "replacement_id": 18
}
```

#### Response:

```json
{
    "id": 6,
    "name": "Marketing",
    "color": "8dd47f",
    "parent_id": null,
    "created_at": "2015-09-15T21:20:44-03:00",
    "updated_at": "2015-09-15T21:20:44-03:00"
}
```