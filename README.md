
# Primeira_API

API de Autores e Postagens

## Descrição
Esta API permite gerenciar autores e postagens, incluindo autenticação JWT, cadastro, edição e exclusão de autores, além de listagem de postagens.

## Instalação
1. Clone o repositório ou baixe os arquivos.
2. Crie um ambiente virtual:
	```pwsh
	python -m venv venv
	.\venv\Scripts\Activate
	```
    
## Uso
1. Execute a aplicação:
	```pwsh
	python app.py
	```
2. Acesse as rotas usando ferramentas como Postman ou curl.

## Rotas Principais
- `GET /health` — Verifica o status da API e do banco de dados
- `POST /login` — Realiza login e retorna um token JWT
- `GET /postagens` — Lista todas as postagens (requer token)
- `GET /autores` — Lista todos os autores (requer token)
- `GET /autores/<id_autor>` — Busca autor por ID (requer token)
- `POST /autores` — Cria novo autor (requer token)
- `PUT /autores/<id_autor>` — Altera dados de um autor (requer token)
- `DELETE /autores/<id_autor>` — Exclui autor (requer token)

## Autenticação
Utilize o endpoint `/login` para obter um token JWT. Inclua o token no header das requisições protegidas:
```
x-access-token: <seu_token>
```
ou
```
Authorization: Bearer <seu_token>
```

## Usuário Padrão
- Nome: Cleverson Passos
- Email: cleversonpassos35@gmail.com
- Senha: 123456

## Banco de Dados
O banco utilizado é SQLite (`banco_de_dados.db`).

## Deploy
O projeto está pronto para deploy em plataformas como Render. Veja o arquivo `Procfile` para detalhes.

## Licença
Este projeto é apenas para fins de estudo.
