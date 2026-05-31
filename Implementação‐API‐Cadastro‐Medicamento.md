# Implementação de testes de API no Postman — Cadastro de medicamento

Endpoint: ```POST /api/medicamentos```

Base URL: ```http://localhost:8080```

Ambiente de Testes: Localhost / Postman v10

Esta página documenta a configuração global da requisição e os scripts JavaScript utilizados na aba Tests do Postman para automatizar a validação das respostas do endpoint de cadastro de medicamentos. 

Configuração Padrão da Requisição

Método: ```POST ``` 

URL: ```localhost:8080/api/medicamentos```

Headers:Content-Type: ```application/json```

Casos de Teste Automatizados (Scripts Postman)

### Caso de Teste 01 — Associação Realizada com Sucesso (Classe Válida)
Request Body (JSON):
```JSON
{
  "idosoId": 1,
  "nomeMedicamento": "Metformina 850mg",
  "dosagem": 850,
  "horario": "12:00"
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
    pm.expect(json.mensagem).to.eql("Medicamento associado com sucesso");
    pm.expect(json.dados).to.have.property('idMedicamento');
});
```

### Caso de Teste 02 — Erro: Campos Obrigatórios / Horário Ausente (Mitigação F6)
Request Body (JSON):
```JSON{
  "idosoId": 1,
  "nomeMedicamento": "Paracetamol 500mg",
  "dosagem": 500
}
```
Scripts (Postman - Tests):
```JavaScript
pm.test("Status code deve ser 400 Bad Request", function () {
    pm.response.to.have.status(400);
});

pm.test("Validar mensagem de erro para campos obrigatorios", function () {
    var json = pm.response.json();
    pm.expect(json.codigoErro).to.eql("CAMPOS_OBRIGATORIOS");
    pm.expect(json.mensagem).to.eql("Todos os campos (idosoId, nomeMedicamento, horario) são obrigatórios.");
});
```
### Caso de Teste 03 — Erro: Dosagem igual a Zero (Mitigação F21)
Request Body (JSON):
```JSON
{
  "idosoId": 1,
  "nomeMedicamento": "Atenolol 25mg",
  "dosagem": 0,
  "horario": "07:00"
}
```

Scripts (Postman - Tests):
```JavaScript

pm.test("Status code deve ser 400 Bad Request", function () {
    pm.response.to.have.status(400);
});

pm.test("Validar mensagem de erro para limite de dosagem", function () {
    var json = pm.response.json();
    pm.expect(json.codigoErro).to.eql("DOSAGEM_INVALIDA");
    pm.expect(json.mensagem).to.eql("A dosagem deve ser maior que zero.");
});
```
### Caso de Teste 04 — Erro: Dosagem negativa (Mitigação F21)
Request Body (JSON):

```JSON{
  "idosoId": 1,
  "nomeMedicamento": "Atenolol 25mg",
  "dosagem": -25,
  "horario": "07:00"
}
```

Scripts (Postman - Tests):
```JavaScript
pm.test("Status code deve ser 400 Bad Request", function () {
    pm.response.to.have.status(400);
});

pm.test("Validar bloqueio de dosagem negativa no escopo", function () {
    var json = pm.response.json();
    pm.expect(json.codigoErro).to.eql("DOSAGEM_INVALIDA");
});
```
### Caso de Teste 05 — Erro: Vínculo com idoso inexistente (ID: 80 - Mitigando F9)

Request Body (JSON):

```JSON
{
  "idosoId": 80,
  "nomeMedicamento": "G飛ntamicina 40mg",
  "dosagem": 40,
  "horario": "14:00"
}
```
Scripts (Postman - Tests):

```JavaScript
pm.test("Status code deve ser 400 Bad Request para ID inexistente", function () {
    pm.response.to.have.status(400);
});

pm.test("Validar mensagem de erro de integridade relacional", function () {
    var json = pm.response.json();
    pm.expect(json.status).to.eql("erro");
    pm.expect(json.codigoErro).to.eql("IDOSO_INEXISTENTE");
    pm.expect(json.mensagem).to.eql("Nenhum idoso encontrado com o ID 80. Vínculo impossível.");
});
```