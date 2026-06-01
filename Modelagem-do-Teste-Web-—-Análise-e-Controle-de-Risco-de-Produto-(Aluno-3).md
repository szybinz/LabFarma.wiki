# Modelagem do Teste Web — Análise e Controle de Risco de Produto (Aluno 3)

**Tela:** Cadastro de Medicamentos (Associação)

**URL de Teste:** http://localhost:8080/medicamentos.html

**Referência FMEA / RF:** Requisito R2 (Associação de Medicamento) — Validação do ID do Idoso

**Técnica Utilizada:** Partição de Equivalência

**Tipo de Teste:** Teste de Aceite

---

## 1. Matriz de Condições e Cenários

| Condição / Regra | CT-03 | CTF-03 |
| :--- | :---: | :---: |
| ID do Idoso preenchido e válido? | Sim | Não (Vazio) |
| Demais campos obrigatórios preenchidos? | Sim | Sim |
| Resultado Esperado | Medicamento associado com sucesso | Mensagem de erro |

---

## 2. Casos de Teste Derivados

### CT-03 — Classe Válida (ID Válido)
* **Objetivo:** Associar medicamento utilizando um ID de idoso preenchido e existente.
* **Massa de Dados:** ID do Idoso: `5` | Nome: `Paracetamol` | Dosagem: `500` | Horário: `14:30`
* **Resultado Esperado:** Mensagem: `Medicamento associado com sucesso`

### CTF-03 — Classe Inválida (ID Vazio)
* **Objetivo:** Bloquear a associação quando o ID do idoso for omitido.
* **Massa de Dados:** ID do Idoso: `(vazio)` | Nome: `Paracetamol` | Dosagem: `500` | Horário: `14:30`
* **Resultado Esperado:** Mensagem: `Todos os campos (idosoId, nomeMedicamento, horario) são obrigatórios.`

---

## 3. Script de Automação — medicamentos.robot

```robot