# Caso de Teste: CTF-12

| ID do Caso de Teste | CTF-12 |
| :--- | :--- |
| **Nome do Teste** | Intercepção de Sessão e Token JWT Expirado/Inválido |
| **Referência FMEA / RF** | Requisito R5 / Falha F24 (Acesso sem permissão ao histórico) |
| **Técnica Utilizada** | Tabela de Decisão |
| **Tipo de Teste** | Controle de Falha |

---

### 🔍 Pré-condições
* Ambiente com rotas protegidas por autenticação JWT configuradas.

### 🚀 Matriz de Condições e Ações

| Condições | Regra 1 | Regra 2 | Regra 3 |
| :--- | :---: | :---: | :---: |
| Token JWT está presente na requisição? | **Não** | **Sim** | **Sim** |
| O token é válido e não expirou? | - | **Não** | **Sim** |
| **Ações / Resultados do Sistema** | | | |
| Permite acesso à rota protegida? | ❌ Nega | ❌ Nega | ✅ Permite |
| Código HTTP retornado | `401 Unauthorized` | `401 Unauthorized` | `200 OK` |
| Mensagem exibida | `Token ausente` | `Token expirado ou inválido` | Dados retornados normalmente |

### 🚀 Passos de Execução
1. Fazer uma requisição para a rota de histórico sem nenhum header de autorização (Regra 1).
2. Fazer a mesma requisição enviando um token JWT expirado ou com assinatura adulterada (Regra 2).
3. Fazer a requisição com um token válido e ativo (Regra 3).

### 🎯 Resultado Esperado
* As Regras 1 e 2 devem ser bloqueadas com `401`, sem retornar nenhum dado sensível do paciente.
* Somente a Regra 3, com token legítimo, deve receber a resposta com os dados solicitados.