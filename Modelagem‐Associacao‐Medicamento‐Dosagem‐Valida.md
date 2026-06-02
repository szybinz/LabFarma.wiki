# Modelagem do Teste Web - Associação de Medicamento com Dosagem Válida - (Vinicius Leal Duarte)

**Tela:** `Associação de Medicamento`  
**URL de Teste:** `http://127.0.0.1:5500/medicamentos.html`  
**Referência FMEA / RF:** Requisito R2 (Medicamentos) — Validação de valor numérico maior que zero  
**Técnica Utilizada:** Particionamento de Equivalência  
**Tipo de Teste:** Teste de aceite  

## 1. Matriz de condições e cenários (Análise base)

| Condição / Regra | CT01 (P1) | CT02 (P2) |
| :--- | :---: | :---: |
| **A dosagem informada é estritamente maior que zero?** | N (Ex: 0) | S (Ex: 500) |
| **Demais campos obrigatórios válidos?** | S | S |
| **Resultado Esperado** | Erro: Dosagem deve ser maior que zero | Associação realizada |

---

## 2. Casos de teste derivados

### CT01 — Partição Inválida (P1: Valor <= 0)
* **Objetivo:** Validar o bloqueio do sistema ao tentar registrar um medicamento com dosagem zero.
* **Massa de Dados:** Dosagem: `0`
* **Resultado Esperado:** Rejeição com a mensagem: `"A dosagem deve ser maior que zero."`

### CT02 — Partição Válida (P2: Valor > 0)
* **Objetivo:** Validar o registro bem-sucedido com uma dosagem válida de partição aceita.
* **Massa de Dados:** Dosagem: `500`
* **Resultado Esperado:** Mensagem de sucesso: `"Medicamento associado com sucesso"`

---

## 3. Script de automação — `medicamentos_dosagem.robot`

```robot
*** Settings ***
Library           SeleniumLibrary

Suite Setup       Dado que o usuário acessa a tela de associação de medicamentos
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
CT01 - Deve rejeitar dosagem igual ou menor que zero (P1)
    Dado que o usuário informa a dosagem    0
    E preenche os demais campos obrigatórios com valores válidos
    Quando solicitar a associação
    Então o sistema deve apresentar a mensagem da partição    A dosagem deve ser maior que zero.

CT02 - Deve realizar associação com dosagem maior que zero (P2)
    Dado que o usuário informa a dosagem    500
    E preenche os demais campos obrigatórios com valores válidos
    Quando solicitar a associação
    Então o sistema deve apresentar a mensagem da partição    Medicamento associado com sucesso

*** Keywords ***
Dado que o usuário acessa a tela de associação de medicamentos
    Open Browser    ${URL}    ${BROWSER}
    Maximize Browser Window

Dado que o usuário informa a dosagem
    [Arguments]    ${dosagem}
    Reload Page
    Input Text     ${INPUT_DOSAGEM}    ${dosagem}

E preenche os demais campos obrigatórios com valores válidos
    Input Text     ${INPUT_IDOSO_ID}   101
    Input Text     ${INPUT_NOME_MED}   Paracetamol
    Input Text     ${INPUT_HORARIO}    08:00

Quando solicitar a associação
    Click Button   ${BTN_ASSOCIAR}
[log.html](https://github.com/user-attachments/files/28488096/log.html)
[output.xml](https://github.com/user-attachments/files/28488099/output.xml)


Então o sistema deve apresentar a mensagem da partição
    [Arguments]    ${mensagem_esperada}
    Wait Until Element Is Visible    ${MENSAGEM_DIV}    timeout=5s
    Element Text Should Be           ${MENSAGEM_DIV}    ${mensagem_esperada}

E fecha o navegador
    Close Browser
```

## 4. Relatório de execução de testes — UI Medicamentos

### Ambiente de testes
* Ferramenta: Robot Framework + SeleniumLibrary
* Navegador: Chrome
* URL: http://127.0.0.1:5500/medicamentos.html
* Data de execução: 01/06/2026

### Tabela de resultados

| Caso de Teste | Resultado Esperado | Resultado Obtido | Status |
| -- | -- | -- | -- |
| CT01 (Dosagem Inválida) | Alerta: Maior que zero | Alerta: Maior que zero | Aprovado |
| CT02 (Dosagem Válida) | Associação com sucesso | Associação com sucesso | Aprovado |

### Arquivos de evidência da execução
| Arquivo | Descrição | Link |
| -- | -- | -- |
| log.html | Log detalhado da execução dos testes | [log.html](https://github.com/user-attachments/files/28488102/log.html) |
| output.xml | Resultado bruto da execução dos testes | [output.xml](https://github.com/user-attachments/files/28488107/output.xml) |
| report.html | Resumo executivo da execução dos testes | [report.html](https://github.com/user-attachments/files/28488109/report.html) |

### Comando de execução utilizado
`python -m robot medicamentos_dosagem.robot`

### Resumo
Total de testes: 2 | Aprovados: 2 | Reprovados: 0

### Conclusão
Os testes foram aprovados e executados com sucesso, confirmando que o particionamento numérico para a entrada do campo de dosagem está blindando o sistema contra valores nulos ou negativos, garantindo uma associação limpa no frontend.
