# Fazendo uma requisição

A autenticação de todas request é via Http Basic com o Username e Password descritos abaixo:
- Username: Email da conta do Controlle
- Password: Token de acesso. Você consegue ele acessando sua conta do Controlle, na url https://app.controlle.com/configuracoes/api-keys.

Todas as requisições são criptografadas, o Controlle não aceita requisições feitas com HTTP simples, apenas HTTPS. A URL base da API é https://api.controlle.com/rest/v2

Todas as requisições à API do Controlle devem ser acompanhadas do header User-Agent, use este header para informar qual a sua aplicação e qual o seu email para contato. Veja alguns exemplos de como você pode se identificar usando o header User-Agent:

```
User-Agent: Meu Site (falecom@admin.com.br)
User-Agent: Controle de Estoque (controledeestoque.com.br)
```

Se você não informar este header, você receberá ```400 Bad Request``` como resposta.