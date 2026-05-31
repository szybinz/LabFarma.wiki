# Caso de Teste: CTF-03

| ID do Caso de Teste | CTF-03 |
| :--- | :--- |
| **Nome do Teste** | Bloqueio de ID de Idoso Inexistente no Remédio |
| **Referência FMEA / RF** | Requisito R2 / Falha F4 (Medicamento não associado ao idoso) |
| **Técnica Utilizada** | Partição de Equivalência |
| **Tipo de Teste** | Controle de Falha |

### Pré-condições
* Acesso direto à API de cadastro de medicamentos (ex: via Postman ou script).

### Passos de Execução
1. Montar o payload de cadastro de medicamento.
2. No campo `idoso_id`, inserir os valores das classes de teste.
3. Enviar a requisição POST para o endpoint correspondente.

### Dados de Entrada
* **Classe Válida:** `idoso_id: 5` (ID existente no banco)
* **Classe Inválida 1 (FK inexistente):** `idoso_id: 99999`
* **Classe Inválida 2 (Nulo):** `idoso_id: null`

### Resultado Esperado
* Classe Válida: retorna `201 Created`.
* Classes Inválidas: banco dispara erro de violação de Chave Estrangeira, API retorna `400` ou `422` com mensagem de erro descritiva.