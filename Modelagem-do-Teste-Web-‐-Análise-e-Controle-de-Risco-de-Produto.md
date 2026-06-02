# Modelagem do Teste Web - Análise e Controle de Risco de Produto

Tela: Cadastro de Medicamentos (Associação)

URL de Teste: http://127.0.0.1:5500/medicamentos.html

Referência FMEA / RF: Requisito R2 (Associação de Medicamento) — Validação do ID do Idoso

Técnica Utilizada: Partição de Equivalência

Tipo de Teste: Teste de Aceite

## 1. Matriz de Condições e Cenários

| Condição / Regra | CT-03 | CTF-03 |
| :--- | :---: | :---: |
| ID do Idoso preenchido e válido? | Sim | Não (Vazio) |
| Demais campos obrigatórios preenchidos? | Sim | Sim |
| Resultado Esperado | Medicamento associado com sucesso | Mensagem de erro |

## 2. Casos de Teste Derivados

### CT-03 — Classe Válida (ID Válido)
Objetivo: Associar medicamento utilizando um ID de idoso preenchido e existente.

Massa de Dados: ID do Idoso: 5 | Nome: Paracetamol | Dosagem: 500 | Horário: 14:30

Resultado Esperado: Medicamento associado com sucesso

### CTF-03 — Classe Inválida (ID Vazio)
Objetivo: Bloquear a associação quando o ID do idoso for omitido.

Massa de Dados: ID do Idoso: (vazio) | Nome: Paracetamol | Dosagem: 500 | Horário: 14:30

Resultado Esperado: Todos os campos (idosoId, nomeMedicamento, horario) são obrigatórios.

## 3. Script de Automação — medicamentos.robot

```robot
*** Settings ***
Library    SeleniumLibrary
Suite Setup       Dado que o usuário acessa a tela de associação de medicamentos
Suite Teardown    E fecha o navegador

*** Variables ***
${URL}                    http://127.0.0.1:5500/medicamentos.html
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

*** Keywords ***
Dado que o usuário acessa a tela de associação de medicamentos
    Open Browser    ${URL}    ${BROWSER}
    Maximize Browser Window
    Sleep    2s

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
```

## 4. Relatório de Execução de Testes — UI Medicamentos CT-03

Ambiente de testes

Ferramenta: Robot Framework + SeleniumLibrary

Navegador: Chrome

URL: http://127.0.0.1:5500/medicamentos.html

Data de execução: 01/06/2026

| Caso de Teste | Resultado Esperado | Resultado Obtido | Status |
| :---: | :--- | :--- | :---: |
| CT-03 | Medicamento associado com sucesso | Medicamento associado com sucesso | Aprovado |
| CTF-03 | Todos os campos (idosoId, nomeMedicamento, horario) são obrigatórios. | Todos os campos (idosoId, nomeMedicamento, horario) são obrigatórios. | Aprovado |

### Arquivos de evidência da execução

| Arquivo | Descrição | Link |
| :--- | :--- | :--- |
| log.html | Log detalhado da execução dos testes | [log.html](https://github.com/szybinz/LabFarma/blob/main/log.html) |
| output.xml | Resultado bruto da execução dos testes | [output.xml](https://github.com/szybinz/LabFarma/blob/main/output.xml) |
| report.html | Resumo executivo da execução dos testes | [report.html](https://github.com/szybinz/LabFarma/blob/main/report.html) |

### Comando de execução utilizado
py -m robot medicamentos.robot

## Resumo

Total de testes: 2 | Aprovados: 2 | Reprovados: 0

## Conclusão

Os testes automatizados foram executados com sucesso utilizando a técnica de Partição de Equivalência. O sistema permitiu corretamente a associação com ID válido e bloqueou a tentativa com ID vazio, confirmando o comportamento esperado das regras de negócio.
[report.html](https://github.com/user-attachments/files/28488475/report.html)
[log.html](https://github.com/user-attachments/files/28488476/log.html)
[output.xml](https://github.com/user-attachments/files/28488478/output.xml)
