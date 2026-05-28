# Documentação da API — Cadastro de Idoso

**Endpoint:** `POST /api/idosos`  
**Descrição:** Rota responsável por realizar o cadastro e a validação inicial de pacientes idosos no sistema LabFarma.
**Autenticação:** Não aplicável nesta versão inicial (Pública).

---

## 📥 Requisição (Request)

### Headers
| Key | Value | Descrição |
| :--- | :--- | :--- |
| `Content-Type` | `application/json` | Obrigatório para o envio de dados em JSON |

### Corpo da Requisição (Body - JSON)
```json
{
  "nome": "string (obrigatório)",
  "idade": "integer (obrigatório)",
  "observacoesMedicas": "string (opcional)"
}
```
📤 Respostas Cadastradas (Responses)
201 — Created (Sucesso no Cadastro)
Retornado quando todos os dados atendem aos critérios de aceitação do sistema (RF1).

```JSON
{
  "status": "sucesso",
  "mensagem": "Idoso cadastrado com sucesso",
  "dados": {
    "idIdoso": 1,
    "nome": "Roberto Silva",
    "idade": 72,
    "observacoesMedicas": "Nenhuma observação.",
    "dataCadastro": "2026-05-28T21:00:00.000Z"
  }
}
```
400 — Bad Request (Nome Obrigatório - Mitigação F2)
Retornado quando o campo nome é enviado vazio ou nulo.

```JSON
{
  "status": "erro",
  "mensagem": "O nome do idoso é obrigatório.",
  "codigoErro": "NOME_OBRIGATORIO",
  "timestamp": "2026-05-28T21:05:00.000Z"
}
```
400 — Bad Request (Idade Inválida/Texto - Mitigação F3)
Retornado quando o formato enviado no campo idade não for um número inteiro.

```JSON
{
  "status": "erro",
  "mensagem": "Idade inválida ou fora do escopo permitido.",
  "codigoErro": "IDADE_INVALIDA",
  "timestamp": "2026-05-28T21:06:00.000Z"
}
```
400 — Bad Request (Idade Fora do Escopo de Idosos)
Retornado se a idade for numericamente válida, mas inferior a 50 anos (regra de negócio do LabFarma).

```JSON
{
  "status": "erro",
  "mensagem": "Sistema exclusivo para gerenciamento de idosos (Idade mínima: 50 anos).",
  "codigoErro": "IDADE_FORA_DO_ESCOPO",
  "timestamp": "2026-05-28T21:07:00.000Z"
}
```