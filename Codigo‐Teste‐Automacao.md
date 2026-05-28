# Implementação dos Casos de Teste no Postman

Para a validação automatizada das classes de Partição de Equivalência do endpoint `POST /cadastro`, os scripts de teste foram desenvolvidos diretamente na aba **Tests** do Postman, utilizando a sintaxe nativa da ferramenta baseada em JavaScript e na biblioteca Chai.

---

## 🛠️ Configuração Global da Requisição
* **Método HTTP:** `POST`
* **URL do Servidor Local:** `http://localhost:8080/cadastro`
* **Headers:** * `Content-Type: application/json`

---

## 💻 Mapeamento de Payloads e Scripts por Cenário

### Caso de Teste 01 — Cadastro com Dados Válidos (Partição P3)
* **Descrição:** Valida o comportamento do sistema ao receber dados de um usuário maior de 18 anos com e-mail e senha bem-formados.
* **Corpo da Requisição (JSON Body):**
```json
{
  "email": "usuario@email.com",
  "senha": "12345678",
  "dataNascimento": "2000-05-10"
} 
```

* **Scripts de Validação (Aba Tests):**
```javascript
pm.test("Status code deve ser 201", function () {
    pm.response.to.have.status(201);
});

pm.test("Validar mensagem de sucesso", function () {
    var json = pm.response.json();
    pm.expect(json.mensagem).to.eql("Registrado com sucesso");
}); 
```