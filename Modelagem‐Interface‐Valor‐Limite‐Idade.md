# Modelagem do Teste Web — Análise de Valor Limite na Idade do Idoso (Sofia Belém)

Tela: `Cadastrar Idoso`
URL de Teste: `http://127.0.0.1:5500/idosos.html`
Técnica Utilizada: Análise de Valor Limite

## Tabela de Valor Limite

| Caso     | Idade | Resultado Esperado |
|----------|-------|--------------------|
| CT-S02.1 | 49    | Erro: idade mínima 50 anos |
| CT-S02.2 | 50    | Idoso cadastrado com sucesso |
| CT-S02.3 | 51    | Idoso cadastrado com sucesso |
| CT-S02.4 | abc   | Erro: idade inválida |

## Casos de Teste Derivados

### CT-S02.1 — Idade abaixo do limite (49)
Nome: `Maria Silva` | Idade: `49`

Resultado esperado: Sistema exclusivo para gerenciamento de idosos (Idade mínima: 50 anos).

### CT-S02.2 — Idade exatamente no limite (50)
Nome: `Maria Silva` | Idade: `50`

Resultado esperado: Idoso cadastrado com sucesso.

### CT-S02.3 — Idade acima do limite (51)
Nome: `Maria Silva` | Idade: `51`

Resultado esperado: Idoso cadastrado com sucesso.

### CT-S02.4 — Idade com texto
Nome: `Maria Silva` | Idade: `abc`

Resultado esperado: Idade inválida ou fora do escopo permitido.

## Script de Automação — CT-Sofia-02-Idade.robot

```plain
*** Settings ***
Library    SeleniumLibrary
Suite Setup       Abrir Navegador
Suite Teardown    Fechar Navegador

*** Variables ***
${URL}        http://127.0.0.1:5500/idosos.html
${BROWSER}    chrome

*** Test Cases ***
CT-S02.1 - Idade Abaixo Do Limite
    Input Text      id=nome      Maria Silva
    Input Text      id=idade     49
    Click Button    id=btnSalvar
    Wait Until Page Contains    Sistema exclusivo para gerenciamento de idosos (Idade mínima: 50 anos).

CT-S02.2 - Idade Exatamente No Limite
    Input Text      id=nome      Maria Silva
    Input Text      id=idade     50
    Click Button    id=btnSalvar
    Wait Until Page Contains    Idoso cadastrado com sucesso

CT-S02.3 - Idade Acima Do Limite
    Input Text      id=nome      Maria Silva
    Input Text      id=idade     51
    Click Button    id=btnSalvar
    Wait Until Page Contains    Idoso cadastrado com sucesso

CT-S02.4 - Idade Com Texto
    Input Text      id=nome      Maria Silva
    Input Text      id=idade     abc
    Click Button    id=btnSalvar
    Wait Until Page Contains    Idade inválida ou fora do escopo permitido.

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
| CT-S02.1 | Sistema exclusivo para gerenciamento de idosos (Idade mínima: 50 anos). | Sistema exclusivo para gerenciamento de idosos (Idade mínima: 50 anos). | Aprovado |
| CT-S02.2 | Idoso cadastrado com sucesso | Idoso cadastrado com sucesso | Aprovado |
| CT-S02.3 | Idoso cadastrado com sucesso | Idoso cadastrado com sucesso | Aprovado |
| CT-S02.4 | Idade inválida ou fora do escopo permitido. | Idade inválida ou fora do escopo permitido. | Aprovado |

### Arquivos de Evidência

| Arquivo | Descrição | Link |
|---|---|---|
| log.html | Log detalhado | https://github.com/user-attachments/files/28527322/log.html |
| output.xml | Resultado bruto | https://github.com/user-attachments/files/28527323/output.xml |
| report.html | Resumo executivo | https://github.com/user-attachments/files/28527324/report.html |

Comando: `python -m robot -d tests/results tests/ui/CT-Sofia-02-Idade.robot`

Total: 4 | Aprovados: 4 | Reprovados: 0
[log.html](https://github.com/user-attachments/files/28527322/log.html)
[output.xml](https://github.com/user-attachments/files/28527323/output.xml)
[report.html](https://github.com/user-attachments/files/28527324/report.html)
