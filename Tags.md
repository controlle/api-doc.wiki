> O recurso de tags está em fase de testes e será liberado em breve.

## Listar

#### Request:

```[GET] /tags```

#### Response:

```json
[
    {
        "entity_id": 1,
        "name": "Luz",
        "created_at": "2019-07-09T16:56:46-03:00",
        "updated_at": "2019-07-09T17:01:53-03:00",
        "uid": 11
    },
    {
        "entity_id": 1,
        "name": "Marketing",
        "created_at": "2019-07-09T16:31:38-03:00",
        "updated_at": "2019-07-09T16:31:38-03:00",
        "uid": 8
    }
]
```

## Detalhar

#### Request:

```[GET] /tags/{uid}```

#### Response:

```json
{
    "entity_id": 1,
    "name": "Transporte",
    "created_at": "2019-07-08T15:45:29-03:00",
    "updated_at": "2019-07-09T16:47:21-03:00",
    "uid": 6
}
```

## Criar

#### Request:

```[POST] /tags```

#### Body:

```json
{
    "name": "Telefone"
}
```

#### Response:

```json
{
    "entity_id": 1,
    "name": "Telefone",
    "created_at": "2019-07-09T17:14:15-03:00",
    "updated_at": "2019-07-09T17:14:15-03:00",
    "uid": null
}
```

## Atualizar

#### Request:

```[PUT] /tags/{uid}```

#### Body:

```json
{
    "name": "Internet"
}
```
#### Response:

```json
{
    "entity_id": 1,
    "name": "Internet",
    "created_at": "2019-07-09T16:56:46-03:00",
    "updated_at": "2019-07-09T17:05:00-03:00",
    "uid": 11
}
```

## Excluir

#### Request:

```[DELETE] /tags/{uid}```

#### Response:

```json
{
    "entity_id": 1,
    "name": "Material de limpeza",
    "created_at": "2019-07-09T16:56:23-03:00",
    "updated_at": "2019-07-09T16:56:23-03:00",
    "uid": 10,
    "deleted": true
}
```