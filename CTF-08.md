# Caso de Teste: CTF-08

| ID do Caso de Teste | CTF-08 |
| :--- | :--- |
| **Nome do Teste** | Bloqueio de Campo Texto Estourando Tamanho Máximo do Banco |
| **Referência FMEA / RF** | Requisito R1 / Falha F17 (Sistema trava ao salvar) |
| **Técnica Utilizada** | Análise de Valor de Borda |
| **Tipo de Teste** | Controle de Falha |

### Pré-condições
* Campo "Nome" do idoso definido com limite máximo de 100 caracteres no banco de dados.
* Usuário na tela de cadastro de idoso.

### Passos de Execução
1. No campo "Nome", inserir sequencialmente os valores de borda definidos.
2. Clicar em "Salvar" para cada tentativa.

### Dados de Entrada
* **Borda Válida (no limite exato):** String de exatamente `100` caracteres
* **Borda Inválida (imediatamente acima):** String de `101` caracteres
* **Borda Inválida (estouro extremo):** String de `500` caracteres

### Resultado Esperado
* `100 caracteres`: sistema aceita e salva normalmente.
* `101` e `500 caracteres`: middleware de validação intercepta antes de chegar ao banco, retornando `400 Bad Request` com mensagem de limite excedido, sem travar ou derrubar a aplicação.