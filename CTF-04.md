# Caso de Teste: CTF-04 - (Sabrina da Silva Moreira)

| ID do Caso de Teste | CTF-04 |
| :--- | :--- |
| **Nome do Teste** | Rejeição de Evento sem Cuidador Autenticado |
| **Referência FMEA / RF** | Requisito R3 (Registro de Administração) / Falha F11 (Registro salvo sem responsável) |
| **Técnica Utilizada** | Partição de Equivalência (Estado da Autenticação)|
| **Tipo de Teste** | Teste de Controle de Falha / Segurança |

### Pré-condições
* API de registro de doses operacional.

* Dados válidos de idoso e medicamento prontos para envio.

### Passos de Execução
* Montar a requisição de registro de dose com dados válidos de dosagem, idoso e medicamento.

* No cabeçalho da requisição (HTTP Header), aplicar a variação do token de autenticação conforme as classes de teste.

* Enviar a requisição POST para o endpoint correspondente e avaliar a resposta do servidor.

### Dados de Entrada
* Classe Válida (Representante): Requisição enviada com o Header Authorization: Bearer [TOKEN_JWT_VALIDO].

* Classe Inválida 1 (Sem Token / Anônimo): Requisição enviada sem a presença do cabeçalho Authorization.

* Classe Inválida 2 (Token Expirado/Corrompido): Requisição enviada com o Header Authorization: Bearer token_invalido_123.

### Resultado Esperado
* Para a Classe Válida: O sistema valida o responsável através do token, salva o registro da dose atrelando o ID do cuidador no log de auditoria e retorna HTTP 201 Created.

* Para as Classes Inválidas 1 e 2: O backend intercepta a chamada na camada de segurança (guard), impede a gravação no banco de dados e retorna HTTP Status 401 Unauthorized, bloqueando o registro sem responsável.