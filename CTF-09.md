# Caso de Teste: CTF-09 - (Sabrina da Silva Moreira)

| ID do Caso de Teste | CTF-09 |
| :--- | :--- |
| **Nome do Teste** | Disparo de Alerta Exato no Limite de 1 Comprimido Restante |
| **Referência FMEA / RF** | Requisito R2 (Cadastro de Medicamentos) / Falha F6 (Medicamento sem controle / Descumprimento de Regra de Negócio) |
| **Técnica Utilizada** | Análise de Valor Limite / Borda (BVA) |
| **Tipo de Teste** | Teste de Controle / Rotina Automática |

### Pré-condições
* O backend do LabFarma possui um gatilho automático que monitora a quantidade em estoque: alertas visuais críticos devem ser gerados assim que a contagem atingir o limite de **1 unidade**.

### Modelagem por BVA
Mapeamento das partições de estoque e limites de transição para o disparo do gatilho de alerta:

| Partição | Tipo | Limite Inferior (Borda) | Limite Superior (Borda) | Valores de Teste (BVA) |
| :--- | :--- | :--- | :--- | :--- |
| **P1: Estoque Crítico (Gatilho)** | Válida para Alerta | 0 unidades | 1 unidade | **0** (Mínimo absoluto / Crítico) e **1** (Limite exato de corte do alerta) |
| **P2: Estoque Regular** | Inválida para Alerta | 2 unidades | $+\infty$ | **2** (Primeiro valor acima do limite crítico) |

### Passos de Execução
1. Atualizar via banco de dados o estoque de medicamentos específicos para as quantidades exatas de borda mapeadas na tabela.
2. Forçar uma operação de consumo (baixa de 1 unidade) para ativar a rotina de validação.
3. Consultar o painel de logs e o endpoint de notificações do sistema.

### Dados de Entrada (Bordas)
* **Borda Fora do Alerta (Limite Inferior de P2):** Quantidade em estoque igual a `2` unidades.
* **Borda Exata do Alerta (Limite Superior de P1):** Quantidade em estoque cai para `1` unidade.
* **Borda Crítica de Alerta (Limite Inferior de P1):** Quantidade em estoque zera para `0` unidades.

### Resultado Esperado
* **Para a entrada de 2 unidades (Borda Fora do Alerta):** O sistema permanece em estado normal de estoque e nenhuma notificação é disparada.
* **Para a entrada de 1 unidade (Borda Exata do Alerta):** O backend intercepta o evento, altera o status do medicamento para estoque crítico e gera imediatamente o payload de alerta visual `[ ALERTA: Estoque Crítico]`.
* **Para a entrada de 0 unidades (Borda Crítica de Alerta):** O backend intercepta o evento, mantém o status do medicamento como estoque crítico e gera o payload de alerta visual `[ ALERTA: Estoque Crítico]`.