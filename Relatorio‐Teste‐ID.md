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
<img width="957" height="725" alt="Screenshot 2026-05-31 194455" src="https://github.com/user-attachments/assets/1c6336be-8d2b-43a4-bb0a-a44b7ccaf29e" />

### Evidência CT03.2 —  Horário de Administração Ausente (Bloqueio)
Status Retornado: 400 bad request
<img width="964" height="732" alt="Screenshot 2026-05-31 194550" src="https://github.com/user-attachments/assets/c43ed181-0904-4a74-abf7-13c999421085" />

**Response Body (JSON):**

### Evidência CT03.3 — ID do Idoso Ausente (Bloqueio)
**Status Retornado:** 400 bad request
**Response Body (JSON):**
<img width="956" height="730" alt="Screenshot 2026-05-31 194533" src="https://github.com/user-attachments/assets/bd54ec8c-089a-45a6-8885-b3696e73f6b0" />

### Evidência CT03.4 — CT04.3 — ID do Idoso inexistente (Bloqueio)
**Status Retornado:** 400 bad request
**Response Body (JSON):**
<img width="951" height="733" alt="Screenshot 2026-05-31 194433" src="https://github.com/user-attachments/assets/d1da6b28-3ed0-4558-b010-915582cf4260" />

Resumo Estatístico
Total de Testes | Aprovados | Reprovados | Taxa de Sucesso
-- | -- | -- | --
4 | 3 | 1 | 75%