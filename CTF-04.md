# Caso de Teste: CTF-04

| ID do Caso de Teste | CTF-04 |
| :--- | :--- |
| **Nome do Teste** | Rejeição de Evento sem Cuidador Autenticado |
| **Referência FMEA / RF** | Requisito R12 (Segurança da API) / Falha F11 (Acesso Anônimo a Rotas Protegidas) |
| **Técnica Utilizada** | Partição de Equivalência |
| **Tipo de Teste** | Teste de Controle / Segurança |

### Pré-condições
* Usuário autenticado e na tela de registro de dose.

* Medicamento e Idoso válidos já selecionados no formulário.

### Passos de Execução
* No campo "Quantidade de Dose", inserir o valor correspondente a cada classe de teste.

* Clicar em "Salvar" para cada tentativa

### Dados de Entrada
* Classe Válida (Representante): 2 (Número inteiro positivo plausível)

* Classe Inválida 1 (Campo vazio):   (Omitir o valor da dose)

* Classe Inválida 2 (Valor excessivo/estourado): 999999

### Resultado Esperado
* Para a Classe Válida: O sistema deve salvar o registro de dose com sucesso e exibir a confirmação.

* Para a Classe Inválida 1: O sistema deve impedir o salvamento por se tratar de um campo obrigatório, exibindo erro de validação.

* Para a Classe Inválida 2: O backend deve rejeitar a requisição com mensagem indicando que o valor ultrapassa o limite máximo permitido por administração.