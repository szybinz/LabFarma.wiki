# Caso de Teste: CTF-13

| ID do Caso de Teste | CTF-13 |
| :--- | :--- |
| **Nome do Teste** | Comportamento do Sistema na Perda Súbita de Banco de Dados |
| **Referência FMEA / RF** | Requisito R2 / Falha F18 (Banco perde conexão durante cadastro) |
| **Técnica Utilizada** | Tabela de Decisão |
| **Tipo de Teste** | Controle de Falha |

### Pré-condições
* Ambiente de testes com acesso para simular queda do container do banco de dados.

### Matriz de Condições e Ações
| Condições | Regra 1 | Regra 2 | Regra 3 |
| :--- | :---: | :---: | :---: |
| Conexão com o banco está ativa? | Sim | Não (queda durante a operação) | Não (queda antes da operação) |
| Transação foi iniciada antes da queda? | - | Sim | Não |
| Operação é salva com sucesso? | Sim | Não (Rollback automático) | Não inicia |
| Sistema exibe erro amigável ao usuário? | Não (fluxo normal) | Sim | Sim |
| Dados ficam corrompidos no banco? | Não | Não (Rollback garante) | Não |

### Passos de Execução
1. Executar cadastro normalmente com banco ativo (Regra 1).
2. Iniciar cadastro e derrubar o container do banco durante a transação (Regra 2).
3. Derrubar o banco antes de iniciar qualquer operação e tentar cadastrar (Regra 3).

### Resultado Esperado
* Na Regra 1, operação bem-sucedida sem erros.
* Nas Regras 2 e 3, o sistema deve exibir mensagem de erro amigável, garantir que nenhum dado parcial foi gravado e se recuperar automaticamente quando a conexão for restabelecida.