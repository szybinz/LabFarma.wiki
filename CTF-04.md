# Caso de Teste: CTF-04 - (Sabrina da Silva Moreira)

| ID do Caso de Teste | CTF-04 |
| :--- | :--- |
| **Nome do Teste** | Rejeição de Evento sem Cuidador Autenticado |
| **Referência FMEA / RF** | Requisito R3 (Registro de Administração) / Falha F11 (Registro salvo sem responsável) |
| **Técnica Utilizada** | Partição de Equivalência |
| **Tipo de Teste** | Teste de Controle de Falha / Segurança |

### Pré-condições
* API de registro de doses operacional.
* Dados válidos de idoso e medicamento prontos para envio.

### Definição das Classes de Equivalência e Representantes
Para a modelagem baseada no Estado da Autenticação via cabeçalho HTTP (Header), foram mapeadas as seguintes classes:

| Identificador da Classe | Definição da Classe de Equivalência | Tipo de Classe | Dado Representante (Entrada) |
| :--- | :--- | :--- | :--- |
| **CE-01** | Token de Autenticação Ativo e Válido | Válida | `Authorization: Bearer [TOKEN_JWT_VALIDO]` |
| **CE-02** | Ausência total de Token (Anônimo) | Inválida | Cabeçalho `Authorization` omitido |
| **CE-03** | Token expirado, malformado ou corrompido | Inválida | `Authorization: Bearer token_invalido_123` |

### Passos de Execução
1. Montar a requisição de registro de dose com dados válidos de dosagem, idoso e medicamento.
2. No cabeçalho da requisição (HTTP Header), aplicar a variação do token de autenticação conforme os representantes definidos na tabela de classes.
3. Enviar a requisição POST para o endpoint correspondente e avaliar a resposta do servidor.

### Dados de Entrada (Representantes)
* **Classe Válida (CE-01):** Requisição enviada com o Header `Authorization: Bearer [TOKEN_JWT_VALIDO]`.
* **Classe Inválida 1 (CE-02):** Requisição enviada sem a presença do cabeçalho `Authorization`.
* **Classe Inválida 2 (CE-03):** Requisição enviada com o Header `Authorization: Bearer token_invalido_123`.

### Resultado Esperado
* **Para a Classe Válida (CE-01):** O sistema valida o responsável através do token, salva o registro da dose atrelando o ID do cuidador no log de auditoria e retorna HTTP 201 Created.
* **Para as Classes Inválidas 1 e 2 (CE-02 e CE-03):** O backend intercepta a chamada na camada de segurança (guard), impede a gravação no banco de dados e retorna HTTP Status 401 Unauthorized, bloqueando o registro sem responsável.