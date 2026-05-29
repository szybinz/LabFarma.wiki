# Caso de Teste: CTF-04

| ID do Caso de Teste | CTF-04 |
| :--- | :--- |
| **Nome do Teste** | Rejeição de Evento sem Cuidador Autenticado |
| **Referência FMEA / RF** | Requisito R12 (Segurança da API) / Falha F11 (Acesso Anônimo a Rotas Protegidas) |
| **Técnica Utilizada** | Partição de Equivalência |
| **Tipo de Teste** | Teste de Controle / Segurança |

### Pré-condições
* API do LabFarma em execução com as rotas de eventos protegidas por Token JWT.
* O payload da requisição de inserção de dose contém dados de estrutura corretos.

### Passos de Execução
1. Enviar uma requisição de registro de dose via API contendo as credenciais de autenticação baseadas em cada classe.
2. Disparar a chamada HTTP POST para o endpoint `/api/v1/doses`.
3. Validar a resposta do servidor e o status HTTP retornado.

### Dados de Entrada
* **Classe Válida (Token Ativo):** Requisição acompanhada do cabeçalho válido `Authorization: Bearer [token_valido_cuidador]`.
* **Classe Inválida 1 (Token Ausente):** Enviar a requisição sem o cabeçalho de autorização *(ausente na requisição)*.
* **Classe Inválida 2 (Token Expirado/Inválido):** Inserir uma string corrompida ou expirada no cabeçalho JWT.

### Resultado Esperado
* **Para a Classe Válida:** O backend processa o registro de dose com sucesso e retorna o status HTTP `201 Created`.
* **Para as Classes Inválidas 1 e 2:** O middleware de segurança do backend intercepta a chamada, bloqueia qualquer alteração no banco de dados e retorna o erro com o status HTTP `401 Unauthorized`.