# Relatório de Execução de Testes — API Cadastro de Idoso

**Endpoint Testado:** `POST /api/idosos`  
**Ferramenta de Execução:** Postman v10  
**Ambiente:** Local (localhost:8080)  
**Data da Execução:** 28/05/2026  

Este relatório consolida os resultados obtidos a partir da execução automatizada da suíte de testes estruturada para validar o Requisito Funcional RF1 (Cadastro de Idoso).

---

## 📊 Tabela Resumo dos Resultados

| ID | Caso de Teste / Cenário | Resultado Esperado | Resultado Obtido | Status |
| :--- | :--- | :--- | :--- | :--- |
| **CT01.1** | Cadastro com dados válidos | HTTP 201 - Sucesso no cadastro | HTTP 201 - Sucesso no cadastro |  Aprovado |
| **CT01.2** | Nome enviado vazio (Mitigação F2) | HTTP 400 - Erro de Nome Obrigatório | HTTP 400 - Erro de Nome Obrigatório |  Aprovado |
| **CT01.3** | Idade em formato de texto (Mitigação F3) | HTTP 400 - Erro de Idade Inválida | HTTP 400 - Erro de Idade Inválida |  Aprovado |
| **CT01.4** | Idade abaixo de 50 anos | HTTP 400 - Erro de Idade Fora do Escopo | HTTP 400 - Erro de Idade Fora do Escopo |  Aprovado |

---

## 🔍 Evidências de Execução (Responses obtidos do Backend)

### Evidência CT01.1 — Cadastro Realizado com Sucesso
* **Status Retornado:** `201 Created`
* **Response Body (JSON):**
```json
{
  "status": "sucesso",
  "mensagem": "Idoso cadastrado com sucesso",
  "dados": {
    "idIdoso": 1,
    "nome": "Roberto Silva",
    "idade": 72,
    "observacoesMedicas": "Nenhuma observação.",
    "dataCadastro": "2026-05-28T21:00:00.000Z"
  }
}
```
Evidência CT01.2 — Validação de Nome Obrigatório
Status Retornado: 400 Bad Request

Response Body (JSON):
```json
{
  "status": "erro",
  "mensagem": "O nome do idoso é obrigatório.",
  "codigoErro": "NOME_OBRIGATORIO",
  "timestamp": "2026-05-28T21:05:00.000Z"
}
```
Resumo Estatístico
Total de Testes | Aprovados | Reprovados | Taxa de Sucesso
-- | -- | -- | --
4 | 4 | 0 | 100%

