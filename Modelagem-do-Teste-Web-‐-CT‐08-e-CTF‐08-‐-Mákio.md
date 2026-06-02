# Modelagem do Teste Web - CT-08 e CTF-08

Tela: Cadastro de Medicamentos (Associação)

URL de Teste: http://127.0.0.1:5500/medicamentos.html

Referência FMEA / RF: Requisito R2 (Associação de Medicamento) — Validação de Dosagem

Técnica Utilizada: Análise de Valor de Borda

Tipo de Teste: Teste de Aceite e Controle de Falha

## 1. Matriz de Condições e Cenários

| Condição / Regra | CT-08 | CTF-08 |
| :--- | :---: | :---: |
| ID do Idoso preenchido? | Sim | Sim |
| Nome do medicamento preenchido? | Sim | Sim |
| Dosagem maior que zero? | Sim (1) | Não (0) |
| Horário preenchido? | Sim | Sim |
| Resultado Esperado | Medicamento associado com sucesso | A dosagem deve ser maior que zero. |

## 2. Casos de Teste Derivados

### CT-08 — Borda Válida (Dosagem mínima permitida)
Objetivo: Associar medicamento utilizando a dosagem no valor mínimo aceito pelo sistema.

Massa de Dados: ID do Idoso: 5 | Nome: Dipirona | Dosagem: 1 | Horário: 08:00

Resultado Esperado: Medicamento associado com sucesso

### CTF-08 — Borda Inválida (Dosagem igual a zero)
Objetivo: Bloquear a associação quando a dosagem for igual a zero.

Massa de Dados: ID do Idoso: 5 | Nome: Dipirona | Dosagem: 0 | Horário: 08:00

Resultado Esperado: A dosagem deve ser maior que zero.

## 3. Script de Automação — medicamentos_ct08.robot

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

## 4. Relatório de Execução de Testes — UI Medicamentos CT-08

Ambiente de testes

Ferramenta: Robot Framework + SeleniumLibrary

Navegador: Chrome

URL: http://127.0.0.1:5500/medicamentos.html

Data de execução: 01/06/2026

| Caso de Teste | Resultado Esperado | Resultado Obtido | Status |
| :---: | :--- | :--- | :---: |
| CT-08 | Medicamento associado com sucesso | Medicamento associado com sucesso | Aprovado |
| CTF-08 | A dosagem deve ser maior que zero. | A dosagem deve ser maior que zero. | Aprovado |

### Arquivos de evidência da execução

| Arquivo | Descrição | Link |
| :--- | :--- | :--- |
| log.html | Log detalhado da execução dos testes | [log.html](https://github.com/user-attachments/files/28486020/log.html) |
| output.xml | Resultado bruto da execução dos testes | [output.xml](https://github.com/user-attachments/files/28486012/output.xml) |
| report.html | Resumo executivo da execução dos testes | [report.xml](https://github.com/user-attachments/files/28486013/report.html) |


### Comando de execução utilizado
py -m robot medicamentos_ct08.robot

## Resumo

Total de testes: 2 | Aprovados: 2 | Reprovados: 0

## Conclusão

Os testes automatizados foram executados com sucesso utilizando a técnica de Análise de Valor de Borda. O sistema aceitou corretamente a dosagem mínima válida (1mg) e bloqueou a dosagem igual a zero, confirmando o comportamento esperado das regras de negócio.
[report.html](https://github.com/user-attachments/files/28488647/report.html)
[report.html](https://github.com/user-attachments/files/28488647/report.html)
[log.html](https://github.com/user-attachments/files/28488648/log.html)
[log.html](https://github.com/user-attachments/files/28488648/log.html)
[output.xml](https://github.com/user-attachments/files/28488650/output.xml)
[output.xml](https://github.com/user-attachments/files/28488650/output.xml)
