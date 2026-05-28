# Documentação da API — Cadastro de Usuário

## 📍 Endpoint
* **Mapeamento:** `POST /cadastro`
* **Content-Type:** `application/json`

## 📥 Requisição (Payload Corpo)
```json
{
  "email": "string",
  "senha": "string",
  "dataNascimento": "YYYY-MM-DD"
}