# Relatório de Execução de Testes de API - Cadastro

* **Ferramenta de Automação:** Mocha v10 / Supertest / Chai (Node.js)
* **Ambiente de Execução:** Ambiente Local (`http://localhost:8080`)
* **Data de Execução:** 28/05/2026

## 📊 Resumo dos Resultados

A suite de testes automatizados disparou as requisições contra o servidor local, simulando os comportamentos lógicos das classes válidas e inválidas mapeadas na Partição de Equivalência. O sistema respondeu com sucesso a todos os cenários.

| Caso de Teste | Descrição do Cenário | Resultado Esperado | Resultado Obtido | Status Final |
| :--- | :--- | :---: | :---: | :---: |
| **CT01** | Cadastro com dados 100% válidos (P3) | `201 Created` | `201 Created` | 🟢 Aprovado |
| **CT02** | Erro de validação: Email sem caractere `@` | `400 Bad Request` | `400 Bad Request` | 🟢 Aprovado |
| **CT03** | Erro de validação: Senha fraca/repetida | `400 Bad Request` | `400 Bad Request` | 🟢 Aprovado |
| **CT04** | Erro de validação: Data inválida/inexistente (P1) | `400 Bad Request` | `400 Bad Request` | 🟢 Aprovado |
| **CT05** | Erro de validação: Idade menor de 18 anos (P2) | `400 Bad Request` | `400 Bad Request` | 🟢 Aprovado |

---

## 📸 Evidência de Execução no Terminal

Abaixo consta a saída oficial do executor de testes Mocha no terminal do VS Code, comprovando que o interpretador Node.js validou todas as asserções em 66ms sem nenhuma quebra de contrato:

<img width="500" height="222" alt="Screenshot 2026-05-28 164155" src="https://github.com/user-attachments/assets/53a3a19c-193b-4680-be8a-9c400cc356e0" />
