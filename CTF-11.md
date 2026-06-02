# Caso de Teste: CTF-11 (Pedro Henrique Nascimento da Silva)
| ID do Caso de Teste | CTF-11 |
| :--- | :--- |
| **Nome do Teste** | Tratamento de Concorrência e Double Submit |
| **Referência FMEA / RF** | Requisito R3 / Falha F12 (Registro duplicado da dose) |
| **Técnica Utilizada** | Tabela de Decisão |
| **Tipo de Teste** | Controle de Falha |

---

### Pré-condições
* Uma dose específica de medicamento com o status configurado como "Pendente" na agenda do idoso.

### Matriz de Condições e Ações
| Condições | Regra 1 | Regra 2 |
| :--- | :---: | :---: |
| É a primeira requisição recebida pelo backend para esta dose? | **Sim** | **Não** (Requisição gêmea enviada no mesmo milissegundo) |
| O status atual da dose no banco de dados é "Pendente"? | **Sim** | **Não** (Já alterado pela thread da primeira requisição) |
| **Ações / Resultados do Sistema** | | |
| Grava o evento no histórico de administração? |  Sim | Rejeita / Descarta |
| Bloqueia o botão na interface gráfica do usuário? |  Sim |  Sim (Mantém desabilitado durante o processamento) |
| Comportamento lógico final | Salva com sucesso | Retorna aviso de conflito/processo já realizado |

### Passos de Execução
1. Acessar a tela de listagem de doses pendentes do idoso.
2. Utilizar um script ou ferramenta de automação para disparar dois cliques ultrarrápidos (Double Submit) no botão "Medicamento tomado".
3. Verificar a resposta visual da interface e a quantidade de registros gerados no banco.

### Resultado Esperado
* A primeira requisição deve cair na Regra 1, mudando o status e salvando o histórico. 
* A segunda requisição, por acontecer em concorrência, deve cair na Regra 2, sendo ignorada ou rejeitada com um alerta amigável na tela, impedindo permanentemente que a dose seja computada em duplicidade no prontuário.