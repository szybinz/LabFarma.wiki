Tela: ```Cadastro de Idoso```

URL de Teste: ```http://localhost:3000/idosos```

Condição / Regra | CT01 | CT02 | CT03 | CT04
-- | -- | -- | -- | --
R1 — Nome preenchido? | S | N | S | S
R2 — Idade preenchida? | S | S | N | S
R3 — Idade $\ge$ 50 anos? | S | S | - | N
Resultado Esperado | Cadastro realizado | Nome obrigatório | Idade inválida | Idade fora do escopo

## Casos de Teste Derivados
### CT01 — Validação da Regra R1 (Sucesso)

Nome: Roberto Silva | Idade: 72

Resultado esperado: Idoso cadastrado com sucesso.

### CT02 — Validação da Regra R1 (Falha)

Nome: (vazio) | Idade: 72

Resultado esperado: O nome do idoso é obrigatório.

### CT03 — Validação da Regra R2 (Falha)

Nome: Roberto Silva | Idade: (vazio)

Resultado esperado: Idade inválida ou fora do escopo permitido.

### CT04 — Validação da Regra R3 (Falha)

Nome: Carlos Souza | Idade: 25

Resultado esperado: Sistema exclusivo para gerenciamento de idosos (Idade mínima: 50 anos).