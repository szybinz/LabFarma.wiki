# Caso de Teste: CTF-05

| ID do Caso de Teste      | CTF-05                                                        |
| ------------------------ | ------------------------------------------------------------- |
| **Nome do Teste**        | Bloqueio de Cadastro Duplicado de Idoso                       |
| **Referência FMEA / RF** | Requisito R1 / Falha F3 (Dados inválidos/duplicados são aceitos)|
| **Técnica Utilizada**    | Partição de Equivalência                                      |
| **Tipo de Teste**        | Controle de Falha                                             |

---

###  Pré-condições

- Usuário autenticado na tela de cadastro de idoso.
- Já existe no banco de dados um idoso previamente cadastrado com o nome **"José Antônio da Silva"** e idade **75**.

###  Passos de Execução

1. Tentar cadastrar um novo idoso com os dados de cada classe de teste abaixo.
2. Clicar em "Salvar" para cada tentativa.
3. Verificar a resposta do sistema para cada cenário.

###  Dados de Entrada

- **Classe Válida (Novo cadastro único):** Nome `"Maria das Graças Oliveira"`, Idade `70` — dados inexistentes no banco.
- **Classe Inválida 1 (Duplicata exata):** Nome `"José Antônio da Silva"`, Idade `75` — idêntico ao já cadastrado.
- **Classe Inválida 2 (Nome duplicado, idade diferente):** Nome `"José Antônio da Silva"`, Idade `80` — mesmo nome com idade diferente.

###  Resultado Esperado

- Para a **Classe Válida**, o sistema deve salvar o novo idoso com sucesso e exibir confirmação.
- Para as **Classes Inválidas**, o backend deve impedir o cadastro e retornar mensagem de erro informando que o idoso já está registrado no sistema, evitando a falha F8 (duplicidade não controlada).

---

##  Detalhamento dos Casos de Teste para API (JSON Payloads)

Endpoint: `POST /api/idosos`

### CTF05.1 — Classe Válida (Cadastro único — Sucesso)

- **Objetivo:** Confirmar que um novo idoso com dados únicos é aceito normalmente.
- **Request Body (JSON):**

```json
{
  "nome": "Maria das Graças Oliveira",
  "idade": 70,
  "observacoesMedicas": "Diabética controlada."
}
```

**Resultado Esperado do Backend:** `HTTP 201 Created` — Idoso cadastrado com sucesso.

### CTF05.2 — Classe Inválida 1 (Duplicata exata — Bloqueio)

- **Objetivo:** Verificar se o sistema rejeita o cadastro de um idoso cujo nome e idade já existem no banco.
- **Request Body (JSON):**

```json
{
  "nome": "José Antônio da Silva",
  "idade": 75,
  "observacoesMedicas": "Cardiopata."
}
```

**Resultado Esperado do Backend:** `HTTP 409 Conflict` — Idoso com esses dados já está cadastrado no sistema.

### CTF05.3 — Classe Inválida 2 (Nome duplicado com idade diferente — Bloqueio)

- **Objetivo:** Verificar se o sistema rejeita ou alerta sobre cadastro com nome já existente, independente da idade.
- **Request Body (JSON):**

```json
{
  "nome": "José Antônio da Silva",
  "idade": 80,
  "observacoesMedicas": "Novo paciente."
}
```

**Resultado Esperado do Backend:** `HTTP 409 Conflict` ou `HTTP 422 Unprocessable Entity` — Sistema alerta que o nome já existe no cadastro, prevenindo possível duplicidade e solicitando confirmação ou dados adicionais de distinção.