# 🔌 API de Autores e Postagens

![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Flask](https://img.shields.io/badge/Flask-22272E?style=for-the-badge&logo=flask&logoColor=white)
![SQLite](https://img.shields.io/badge/SQLite-003B57?style=for-the-badge&logo=sqlite&logoColor=white)
![JWT](https://img.shields.io/badge/JWT-527866?style=for-the-badge)

## 📋 Sobre o projeto

A **API de Autores e Postagens** é um projeto de estudo que reúne autenticação, persistência e operações REST em Flask.

### Como funciona na prática

1. Faça o login para obter um token JWT e use-o nas requisições protegidas.
2. Consulte as postagens ou gerencie autores. A API oferece listagem, consulta por ID, criação, atualização e exclusão de autores.

### Como o projeto é construído

O SQLite mantém os registros. O endpoint `/health` verifica a disponibilidade da API e o acesso ao banco.

## 🗂️ Estrutura do projeto

```text
Primeira_API/
├── app.py                       # API Flask com autenticação JWT e rotas de autores e postagens
├── estrutura_banco_de_dados.py  # Modelos de autores e postagens e inicialização do banco
├── banco_de_dados.db            # Banco de dados SQLite
├── requirements.txt             # Dependências da API
├── Procfile                     # Comando de inicialização com Gunicorn
├── .gitignore                   # Arquivos ignorados pelo Git
└── README.md                    # Documentação do projeto
```

## ⚙️ Instalação

1. Clone o repositório ou baixe os arquivos.
2. Crie um ambiente virtual:
	```pwsh
	python -m venv venv
	.\venv\Scripts\Activate
	```
    

## 🚀 Como executar

1. Execute a aplicação:
	```pwsh
	python app.py
	```
2. Acesse as rotas usando ferramentas como Postman ou curl.

## 🔌 Rotas Principais

- `GET /health` — Verifica o status da API e do banco de dados
- `POST /login` — Realiza login e retorna um token JWT
- `GET /postagens` — Lista todas as postagens (requer token)
- `GET /autores` — Lista todos os autores (requer token)
- `GET /autores/<id_autor>` — Busca autor por ID (requer token)
- `POST /autores` — Cria novo autor (requer token)
- `PUT /autores/<id_autor>` — Altera dados de um autor (requer token)
- `DELETE /autores/<id_autor>` — Exclui autor (requer token)

## 🔐 Autenticação

Utilize o endpoint `/login` para obter um token JWT. Inclua o token no header das requisições protegidas:
```
x-access-token: <seu_token>
```
ou
```
Authorization: Bearer <seu_token>
```

## Usuário padrão

O projeto inclui uma conta de demonstração. Consulte a inicialização da aplicação para configurar suas credenciais em um ambiente local.

## Banco de Dados

O banco utilizado é SQLite (`banco_de_dados.db`).

## 🌐 Deploy

O projeto está pronto para deploy em plataformas como Render. Veja o arquivo `Procfile` para detalhes.

## 📄 Licença

Este projeto é apenas para fins de estudo.

## 👨‍💻 Desenvolvedor

**Cleverson dos Passos**

[![GitHub](https://img.shields.io/badge/GitHub-Cleverson10C-24292F?style=for-the-badge&logo=github&logoColor=white)](https://github.com/Cleverson10C)
[![Portfólio](https://img.shields.io/badge/Portf%C3%B3lio-www.cleversondev.com.br-0F766E?style=for-the-badge)](https://www.cleversondev.com.br/)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Cleverson%20dos%20Passos-0A66C2?style=for-the-badge)](https://www.linkedin.com/in/cleverson-dos-passos/)
