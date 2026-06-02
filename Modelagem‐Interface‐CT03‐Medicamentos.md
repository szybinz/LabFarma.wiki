# Modelagem do Teste Web — Cadastro de Medicamento (Sofia Belém)

Tela: `Associar Medicamento`

URL de Teste: `http://127.0.0.1:5500/medicamentos.html` (teste realizado utilizando live server)

| Condição / Regra              | CT03.1             | CT03.2                        |
| ----------------------------- | ------------------ | ----------------------------- |
| R1 — ID do Idoso preenchido?  | S                  | S                             |
| R2 — Nome preenchido?         | S                  | S                             |
| R3 — Dosagem > 0?             | S                  | N                             |
| R4 — Horário preenchido?      | S                  | S                             |
| Resultado Esperado            | Associado com sucesso | Dosagem deve ser maior que zero |

## Casos de Teste Derivados

### CT03.1 — Cadastro de Medicamento com Sucesso

ID do Idoso: 1 | Nome: Dipirona | Dosagem: 500 | Horário: 08:00

Resultado esperado: Medicamento associado com sucesso.

### CT03.2 — Validação Dosagem Obrigatória

ID do Idoso: 1 | Nome: Dipirona | Dosagem: 0 | Horário: 08:00

Resultado esperado: A dosagem deve ser maior que zero.

## Script de Automação — CT-03-Medicamentos.robot

​```
*** Settings ***
Library    SeleniumLibrary
Suite Setup       Abrir Navegador
Suite Teardown    Fechar Navegador

*** Variables ***
${URL}        http://127.0.0.1:5500/medicamentos.html
${BROWSER}    chrome

*** Test Cases ***
CT-03.1 - Cadastro Medicamento com Sucesso
    Input Text      id=idosoId            1
    Input Text      id=nomeMedicamento    Dipirona
    Input Text      id=dosagem            500
    Input Text      id=horario            08:00
    Click Button    id=btnAssociar
    Wait Until Page Contains    Medicamento associado com sucesso

CT-03.2 - Validacao Dosagem Obrigatoria
    Input Text      id=idosoId            1
    Input Text      id=nomeMedicamento    Dipirona
    Input Text      id=dosagem            0
    Input Text      id=horario            08:00
    Click Button    id=btnAssociar
    Wait Until Page Contains    A dosagem deve ser maior que zero

*** Keywords ***
Abrir Navegador
    Open Browser    ${URL}    ${BROWSER}
    Maximize Browser Window

Fechar Navegador
    Close Browser
​```

## Relatório de Execução de Testes — UI Medicamentos

Ferramenta: Robot Framework + SeleniumLibrary

Navegador: Chrome

URL: http://127.0.0.1:5500/medicamentos.html

Data de execução: 01/06/2026

| Caso de Teste | Resultado Esperado                      | Resultado Obtido                        | Status   |
| ------------- | --------------------------------------- | --------------------------------------- | -------- |
| CT03.1        | Medicamento associado com sucesso       | Medicamento associado com sucesso       | Aprovado |
| CT03.2        | A dosagem deve ser maior que zero       | A dosagem deve ser maior que zero       | Aprovado |


### Arquivos de Evidência da Execução

| Arquivo     | Descrição                               | Link                                                                          |
| ----------- | --------------------------------------- | ----------------------------------------------------------------------------- |
| log.html    | Log detalhado da execução dos testes    | [log.html](https://github.com/user-attachments/files/28488130/log.html)       |
| output.xml  | Resultado bruto da execução dos testes  | [output.xml](https://github.com/user-attachments/files/28488131/output.xml)   |
| report.html | Resumo executivo da execução dos testes | [report.html](https://github.com/user-attachments/files/28488132/report.html) |

### Comando de execução utilizado

python -m robot -d tests/results tests/ui/CT-03-Medicamentos.robot

### Resumo

Total de testes: 2 | Aprovados: 2 | Reprovados: 0

### Conclusão

Os testes automatizados executados utilizando Robot Framework e SeleniumLibrary apresentaram conformidade com o comportamento esperado da tela de associação de medicamentos, sem divergências entre os resultados esperados e os resultados obtidos.
[log.html](https://github.com/user-attachments/files/28488130/log.html)
[output.xml](https://github.com/user-attachments/files/28488131/output.xml)
[report.html](https://github.com/user-attachments/files/28488132/report.html)
[log.html](https://github.com/user-attachments/files/28488208/log.html)
[output.xml](https://github.com/user-attachments/files/28488210/output.xml)
[report.html](https://github.com/user-attachments/files/28488211/report.html)
