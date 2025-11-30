# Testes de API com Postman

## Descrição
Coleção de testes automatizados para API JSONPlaceholder desenvolvida para a disciplina S206.

## Como Executar

### Via Postman GUI:
1. Importe a coleção: `collections/Lista02.postman_collection.json`
2. Importe o environment: `environments/Lista02.postman_environment.json`
3. Execute via Postman Runner

### Via CLI (Newman):
```bash
npm install -g newman
newman run collections/Lista02.postman_collection.json -e environments/Lista02.postman_environment.json

