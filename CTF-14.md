# Caso de Teste: CTF-14 - (Sabrina da Silva Moreira)

| ID do Caso de Teste | CTF-14 |
| :--- | :--- |
| **Nome do Teste** | Validação Combinatória de Concorrência de Salvamento Simultâneo |
| **Referência FMEA / RF** | Requisito R2 (Cadastro de Medicamentos) / Falha F18 (Falha transacional / Erro de gravação no banco)|
| **Técnica Utilizada** | Tabela de Decisão |
| **Tipo de Teste** | Teste de Controle / Infraestrutura |

### Pré-condições
* Servidor backend configurado e conectado ao banco de dados com pool de conexões ativo.
* Ferramenta de teste simulando disparos assíncronos paralelos instantâneos habilitada.

### Matriz de Condições e Ações
| Condições | Regra 1 | Regra 2 | Regra 3 |
| :--- | :---: | :---: | :---: |
| Requisições concorrentes alteram o mesmo ID? | **Não** | **Sim** | **Sim** |
| O carimbo de data/hora (Timestamp) é idêntico? | - | **Não** | **Sim** |
| **Ações / Resultados do Sistema** | | | |
| Aplica mecanismo de trava de concorrência (Lock)?| Nenhum | Fila Linear | Ativa Bloqueio Atômico |
| Resposta HTTP da segunda chamada processada | `200 OK` | `200 OK` | `409 Conflict` ou `422` |

### Passos de Execução
1. Disparar chamadas HTTP simultâneas simulando os estados lógicos descritos nas Regras 1, 2 e 3.
2. Analisar o comportamento do banco de dados e os códigos de resposta HTTP retornados na segunda chamada de cada thread concorrente.

### Resultado Esperado
* O backend deve salvaguardar a integridade dos dados e impedir perdas de atualização (*lost updates*). Na Regra 3, o sistema deve isolar as transações, aceitar a primeira e rejeitar a segunda chamada concorrente com o status HTTP `409 Conflict`.