## Listar
A paginação de movimentações é feita com os parâmetros _start_date_ e _end_date_, conforme descrito na seção de [Paginação](Paginação). O periodo processado será sempre mês inteiro. Ou seja, seu _start_date_ é sempre processado como ```start_date.beginning_of_month``` e o seu _end_date_ é sempre convertido para ```end_date.end_of_month```.

#### Request:

```[GET] /transactions```

Parâmetros disponíveis: ```start_date, end_date, contact_id, cost_center_id, page ```

#### Response:

```json
[
    {
        "id": 15,
        "description": "SAQUE LOT",
        "date": "2019-10-10",
        "competency_date": "2019-10-01",
        "billing_date": "2019-10-18",
        "tax_attrs": {
            "fine": 2.22,
            "interest": 3.21,
            "discount": 2.11
        },
        "paid": false,
        "amount_cents": -15000,
        "total_installments": 1,
        "installment": 1,
        "recurring": false,
        "account_id": 3,
        "account_type": "CreditCard",
        "category_id": 21,
        "contact_id": null,
        "notes": "",
        "attachments_count": 0,
        "credit_card_id": 3,
        "credit_card_invoice_id": 189,
        "paid_credit_card_id": null,
        "paid_credit_card_invoice_id": null,
        "oposite_transaction_id": null,
        "oposite_account_id": null,
        "created_at": "2015-07-01T10:52:06-03:00",
        "updated_at": "2015-08-04T20:17:17-03:00"
    },
    {
        "id": 31,
        "description": "Lanche",
        "date": "2019-10-10",
        "competency_date": "2019-10-01",
        "billing_date": "2019-10-18",
        "tax_attrs": {
            "fine": 2.22,
            "interest": 3.21,
            "discount": 2.11
        },
        "paid": false,
        "amount_cents": -2098,
        "total_installments": 1,
        "installment": 1,
        "recurring": false,
        "account_id": 3,
        "account_type": "Account",
        "category_id": 18,
        "contact_id": null,
        "notes": "",
        "attachments_count": 0,
        "credit_card_id": null,
        "credit_card_invoice_id": null,
        "paid_credit_card_id": null,
        "paid_credit_card_invoice_id": null,
        "oposite_transaction_id": 63,
        "oposite_account_id": 4,
        "created_at": "2015-08-20T18:00:20-03:00",
        "updated_at": "2015-09-01T18:14:54-03:00"
    },
    {
        "id": 63,
        "description": "Gasolina",
        "date": "2019-10-10",
        "competency_date": "2019-10-01",
        "billing_date": "2019-10-18",
        "tax_attrs": {
            "fine": 2.22,
            "interest": 3.21,
            "discount": 2.11
        },
        "paid": false,
        "amount_cents": 20000,
        "total_installments": 1,
        "installment": 1,
        "recurring": false,
        "account_id": 4,
        "account_type": "Account",
        "category_id": 18,
        "contact_id": null,
        "notes": "",
        "attachments_count": 0,
        "credit_card_id": null,
        "credit_card_invoice_id": null,
        "paid_credit_card_id": null,
        "paid_credit_card_invoice_id": null,
        "oposite_transaction_id": 31,
        "oposite_account_id": 3,
        "created_at": "2015-08-20T18:00:20-03:00",
        "updated_at": "2015-09-01T18:14:54-03:00"
    },
    {
        "id": 83,
        "description": "Pagamento Julho de 2015",
        "date": "2019-10-10",
        "competency_date": "2019-10-01",
        "billing_date": "2019-10-18",
        "tax_attrs": {
            "fine": 2.22,
            "interest": 3.21,
            "discount": 2.11
        },
        "paid": true,
        "amount_cents": -20000,
        "total_installments": 1,
        "installment": 1,
        "recurring": false,
        "account_id": 3,
        "account_type": "Account",
        "category_id": 21,
        "contact_id": null,
        "notes": null,
        "attachments_count": 0,
        "credit_card_id": null,
        "credit_card_invoice_id": null,
        "paid_credit_card_id": 3,
        "paid_credit_card_invoice_id": 186,
        "oposite_transaction_id": null,
        "oposite_account_id": null,
        "created_at": "2015-09-01T23:42:29-03:00",
        "updated_at": "2015-09-01T23:42:29-03:00"
    }
]
```

## Detalhar

#### Request:

```[GET] /transactions/{id}```

#### Response:

```json
{
    "id": 15,
    "description": "SAQUE LOT",
    "date": "2019-10-10",
    "competency_date": "2019-10-01",
    "billing_date": "2019-10-18",
    "tax_attrs": {
         "fine": 2.22,
         "interest": 3.21,
         "discount": 2.11
    },
    "paid": false,
    "amount_cents": -15000,
    "total_installments": 1,
    "installment": 1,
    "recurring": false,
    "account_id": 3,
    "category_id": 21,
    "contact_id": null,
    "notes": "",
    "attachments_count": 0,
    "credit_card_id": 3,
    "credit_card_invoice_id": 189,
    "paid_credit_card_id": null,
    "paid_credit_card_invoice_id": null,
    "oposite_transaction_id": null,
    "oposite_account_id": null,
    "created_at": "2015-07-01T10:52:06-03:00",
    "updated_at": "2015-08-04T20:17:17-03:00"
}
```

## Criar _(simples)_

#### Request:

```[POST] /transactions```

#### Body:

```json
{
    "description": "Computador",
    "notes": "Pagamento via boleto",
    "date": "2019-10-10",
    "competency_date": "2019-10-01",
    "billing_date": "2019-10-18",
    "tax_attrs": {
        "fine": 2.22,
        "interest": 3.21,
        "discount": 2.11
    },
    "cost_center_id": "1",
    "amount_cents": "12578"
}
```

#### Response:

```json
{
    "id": 97,
    "description": "Computador",
    "date": "2019-10-10",
    "competency_date": "2019-10-01",
    "billing_date": "2019-10-18",
    "tax_attrs": {
        "fine": 2.22,
        "interest": 3.21,
        "discount": 2.11
    },
    "paid": false,
    "amount_cents": 0,
    "total_installments": 1,
    "installment": 1,
    "recurring": false,
    "account_id": 3,
    "category_id": 21,
    "contact_id": null,
    "notes": "Pagamento via boleto",
    "attachments_count": 0,
    "credit_card_id": null,
    "credit_card_invoice_id": null,
    "paid_credit_card_id": null,
    "paid_credit_card_invoice_id": null,
    "oposite_transaction_id": null,
    "oposite_account_id": null,
    "created_at": "2015-09-04T00:09:34-03:00",
    "updated_at": "2015-09-04T00:09:34-03:00"
}
```


## Criar recorrente _(fixa)_

Os valores para `periodicity` são: `["monthly", "yearly", "weekly", "biweekly", "bimonthly", "trimonthly"]`

#### Request:

```[POST] /transactions```

#### Body:

```json
{
    "description": "Despesa fixa",
    "notes": "Pagamento via boleto",
    "date": "2019-10-10",
    "competency_date": "2019-10-01",
    "billing_date": "2019-10-18",
    "tax_attrs": {
        "fine": 2.22,
        "interest": 3.21,
        "discount": 2.11
    },
    "recurrence_attributes": {"periodicity": "monthly"}
}
```

#### Response:

```json
{
    "id": 97,
    "description": "Despesa fixa",
    "date": "2019-10-10",
    "competency_date": "2019-10-01",
    "billing_date": "2019-10-18",
    "tax_attrs": {
        "fine": 2.22,
        "interest": 3.21,
        "discount": 2.11
    },
    "paid": false,
    "amount_cents": 0,
    "total_installments": 1,
    "installment": 1,
    "recurring": true,
    "account_id": 3,
    "category_id": 21,
    "contact_id": null,
    "notes": "Pagamento via boleto",
    "attachments_count": 0,
    "credit_card_id": null,
    "credit_card_invoice_id": null,
    "paid_credit_card_id": null,
    "paid_credit_card_invoice_id": null,
    "oposite_transaction_id": null,
    "oposite_account_id": null,
    "created_at": "2015-09-04T00:09:34-03:00",
    "updated_at": "2015-09-04T00:09:34-03:00"
}
```

## Criar recorrente _(parcelada)_

Os valores para `periodicity` são: `["monthly", "yearly", "weekly", "biweekly", "bimonthly", "trimonthly"]`

#### Request:

```[POST] /transactions```

#### Body:

```json
{
    "description": "Despesa parcelada",
    "notes": "Pagamento via boleto",
    "date": "2019-10-10",
    "competency_date": "2019-10-01",
    "billing_date": "2019-10-18",
    "tax_attrs": {
        "fine": 2.22,
        "interest": 3.21,
        "discount": 2.11
    },
    "installments_attributes": {"periodicity": "monthly", "total": 12}
}
```

#### Response:

```json
{
    "id": 97,
    "description": "Despesa parcelada",
    "date": "2019-10-10",
    "competency_date": "2019-10-01",
    "billing_date": "2019-10-18",
    "tax_attrs": {
        "fine": 2.22,
        "interest": 3.21,
        "discount": 2.11
    },
    "paid": false,
    "amount_cents": 0,
    "total_installments": 12,
    "installment": 1,
    "recurring": false,
    "account_id": 3,
    "category_id": 21,
    "contact_id": null,
    "notes": "Pagamento via boleto",
    "attachments_count": 0,
    "credit_card_id": null,
    "credit_card_invoice_id": null,
    "paid_credit_card_id": null,
    "paid_credit_card_invoice_id": null,
    "oposite_transaction_id": null,
    "oposite_account_id": null,
    "created_at": "2015-09-04T00:09:34-03:00",
    "updated_at": "2015-09-04T00:09:34-03:00"
}
```

## Atualizar

No caso de movimentações fixas ou parceladas, para atualizar a movimentação e as próximas ocorrências envie o attributo `"update_future": true`; Caso queira atualizar todas as ocorrências, inclusive as anteriores, envie o attributo `"update_all": true`. Observe que este último pode alterar o saldo da conta caso as movimentações anteriores já estejam pagas/recebidas.

#### Request:

```[PUT] /transactions/{id}```

#### Body:

```json
{
    "description": "Updated parcelada via API",
    "notes": "Pagamento via boleto",
    "amount_cents": 20050,
    "date": "2019-10-10",
    "competency_date": "2019-10-01",
    "billing_date": "2019-10-18",
    "tax_attrs": {
        "fine": 2.22,
        "interest": 3.21,
        "discount": 2.11
    },
    "update_future": true
}
```

#### Response:

```json
{
    "id": 101,
    "description": "Updated parcelada via API",
    "date": "2019-10-10",
    "competency_date": "2019-10-01",
    "billing_date": "2019-10-18",
    "tax_attrs": {
        "fine": 2.22,
        "interest": 3.21,
        "discount": 2.11
    },
    "paid": false,
    "amount_cents": -20050,
    "total_installments": 1,
    "installment": 1,
    "recurring": true,
    "account_id": 3,
    "category_id": 21,
    "contact_id": null,
    "notes": "Pagamento via boleto",
    "attachments_count": 0,
    "credit_card_id": null,
    "credit_card_invoice_id": null,
    "paid_credit_card_id": null,
    "paid_credit_card_invoice_id": null,
    "oposite_transaction_id": null,
    "oposite_account_id": null,
    "created_at": "2015-09-04T00:09:34-03:00",
    "updated_at": "2015-09-04T00:34:54-03:00"
}
```

## Excluir

No caso de movimentações fixas ou parceladas, para excluir a movimentação e as próximas ocorrências envie o attributo `"update_future": true`; Caso queira excluir todas as ocorrências, inclusive as anteriores, envie o attributo `"update_all": true`. Observe que este último pode alterar o saldo da conta caso as movimentações anteriores já estejam pagas/recebidas.

#### Request:

```[DELETE] /transactions/101```


#### Body:

```json
{
    "update_future": true
}
```

#### Response:

```json
{
    "id": 101,
    "description": "Updated parcelada via API",
    "date": "2019-10-10",
    "competency_date": "2019-10-01",
    "billing_date": "2019-10-18",
    "tax_attrs": {
        "fine": 2.22,
        "interest": 3.21,
        "discount": 2.11
    },
    "paid": false,
    "amount_cents": -20050,
    "total_installments": 1,
    "installment": 1,
    "recurring": true,
    "account_id": 3,
    "category_id": 21,
    "contact_id": null,
    "notes": "Pagamento via boleto",
    "attachments_count": 0,
    "credit_card_id": null,
    "credit_card_invoice_id": null,
    "paid_credit_card_id": null,
    "paid_credit_card_invoice_id": null,
    "oposite_transaction_id": null,
    "oposite_account_id": null,
    "created_at": "2015-09-04T00:09:34-03:00",
    "updated_at": "2015-09-04T00:34:54-03:00"
}
```