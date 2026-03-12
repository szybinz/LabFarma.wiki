# RF1 - Cadastro de idoso
Classificação: Funcional

O sistema deve permitir o cadastro de idosos contendo informações básicas, como nome, idade e observações médicas.

Referência: HU1, RN1

## Critério de aceitação
### Cenário: Cadastro de idoso com sucesso
Dado que o usuário está na tela de cadastro de idoso
Quando ele informar nome e idade válidos
E clicar em "Salvar"
Então o sistema deve registrar o idoso
E exibir uma confirmação de cadastro realizado.

# RF2 - Cadastro de medicamentos
Classificação: Funcional

O sistema deve permitir o cadastro de medicamentos associados a um idoso, incluindo nome do medicamento, dose e horário de administração.

Referência: HU2, RN2, RN5

## Critério de aceitação
### Cenário: Cadastro de medicamento
Dado que um idoso está cadastrado no sistema
Quando o usuário cadastrar um medicamento com nome e horário
Então o sistema deve associar o medicamento ao idoso
E salvar as informações no banco de dados.

# RF3 - Registro de administração de medicamento
Classificação: Funcional

O sistema deve permitir que o usuário registre quando um medicamento foi administrado ao idoso.

Referência: HU3, RN3, RN4

## Critério de aceitação
### Cenário: Registrar medicamento como tomado
Dado que existe um medicamento cadastrado
Quando o usuário clicar em "Medicamento tomado"
Então o sistema deve registrar a data e horário
E salvar o registro no histórico.

# RF4 - Visualização de histórico de medicamentos
Classificação: Funcional

O sistema deve permitir a visualização do histórico de medicamentos administrados para cada idoso cadastrado.

Referência: HU4, RN6

## Critério de Aceitação
### Cenário: Visualizar histórico
Dado que existem registros de medicamentos administrados
Quando o usuário acessar a tela de histórico
Então o sistema deve exibir a lista de medicamentos
E suas respectivas datas e horários de administração