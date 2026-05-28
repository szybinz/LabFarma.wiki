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

--- 
Aba Tests:

pm.test("Status code deve ser 400", function () {
    pm.response.to.have.status(400);
});

pm.test("Mensagem de erro de idade", function () {
    var json = pm.response.json();
    pm.expect(json.mensagem).to.eql("Idade insuficiente");
});

Caso de Teste 02 — Erro de Email Inválido
Body (Payload):

JSON
{
  "email": "usuarioemail.com",
  "senha": "12345678",
  "dataNascimento": "2000-05-10"
}
Aba Tests:

JavaScript
pm.test("Status code deve ser 400", function () {
    pm.response.to.have.status(400);
});

pm.test("Mensagem de erro de email", function () {
    var json = pm.response.json();
    pm.expect(json.mensagem).to.eql("Email inválido");
});
Caso de Teste 03 — Erro de Senha Inválida
Body (Payload):

JSON
{
  "email": "usuario@email.com",
  "senha": "11111111",
  "dataNascimento": "2000-05-10"
}
Aba Tests:

JavaScript
pm.test("Status code deve ser 400", function () {
    pm.response.to.have.status(400);
});

pm.test("Mensagem de erro de senha", function () {
    var json = pm.response.json();
    pm.expect(json.mensagem).to.eql("Senha inválida");
});
Caso de Teste 04 — Erro de Data de Nascimento Inválida (P1)
Body (Payload):

JSON
{
  "email": "usuario@email.com",
  "senha": "12345678",
  "dataNascimento": "2026-15-40"
}
Aba Tests:

JavaScript
pm.test("Status code deve ser 400", function () {
    pm.response.to.have.status(400);
});

pm.test("Mensagem de erro de data", function () {
    var json = pm.response.json();
    pm.expect(json.mensagem).to.eql("Data de nascimento inválida");
});
Caso de Teste 05 — Erro de Idade Insuficiente (P2)
Body (Payload):

JSON
{
  "email": "usuario@email.com",
  "senha": "12345678",
  "dataNascimento": "2012-05-10"
}
Aba Tests:

JavaScript
pm.test("Status code deve ser 400", function () {
    pm.response.to.have.status(400);
});

pm.test("Mensagem de erro de idade", function () {
    var json = pm.response.json();
    pm.expect(json.mensagem).to.eql("Idade insuficiente");
});