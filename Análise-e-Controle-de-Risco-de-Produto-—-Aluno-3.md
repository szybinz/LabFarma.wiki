<html>
<body>
<!--StartFragment--><p data-pm-slice="1 1 []"><strong>Tela:</strong> Cadastro de Medicamentos (Associação)</p><p><strong>URL de Teste:</strong> http://localhost:8080/medicamentos.html</p><p><strong>Referência FMEA / RF:</strong> Requisito R2 (Associação de Medicamento) — Validação do ID do Idoso</p><p><strong>Técnica Utilizada:</strong> Partição de Equivalência</p><p><strong>Tipo de Teste:</strong> Teste de Aceite</p><h3>1. Matriz de condições e cenários (Análise base)</h3>
Condição / Regra | CT-03 | CTF-03
-- | -- | --
ID do Idoso preenchido e válido? | Sim | Não (Vazio)
Demais campos obrigatórios preenchidos? | Sim | Sim
Resultado esperado | Medicamento associado com sucesso | Mensagem de erro

<h4>Comando de execução utilizado</h4><p><code>py -m robot medicamentos.robot</code></p><h4>Resumo</h4><p>Total de testes: 2 | Aprovados: 2 | Reprovados: 0</p><h4>Conclusão</h4><p>Os testes automatizados foram executados com sucesso total de acordo com as regras de negócio da aplicação. O sistema impediu corretamente o cadastro com o ID em branco e permitiu a associação com os dados corretos conforme a técnica de partição de equivalência aplicada.</p><!--EndFragment-->
</body>
</html>Tela: Cadastro de Medicamentos (Associação)

URL de Teste: http://localhost:8080/medicamentos.html

Referência FMEA / RF: Requisito R2 (Associação de Medicamento) — Validação do ID do Idoso

Técnica Utilizada: Partição de Equivalência

Tipo de Teste: Teste de Aceite

1. Matriz de condições e cenários (Análise base)

Condição / Regra

CT-03

CTF-03

ID do Idoso preenchido e válido?

Sim

Não (Vazio)

Demais campos obrigatórios preenchidos?

Sim

Sim

Resultado esperado

Medicamento associado com sucesso

Mensagem de erro

2. Casos de teste derivados

CT-03 — Classe Válida (ID Válido)

Objetivo: Associar medicamento utilizando um ID de idoso preenchido e existente.

Massa de Dados: ID do Idoso: 5 | Nome do Medicamento: Paracetamol | Dosagem: 500 | Horário: 14:30

Resultado Esperado: Mensagem: "Medicamento associado com sucesso"

CTF-03 — Classe Inválida (ID Vazio)

Objetivo: Bloquear a associação quando o ID do idoso for omitido.

Massa de Dados: ID do Idoso: (vazio) | Nome do Medicamento: Paracetamol | Dosagem: 500 | Horário: 14:30

Resultado Esperado: Mensagem de erro: "Todos os campos (idosoId, nomeMedicamento, horario) são obrigatórios."

3. Script de automação — medicamentos.robot

*** Settings ***
Library    SeleniumLibrary
Suite Setup       Dado que o usuário acessa a tela de associação de medicamentos
Suite Teardown    E fecha o navegador

*** Variables ***
${URL}                    http://localhost:8080/medicamentos.html
${BROWSER}                chrome
${INPUT_IDOSO_ID}         id=idosoId
${INPUT_NOME}             id=nomeMedicamento
${INPUT_DOSAGEM}          id=dosagem
${INPUT_HORARIO}          id=horario
${BOTAO_ASSOCIAR}         id=btnAssociar
${MENSAGEM}               id=mensagemMedicamento

*** Test Cases ***
CT03 - Deve associar medicamento com ID de idoso válido
    Dado que o usuário informa o id do idoso    5
    E informa o nome do medicamento    Paracetamol
    E informa a dosagem    500
    E informa o horario    14:30
    Quando solicitar a associação
    Então o sistema deve apresentar a mensagem    Medicamento associado com sucesso

CTF03 - Deve bloquear associação com ID de idoso vazio
    Dado que o usuário informa o id do idoso    ${EMPTY}
    E informa o nome do medicamento    Paracetamol
    E informa a dosagem    500
    E informa o horario    14:30
    Quando solicitar a associação
    Então o sistema deve apresentar a mensagem    Todos os campos (idosoId, nomeMedicamento, horario) são obrigatórios.

*** Keywords ***
Dado que o usuário acessa a tela de associação de medicamentos
    Open Browser    ${URL}    ${BROWSER}
    Maximize Browser Window

Dado que o usuário informa o id do idoso
    [Arguments]    ${id}
    Input Text    ${INPUT_IDOSO_ID}    ${id}

E informa o nome do medicamento
    [Arguments]    ${nome}
    Input Text    ${INPUT_NOME}    ${nome}

E informa a dosagem
    [Arguments]    ${dosagem}
    Input Text    ${INPUT_DOSAGEM}    ${dosagem}

E informa o horario
    [Arguments]    ${horario}
    Input Text    ${INPUT_HORARIO}    ${horario}

Quando solicitar a associação
    Click Button    ${BOTAO_ASSOCIAR}

Então o sistema deve apresentar a mensagem
    [Arguments]    ${mensagem_esperada}
    Element Text Should Be    ${MENSAGEM}    ${mensagem_esperada}

E fecha o navegador
    Close Browser


4. Relatório de Execução de Testes — UI Medicamentos

Ambiente de testes

Ferramenta: Robot Framework + SeleniumLibrary

Navegador: Chrome

Data de execução: 31/05/2026

Tabela de resultados

Caso de Teste

Resultado Esperado

Resultado Obtido

Status

CT-03

Medicamento associado com sucesso

Medicamento associado com sucesso

Aprovado

CTF-03

Todos os campos (idosoId, nomeMedicamento, horario) são obrigatórios.

Todos os campos (idosoId, nomeMedicamento, horario) são obrigatórios.

Aprovado

Arquivos de evidência da execução

Arquivo

Descrição

Link

[log.html](https://github.com/szybinz/LabFarma/wiki/An%C3%A1lise-e-Controle-de-Risco-de-Produto-%E2%80%94-Aluno-3/log.html)

Log detalhado passo a passo da execução dos testes

log.html

[output.xml](https://github.com/szybinz/LabFarma/wiki/An%C3%A1lise-e-Controle-de-Risco-de-Produto-%E2%80%94-Aluno-3/output.xml)

Resultado bruto gerado pela execução do Robot

output.xml

[report.html](https://github.com/szybinz/LabFarma/wiki/An%C3%A1lise-e-Controle-de-Risco-de-Produto-%E2%80%94-Aluno-3/report.html)

Resumo visual do resultado dos testes executados

report.html

Comando de execução utilizado

py -m robot medicamentos.robot

Resumo

Total de testes: 2 | Aprovados: 2 | Reprovados: 0

Conclusão

Os testes automatizados foram executados com sucesso total de acordo com as regras de negócio da aplicação. O sistema impediu corretamente o cadastro com o ID em branco e permitiu a associação com os dados corretos conforme a técnica de partição de equivalência aplicada.