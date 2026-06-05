# Modelagem do Teste Web - CT-03 e CTF-03

Tela: Cadastro de Medicamentos (Associação)
URL de Teste: http://127.0.0.1:5500/medicamentos.html
Referência FMEA / RF: Requisito R2 (Associação de Medicamento) — Validação de Campos Obrigatórios
Técnica Utilizada: Partição de Equivalência
Tipo de Teste: Teste de Aceite e Controle de Falha

## 1. Matriz de Condições e Cenários

| Condição / Regra                | CT-03                             | CTF-03                                                              |
| ------------------------------- | --------------------------------- | ------------------------------------------------------------------- |
| ID do Idoso preenchido?         | Sim (ID válido: 5)                | Sim (ID válido: 5)                                                  |
| Nome do medicamento preenchido? | Sim                               | Sim                                                                 |
| Dosagem preenchida?             | Sim (850)                         | Sim (500)                                                           |
| Horário preenchido?             | Sim (12:00)                       | Não (vazio)                                                         |
| Resultado Esperado              | Medicamento associado com sucesso | Todos os campos são obrigatórios.                                   |

## 2. Casos de Teste Derivados

### CT-03 — Partição Válida (Todos os campos preenchidos corretamente)

Objetivo: Associar medicamento utilizando dados completamente válidos (partição válida).

Massa de Dados: ID do Idoso: 5 | Nome: Metformina | Dosagem: 850 | Horário: 12:00

Resultado Esperado: Medicamento associado com sucesso

### CTF-03 — Partição Inválida (Campo horário ausente)

Objetivo: Bloquear a associação quando um campo obrigatório (horário) estiver vazio.

Massa de Dados: ID do Idoso: 5 | Nome: Paracetamol | Dosagem: 500 | Horário: (vazio)

Resultado Esperado: Todos os campos são obrigatórios.

## 3. Script de Automação — medicamentos_ct03.robot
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
CT03 - Deve associar medicamento com ID de idoso válido (Partição Válida)
    Dado que o usuário informa o id do idoso    5
    E informa o nome do medicamento    Metformina
    E informa a dosagem    850
    E informa o horario    12:00
    Quando solicitar a associação
    Então o sistema deve apresentar a mensagem    Medicamento associado com sucesso

CTF03 - Deve bloquear associação quando horário estiver ausente (Partição Inválida)
    Dado que o usuário informa o id do idoso    5
    E informa o nome do medicamento    Paracetamol
    E informa a dosagem    500
    E informa o horario    ${EMPTY}
    Quando solicitar a associação
    Então o sistema deve apresentar a mensagem    Todos os campos são obrigatórios.

*** Keywords ***
Dado que o usuário acessa a tela de associação de medicamentos
    Open Browser    ${URL}    ${BROWSER}
    Maximize Browser Window
    Sleep    2s

Dado que o usuário informa o id do idoso
    [Arguments]    ${id}
    Clear Element Text    ${INPUT_IDOSO_ID}
    Input Text    ${INPUT_IDOSO_ID}    ${id}

E informa o nome do medicamento
    [Arguments]    ${nome}
    Clear Element Text    ${INPUT_NOME}
    Input Text    ${INPUT_NOME}    ${nome}

E informa a dosagem
    [Arguments]    ${dosagem}
    Clear Element Text    ${INPUT_DOSAGEM}
    Input Text    ${INPUT_DOSAGEM}    ${dosagem}

E informa o horario
    [Arguments]    ${horario}
    Clear Element Text    ${INPUT_HORARIO}
    Input Text    ${INPUT_HORARIO}    ${horario}

Quando solicitar a associação
    Click Button    ${BOTAO_ASSOCIAR}

Então o sistema deve apresentar a mensagem
    [Arguments]    ${mensagem_esperada}
    Element Text Should Be    ${MENSAGEM}    ${mensagem_esperada}

E fecha o navegador
    Close Browser

## 4. Relatório de Execução de Testes — UI Medicamentos CT-03

Ferramenta: Robot Framework + SeleniumLibrary
Navegador: Chrome
URL: http://127.0.0.1:5500/medicamentos.html
Data de execução: 05/06/2026

| Caso de Teste | Resultado Esperado                | Resultado Obtido                                                                          | Status      |
| ------------- | --------------------------------- | ----------------------------------------------------------------------------------------- | ----------- |
| CT-03         | Medicamento associado com sucesso | Medicamento associado com sucesso                                                         | Aprovado ✅ |
| CTF-03        | Todos os campos são obrigatórios. | Todos os campos (idosoId, nomeMedicamento, horario) são obrigatórios.                     | Reprovado ❌ |

### Análise da Falha — CTF-03

O teste CTF-03 falhou porque a mensagem retornada pelo sistema difere da mensagem esperada no script. O sistema retornou `"Todos os campos (idosoId, nomeMedicamento, horario) são obrigatórios."`, enquanto o script esperava `"Todos os campos são obrigatórios."`. Trata-se de uma divergência entre a especificação do caso de teste e o texto implementado no frontend, evidenciando a necessidade de alinhamento entre documentação e implementação.

### Arquivos de evidência da execução

| Arquivo     | Descrição                               | Link |
| ----------- | --------------------------------------- | ---- |
| log.html    | Log detalhado da execução dos testes    | [log.html](https://github.com/user-attachments/files/28644302/log.html) |
| output.xml  | Resultado bruto da execução dos testes  | [output.xml](https://github.com/user-attachments/files/28644298/output.xml) |
| report.html | Resumo executivo da execução dos testes | [report.html](https://github.com/user-attachments/files/28644300/report.html) |

### Comando de execução utilizado

py -m robot medicamentos_ct03.robot

## Resumo

Total de testes: 2 | Aprovados: 1 | Reprovados: 1

## Conclusão

Os testes automatizados foram executados utilizando a técnica de Partição de Equivalência. O CT-03 confirmou o comportamento correto do sistema para a partição válida. O CTF-03 identificou uma divergência entre a mensagem de erro especificada no caso de teste e a mensagem efetivamente exibida pelo sistema, evidenciando uma inconsistência entre a documentação e a implementação do frontend.
[output.xml](https://github.com/user-attachments/files/28644298/output.xml)
[report.html](https://github.com/user-attachments/files/28644300/report.html)
[log.html](https://github.com/user-attachments/files/28644302/log.html)
