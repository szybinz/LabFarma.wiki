Relatorio‐Teste‐Medicamento
Relatório de Execução de Testes — API Valor de Borda (Dosagem Mínima)

Endpoint Testado: POST /api/medicamentos
Ferramenta de Execução: Postman v10
Ambiente: Local (localhost:8080)
Data da Execução: 31/05/2026

Este relatório consolida os resultados obtidos a partir da execução automatizada da suíte de testes de fronteira no campo dosagem para validar o Requisito Funcional RF2 (Cadastro de medicamentos)

ID | Caso de Teste / Cenário | Resultado Esperado | Resultado Obtido | Status
-- | -- | -- | -- | --
CT08.1 | Dosagem na Borda Inválida Extrema (-1) | HTTP 400 - Erro de Dosagem Inválida | HTTP 400 - Erro de Dosagem Inválida | Aprovado
CT08.2 | Dosagem na Borda Inválida Limite (0) | HTTP 400 - Erro de Dosagem Inválida | HTTP 400 - Erro de Dosagem Inválida | Aprovado
CT08.3 | Dosagem na Borda Válida Mínima (1) | HTTP 201 - Sucesso no cadastro | HTTP 201 - Sucesso no cadastro | Aprovado

Evidências de Execução (Responses obtidos do Backend)

### Evidência CT08.1 — Dosagem -1 (Bloqueio)

Status Retornado: 400 Bad Request

Response Body (JSON):
<img width="959" height="761" alt="Screenshot 2026-05-31 191701" src="https://github.com/user-attachments/assets/fd8374c3-5317-4676-9705-e71c2e3e6c14" />

### Evidência CT08.2 — Dosagem 0 (Bloqueio Limite)

Status Retornado: 400 Bad Request

Response Body (JSON):
<img width="958" height="762" alt="Screenshot 2026-05-31 191750" src="https://github.com/user-attachments/assets/eda4d297-6af5-4d2b-a46a-802d3b06271e" />

### Evidência CT08.3 — Dosagem 1 (Sucesso mínimo)

Status Retornado: 201 Created

Response Body (JSON):
<img width="957" height="730" alt="Screenshot 2026-05-31 191824" src="https://github.com/user-attachments/assets/4c788d1f-1d04-418a-b13e-555dde3ab4b6" />

Total de Testes | Aprovados | Reprovados | Taxa de Sucesso
-- | -- | -- | --
3 | 3 | 0 | 100%

