# Modelagem do teste web — Validação do campo de observações médicas

**Tela:** `Cadastro de idoso`  
**URL de Teste:** `http://127.0.0.1:5500/idosos.html`  
**Referência FMEA / RF:** Requisito R1 (Cadastro de Idoso) — Campo Opcional com Limite de Caracteres  
**Técnica Utilizada:** Partição de Equivalência  
**Tipo de Teste:** Teste de Aceite  

## 1. Matriz de condições e cenários (Análise base)

| Condição / Regra | CT05.1 | CT05.2 | CT05.3 | CT05.4 |
| :--- | :---: | :---: | :---: | :---: |
| **Campos obrigatórios preenchidos e válidos?** | S | S | S | S |
| **Observação preenchida dentro do limite?** | S (Completo) | S (Curto) | N (Omitido) | N (Excede 500 caract.) |
| **Resultado esperado** | Cadastro realizado | Cadastro realizado | Cadastro realizado | Mensagem de erro (Limite excedido) |

---

## 2. Casos de teste derivados

### CT05.1 — Classe válida 1 (Observação com conteúdo completo)
* **Objetivo:** Inserir um texto de observação médica dentro do limite permitido.
* **Massa de Dados:** Nome: `Ana Paula Ferreira` \| Idade: `68` \| Observações: `"Hipertenso, faz uso contínuo de Losartana."`
* **Resultado Esperado:** Idoso cadastrado com sucesso.

### CT05.2 — Classe válida 2 (Observação curta)
* **Objetivo:** Inserir um texto mínimo no campo de observações.
* **Massa de Dados:** Nome: `Ana Paula Ferreira` \| Idade: `68` \| Observações: `"Nenhuma observação."`
* **Resultado Esperado:** Idoso cadastrado com sucesso.

### CT05.3 — Classe válida 3 / Omitida (Campo ausente)
* **Objetivo:** Deixar o campo de observações vazio para verificar a opcionalidade na UI.
* **Massa de Dados:** Nome: `Ana Paula Ferreira` \| Idade: `68` \| Observações: `(vazio)`
* **Resultado Esperado:** Idoso cadastrado com sucesso.

### CT05.4 — Classe inválida 2 (Texto acima do limite)
* **Objetivo:** Enviar uma string com mais de 500 caracteres para verificar o bloqueio e mensagem de erro.
* **Massa de Dados:** Nome: `Ana Paula Ferreira` \| Idade: `68` \| Observações: Texto longo contendo mais de 500 caracteres.
* **Resultado Esperado:** Rejeição com a mensagem: `"O campo de observações excede o limite de caracteres permitido."`

---

## 3. Script de automação — `idosos.robot`

```robot
*** Settings ***
Documentation     CT-05: Validação do Campo de Observações Médicas no Cadastro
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
CT05.1 - Deve realizar cadastro com observação completa
    Dado que o usuário preenche os campos obrigatórios válidos
    E informa a observação médica    Hipertenso, faz uso contínuo de Losartana.
    Quando solicitar o salvamento
    Então o sistema deve apresentar a mensagem de sucesso    Idoso cadastrado com sucesso

CT05.2 - Deve realizar cadastro com observação curta
    Dado que o usuário preenche os campos obrigatórios válidos
    E informa a observação médica    Nenhuma observação.
    Quando solicitar o salvamento
    Então o sistema deve apresentar a mensagem de sucesso    Idoso cadastrado com sucesso

CT05.3 - Deve realizar cadastro sem preencher observação (Opcional)
    Dado que o usuário preenche os campos obrigatórios válidos
    E informa a observação médica    ${EMPTY}
    Quando solicitar o salvamento
    Então o sistema deve apresentar a mensagem de sucesso    Idoso cadastrado com sucesso

CT05.4 - Deve apresentar erro com observação acima de 500 caracteres
    Dado que o usuário preenche os campos obrigatórios válidos
    ${texto_longo}=    Set Variable    Teste genérico de caracteres - Lorem ipsum dolor sit amet, consectetur adipiscing elit. Sed do eiusmod tempor incididunt ut labore et dolore magna aliqua. Ut enim ad minim veniam, quis nostrud exercitation ullamco laboris nisi ut aliquip ex ea commodo consequat. Duis aute irure dolor in reprehenderit in voluptate velit esse cillum dolore eu fugiat nulla pariatur. Excepteur sint occaecat cupidatat non proident, sunt in culpa qui officia deserunt mollit anim id est laborum. Extra padding text to exceed limit.
    E informa a observação médica    ${texto_longo}
    Quando solicitar o salvamento
    Então o sistema deve apresentar a mensagem de erro       O campo de observações excede o limite de caracteres permitido.

*** Keywords ***
Dado que o usuário acessa a tela de cadastro de idosos
    Open Browser    ${URL}    ${BROWSER}
    Maximize Browser Window

Dado que o usuário preenche os campos obrigatórios válidos
    Reload Page
    Input Text    ${INPUT_NOME}     Ana Paula Ferreira
    Input Text    ${INPUT_IDADE}    68

E informa a observação médica
    [Arguments]    ${observacao}
    Input Text    ${TXT_OBS}    ${observacao}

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

## 4. Relatório de Execução de Testes — UI Idosos CT-05

### Ambiente de testes

* Ferramenta: Robot Framework + SeleniumLibrary

* Navegador: Chrome

* URL: http://127.0.0.1:5500/idosos.html

* Data de execução: 31/05/2026

### Tabela de resultados

Caso de Teste | Resultado Esperado | Resultado Obtido | Status
-- | -- | -- | --
CT05.1 | Idoso cadastrado com sucesso | Idoso cadastrado com sucesso | Aprovado
CT05.2 | Idoso cadastrado com sucesso | Idoso cadastrado com sucesso | Aprovado
CT05.3 | Idoso cadastrado com sucesso | Idoso cadastrado com sucesso | Aprovado
CT05.4 | O campo de observações excede o limite de caracteres permitido. | Idoso cadastrado com sucesso | Reprovado

### Arquivos de evidência da execução

Arquivo | Descrição | Link
-- | -- | -- 
log.html | Log detalhado da execução dos testes | [log.html](https://github.com/user-attachments/files/28447375/log.html)
output.xml | Resultado bruto da execução dos testes | [output.xml](https://github.com/user-attachments/files/28447380/output.xml)
report.html | Resumo executivo da execução dos testes | [report.html](https://github.com/user-attachments/files/28447387/report.html)


### Comando de execução utilizado
python -m robot idosos.robot

### Resumo
Total de testes: 4 | Aprovados: 3 | Reprovados: 1

### Conclusão
Os testes automatizados executados utilizando Robot Framework e SeleniumLibrary apresentaram conformidade em 3 dos testes porém ocorreu falha em 1 dos testes.


