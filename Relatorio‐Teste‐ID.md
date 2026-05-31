Relatório de Execução de Testes — API 
Endpoint Testado: POST /api/medicamentos
Ferramenta de Execução: Postman v10
Ambiente: Local (localhost:8080)
Data da Execução: 28/05/2026

Este relatório consolida os resultados obtidos a partir da execução automatizada da suíte de testes de fronteira no campo dosagem para validar o Requisito Funcional RF2 (Cadastro de Medicamentos)
---

## Tabela Resumo dos Resultados

| ID | Caso de Teste / Cenário | Resultado Esperado | Resultado Obtido | Status |
| :--- | :--- | :--- | :--- | :--- |
| **CT03.1** | Associação Válida (Sucesso) | HTTP 201 - Medicamento associado com sucesso | Medicamento associado com sucesso| Aprovado |
| **CT03.2** | Partição Inválida (horario omitido) | HTTP 400 - bad request |  HTTP 400 - bad request | Aprovado |
| **CT03.3** | Partição Inválida ( id ausente ) | HTTP 400 - bad request  | HTTP 400 - bad request  | Aprovado |
| **CT03.4** | Partição Inválida ( id inexistente ) | HTTP 400 - bad request  | HTTP 201 - Medicamento associado com sucesso   | Reprovado |

---

## Evidências de Execução (Responses obtidos do Backend)

### Evidência CT03.1 — Associação Válida (Sucesso)
**Status Retornado:** 201 sucesso
**Response Body (JSON):**

### Evidência CT03.2 —  Horário de Administração Ausente (Bloqueio)
Status Retornado: 400 bad request

**Response Body (JSON):**

### Evidência CT03.3 — ID do Idoso Ausente (Bloqueio)
**Status Retornado:** 400 bad request
**Response Body (JSON):**

### Evidência CT03.4 — CT04.3 — ID do Idoso inexistente (Bloqueio)
**Status Retornado:** 400 bad request
**Response Body (JSON):**