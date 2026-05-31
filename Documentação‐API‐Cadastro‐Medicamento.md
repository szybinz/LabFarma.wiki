Documentação da API — Cadastro de medicamento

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
Respostas cadastradas (Responses)
201 — Created (Sucesso no vínculo)
Retornado quando todos os dados atendem aos critérios de aceitação do sistema (RF2)
```json
{
  "status": "sucesso",
  "mensagem": "Medicamento associado com sucesso",
  "dados": {
    "idMedicamento": 1,
    "idosoId": 1,
    "nomeMedicamento": "Metformina 850mg",
    "dosagem": 850,
    "horario": "12:00",
    "dataCadastro": "2026-05-31T22:25:00.000Z"
  }
}
```
400 — Bad Request (Campos Obrigatórios - Mitigação F6)
Retornado quando propriedades obrigatórias como idosoId, nomeMedicamento ou horario não são fornecidas.
```json
{
  "status": "erro",
  "mensagem": "Todos os campos (idosoId, nomeMedicamento, horario) são obrigatórios.",
  "codigoErro": "CAMPOS_OBRIGATORIOS",
  "timestamp": "2026-05-31T22:26:00.000Z"
}
```
400 — Bad Request (Dosagem Inválida - Mitigação F21)
Retornado se o valor numérico da dosagem for igual ou inferior a zero (fronteira de validação do limite mínimo de insumo)

```json
{
  "status": "erro",
  "mensagem": "A dosagem deve ser maior que zero.",
  "codigoErro": "DOSAGEM_INVALIDA",
  "timestamp": "2026-05-31T22:27:00.000Z"
}
```
