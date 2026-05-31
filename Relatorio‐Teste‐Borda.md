# Relatório de Execução de Testes — API Valor de Borda (Idade Mínima)

**Endpoint Testado:** `POST /api/idosos`  
**Ferramenta de Execução:** Postman v10  
**Ambiente:** Local (localhost:8080)  
**Data da Execução:** 28/05/2026  

Este relatório consolida os resultados obtidos a partir da execução automatizada da suíte de testes de fronteira no campo `idade` para validar o Requisito Funcional RF1 (Cadastro de Idoso).

---

## Tabela Resumo dos Resultados

| ID | Caso de Teste / Cenário | Resultado Esperado | Resultado Obtido | Status |
| :--- | :--- | :--- | :--- | :--- |
| **CT06.1** | Idade na Borda Inválida (49 anos) | HTTP 400 - Erro de Idade Fora do Escopo | HTTP 400 - Erro de Idade Fora do Escopo | Aprovado |
| **CT06.2** | Idade na Borda Válida Exata (50 anos) | HTTP 201 - Sucesso no cadastro | HTTP 201 - Sucesso no cadastro | Aprovado |
| **CT06.3** | Idade na Borda Válida Superior (51 anos) | HTTP 201 - Sucesso no cadastro | HTTP 201 - Sucesso no cadastro | Aprovado |

---

## Evidências de Execução (Responses obtidos do Backend)

### Evidência CT06.1 — Idade 49 Anos (Bloqueio)
* **Status Retornado:** `400 Bad Request`
* **Response Body (JSON):**
<img width="958" height="737" alt="Screenshot 2026-05-31 185621" src="https://github.com/user-attachments/assets/c5e74953-71cd-4dcc-8a1e-0eeb8414e514" />

### Evidência CT06.2 — Idade 50 Anos (Sucesso Exato)
Status Retornado: 201 Created

* **Response Body (JSON):**
<img width="963" height="757" alt="Screenshot 2026-05-31 185633" src="https://github.com/user-attachments/assets/6dbf9898-1420-4892-9b7f-5a055b0d0a12" />

### Evidência CT06.3 — Idade 10 Anos (Sucesso esperado)
Status Retornado: 201 Created

* **Response Body (JSON):**
<img width="953" height="728" alt="Screenshot 2026-05-31 185652" src="https://github.com/user-attachments/assets/ac9dd973-22fa-478c-a569-be0737739907" />


### Resumo Estatístico
Total de Testes | Aprovados | Reprovados | Taxa de Sucesso
-- | -- | -- | --
3 | 3 | 0 | 100%