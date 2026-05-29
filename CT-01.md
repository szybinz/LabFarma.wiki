# Caso de Teste: CT-01

| ID do Caso de Teste | CT-01 |
| :--- | :--- |
| **Nome do Teste** | Validação de Idade Válida no Cadastro |
| **Referência FMEA / RF** | Requisito R1 (Cadastro de Idoso) |
| **Técnica Utilizada** | Partição de Equivalência |
| **Tipo de Teste** | Teste de Aceite |

### Pré-condições
* Usuário autenticado e com a tela de cadastro de idoso aberta.

### Passos de Execução
1. Preencher o campo "Nome" com um valor alfabético comum (ex: "Roberto Silva").
2. No campo "Idade", inserir um dos valores definidos nos dados de entrada.
3. Clicar em "Salvar".

### Dados de Entrada
* **Classe Válida (Representante):** `72` (Número inteiro positivo plausível)
* **Classe Inválida 1 (Idade Negativa):** `-5`
* **Classe Inválida 2 (Formato Texto):** `noventa`
* **Classe Inválida 3 (Campo Vazio):** ` `

### Resultado Esperado
* Para a Classe Válida, o sistema deve salvar o idoso com sucesso e exibir a confirmação.
* Para qualquer uma das Classes Inválidas, o backend deve impedir a gravação, retornando erro de validação.

---

## Detalhamento dos Casos de Teste para API (JSON Payloads)

Para validar as classes descritas acima no endpoint `POST /api/idosos`, são derivados os seguintes cenários de requisição:

### CT01.1 — Classe Válida (Sucesso)
* **Objetivo:** Inserir um valor inteiro positivo plausível (Representante: 72).
* **Request Body (JSON):**
```json
{
  "nome": "Roberto Silva",
  "idade": 72,
  "observacoesMedicas": "Nenhuma observação."
}
```
Resultado Esperado do Backend: HTTP Status 201 Created - Idoso cadastrado com sucesso.

CT01.2 — Classe Inválida 1 (Idade Negativa)
Objetivo: Enviar um valor abaixo do limite lógico real (Representante: -5).

Request Body (JSON):
```json
{
  "nome": "Roberto Silva",
  "idade": -5
}
```
Resultado Esperado do Backend: HTTP Status 400 Bad Request - Idade inválida ou fora do escopo.

CT01.3 — Classe Inválida 2 (Formato Texto)
Objetivo: Enviar um valor em formato de texto alfabético (Representante: "noventa").

Request Body (JSON):
```json
{
  "nome": "Roberto Silva",
  "idade": "noventa"
}
```
Resultado Esperado do Backend: HTTP Status 400 Bad Request - Idade deve ser um número válido.

CT01.4 — Classe Inválida 3 (Campo Vazio - Mitigando F2)
Objetivo: Deixar o campo de idade ausente na requisição.

Request Body (JSON):
```json
{
  "nome": "Roberto Silva"
}
```
Resultado Esperado do Backend: HTTP Status 400 Bad Request - A idade do idoso é obrigatória.