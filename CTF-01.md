# Caso de Teste: CTF-01

| ID do Caso de Teste | CTF-01 |
| :--- | :--- |
| **Nome do Teste** | Bloqueio de Horário em Formato Inválido |
| **Referência FMEA / RF** | Requisito R2 / Modo de Falha Crítico F5 (Horário inválido é aceito)|
| **Técnica Utilizada** | Partição de Equivalência |
| **Tipo de Teste** | Controle de Falha |

### Pré-condições
* Usuário na tela de configuração de grade horária de um medicamento.

### Passos de Execução
1. Selecionar um idoso e um medicamento previamente cadastrados.
2. No campo "Horário de Administração", inserir o valor de teste.
3. Clicar em "Adicionar Horário".

### Dados de Entrada
* **Classe Válida (Representante):** `14:30` (Formato HH:MM válido)
* **Classe Inválida 1 (Formato de texto):** `tarde`
* **Classe Inválida 2 (Horas estouradas):** `25:00`
* **Classe Inválida 3 (Minutos estourados):** `08:61`

### Resultado Esperado
* O horário válido é aceito e anexado à lista.
* Qualquer horário das classes inválidas deve ser rejeitado na hora pela validação de esquema (Regex do backend) sem tocar no banco de dados.