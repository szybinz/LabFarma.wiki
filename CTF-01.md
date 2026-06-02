# Caso de Teste: CTF-01 (Pedro Henrique Nascimento da Silva)

| ID do Caso de Teste | CTF-01 |
| :--- | :--- |
| **Nome do Teste** | Bloqueio de Horário em Formato Inválido |
| **Referência FMEA / RF** | Requisito R2 / Modo de Falha Crítico F5 (Horário inválido é aceito)|
| **Técnica Utilizada** | Partição de Equivalência |
| **Tipo de Teste** | Controle de Falha |

## Pré-condições:

* Idoso cadastrado previamente no sistema (ex: ID 1).

* Medicamento cadastrado previamente no sistema (ex: ID 12).

* Usuário autenticado e com permissão de escrita no endpoint /api/medicamentos/horarios.

## Passos de Execução

* Configurar uma requisição HTTP POST para o endpoint de associação de grade horária.

* Inserir os IDs válidos de amarração para o idoso e o medicamento.

* No campo "horario", injetar os valores definidos nas classes de dados de entrada.

* Disparar a requisição e avaliar o comportamento da camada de validação (Regex/Middleware) do backend.

## Dados de Entrada

* Classe Válida (Representante): "14:30" (String no formato HH:MM válido de 24h)

* Classe Inválida 1 (Formato de texto puro): "tarde"

* Classe Inválida 2 (Horas estouradas): "25:00"

* Classe Inválida 3 (Minutos estourados): "08:61"

## Resultado Esperado

* Para a Classe Válida: O horário deve ser aceito, vinculado com sucesso ao medicamento e retornar HTTP Status 201 Created (ou 200 OK).

* Para as Classes Inválidas: A requisição deve ser sumariamente bloqueada na camada de controle/middleware de validação lógica por falha de correspondência de padrão (Regex). O backend deve retornar HTTP Status 400 Bad Request e não deve abrir transação ou tocar nas tabelas do banco de dados.