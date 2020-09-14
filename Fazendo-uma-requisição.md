A autenticação de todas as requests é via Basic Auth _(No Authorization)_ com o Username e Password descritos abaixo:
- Username: Email da conta no Controlle
- Password: Token de acesso. Você consegue ele acessando sua conta do Controlle, na url https://app.controlle.com/configuracoes/api-keys.

Todas as requisições são criptografadas, o Controlle não aceita requisições feitas com HTTP simples, apenas HTTPS. A URL base da API é https://api.controlle.com/rest/v3

Todas as requisições à API do Controlle devem ser acompanhadas do header User-Agent, use este header para informar qual é a sua aplicação e qual o seu email para contato. Veja um exemplos de como você pode se identificar usando o header User-Agent:

```
User-Agent: Controle de Estoque (meuemail@meudominio.com.br)
```

Se você não informar este header, você receberá ```400 Bad Request``` como resposta.

Veja um exemplo de requisição utilizando o Postman:
