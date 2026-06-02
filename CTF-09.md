# Caso de Teste: CTF-09 - (Sabrina da Silva Moreira)

| ID do Caso de Teste | CTF-09 |
| :--- | :--- |
| **Nome do Teste** | Disparo de Alerta Exato no Limite de 1 Comprimido Restante |
| **Referência FMEA / RF** | Requisito R2 (Cadastro de Medicamentos) / Falha F6 (Medicamento sem controle / Descumprimento de Regra de Negócio)|
| **Técnica Utilizada** | Análise de Valor de Borda |
| **Tipo de Teste** | Teste de Controle / Rotina Automática |

### Pré-condições
* O backend do LabFarma possui um gatilho automático que monitora a quantidade em estoque: alertas visuais críticos devem ser gerados assim que a contagem atingir o limite de **1 unidade**.

### Passos de Execução
1. Atualizar via banco de dados o estoque de medicamentos específicos para as quantidades exatas de borda mapeadas.
2. Forçar uma operação de consumo (baixa de 1 unidade) para ativar a rotina de validação.
3. Consultar o painel de logs e o endpoint de notificações do sistema.

### Dados de Entrada
* **Borda Fora do Alerta - Acima do limite crítico:** Quantidade em estoque igual a `2` unidades.
* **Borda Exata do Alerta - No limite exato de corte:** Quantidade em estoque cai para `1` unidade.
* **Borda Crítica de Alerta - Abaixo do limite:** Quantidade em estoque zera para `0` unidades.

### Resultado Esperado
* **Para a entrada de 2 unidades:** O sistema permanece em estado normal de estoque e nenhuma notificação é disparada.
* **Para os valores de 1 e 0 unidades:** O backend intercepta o evento, altera o status do medicamento para estoque crítico e gera imediatamente o payload de alerta visual `[ ALERTA: Estoque Crítico]`.