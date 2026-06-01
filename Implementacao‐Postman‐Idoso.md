# Implementação de testes de API no Postman — Cadastro de idoso

**Endpoint:** `POST /api/idosos`  
**Base URL:** `http://localhost:8080`  
**Ambiente de Testes:** Localhost / Postman v10

Esta página documenta a configuração global da requisição e os scripts JavaScript utilizados na aba **Tests** do Postman para automatizar a validação das respostas do endpoint de cadastro de idosos.

O resultado dos testes podem ser encontratos em [Relatorio de teste do cadastro de idoso](Relatorio‐Teste‐Idoso)

---

## Configuração padrão da requisição

* **Método:** `POST`
* **URL:** `{{base_url}}/api/idosos`
* **Headers:**
  * `Content-Type: application/json`

---

## Casos de teste automatizados (Scripts Postman)

### Caso de Teste 01 — Cadastro realizado com sucesso (Classe Válida)
* **Request Body (JSON):**
```json
{
  "nome": "Roberto Silva",
  "idade": 72,
  "observacoesMedicas": "Nenhuma observação."
}
```
Scripts (Postman - Tests):
```javascript
pm.test("Status code deve ser 201 Created", function () {
    pm.response.to.have.status(201);
});

pm.test("Validar estrutura de sucesso do LabFarma", function () {
    var json = pm.response.json();
    pm.expect(json.status).to.eql("sucesso");
    pm.expect(json.mensagem).to.eql("Idoso cadastrado com sucesso");
    pm.expect(json.dados).to.have.property('idIdoso');
});
```
Caso de Teste 02 — Erro: Nome obrigatório (Mitigação F2)
Request Body (JSON):
```json
{
  "nome": "",
  "idade": 72
}
```
Scripts (Postman - Tests):
```javascript
pm.test("Status code deve ser 400 Bad Request", function () {
    pm.response.to.have.status(400);
});

pm.test("Validar mensagem de erro para nome obrigatório", function () {
    var json = pm.response.json();
    pm.expect(json.codigoErro).to.eql("NOME_OBRIGATORIO");
    pm.expect(json.mensagem).to.eql("O nome do idoso é obrigatório.");
});
```
Caso de Teste 03 — Erro: Idade inválida/Texto (Mitigação F3)
Request Body (JSON):
```json
{
  "nome": "Roberto Silva",
  "idade": "noventa"
}
```
Scripts (Postman - Tests):

```javascript
pm.test("Status code deve ser 400 Bad Request", function () {
    pm.response.to.have.status(400);
});

pm.test("Validar mensagem de erro para formato de idade", function () {
    var json = pm.response.json();
    pm.expect(json.codigoErro).to.eql("IDADE_INVALIDA");
});
```
Caso de Teste 04 — Erro: Idade Fora do Escopo Real
Request Body (JSON):

```json
{
  "nome": "Carlos Souza",
  "idade": 25
}
```
Scripts (Postman - Tests):

```javascript
pm.test("Status code deve ser 400 Bad Request", function () {
    pm.response.to.have.status(400);
});

pm.test("Validar bloqueio de idade fora do escopo", function () {
    var json = pm.response.json();
    pm.expect(json.codigoErro).to.eql("IDADE_FORA_DO_ESCOPO");
});
```