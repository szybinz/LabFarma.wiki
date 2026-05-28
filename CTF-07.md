# Caso de Teste: CTF-07

| ID do Caso de Teste | CTF-07 |
| :--- | :--- |
| **Nome do Teste** | Proteção contra Estouro de Inteiro em ID Sequencial (IDOR) |
| **Referência FMEA / RF** | Requisito R4 / Falha F11 (Exposição de IDs sequenciais) |
| **Técnica Utilizada** | Análise de Valor de Borda |
| **Tipo de Teste** | Controle de Falha |

---

### 🔍 Pré-condições
* Existência de ao mínimo dois idosos cadastrados com IDs sequenciais distintos no banco.
* Usuário logado com perfil de "Cuidador" (sem acesso administrativo).

### 🚀 Passos de Execução
1. Autenticar como Cuidador responsável pelo idoso de ID `1`.
2. Manipular manualmente a URL ou o payload da requisição para tentar acessar o histórico do idoso de ID `2` (pertencente a outro cuidador).
3. Testar também com IDs extremos: `0`, `-1` e um valor muito alto como `999999`.

### 📊 Dados de Entrada
* **ID Válido (Pertence ao cuidador logado):** `1`
* **Borda Inválida (ID de outro paciente):** `2`
* **Borda Inválida (Abaixo do mínimo):** `0` e `-1`
* **Borda Inválida (ID inexistente):** `999999`

### 🎯 Resultado Esperado
* O acesso ao ID `1` deve funcionar normalmente.
* Qualquer tentativa de acessar IDs fora do escopo do cuidador deve retornar `403 Forbidden` ou `404 Not Found`, sem vazar nenhuma informação de outros pacientes.