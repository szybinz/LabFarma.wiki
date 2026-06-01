## Modelagem do Teste Web — Análise e Controle de Risco de Produto

**Tela:** Cadastro de Medicamentos (Associação)  
**URL de Teste:** http://localhost:8080/medicamentos.html  
**Referência FMEA / RF:** Requisito R2 (Associação de Medicamento) — Campos Obrigatórios e Regras de Dosagem  
**Técnicas Utilizadas:** Partição de Equivalência, Análise de Valor Limite e Tabela de Decisão  
**Tipo de Teste:** Teste de Aceite

---

### 1. Matriz de condições e cenários (Análise base)

| Condição / Regra | CT-03 | CTF-03 | CT-08 | CTF-08 | CT-13 | CTF-13 |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| ID Idoso preenchido e válido? | S | N | S | S | S | S |
| Nome do Medicamento preenchido? | S | S | S | S | N | S |
| Dosagem válida (> 0)? | S | S | S (Limite 1) | N (Zero) | S | S |
| **Resultado esperado** | Cadastro realizado | Mensagem de erro | Cadastro realizado | Mensagem de erro | Mensagem de erro | Cadastro realizado |

---

### 2. Casos de teste derivados

#### CT-03 e CTF-03 — Partição de Equivalência (ID do Idoso)

* **CT-03 — Classe Válida (ID Válido)**
  * **Objetivo:** Associar medicamento utilizando um ID de idoso preenchido e válido.
  * **Massa de Dados:** ID do Idoso: 5 | Nome do Medicamento: Paracetamol | Dosagem: 500 | Horário: 14:30
  * **Resultado Esperado:** Mensagem: "Medicamento associado com sucesso"

* **CTF-03 — Classe Inválida (ID Vazio)**
  * **Objetivo:** Bloquear a associação quando o ID do idoso for omitido.
  * **Massa de Dados:** ID do Idoso: (vazio) | Nome do Medicamento: Paracetamol | Dosagem: 500 | Horário: 14:30
  * **Resultado Esperado:** Mensagem de erro: "Todos os campos (idosoId, nomeMedicamento, horario) são obrigatórios."

#### CT-08 e CTF-08 — Análise de Valor Limite (Dosagem Mínima)

* **CT-08 — Limite Válido (Dosagem = 1)**
  * **Objetivo:** Associar medicamento com o valor limite mínimo aceitável para a dosagem.
  * **Massa de Dados:** ID do Idoso: 5 | Nome do Medicamento: Dipirona | Dosagem: 1 | Horário: 08:00
  * **Resultado Esperado:** Mensagem: "Medicamento associado com sucesso"

* **CTF-08 — Limite Inválido (Dosagem = 0)**
  * **Objetivo:** Bloquear a associação quando a dosagem for igual a zero.
  * **Massa de Dados:** ID do Idoso: 5 | Nome do Medicamento: Dipirona | Dosagem: 0 | Horário: 08:00
  * **Resultado Esperado:** Mensagem de erro: "A dosagem deve ser maior que zero."

#### CT-13 e CTF-13 — Tabela de Decisão (Ausência de Nome e Sucesso Geral)

* **CT-13 — Cenário de Bloqueio (Sem Nome do Medicamento)**
  * **Objetivo:** Bloquear a associação quando o nome do medicamento não for preenchido.
  * **Massa de Dados:** ID do Idoso: 5 | Nome do Medicamento: (vazio) | Dosagem: 500 | Horário: 14:30
  * **Resultado Esperado:** Mensagem de erro: "Todos os campos (idosoId, nomeMedicamento, horario) são obrigatórios."

* **CTF-13 — Cenário de Sucesso Completo**
  * **Objetivo:** Associar medicamento com todos os dados preenchidos corretamente.
  * **Massa de Dados:** ID do Idoso: 5 | Nome do Medicamento: Amoxicilina | Dosagem: 250 | Horário: 12:00
  * **Resultado Esperado:** Mensagem: "Medicamento associado com sucesso"

---

### 3. Script de automação — medicamentos.robot

```robot
*** Settings ***
Library    SeleniumLibrary
Suite Setup       Dado que o usuário acessa a tela de associação de medicamentos
Suite Teardown    E fecha o navegador

*** Variables ***
${URL}                    http://localhost:8080/medicamentos.html
${BROWSER}                chrome
${INPUT_IDOSO_ID}         id=idosoId
${INPUT_NOME}             id=nomeMedicamento
${INPUT_DOSAGEM}          id=dosagem
${INPUT_HORARIO}          id=horario
${BOTAO_ASSOCIAR}         id=btnAssociar
${MENSAGEM}               id=mensagemMedicamento

*** Test Cases ***
CT03 - Deve associar medicamento com ID de idoso válido
    Dado que o usuário informa o id do idoso    5
    E informa o nome do medicamento    Paracetamol
    E informa a dosagem    500
    E informa o horario    14:30
    Quando solicitar a associação
    Então o sistema deve apresentar a mensagem    Medicamento associado com sucesso

CTF03 - Deve bloquear associação com ID de idoso vazio
    Dado que o usuário informa o id do idoso    ${EMPTY}
    E informa o nome do medicamento    Paracetamol
    E informa a dosagem    500
    E informa o horario    14:30
    Quando solicitar a associação
    Então o sistema deve apresentar a mensagem    Todos os campos (idosoId, nomeMedicamento, horario) são obrigatórios.

CT08 - Deve associar medicamento com dosagem no limite mínimo válido
    Dado que o usuário informa o id do idoso    5
    E informa o nome do medicamento    Dipirona
    E informa a dosagem    1
    E informa o horario    08:00
    Quando solicitar a associação
    Então o sistema deve apresentar a mensagem    Medicamento associado com sucesso

CTF08 - Deve bloquear dosagem igual a zero
    Dado que o usuário informa o id do idoso    5
    E informa o nome do medicamento    Dipirona
    E informa a dosagem    0
    E informa o horario    08:00
    Quando solicitar a associação
    Então o sistema deve apresentar a mensagem    A dosagem deve ser maior que zero.

CT13 - Deve bloquear associação sem nome do medicamento
    Dado que o usuário informa o id do idoso    5
    E informa o nome do medicamento    ${EMPTY}
    E informa a dosagem    500
    E informa o horario    14:30
    Quando solicitar a associação
    Então o sistema deve apresentar a mensagem    Todos os campos (idosoId, nomeMedicamento, horario) são obrigatórios.

CTF13 - Deve associar medicamento com todos os campos preenchidos corretamente
    Dado que o usuário informa o id do idoso    5
    E informa o nome do medicamento    Amoxicilina
    E informa a dosagem    250
    E informa o horario    12:00
    Quando solicitar a associação
    Então o sistema deve apresentar a mensagem    Medicamento associado com sucesso

*** Keywords ***
Dado que o usuário acessa a tela de associação de medicamentos
    Open Browser    ${URL}    ${BROWSER}
    Maximize Browser Window

Dado que o usuário informa o id do idoso
    [Arguments]    ${id}
    Input Text    ${INPUT_IDOSO_ID}    ${id}

E informa o nome do medicamento
    [Arguments]    ${nome}
    Input Text    ${INPUT_NOME}    ${nome}

E informa a dosagem
    [Arguments]    ${dosagem}
    Input Text    ${INPUT_DOSAGEM}    ${dosagem}

E informa o horario
    [Arguments]    ${horario}
    Input Text    ${INPUT_HORARIO}    ${horario}

Quando solicitar a associação
    Click Button    ${BOTAO_ASSOCIAR}

Então o sistema deve apresentar a mensagem
    [Arguments]    ${mensagem_esperada}
    Element Text Should Be    ${MENSAGEM}    ${mensagem_esperada}

E fecha o navegador
    Close Browser