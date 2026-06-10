# Implementação de testes de API no Postman — Valor de borda (Idade mínima: 50 anos)

**Endpoint:** `POST /api/idosos`  
**Base URL:** `http://localhost:8080`  
**Ambiente de Testes:** Localhost / Postman v10

Esta página documenta os scripts JavaScript inseridos na aba **Tests** do Postman para validar as fronteiras lógicas da regra de negócio de idade mínima (50 anos), mitigando riscos lógicos do sistema.

---

## Scripts de Teste por Cenário (Postman - Tests)

### Caso de Teste 06.1 — Borda Inválida (Idade: 0 anos)
* **Request Body (JSON):**
```json
{
  "nome": "Cláudio Ferreira",
  "idade": 0
}
```
Scripts de Validação:

```JavaScript
pm.test("Status code deve ser 400 Bad Request para idade menor que 50", function () {
    pm.response.to.have.status(400);
});

pm.test("Validar bloqueio de regra de negócio por idade insuficiente", function () {
    var json = pm.response.json();
    pm.expect(json.codigoErro).to.eql("IDADE_FORA_DO_ESCOPO");
    pm.expect(json.mensagem).to.eql("Sistema exclusivo para gerenciamento de idosos (Idade mínima: 50 anos).");
});
```
Caso de Teste 06.2 — Borda Válida Exata (Idade: 50 anos)
Request Body (JSON):

```JSON
{
  "nome": "Cláudio Ferreira",
  "idade": 50
}
```
Scripts de Validação:

```JavaScript
pm.test("Status code deve ser 201 Created para o limite exato de corte", function () {
    pm.response.to.have.status(201);
});

pm.test("Validar mensagem de sucesso no limite inferior", function () {
    var json = pm.response.json();
    pm.expect(json.status).to.eql("sucesso");
    pm.expect(json.mensagem).to.eql("Idoso cadastrado com sucesso");
});
```
Caso de Teste 06.3 — Borda válida superior (Idade: 51 anos)
Request Body (JSON):

```JSON
{
  "nome": "Cláudio Ferreira",
  "idade": 51
}
```
Scripts de validação:

```JavaScript
pm.test("Status code deve ser 201 Created para idade acima do limite", function () {
    pm.response.to.have.status(201);
});

pm.test("Validar configuração de dados normais", function () {
    var json = pm.response.json();
    pm.expect(json.dados.idade).to.eql(51);
});
```
Caso de Teste 06.4 — Borda Invalida superior (Idade: 121 anos)
Request Body (JSON):

```JSON
{
  "nome": "Cláudio Ferreira",
  "idade": 121
}
```
Scripts de validação:

```JavaScript
pm.test("Status code deve ser 201 Created para idade acima do limite", function () {
    pm.response.to.have.status(201);
});

pm.test("Validar configuração de dados normais", function () {
    var json = pm.response.json();
    pm.expect(json.dados.idade).to.eql(51);
});
```