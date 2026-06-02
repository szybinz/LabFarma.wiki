# Modelagem do Teste Web — Cadastro de Idoso (Validação de Tipagem) - (Vinicius Leal Duarte)

**Tela:** `Cadastro de Idoso`  
**URL de Teste:** `http://127.0.0.1:5500/idosos.html` (teste realizado utilizando live server)  
**Referência FMEA / RF:** Requisito R1 (Cadastro de idoso) — Proteção contra dados não numéricos  
**Técnica Utilizada:** Particionamento de Equivalência (Classes de Tipagem)  
**Tipo de Teste:** Teste de aceite  

## 1. Matriz de condições e cenários (Análise base)

| Condição / Regra | CT01 (Tipagem Inválida) | CT02 (Tipagem Válida) |
| :--- | :---: | :---: |
| **O campo idade recebeu caracteres alfabéticos?** | S (Input via teclado) | N (Apenas números) |
| **Resultado Esperado** | Idade inválida | Cadastro realizado |

---

## 2. Casos de Teste Derivados

### CT01 — Tipagem Inválida (Letras onde há números)
* **Nome:** Cláudio Ferreira | **Idade:** cinquenta
* **Resultado Esperado:** Idade inválida ou fora do escopo permitido.

### CT02 — Tipagem Válida (Apenas números)
* **Nome:** Cláudio Ferreira | **Idade:** 60
* **Resultado Esperado:** Idoso cadastrado com sucesso

---

## 3. Script de Automação — `idosos_tipagem.robot`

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
${BOTAO_SALVAR}   id=btnSalvar
${MENSAGEM}       id=mensagemErroSucesso

*** Test Cases ***
CT01 - Deve rejeitar idade contendo caracteres alfabéticos
    Dado que o usuário acessa a tela de cadastro de idosos
    E informa o nome    Cláudio Ferreira
    E informa a idade    cinquenta
    Quando solicitar o salvamento
    Então o sistema deve apresentar a mensagem    Idade inválida ou fora do escopo permitido.

CT02 - Deve realizar cadastro com tipagem numérica correta
    Dado que o usuário acessa a tela de cadastro de idosos
    E informa o nome    Cláudio Ferreira
    E informa a idade    60
    Quando solicitar o salvamento
    Então o sistema deve apresentar a mensagem    Idoso cadastrado com sucesso

*** Keywords ***
Dado que o usuário acessa a tela de cadastro de idosos
    Go To    ${URL}
    Maximize Browser Window

E informa o nome
    [Arguments]    ${nome}
    Input Text     ${INPUT_NOME}    ${nome}

E informa a idade
    [Arguments]    ${idade}
    Input Text     ${INPUT_IDADE}   ${idade}

Quando solicitar o salvamento
    Click Button   ${BOTAO_SALVAR}

Então o sistema deve apresentar a mensagem
    [Arguments]    ${mensagem_esperada}
    Wait Until Element Is Visible    ${MENSAGEM}    timeout=5s
    Element Text Should Be           ${MENSAGEM}    ${mensagem_esperada}

E fecha o navegador
    Close Browser
```

## 4. Relatório de Execução de Testes — UI Idosos

### Ambiente de Testes
* **Ferramenta:** Robot Framework + SeleniumLibrary
* **Navegador:** Chrome
* **URL:** http://127.0.0.1:5500/idosos.html
* **Data de execução:** 01/06/2026

| Caso de Teste | Resultado Esperado | Resultado Obtido | Status |
| -- | -- | -- | -- |
| CT01 | Idade inválida ou fora do escopo permitido. | Idade inválida ou fora do escopo permitido. | Aprovado |
| CT02 | Idoso cadastrado com sucesso | Idoso cadastrado com sucesso | Aprovado |

### Arquivos de Evidência da Execução

| Arquivo | Descrição | Link |
| -- | -- | -- |
| log.html | Log detalhado da execução dos testes | [log.html](https://github.com/user-attachments/files/28488379/log.html) |
| output.xml | Resultado bruto da execução dos testes | [output.xml](https://github.com/user-attachments/files/28488373/output.xml) |
| report.html | Resumo executivo da execução dos testes | [report.html](https://github.com/user-attachments/files/28488353/report.html) |

### Comando de execução utilizado
`python -m robot idosos_tipagem.robot`

### Resumo
Total de testes: 2 | Aprovados: 2 | Reprovados: 0

### Conclusão
Os testes executados validaram a integridade do input da idade, garantindo que o sistema rejeita strings de texto e processa apenas valores numéricos, mantendo a consistência dos dados do usuário.
