# Modelagem do Teste Web — Associação de Medicamentos (Validação de Tipagem) - (Vinicius Leal Duarte)

**Tela:** `Associação de Medicamento`  
**URL de Teste:** `http://127.0.0.1:5500/medicamentos.html` (teste realizado utilizando live server)  
**Referência FMEA / RF:** Requisito R2 — Validação de integridade de entrada na Dosagem  
**Técnica Utilizada:** Particionamento de Equivalência  
**Tipo de Teste:** Teste de aceite  

## 1. Matriz de condições e cenários (Análise base)

| Condição / Regra | CT01 (Tipagem Inválida) | CT02 (Tipagem Válida) |
| :--- | :---: | :---: |
| **O campo dosagem recebeu caracteres alfabéticos?** | S (Ex: ABC) | N (Ex: 500) |
| **Resultado Esperado** | A dosagem deve ser maior que zero. | Medicamento associado com sucesso |

---

## 2. Casos de Teste Derivados

### CT01 — Letras em campo de Dosagem
* **Massa de Dados:** Idoso ID: `101` | Medicamento: `Aspirina` | Dosagem: `ABC` | Horário: `08:00`
* **Resultado Esperado:** A dosagem deve ser maior que zero. *(O navegador barra strings em input type="number" resultando em conversão nula para a regra matemática).*

### CT02 — Tipagem Numérica Correta
* **Massa de Dados:** Idoso ID: `101` | Medicamento: `Aspirina` | Dosagem: `500` | Horário: `08:00`
* **Resultado Esperado:** Medicamento associado com sucesso

---

## 3. Script de Automação — `medicamentos_tipagem.robot`

```robot
*** Settings ***
Library           SeleniumLibrary

Suite Setup       Dado que o usuário acessa a tela de medicamentos
Suite Teardown    E fecha o navegador

*** Variables ***
${URL}            [http://127.0.0.1:5500/medicamentos.html](http://127.0.0.1:5500/medicamentos.html)
${BROWSER}        chrome

${INPUT_IDOSO_ID}  id=idosoId
${INPUT_NOME_MED}  id=nomeMedicamento
${INPUT_DOSAGEM}   id=dosagem
${INPUT_HORARIO}   id=horario
${BTN_ASSOCIAR}    id=btnAssociar
${MENSAGEM_DIV}    id=mensagemMedicamento

*** Test Cases ***
CT01 - Deve rejeitar caracteres alfabéticos no campo numérico
    Dado que o usuário acessa a tela de medicamentos
    E informa a dosagem    ABC
    E preenche os demais campos com valores fixos válidos
    Quando solicitar a associação
    Então o sistema deve apresentar a mensagem    A dosagem deve ser maior que zero.

CT02 - Deve realizar associação informando valor numérico
    Dado que o usuário acessa a tela de medicamentos
    E informa a dosagem    500
    E preenche os demais campos com valores fixos válidos
    Quando solicitar a associação
    Então o sistema deve apresentar a mensagem    Medicamento associado com sucesso

*** Keywords ***
Dado que o usuário acessa a tela de medicamentos
    Go To    ${URL}
    Maximize Browser Window

Dado que o usuário informa a dosagem
    [Arguments]    ${dosagem}
    Input Text     ${INPUT_DOSAGEM}    ${dosagem}

E preenche os demais campos com valores fixos válidos
    Input Text     ${INPUT_IDOSO_ID}   101
    Input Text     ${INPUT_NOME_MED}   Aspirina
    Input Text     ${INPUT_HORARIO}    08:00

Quando solicitar a associação
    Click Button   ${BTN_ASSOCIAR}

Então o sistema deve apresentar a mensagem
    [Arguments]    ${mensagem_esperada}
    Wait Until Element Is Visible    ${MENSAGEM_DIV}    timeout=5s
    Element Text Should Be           ${MENSAGEM_DIV}    ${mensagem_esperada}

E fecha o navegador
    Close Browser
```

## 4. Relatório de Execução de Testes — UI Medicamentos

### Ambiente de Testes
* **Ferramenta:** Robot Framework + SeleniumLibrary
* **Navegador:** Chrome
* **URL:** http://127.0.0.1:5500/medicamentos.html
* **Data de execução:** 01/06/2026

| Caso de Teste | Resultado Esperado | Resultado Obtido | Status |
| -- | -- | -- | -- |
| CT01 | A dosagem deve ser maior que zero. | A dosagem deve ser maior que zero. | Aprovado |
| CT02 | Medicamento associado com sucesso | Medicamento associado com sucesso | Aprovado |

### Arquivos de Evidência da Execução

| Arquivo | Descrição | Link |
| -- | -- | -- |
| log.html | Log detalhado da execução dos testes | [log.html](https://github.com/user-attachments/files/28488445/log.html) |
| output.xml | Resultado bruto da execução dos testes | [output.xml](https://github.com/user-attachments/files/28488446/output.xml) |
| report.html | Resumo executivo da execução dos testes | [report.html](https://github.com/user-attachments/files/28488448/report.html) |

### Comando de execução utilizado
`python -m robot medicamentos_tipagem.robot`

### Resumo
Total de testes: 2 | Aprovados: 2 | Reprovados: 0

### Conclusão
O script confirmou que injeções alfabéticas no campo numérico de dosagem são interpretadas como falhas de preenchimento, barrando a associação e informando corretamente a obrigatoriedade de valor matemático positivo.

