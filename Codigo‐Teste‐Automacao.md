# Implementação dos Casos de Teste no Postman

Para a validação automatizada das classes de Partição de Equivalência do endpoint `POST /cadastro`, os scripts de teste foram desenvolvidos diretamente na aba **Tests** do Postman, utilizando a sintaxe nativa da ferramenta baseada em JavaScript e na biblioteca Chai.

---

## 🛠️ Configuração Global da Requisição
* **Método:** `POST`
* **URL:** `http://localhost:8080/cadastro`
* **Headers:** `Content-Type: application/json`

---

## 💻 Scripts de Teste por Cenário

### Caso de Teste 01 — Cadastro com Dados Válidos (P3)
* **Body (Payload):**
```json
{
  "email": "usuario@email.com",
  "senha": "12345678",
  "dataNascimento": "2000-05-10"
}