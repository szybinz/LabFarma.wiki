# Modelagem e Automação de Interface - Cadastro de Medicamento (Pedro Henrique Nascimento da Silva)

Tela: ```Cadastro de Medicamento ```

URL de Teste: ```http://127.0.0.1:5500/medicamentos.html``` (teste realizado utilizando live server)

Requisito Funcional: RF2 - Cadastro de Medicamentos

Esta página documenta a modelagem por Tabela de Decisão, o script funcional do Robot Framework e o relatório final de execução para os testes de interface da tela de associação de medicamentos do LabFarma.

Condição / Regra | CT01 | CT02 | CT03
-- | -- | -- | --
R1 — Todos os campos preenchidos? | S | N | S
R2 — Dosagem maior que zero ($>0$)? | S | - | N
Resultado Esperado | Medicamento associado | Campos obrigatórios | Dosagem inválida

## Casos de Teste Derivados

### CT01 - Validação da Regra R1 (Sucesso)
Dados de Entrada: Idoso ID: 1 | Medicamento: Metformina 850mg | Dosagem: 850 | Horário: 12:00

Resultado esperado: Medicamento associado com sucesso.

### CT02 - Validação da Regra R1 (Falha)
Dados de Entrada: Idoso ID: 1 | Medicamento: Paracetamol 500mg | Dosagem: 500 | Horário: (vazio)

Resultado esperado: Todos os campos (idosoId, nomeMedicamento, horario) são obrigatórios.

### CT03 - Validação da Regra R2 (Falha)
Dados de Entrada: Idoso ID: 1 | Medicamento: Atenolol 25mg | Dosagem: 0 | Horário: 07:00

Resultado esperado: A dosagem deve ser maior que zero.

2. Script de Automação — ```medicamentos.robot```
```robot
*** Settings ***
Library    SeleniumLibrary

Suite Setup       Dado que o usuário acessa a tela de cadastro de medicamentos
Suite Teardown    E fecha o navegador

*** Variables ***
${URL}                 http://127.0.0.1:5500/medicamentos.html
${BROWSER}             edge

${INPUT_IDOSOID}       id=idosoId
${INPUT_NOME_MED}      id=nomeMedicamento
${INPUT_DOSAGEM}       id=dosagem
${INPUT_HORARIO}       id=horario
${BOTAO_ASSOCIAR}      id=btnAssociar
${MENSAGEM}            id=mensagemMedicamento

*** Test Cases ***
CT01 - Deve realizar a associação do medicamento com sucesso
    Dado que o usuário informa o idosoId    1
    E informa o nome do medicamento    Metformina 850mg
    E informa a dosagem    850
    E informa o horário    12:00
    Quando solicitar a associação
    Então o sistema deve apresentar a mensagem de medicamento    Medicamento associado com sucesso

CT02 - Deve validar campos obrigatórios com horário ausente
    Dado que o usuário informa o idosoId    1
    E informa o nome do medicamento    Paracetamol 500mg
    E informa a dosagem    500
    E informa o horário    ${EMPTY}
    Quando solicitar a associação
    Então o sistema deve apresentar a mensagem de medicamento    Todos os campos (idosoId, nomeMedicamento, horario) são obrigatórios.

CT03 - Deve validar limite mínimo de dosagem nula
    Dado que o usuário informa o idosoId    1
    E informa o nome do medicamento    Atenolol 25mg
    E informa a dosagem    0
    E informa o horário    07:00
    Quando solicitar a associação
    Então o sistema deve apresentar a mensagem de medicamento    A dosagem deve ser maior que zero.

*** Keywords ***
Dado que o usuário acessa a tela de cadastro de medicamentos
    Open Browser    ${URL}    ${BROWSER}
    Maximize Browser Window

Dado que o usuário informa o idosoId
    [Arguments]    ${idosoId}
    Input Text    ${INPUT_IDOSOID}    ${idosoId}

E informa o nome do medicamento
    [Arguments]    ${nome}
    Input Text    ${INPUT_NOME_MED}    ${nome}

E informa a dosagem
    [Arguments]    ${dosagem}
    Input Text    ${INPUT_DOSAGEM}    ${dosagem}

E informa o horário
    [Arguments]    ${horario}
    Input Text    ${INPUT_HORARIO}    ${horario}

Quando solicitar a associação
    Click Button    ${BOTAO_ASSOCIAR}

Então o sistema deve apresentar a mensagem de medicamento
    [Arguments]    ${mensagem_esperada}
    Element Text Should Be    ${MENSAGEM}    ${mensagem_esperada}

E fecha o navegador
    Close Browser
```

## 3. Relatório de Execução de Testes - UI Medicamentos
Ambiente de Testes
Ferramenta: Robot Framework + SeleniumLibrary

Navegador: Microsoft Edge

URL: http://127.0.0.1:5500/medicamentos.html

Data de execução: 31/05/2026

Caso de Teste | Resultado Esperado | Resultado Obtido | Status
-- | -- | -- | --
CT01 | Medicamento associado com sucesso | Medicamento associado com sucesso | Aprovado
CT02 | Todos os campos (idosoId, nomeMedicamento, horario) são obrigatórios. | Todos os campos (idosoId, nomeMedicamento, horario) são obrigatórios. | Aprovado
CT03 | A dosagem deve ser maior que zero. | A dosagem deve ser maior que zero. | Aprovado

### Arquivos de Evidência da Execução
### Arquivos de Evidência da Execução

Arquivo | Descrição | Link
-- | -- | -- 
log.html | Log detalhado da execução dos testes | [log.html](https://github.com/user-attachments/files/28446458/log.html)
output.xml | Resultado bruto da execução dos testes | [output.xml](https://github.com/user-attachments/files/28446459/output.xml)
report.html | Resumo executivo da execução dos testes | [report.html](https://github.com/user-attachments/files/28446460/report.html)

### Comando de execução utilizado

python -m robot medicamentos.robot

### Resumo
Total de testes: 3 | Aprovados: 3 | Reprovados: 0

### Conclusão

Os testes automatizados executados utilizando Robot Framework e SeleniumLibrary apresentaram conformidade com o comportamento esperado da tela de cadastro, sem divergências entre os resultados esperados e os resultados obtidos.