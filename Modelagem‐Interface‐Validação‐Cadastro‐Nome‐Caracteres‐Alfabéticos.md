# Modelagem do teste web — Cadastro de nome com caracteres alfabéticos

**Tela:** `Cadastro de idoso`  
**URL de Teste:** `http://127.0.0.1:5500/idosos.html`  
**Referência FMEA / RF:** Requisito R1 (Cadastro de idoso) — Validação de tipo de dados do nome  
**Técnica Utilizada:** Partição de equivalência  
**Tipo de Teste:** Teste de aceite  

## 1. Matriz de condições e cenários (Análise base)

| Condição / Regra | CT02.1 | CT02.2 | CT02.3 | CT02.4 |
| :--- | :---: | :---: | :---: | :---: |
| **Nome possui apenas letras e espaços?** | S | N (Números) | N (Vazio) | N (Apenas espaços) |
| **Demais campos obrigatórios válidos?** | S | S | S | S |
| **Resultado Esperado** | Cadastro realizado | Erro: Apenas caract. alfabéticos | Erro: Nome obrigatório | Erro: Nome obrigatório |

---

## 2. Casos de teste derivados

### CT02.1 — Classe válida (Texto alfabético comum)
* **Objetivo:** Inserir um nome contendo exclusivamente letras e espaços.
* **Massa de Dados:** Nome: `Maria Aparecida` \| Idade: `65`
* **Resultado Esperado:** Idoso cadastrado com sucesso.

### CT02.2 — Classe inválida 1 (Números no nome)
* **Objetivo:** Inserir caracteres numéricos no campo Nome para garantir o bloqueio.
* **Massa de Dados:** Nome: `Maria123` \| Idade: `65`
* **Resultado Esperado:** Rejeição com a mensagem: `"O nome do idoso deve conter apenas caracteres alfabéticos."`

### CT02.3 — Classe inválida 2 (Campo vazio)
* **Objetivo:** Enviar o formulário sem preencher o nome para validar a obrigatoriedade.
* **Massa de Dados:** Nome: `(vazio)` \| Idade: `65`
* **Resultado Esperado:** Rejeição com a mensagem: `"O nome do idoso é obrigatório."`

### CT02.4 — Classe inválida 3 (Apenas espaços)
* **Objetivo:** Tentar burlar a obrigatoriedade preenchendo o nome apenas com caracteres de espaço.
* **Massa de Dados:** Nome: `    ` (4 espaços) \| Idade: `65`
* **Resultado Esperado:** Rejeição com a mensagem: `"O nome do idoso é obrigatório."`

---

## 3. Script de automação — `ct_02_nome.robot`

```robot
*** Settings ***
Documentation     CT-02: Cadastro de nome com caracteres alfabéticos
Library           SeleniumLibrary

Suite Setup       Dado que o usuário acessa a tela de cadastro de idosos
Suite Teardown    E fecha o navegador

*** Variables ***
${URL}            [http://127.0.0.1:5500/idosos.html](http://127.0.0.1:5500/idosos.html)
${BROWSER}        chrome

${INPUT_NOME}     id=nome
${INPUT_IDADE}    id=idade
${TXT_OBS}        id=observacoes
${BOTAO_SALVAR}   id=btnSalvar
${MENSAGEM}       id=mensagemErroSucesso

*** Test Cases ***
CT02.1 - Deve realizar cadastro com nome alfabético comum
    Dado que o usuário informa o nome    Maria Aparecida
    E preenche os demais campos obrigatórios com valores válidos
    Quando solicitar o salvamento
    Então o sistema deve apresentar a mensagem de sucesso    Idoso cadastrado com sucesso

CT02.2 - Deve rejeitar cadastro com números no nome
    Dado que o usuário informa o nome    Maria123
    E preenche os demais campos obrigatórios com valores válidos
    Quando solicitar o salvamento
    Então o sistema deve apresentar a mensagem de erro       O nome do idoso deve conter apenas caracteres alfabéticos.

CT02.3 - Deve rejeitar cadastro com nome vazio
    Dado que o usuário informa o nome    ${EMPTY}
    E preenche os demais campos obrigatórios com valores válidos
    Quando solicitar o salvamento
    Então o sistema deve apresentar a mensagem de erro       O nome do idoso é obrigatório.

CT02.4 - Deve rejeitar cadastro com nome contendo apenas espaços
    Dado que o usuário informa o nome    ${SPACE}${SPACE}${SPACE}${SPACE}
    E preenche os demais campos obrigatórios com valores válidos
    Quando solicitar o salvamento
    Então o sistema deve apresentar a mensagem de erro       O nome do idoso é obrigatório.

*** Keywords ***
Dado que o usuário acessa a tela de cadastro de idosos
    Open Browser    ${URL}    ${BROWSER}
    Maximize Browser Window

Dado que o usuário informa o nome
    [Arguments]    ${nome}
    Reload Page
    Input Text    ${INPUT_NOME}    ${nome}

E preenche os demais campos obrigatórios com valores válidos
    Input Text    ${INPUT_IDADE}   65
    Input Text    ${TXT_OBS}       Nenhuma observação relevante.

Quando solicitar o salvamento
    Click Button    ${BOTAO_SALVAR}

Então o sistema deve apresentar a mensagem de sucesso
    [Arguments]    ${mensagem_esperada}
    Element Text Should Be    ${MENSAGEM}    ${mensagem_esperada}
    ${style_atual}=    Get Element Attribute    ${MENSAGEM}    style
    Should Contain    ${style_atual}    color: green;

Então o sistema deve apresentar a mensagem de erro
    [Arguments]    ${mensagem_esperada}
    Element Text Should Be    ${MENSAGEM}    ${mensagem_esperada}
    ${style_atual}=    Get Element Attribute    ${MENSAGEM}    style
    Should Contain    ${style_atual}    color: red;

E fecha o navegador
    Close Browser
```

