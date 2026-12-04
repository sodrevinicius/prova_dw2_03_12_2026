# Respostas — Prova Prática Individual de DW2 — Versão A

Nome: Vinícius Sodré Vito
RA:

## R1 (Item 10)

Status da página  /  : 302

Status da API  /api/palestrantes  : 401

Explicação:
A página inicial redireciona para o login com usuário e senha, por isso responde com 302. A API não redireciona, ela recusa a requisição sem autenticação com status 401.

## R2 (Item 11)

Status observado: 405

Explicação:
O status 405 quer dizer que o método POST não é permitido nesse endereço. A rota `/api/palestrantes` aceita GET somente para listar os palestrantes, mas não aceita o POST.
