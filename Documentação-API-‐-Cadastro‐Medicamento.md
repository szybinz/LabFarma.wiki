Documentação da API — Cadastro de Medicamento

Endpoint: ```POST /api/medicamentos```

Descrição: Rota responsável por realizar a associação, validação e cronograma de novos medicamentos ao prontuário do idoso no sistema LabFarma.
Autenticação: Não aplicável nesta versão inicial (Pública).

Requisição (Request)
Headers

Key | Value | Descrição
-- | -- | --
```Content-Type``` | ```application/json``` | ```Obrigatório para o envio de dados em JSON```

Corpo da Requisição (Body - JSON)
```json
{
  "idosoId": "integer (obrigatório)",
  "nomeMedicamento": "string (obrigatório)",
  "dosagem": "integer (obrigatório)",
  "horario": "string (obrigatório)"
}
```
