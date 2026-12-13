# docker-sistema

## O que o sistema faz
Sistema simples com uma API em Python, um banco de dados PostgreSQL e uma página web, tudo rodando em containers Docker orquestrados com Docker Compose.

## Serviços
- **db**: banco de dados PostgreSQL 16. Guarda os dados da aplicação em um volume (`dados_db`), então eles não se perdem quando os containers param.
- **api**: backend em Python (`api/app.py`). Conecta no banco `db` e responde às requisições do frontend.
- **frontend**: página `index.html` servida por Nginx (configuração em `default.conf`). É a porta de entrada para o usuário.

## Como rodar
```bash
docker compose up -d --build
```
Depois acesse: https://glorious-waffle-7j5pg7jrqwxhpq5r-8080.app.github.dev/

## Como desligar
```bash
docker compose down
```