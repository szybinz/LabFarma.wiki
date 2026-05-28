# Caso de Teste: CTF-02

| ID do Caso de Teste | CTF-02 |
| :--- | :--- |
| **Nome do Teste** | Tratamento de Injeção de Scripts XSS no Nome |
| **Referência FMEA / RF** | Requisito R1 / Falha F2 (Campos sem sanitização) |
| **Técnica Utilizada** | Partição de Equivalência |
| **Tipo de Teste** | Controle de Falha |

---

### 🔍 Pré-condições
* Usuário autenticado na tela de cadastro de idoso.

### 🚀 Passos de Execução
1. No campo "Nome", inserir o valor correspondente a cada classe de teste.
2. Clicar em "Salvar" para cada tentativa.

### 📊 Dados de Entrada
* **Classe Válida (Representante):** `José Carlos` (Texto simples sem caracteres perigosos)
* **Classe Inválida 1 (Script HTML):** `<script>alert('xss')</script>`
* **Classe Inválida 2 (Injeção SQL):** `' OR '1'='1`
* **Classe Inválida 3 (Tag HTML simples):** `<b>Nome</b>`

### 🎯 Resultado Esperado
* A Classe Válida é aceita e salva normalmente.
* Para todas as Classes Inválidas, o middleware de sanitização do backend deve escapar ou rejeitar a entrada, impedindo qualquer execução de código e retornando HTTP 400.