<html>
<body>
<!--StartFragment--><p data-pm-slice="1 1 []"><strong>Tela:</strong> Cadastro de Medicamentos (Associação)</p><p><strong>URL de Teste:</strong> http://localhost:8080/medicamentos.html</p><p><strong>Referência FMEA / RF:</strong> Requisito R2 (Associação de Medicamento) — Validação do ID do Idoso</p><p><strong>Técnica Utilizada:</strong> Partição de Equivalência</p><p><strong>Tipo de Teste:</strong> Teste de Aceite</p><h3>1. Matriz de condições e cenários (Análise base)</h3>
Condição / Regra | CT-03 | CTF-03
-- | -- | --
ID do Idoso preenchido e válido? | Sim | Não (Vazio)
Demais campos obrigatórios preenchidos? | Sim | Sim
Resultado esperado | Medicamento associado com sucesso | Mensagem de erro

<h3>2. Casos de teste derivados</h3><h4>CT-03 — Classe Válida (ID Válido)</h4><ul><li><p><strong>Objetivo:</strong> Associar medicamento utilizando um ID de idoso preenchido e existente.</p></li><li><p><strong>Massa de Dados:</strong> ID do Idoso: <code>5</code> | Nome do Medicamento: <code>Paracetamol</code> | Dosagem: <code>500</code> | Horário: <code>14:30</code></p></li><li><p><strong>Resultado Esperado:</strong> Mensagem: "Medicamento associado com sucesso"</p></li></ul><h4>CTF-03 — Classe Inválida (ID Vazio)</h4><ul><li><p><strong>Objetivo:</strong> Bloquear a associação quando o ID do idoso for omitido.</p></li><li><p><strong>Massa de Dados:</strong> ID do Idoso: <code>(vazio)</code> | Nome do Medicamento: <code>Paracetamol</code> | Dosagem: <code>500</code> | Horário: <code>14:30</code></p></li><li><p><strong>Resultado Esperado:</strong> Mensagem de erro: "Todos os campos (idosoId, nomeMedicamento, horario) são obrigatórios."</p></li></ul><h3>3. Script de automação — medicamentos.robot</h3><pre><code>*** Settings ***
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
    Close Browser</code></pre><!--EndFragment-->
</body>
</html>