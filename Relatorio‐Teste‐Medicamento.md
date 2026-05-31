Relatorio‐Teste‐Medicamento
Relatório de Execução de Testes — API Valor de Borda (Dosagem Mínima)

Endpoint Testado: POST /api/medicamentos
Ferramenta de Execução: Postman v10
Ambiente: Local (localhost:8080)
Data da Execução: 31/05/2026

Este relatório consolida os resultados obtidos a partir da execução automatizada da suíte de testes de fronteira no campo dosagem para validar o Requisito Funcional RF2 (Cadastro de Medicamentos)

ID | Caso de Teste / Cenário | Resultado Esperado | Resultado Obtido | Status
-- | -- | -- | -- | --
CT08.1 | Dosagem na Borda Inválida Extrema (-1) | HTTP 400 - Erro de Dosagem Inválida | HTTP 400 - Erro de Dosagem Inválida | Aprovado
CT08.2 | Dosagem na Borda Inválida Limite (0) | HTTP 400 - Erro de Dosagem Inválida | HTTP 400 - Erro de Dosagem Inválida | Aprovado
CT08.3 | Dosagem na Borda Válida Mínima (1) | HTTP 201 - Sucesso no cadastro | HTTP 201 - Sucesso no cadastro | Aprovado

Evidências de Execução (Responses obtidos do Backend)

Evidência CT08.1 — Dosagem -1 (Bloqueio)

Status Retornado: 400 Bad Request

Response Body (JSON):
