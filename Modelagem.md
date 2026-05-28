# Modelagem de Casos de Teste

Esta página centraliza o índice de engenharia de testes do projeto, utilizando técnicas de teste de caixa-preta para cobrir os Requisitos Funcionais (Aceite) e mitigar os riscos técnicos levantados na FMEA (Controle de Falha).

---

## 📂 Índice de Casos de Teste Individuais

### 🔄 1. Partição de Equivalência (10 Testes)
* [CT-01 - Validação de Idade Válida no Cadastro (Aceite)](https://github.com/szybinz/LabFarma/wiki/Parti%C3%A7%C3%A3o-de-Equival%C3%AAncia/CT-01)
* [CT-02 - Cadastro de Nome com Caracteres Alfabéticos (Aceite)](Link_da_sua_wiki/CT-02)
* [CT-03 - Vinculação de Medicamento com ID Existente (Aceite)](Link_da_sua_wiki/CT-03)
* [CT-04 - Registro de Dose por Cuidador Ativo (Aceite)](Link_da_sua_wiki/CT-04)
* [CT-05 - Exportação de Histórico em Período Válido (Aceite)](Link_da_sua_wiki/CT-05)
* [CTF-01 - Bloqueio de Horário em Formato Inválido (Controle F5)](Link_da_sua_wiki/CTF-01)
* [CTF-02 - Tratamento de Injeção de Scripts XSS no Nome (Controle F2)](Link_da_sua_wiki/CTF-02)
* [CTF-03 - Bloqueio de ID de Idoso Inexistente no Remédio (Controle F4)](Link_da_sua_wiki/CTF-03)
* [CTF-04 - Rejeição de Evento sem Cuidador Autenticado (Controle F11)](Link_da_sua_wiki/CTF-04)
* [CTF-05 - Barrar Edição de Registro de Histórico Fechado (Controle F15)](Link_da_sua_wiki/CTF-05)

### 📈 2. Análise de Valor de Borda (10 Testes)
* [CT-06 - Cadastro de Idoso no Limite Mínimo de Idade (Aceite)](Link_da_sua_wiki/CT-06)
* [CT-07 - Cadastro de Nome de Idoso no Limite Máximo de Caracteres (Aceite)](Link_da_sua_wiki/CT-07)
* [CT-08 - Configuração de Dosagem no Limite Mínimo Permitido (Aceite)](Link_da_sua_wiki/CT-08)
* [CT-09 - Intervalo Limite Mínimo de Horários Agendados (Aceite)](Link_da_sua_wiki/CT-09)
* [CT-10 - Consulta de Histórico no Limite Máximo de Registros por Página (Aceite)](Link_da_sua_wiki/CT-10)
* [CTF-06 - Rejeição de Dosagem Negativa ou Zero (Controle F21)](Link_da_sua_wiki/CTF-06)
* [CTF-07 - Proteção contra Estouro de Inteiro em ID Sequencial (Controle F11/IDOR)](Link_da_sua_wiki/CTF-07)
* [CTF-08 - Bloqueio de Campo Texto Estourando Tamanho Máximo do Banco (Controle F17)](Link_da_sua_wiki/CTF-08)
* [CTF-09 - Disparo de Alerta Exato no Limite de 1 Comprimido Restante (Controle F8)](Link_da_sua_wiki/CTF-09)
* [CTF-10 - Resposta do Timeout da API Exatamente em 5000ms (Controle F25)](Link_da_sua_wiki/CTF-10)

### 📊 3. Tabela de Decisão (10 Testes)
* [CT-11 - Matriz de Permissão de Perfis de Usuário (Aceite R5)](Link_da_sua_wiki/CT-11)
* [CT-12 - Regra de Ativação do Alerta Visual de Horário (Aceite R6)](Link_da_sua_wiki/CT-12)
* [CT-13 - Liberação de Fluxo de Descarte de Medicamento Controlado (Aceite)](Link_da_sua_wiki/CT-13)
* [CT-14 - Condições de Elegibilidade para Alta do Monitoramento (Aceite)](Link_da_sua_wiki/CT-14)
* [CT-15 - Validação de Payload Completo de Confirmação de Dose (Aceite R3)](Link_da_sua_wiki/CT-15)
* [CTF-11 - Tratamento de Concorrência e Double Submit (Controle F12)](Link_da_sua_wiki/CTF-11)
* [CTF-12 - Intercepção de Sessão e Token JWT Expirado/Inválido (Controle F24)](Link_da_sua_wiki/CTF-12)
* [CTF-13 - Comportamento do Sistema na Perda Súbita de Banco de Dados (Controle F18)](Link_da_sua_wiki/CTF-13)
* [CTF-14 - Validação Combinatória de Concorrência de Salvamento Simultâneo (Controle F23)](Link_da_sua_wiki/CTF-14)
* [CTF-15 - Lógica de Sincronização de Dados Off-line vs On-line (Controle F16)](Link_da_sua_wiki/CTF-15)