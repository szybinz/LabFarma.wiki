# Modelagem do teste web - Cadastro de Idoso com Limite de Idade (Vinicius Leal Duarte)

**Tela:** `Cadastro de idoso`  
**URL de Teste:** `http://127.0.0.1:5500/idosos.html`  
**Referência FMEA / RF:** Requisito R1 (Cadastro de idoso) — Validação de idade mínima (50 anos)  
**Técnica Utilizada:** Análise de Valor de Borda  
**Tipo de Teste:** Teste de aceite  

## 1. Matriz de condições e cenários (Análise base)

| Condição / Regra | CT06.1 | CT06.2 | CT06.3 |
| :--- | :---: | :---: | :---: |
| **Valor da Idade Testado** | 49 (Abaixo da borda) | 50 (Exatamente na borda) | 51 (Acima da borda) |
| **Demais campos obrigatórios válidos?** | S | S | S |
| **Resultado Esperado** | Erro: Idade mínima 50 anos | Cadastro realizado | Cadastro realizado |

---

## 2. Casos de teste derivados

### CT06.1 — Borda Inválida (Abaixo do limite)
* **Objetivo:** Inserir uma idade imediatamente inferior ao limite permitido.
* **Massa de Dados:** Nome: `Cláudio Ferreira` | Idade: `49`
* **Resultado Esperado:** Rejeição com a mensagem de erro (cor vermelha): `"Sistema exclusivo para gerenciamento de idosos (Idade mínima: 50 anos)."`

### CT06.2 — Borda Válida (No limite exato de corte)
* **Objetivo:** Inserir a idade exata da fronteira para garantir a inclusão.
* **Massa de Dados:** Nome: `Cláudio Ferreira` | Idade: `50`
* **Resultado Esperado:** Idoso cadastrado com sucesso (mensagem na cor verde).

### CT06.3 — Borda Válida (Acima do limite)
* **Objetivo:** Inserir uma idade imediatamente superior ao limite permitido.
* **Massa de Dados:** Nome: `Cláudio Ferreira` | Idade: `51`
* **Resultado Esperado:** Idoso cadastrado com sucesso (mensagem na cor verde).

---

## 3. Script de automação — `idosos_idade.robot`

```robot
*** Settings ***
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
CT06.1 - Deve rejeitar cadastro de usuário com 49 anos
    Dado que o usuário informa a idade    49
    E preenche o nome com um valor válido
    Quando solicitar o salvamento
    Então o sistema deve apresentar a mensagem de erro       Sistema exclusivo para gerenciamento de idosos (Idade mínima: 50 anos).

CT06.2 - Deve realizar cadastro de usuário com exatos 50 anos
    Dado que o usuário informa a idade    50
    E preenche o nome com um valor válido
    Quando solicitar o salvamento
    Então o sistema deve apresentar a mensagem de sucesso    Idoso cadastrado com sucesso

CT06.3 - Deve realizar cadastro de usuário com 51 anos
    Dado que o usuário informa a idade    51
    E preenche o nome com um valor válido
    Quando solicitar o salvamento
    Então o sistema deve apresentar a mensagem de sucesso    Idoso cadastrado com sucesso

*** Keywords ***
Dado que o usuário acessa a tela de cadastro de idosos
    Open Browser    ${URL}    ${BROWSER}
    Maximize Browser Window

Dado que o usuário informa a idade
    [Arguments]    ${idade}
    Reload Page
    Input Text     ${INPUT_IDADE}    ${idade}

E preenche o nome com um valor válido
    Input Text     ${INPUT_NOME}     Cláudio Ferreira
    Input Text     ${TXT_OBS}        Nenhuma observação relevante.

Quando solicitar o salvamento
    Click Button   ${BOTAO_SALVAR}

Então o sistema deve apresentar a mensagem de sucesso
    [Arguments]    ${mensagem_esperada}
    Wait Until Element Is Visible    ${MENSAGEM}    timeout=5s
    Element Text Should Be           ${MENSAGEM}    ${mensagem_esperada}
    ${style_atual}=                  Get Element Attribute    ${MENSAGEM}    style
    Should Contain                   ${style_atual}    color: green;

Então o sistema deve apresentar a mensagem de erro
    [Arguments]    ${mensagem_esperada}
    Wait Until Element Is Visible    ${MENSAGEM}    timeout=5s
    Element Text Should Be           ${MENSAGEM}    ${mensagem_esperada}
    ${style_atual}=                  Get Element Attribute    ${MENSAGEM}    style
    Should Contain                   ${style_atual}    color: red;

E fecha o navegador
    Close Browser
```

## 4. Relatório de execução de testes — UI Idosos CT-06

### Ambiente de testes
* Ferramenta: Robot Framework + SeleniumLibrary
* Navegador: Chrome
* URL: http://127.0.0.1:5500/idosos.html
* Data de execução: 01/06/2026

### Tabela de resultados

| Caso de Teste | Resultado Esperado | Resultado Obtido | Status |
| -- | -- | -- | -- |
| CT06.1 | Erro de idade mínima bloqueado | Erro de idade mínima bloqueado | Aprovado |
| CT06.2 | Idoso cadastrado com sucesso | Idoso cadastrado com sucesso | Aprovado |
| CT06.3 | Idoso cadastrado com sucesso | Idoso cadastrado com sucesso | Aprovado |

### Arquivos de evidência da execução
| Arquivo | Descrição | Link |
| -- | -- | -- |
| log.html | Log detalhado da execução dos testes | [log.html](https://github.com/user-attachments/files/28487901/log.html) |
| output.xml | Resultado bruto da execução dos testes | [output.xml](https://github.com/user-attachments/files/28487908/output.xml) |
| report.html | Resumo executivo da execução dos testes | [report.html](https://github.com/user-attachments/files/28487910/report.html) |

### Comando de execução utilizado
`python -m robot idosos_idade.robot`

### Resumo
Total de testes: 3 | Aprovados: 3 | Reprovados: 0

### Conclusão
Os testes automatizados apresentaram conformidade total com o comportamento esperado da aplicação, validando corretamente as fronteiras da regra de negócio (idade mínima de 50 anos) e bloqueando valores inferiores com a cor e mensagem esperadas.
