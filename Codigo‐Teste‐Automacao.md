# Modelagem de Teste de API — Particionamento de Equivalência

**Endpoint:** `POST /api/idosos`  
**Requisito Funcional:** RF1 - Cadastro de Idoso  
**História de Usuário:** HU1  
**Mitigação FMEA:** ID F2 (Campos vazios) e ID F3 (Dados inválidos)

Esta página documenta a modelagem dos testes de caixa-preta para o endpoint de cadastro de idosos, utilizando a técnica de Particionamento de Equivalência para validar o campo de entrada `idade`.

## Partições de Equivalência — Campo: Idade

| Índice Partição | Classe de Equivalência / Descrição | Resultado Esperado | HTTP Status |
| :--- | :--- | :--- | :--- |
| **P1** | Idade inválida (Nula, vazia ou texto/caractere) | Erro: Idade inválida ou obrigatória | 400 Bad Request |
| **P2** | Idade abaixo do limite lógico (Usuário com menos de 50 anos) | Erro: Idade fora do escopo (Idade mínima: 50) | 400 Bad Request |
| **P3** | Idade válida (Usuário com idade maior ou igual a 50 anos) | Idoso registrado com sucesso | 201 Created |

---

## Casos de Teste Derivados

### CT01 — Partição P1: Idade inválida (Texto)
* **Objetivo:** Garantir que o sistema rejeite valores não numéricos no campo de idade (Mitigando risco F3).
* **Payload de Envio (JSON):**
```json
{
  "nome": "Antero da Silva",
  "idade": "noventa"
}
```
Resultado Esperado: Código HTTP 400 Bad Request com o identificador de erro IDADE_INVALIDA.

CT02 — Partição P2: Idade abaixo do limite (49 anos)
Responsável: Aluno 3

Objetivo: Aplicar a Análise de Valor de Borda imediatamente abaixo do limite de corte de 50 anos.

Payload de Envio (JSON):
```json
{
  "nome": "Carlos Alberto",
  "idade": 49
}
```
Resultado Esperado: Código HTTP 400 Bad Request com o identificador de erro IDADE_FORA_DO_ESCOPO.

CT03 — Partição P3: Idade no limite exato de corte (50 anos)
Responsável: Aluno 3

Objetivo: Aplicar a Análise de Valor de Borda no limite exato de aceitação do sistema.

Payload de Envio (JSON):
```json
{
  "nome": "Carlos Alberto",
  "idade": 50
}
```
Resultado Esperado: Código HTTP 201 Created com a mensagem "Idoso cadastrado com sucesso".