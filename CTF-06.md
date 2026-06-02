# Caso de Teste: CTF-06 (Pedro Henrique Nascimento da Silva)

| ID do Caso de Teste | CTF-06 |
| :--- | :--- |
| **Nome do Teste** | Rejeição de Dosagem Negativa ou Zero |
| **Referência FMEA / RF** | Requisito R2 / Falha F21 (Dosagem negativa aceita) |
| **Técnica Utilizada** | Análise de Valor de Borda |
| **Tipo de Teste** | Controle de Falha |

---

### Pré-condições
* Idoso ativo previamente selecionado para a vinculação da receita médica.
* Usuário logado na tela de inclusão de novos medicamentos.

### Passos de Execução
1. Iniciar o fluxo de adicionar medicamento ao prontuário do idoso.
2. Preencher o nome do medicamento de forma válida (ex: "Metformina 850mg").
3. No campo numérico correspondente à "Dosagem (mg)", inserir sequencialmente os valores limites de borda.
4. Clicar no botão "Salvar" para cada tentativa.

### Dados de Entrada
* **Limite Lógico Definido:** O valor do campo de dosagem deve ser estritamente maior do que zero ($> 0$).
* **Borda Inválida (Valor negativo):** `-1`
* **Borda Inválida (Valor neutro de corte):** `0`
* **Borda Válida (Menor valor positivo aceito):** `1`

### Resultado Esperado
* **Para as entradas -1 e 0:** O sistema deve barrar o avanço imediatamente, exibindo uma mensagem de erro de validação numérica e impedindo o envio do payload ao banco de dados.
* **Para a entrada 1:** O sistema deve aceitar o registro, salvando a vinculação do medicamento com sucesso no banco de dados.