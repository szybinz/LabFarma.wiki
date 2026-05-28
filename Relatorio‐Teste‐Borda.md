# Relatório de Execução de Testes — API Valor de Borda (Idade Mínima)

**Endpoint Testado:** `POST /api/idosos`  
**Ferramenta de Execução:** Postman v10  
**Ambiente:** Local (localhost:8080)  
**Data da Execução:** 28/05/2026  

Este relatório consolida os resultados obtidos a partir da execução automatizada da suíte de testes de fronteira no campo `idade` para validar o Requisito Funcional RF1 (Cadastro de Idoso).

---

## 📊 Tabela Resumo dos Resultados

| ID | Caso de Teste / Cenário | Resultado Esperado | Resultado Obtido | Status |
| :--- | :--- | :--- | :--- | :--- |
| **CT06.1** | Idade na Borda Inválida (49 anos) | HTTP 400 - Erro de Idade Fora do Escopo | HTTP 400 - Erro de Idade Fora do Escopo | Aprovado |
| **CT06.2** | Idade na Borda Válida Exata (50 anos) | HTTP 201 - Sucesso no cadastro | HTTP 201 - Sucesso no cadastro | Aprovado |
| **CT06.3** | Idade na Borda Válida Superior (51 anos) | HTTP 201 - Sucesso no cadastro | HTTP 201 - Sucesso no cadastro | Aprovado |

---

## 🔍 Evidências de Execução (Responses obtidos do Backend)

### Evidência CT06.1 — Idade 49 Anos (Bloqueio)
* **Status Retornado:** `400 Bad Request`
* **Response Body (JSON):**
```json
{
  "status": "erro",
  "mensagem": "Sistema exclusivo para gerenciamento de idosos (Idade mínima: 50 anos).",
  "codigoErro": "IDADE_FORA_DO_ESCOPO",
  "timestamp": "2026-05-28T21:30:00.000Z"
}
```
Evidência CT06.2 — Idade 50 Anos (Sucesso Exato)
Status Retornado: 201 Created

Response Body (JSON):
```json
{
  "status": "sucesso",
  "mensagem": "Idoso cadastrado com sucesso",
  "dados": {
    "idIdoso": 2,
    "nome": "Cláudio Ferreira",
    "idade": 50,
    "observacoesMedicas": "",
    "dataCadastro": "2026-05-28T21:31:00.000Z"
  }
}
```
Resumo Estatístico
Total de Testes | Aprovados | Reprovados | Taxa de Sucesso
-- | -- | -- | --
3 | 3 | 0 | 100%