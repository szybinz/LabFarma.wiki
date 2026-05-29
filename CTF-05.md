# Caso de Teste: CT-05

| ID do Caso de Teste      | CT-05                                                   |
| ------------------------ | ------------------------------------------------------- |
| **Nome do Teste**        | Validação do Campo de Observações Médicas no Cadastro   |
| **Referência FMEA / RF** | Requisito R1 (Cadastro de Idoso)                        |
| **Técnica Utilizada**    | Partição de Equivalência                                |
| **Tipo de Teste**        | Teste de Aceite                                         |

---

### Pré-condições

- Usuário autenticado e com a tela de cadastro de idoso aberta.
- Os campos obrigatórios "Nome" e "Idade" já estão preenchidos com valores válidos.

### Passos de Execução

1. No campo "Observações Médicas", inserir o valor correspondente a cada classe de teste.
2. Manter os demais campos obrigatórios com valores válidos.
3. Clicar em "Salvar" para cada tentativa.

### Dados de Entrada

- **Classe Válida (Representante):** `"Hipertenso, faz uso contínuo de Losartana."` (Texto alfanumérico dentro do limite)
- **Classe Inválida 1 (Campo vazio — campo opcional sem valor padrão):** *(ausente na requisição)*
- **Classe Inválida 2 (Tamanho excessivo):** String com mais de `500` caracteres
- **Classe Válida 2 (Campo opcional preenchido com texto curto):** `"Nenhuma observação."`

### Resultado Esperado

- Para a **Classe Válida 1 e 2**, o sistema deve salvar o idoso com sucesso e exibir a confirmação de cadastro.
- Para a **Classe Inválida 1** (campo ausente), o sistema deve aceitar normalmente caso o campo seja opcional, ou retornar erro de validação caso seja obrigatório na regra de negócio.
- Para a **Classe Inválida 2** (texto excessivo), o backend deve rejeitar a requisição com mensagem indicando o limite máximo de caracteres permitido.

---

## Detalhamento dos Casos de Teste para API (JSON Payloads)

Para validar as classes descritas acima no endpoint `POST /api/idosos`, são derivados os seguintes cenários de requisição:

### CT05.1 — Classe Válida 1 (Observação com conteúdo completo)

- **Objetivo:** Inserir um texto de observação médica dentro do limite permitido.
- **Request Body (JSON):**

```json
{
  "nome": "Ana Paula Ferreira",
  "idade": 68,
  "observacoesMedicas": "Hipertenso, faz uso contínuo de Losartana."
}
```

**Resultado Esperado do Backend:** `HTTP 201 Created` — Idoso cadastrado com sucesso.

### CT05.2 — Classe Válida 2 (Observação curta)

- **Objetivo:** Inserir um texto mínimo no campo de observações.
- **Request Body (JSON):**

```json
{
  "nome": "Ana Paula Ferreira",
  "idade": 68,
  "observacoesMedicas": "Nenhuma observação."
}
```

**Resultado Esperado do Backend:** `HTTP 201 Created` — Idoso cadastrado com sucesso.

### CT05.3 — Classe Inválida 1 (Campo ausente)

- **Objetivo:** Enviar requisição sem o campo de observações para verificar se é tratado corretamente.
- **Request Body (JSON):**

```json
{
  "nome": "Ana Paula Ferreira",
  "idade": 68
}
```

**Resultado Esperado do Backend:** `HTTP 201 Created` (se campo opcional) ou `HTTP 400 Bad Request` (se campo obrigatório) — conforme regra de negócio definida.

### CT05.4 — Classe Inválida 2 (Texto acima do limite)

- **Objetivo:** Enviar uma string com mais de 500 caracteres para verificar a rejeição por tamanho.
- **Request Body (JSON):**

```json
{
  "nome": "Ana Paula Ferreira",
  "idade": 68,
  "observacoesMedicas": " Teste genérico de caracteres - Lorem ipsum dolor sit amet, consectetur adipiscing elit. Sed do eiusmod tempor incididunt ut labore et dolore magna aliqua. Ut enim ad minim veniam, quis nostrud exercitation ullamco laboris nisi ut aliquip ex ea commodo consequat. Duis aute irure dolor in reprehenderit in voluptate velit esse cillum dolore eu fugiat nulla pariatur. Excepteur sint occaecat cupidatat non proident, sunt in culpa qui officia deserunt mollit anim id est laborum."
}
```

**Resultado Esperado do Backend:** `HTTP 400 Bad Request` — O campo de observações excede o limite de caracteres permitido.
