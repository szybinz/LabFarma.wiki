# Modelagem do Teste Web - Cadastro de Idoso (Pedro Henrique Nascimento da Silva)

Tela: ```Cadastro de Idoso```

URL de Teste: ```http://127.0.0.1:5500/idosos.html``` (teste realizado utilizando live server)

Condição / Regra | CT01 | CT02 | CT03 | CT04
-- | -- | -- | -- | --
R1 — Nome preenchido? | S | N | S | S
R2 — Idade preenchida? | S | S | N | S
R3 — Idade $\ge$ 50 anos? | S | S | - | N
Resultado Esperado | Cadastro realizado | Nome obrigatório | Idade inválida | Idade fora do escopo

## Casos de Teste Derivados
### CT01 - Validação da Regra R1 (Sucesso)

Nome: Roberto Silva | Idade: 72

Resultado esperado: Idoso cadastrado com sucesso.

### CT02 - Validação da Regra R1 (Falha)

Nome: (vazio) | Idade: 72

Resultado esperado: O nome do idoso é obrigatório.

### CT03 - Validação da Regra R2 (Falha)

Nome: Roberto Silva | Idade: (vazio)

Resultado esperado: Idade inválida ou fora do escopo permitido.

### CT04 - Validação da Regra R3 (Falha)

Nome: Carlos Souza | Idade: 25

Resultado esperado: Sistema exclusivo para gerenciamento de idosos (Idade mínima: 50 anos).

## 2. Script de Automação — idosos.robot 
```robot
*** Settings ***
Library    SeleniumLibrary

Suite Setup       Dado que o usuário acessa a tela de cadastro de idosos
Suite Teardown    E fecha o navegador

*** Variables ***
${URL}                 http://127.0.0.1:5500/idosos.html 
${BROWSER}             chrome

${INPUT_NOME}          id=nome
${INPUT_IDADE}         id=idade
${BOTAO_SALVAR}        id=btnSalvar
${MENSAGEM}            id=mensagemErroSucesso

*** Test Cases ***
CT01 - Deve realizar cadastro de idoso com dados válidos
    Dado que o usuário informa o nome    Roberto Silva
    E informa a idade    72
    Quando solicitar o salvamento
    Então o sistema deve apresentar a mensagem    Idoso cadastrado com sucesso

CT02 - Deve validar nome obrigatório
    Dado que o usuário informa o nome    ${EMPTY}
    E informa a idade    72
    Quando solicitar o salvamento
    Então o sistema deve apresentar a mensagem    O nome do idoso é obrigatório.

CT03 - Deve validar idade vazia
    Dado que o usuário informa o nome    Roberto Silva
    E informa a idade    ${EMPTY}
    Quando solicitar o salvamento
    Então o sistema deve apresentar a mensagem    Idade inválida ou fora do escopo permitido.

CT04 - Deve validar idade abaixo do limite permitido
    Dado que o usuário informa o nome    Carlos Souza
    E informa a idade    25
    Quando solicitar o salvamento
    Então o sistema deve apresentar a mensagem    Sistema exclusivo para gerenciamento de idosos (Idade mínima: 50 anos).

*** Keywords ***
Dado que o usuário acessa a tela de cadastro de idosos
    Open Browser    ${URL}    ${BROWSER}
    Maximize Browser Window

Dado que o usuário informa o nome
    [Arguments]    ${nome}
    Input Text    ${INPUT_NOME}    ${nome}

E informa a idade
    [Arguments]    ${idade}
    Input Text    ${INPUT_IDADE}    ${idade}

Quando solicitar o salvamento
    Click Button    ${BOTAO_SALVAR}

Então o sistema deve apresentar a mensagem
    [Arguments]    ${mensagem_esperada}
    Element Text Should Be    ${MENSAGEM}    ${mensagem_esperada}

E fecha o navegador
    Close Browser
```

## 3.Relatório de Execução de Testes — UI Idosos

Ambiente de Testes
Ferramenta: Robot Framework + SeleniumLibrary

Navegador: Edge

URL: http://127.0.0.1:5500/idosos.html

Data de execução: 31/05/2026

Caso de Teste | Resultado Esperado | Resultado Obtido | Status
-- | -- | -- | --
CT01 | Idoso cadastrado com sucesso | Idoso cadastrado com sucesso | Aprovado 
CT02 | O nome do idoso é obrigatório. | O nome do idoso é obrigatório. | Aprovado 
CT03 | Idade inválida ou fora do escopo permitido. | Idade inválida ou fora do escopo permitido. | Aprovado 
CT04 | Sistema exclusivo para idosos (Idade mínima: 50 anos). | Sistema exclusivo para idosos (Idade mínima: 50 anos). | Aprovado 

### Arquivos de Evidência da Execução

Arquivo | Descrição | Link
-- | -- | -- 
log.html | Log detalhado da execução dos testes | [log.html](https://github.com/user-attachments/files/28446426/log.html)
output.xml | Resultado bruto da execução dos testes | [output.xml](https://github.com/user-attachments/files/28446427/output.xml)
report.html | Resumo executivo da execução dos testes | [report.html](https://github.com/user-attachments/files/28446428/report.html)


### Comando de execução utilizado
python -m robot idosos.robot

### Resumo
Total de testes: 4 | Aprovados: 4 | Reprovados: 0

### Conclusão
Os testes automatizados executados utilizando Robot Framework e SeleniumLibrary apresentaram conformidade com o comportamento esperado da tela de cadastro, sem divergências entre os resultados esperados e os resultados obtidos.