# Análise e Controle de Risco de Produto (FMEA)

Esta página documenta a análise **FMEA (Failure Mode and Effects Analysis)** focada exclusivamente nas características de design do software **LabFarm Web**, mitigando riscos lógicos, arquiteturais, de segurança e de consistência de dados. Foram desconsiderados aspectos puramente operacionais, de gestão ou processos fabris. A análise foi dividida igualmente entre os 5 integrantes do grupo, totalizando 25 modos de falha.

O cálculo do RPN (Número de Prioridade de Risco) segue a fórmula:
$$\text{RPN} = \text{Severidade (S)} \times \text{Ocorrência (O)} \times \text{Detecção (D)}$$

---

ID | Função | Modo de Falha | Efeito da Falha | Possível Causa | S | O | D | RPN | Ação de Controle
-- | -- | -- | -- | -- | -- | -- | -- | -- | --
F1 | RF1 - Cadastro de idoso | Sistema não salva idoso | Perda de informações do paciente | Erro de banco de dados | 9 | 4 | 3 | 108 | Teste de persistência
F2 | RF1 - Cadastro de idoso | Campos obrigatórios vazios são aceitos | Cadastro incompleto | Falha de validação | 7 | 5 | 4 | 140 | Teste de formulário
F3 | RF1 - Cadastro de idoso | Dados inválidos são aceitos | Informações incorretas | Ausência de validação | 7 | 4 | 5 | 140 | Teste de entrada
F4 | RF2 - Cadastro de medicamentos | Medicamento não é associado ao idoso | Medicamento perdido | Falha de relacionamento | 8 | 4 | 4 | 128 | Teste de associação
F5 | RF2 - Cadastro de medicamentos | Horário inválido é aceito | Administração incorreta | Validação incorreta | 9 | 5 | 4 | 180 | Teste de horário
F6 | RF2 - Cadastro de medicamentos | Sistema permite cadastro sem horário | Medicamento sem controle | Descumprimento RN2 | 8 | 4 | 4 | 128 | Teste de obrigatoriedade
F7 | RF2 - Cadastro de medicamentos | Medicamento duplicado cadastrado | Confusão na administração | Falha de verificação | 6 | 5 | 5 | 150 | Teste de duplicidade
F8 | RF3 - Registro de administração | Dose não registrada | Histórico inconsistente | Erro de gravação | 9 | 4 | 5 | 180 | Teste de persistência
F9 | RF3 - Registro de administração | Medicamento inexistente pode ser marcado | Dados inválidos | Descumprimento RN3 | 8 | 3 | 5 | 120 | Teste de validação
F10 | RF3 - Registro de administração | Registro salvo sem data/hora | Histórico incompleto | Descumprimento RN4 | 8 | 4 | 4 | 128 | Teste de obrigatoriedade
F11 | RF3 - Registro de administração | Registro salvo sem responsável | Falta de rastreabilidade | Erro de formulário | 7 | 4 | 4 | 112 | Teste de campos obrigatórios
F12 | RF3 - Registro de administração | Registro duplicado da dose | Administração incorreta | Clique duplo | 8 | 5 | 5 | 200 | Teste de duplicidade
F13 | RF4 - Histórico de medicamentos | Histórico não carrega | Usuário sem acompanhamento | Erro SQL | 7 | 4 | 4 | 112 | Teste de integração
F14 | RF4 - Histórico de medicamentos | Histórico mostra dados incorretos | Informações inconsistentes | Consulta incorreta | 8 | 3 | 5 | 120 | Teste de comparação
F15 | RF4 - Histórico de medicamentos | Histórico pode ser alterado | Perda de confiabilidade | Descumprimento RN6 | 10 | 3 | 5 | 150 | Teste de permissão
F16 | RF4 - Histórico de medicamentos | Dados não atualizam | Informações desatualizadas | Problema de sincronização | 7 | 5 | 5 | 175 | Teste de atualização
F17 | RF1 - Cadastro de idoso | Sistema trava ao salvar | Interrupção do cadastro | Exceção não tratada | 8 | 3 | 6 | 144 | Teste de estabilidade
F18 | RF2 - Cadastro de medicamentos | Banco perde conexão durante cadastro | Medicamento não salvo | Falha de conexão | 8 | 4 | 6 | 192 | Teste de recuperação
F19 | RF3 - Registro de administração | Sistema registra horário incorreto | Controle inválido | Problema de timezone | 7 | 4 | 5 | 140 | Teste de horário
F20 | RF4 - Histórico de medicamentos | Histórico exibe medicamento errado | Risco ao paciente | Relacionamento incorreto | 10 | 2 | 5 | 100 | Teste de associação
F21 | RF2 - Cadastro de medicamentos | Sistema aceita dosagem negativa | Dados inválidos | Falha de validação numérica | 8 | 4 | 4 | 128 | Teste de limite
F22 | RF1 - Cadastro de idoso | Caracteres especiais quebram sistema | Erro na aplicação | Sanitização inadequada | 7 | 3 | 6 | 126 | Teste de entrada inválida
F23 | RF3 - Registro de administração | Dois usuários registram mesma dose | Duplicidade no histórico | Falha concorrência | 8 | 4 | 6 | 192 | Teste concorrente
F24 | RF4 - Histórico de medicamentos | Usuário sem permissão acessa histórico | Vazamento de informações | Controle de acesso falho | 10 | 2 | 5 | 100 | Teste de permissão
F25 | RF2 - Cadastro de medicamentos | Sistema lento no cadastro | Má experiência do usuário | Consulta ineficiente | 5 | 6 | 5 | 150 | Teste de desempenho

## 2. Matriz FMEA (Severidade vs Ocorrência)

## Critérios da Matriz

### 📌 Severidade
* **1 a 3** → Baixa
* **4 a 6** → Média
* **7 a 8** → Alta
* **9 a 10** → Crítica

### 📉 Ocorrência
* **1 a 3** → Baixa
* **4 a 6** → Média
* **7 a 10** → Alta

---

## 📊 Matriz de Risco FMEA

| Severidade \ Ocorrência | Baixa (1-3) | Média (4-6) | Alta (7-10) |
| :--- | :--- | :--- | :--- |
| **Crítica (9-10)** | F20, F24 | F1, F5, F8, F13 | - |
| **Alta (7-8)** | F9, F14, F17, F22 | F2, F3, F4, F6, F7, F10, F11, F12, F16, F18, F19, F21, F23 | - |
| **Média (4-6)** | - | F25 | - |
| **Baixa (1-3)** | - | - | - |

---

## 🔍 Interpretação da Matriz

### 🔴 Riscos Críticos
As falhas classificadas como críticas possuem alto impacto para o usuário e podem comprometer diretamente o controle da administração de medicamentos dos idosos.

**Principais riscos críticos identificados:**
* **F5** – Horário inválido aceito
* **F8** – Dose não registrada
* **F13** – Notificação não enviada
* **F20** – Histórico exibe medicamento errado
* **F24** – Usuário sem permissão acessa histórico

---

### 🟡 Riscos Altos
As falhas de risco alto afetam diretamente a confiabilidade e funcionamento do sistema, exigindo testes frequentes de validação, integração e persistência.

---

### 🟢 Riscos Médios
As falhas médias possuem impacto reduzido, porém devem ser monitoradas para evitar degradação da experiência do usuário.

---

## 🚀 Prioridade de Tratamento

As falhas com maior prioridade de tratamento são:
* F5
* F8
* F12
* F18
* F23

> ⚠️ **Nota:** Esta ordem de prioridade foi estabelecida devido aos maiores índices de RPN (Risk Priority Number) encontrados durante a análise FMEA.
