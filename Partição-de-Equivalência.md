# Caso de Teste: CTF-01

| ID do Caso de Teste | CTF-01 |
| :--- | :--- |
| **Nome do Teste** | Bloqueio de Horário em Formato Inválido |
| **Referência FMEA / RF** | Requisito R3 / Falha F5 (Horário inválido aceito) |
| **Técnica Utilizada** | Partição de Equivalência |
| **Tipo de Teste** | Controle de Falha |

### 🔍 Pré-condições
* Usuário logado na tela de cadastro de grade horária do medicamento.

### 🚀 Passos de Execução
1. Selecionar um idoso e um medicamento válido.
2. No campo "Horário de Administração", inserir o valor definido nos dados de entrada.
3. Clicar no botão "Adicionar Horário".

### 📊 Dados de Entrada
* **Classe Válida (Representante):** `14:30` (Formato HH:MM válido)
* **Classe Inválida 1 (Formato de texto):** `abcde`
* **Classe Inválida 2 (Horas fora do limite):** `25:00`
* **Classe Inválida 3 (Minutos fora do limite):** `12:62`

### 🎯 Resultado Esperado
* Para a Classe Válida, o sistema aceita e adiciona o horário.
* Para qualquer uma das Classes Inválidas, o backend intercepta, bloqueia a operação, impede o salvamento no banco e retorna HTTP 400 com mensagem amigável.