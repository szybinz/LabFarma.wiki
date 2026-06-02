# Modelagem do Teste Web — Validação de Símbolos no Nome do Idoso (Sofia Belém)

Tela: `Cadastrar Idoso`
URL de Teste: `http://127.0.0.1:5500/idosos.html`
Técnica Utilizada: Partição de Equivalência

## Tabela de Decisão

| Condição / Regra           | CT-S01.1        | CT-S01.2    | CT-S01.3 |
| -------------------------- | --------------- | ----------- | -------- |
| Nome contém apenas letras? | N (só símbolos) | N (mistura) | S        |
| Idade válida?              | S               | S           | S        |
| Resultado Esperado         | Erro: apenas caracteres alfabéticos | Erro: apenas caracteres alfabéticos | Cadastro com sucesso |

## Casos de Teste Derivados

### CT-S01.1 — Nome apenas com símbolos
Nome: `!@#$%¨&*` | Idade: 65

Resultado esperado: O nome do idoso deve conter apenas caracteres alfabéticos.

### CT-S01.2 — Nome com mistura de letras e símbolos
Nome: `Maria@Silva!` | Idade: 65

Resultado esperado: O nome do idoso deve conter apenas caracteres alfabéticos.

### CT-S01.3 — Nome válido após tentativas com símbolos
Nome: `Maria Silva` | Idade: 65

Resultado esperado: Idoso cadastrado com sucesso.

## Script de Automação — CT-Sofia-01-Simbolos.robot

```plain
*** Settings ***
Library    SeleniumLibrary
Suite Setup       Abrir Navegador
Suite Teardown    Fechar Navegador

*** Variables ***
${URL}        http://127.0.0.1:5500/idosos.html
${BROWSER}    chrome

*** Test Cases ***
CT-S01.1 - Nome com Simbolos Especiais
    Input Text      id=nome      !@#$%¨&*
    Input Text      id=idade     65
    Click Button    id=btnSalvar
    Wait Until Page Contains    O nome do idoso deve conter apenas caracteres alfabéticos.

CT-S01.2 - Nome com Mistura Letras e Simbolos
    Input Text      id=nome      Maria@Silva!
    Input Text      id=idade     65
    Click Button    id=btnSalvar
    Wait Until Page Contains    O nome do idoso deve conter apenas caracteres alfabéticos.

CT-S01.3 - Nome Valido Apos Simbolo
    Input Text      id=nome      Maria Silva
    Input Text      id=idade     65
    Click Button    id=btnSalvar
    Wait Until Page Contains    Idoso cadastrado com sucesso

*** Keywords ***
Abrir Navegador
    Open Browser    ${URL}    ${BROWSER}
    Maximize Browser Window

Fechar Navegador
    Close Browser
```

## Relatório de Execução

Ferramenta: Robot Framework + SeleniumLibrary | Navegador: Chrome | Data: 02/06/2026

| Caso de Teste | Resultado Esperado | Resultado Obtido | Status |
|---|---|---|---|
| CT-S01.1 | O nome do idoso deve conter apenas caracteres alfabéticos. | O nome do idoso deve conter apenas caracteres alfabéticos. | Aprovado |
| CT-S01.2 | O nome do idoso deve conter apenas caracteres alfabéticos. | O nome do idoso deve conter apenas caracteres alfabéticos. | Aprovado |
| CT-S01.3 | Idoso cadastrado com sucesso | Idoso cadastrado com sucesso | Aprovado |

### Arquivos de Evidência

| Arquivo | Descrição | Link |
|---|---|---|
| log.html | Log detalhado | https://github.com/user-attachments/files/28527185/log.html |
| output.xml | Resultado bruto | https://github.com/user-attachments/files/28527187/output.xml |
| report.html | Resumo executivo | https://github.com/user-attachments/files/28527188/report.html |

Comando: `python -m robot -d tests/results tests/ui/CT-Sofia-01-Simbolos.robot`

Total: 3 | Aprovados: 3 | Reprovados: 0
[log.html](https://github.com/user-attachments/files/28527185/log.html)
[output.xml](https://github.com/user-attachments/files/28527187/output.xml)
[report.html](https://github.com/user-attachments/files/28527188/report.html)
