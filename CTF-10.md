# Caso de Teste: CTF-10

| ID do Caso de Teste      | CTF-10                                                              |
| ------------------------ | ------------------------------------------------------------------- |
| **Nome do Teste**        | Rejeição de Horários com Intervalo Inferior ao Mínimo Entre Doses   |
| **Referência FMEA / RF** | Requisito R3 / Falha F15 (Intervalo insuficiente entre doses aceito)|
| **Técnica Utilizada**    | Análise de Valor de Borda                                           |
| **Tipo de Teste**        | Controle de Falha                                                   |

---

###  Pré-condições

- A regra de negócio define que o intervalo mínimo entre dois horários de administração do **mesmo medicamento** é de **4 horas**.
- Idoso ativo previamente selecionado.
- Usuário logado na tela de configuração de grade horária do medicamento.
- O medicamento já possui pelo menos um horário cadastrado: `08:00`.

###  Passos de Execução

1. Com o horário base de `08:00` já cadastrado, tentar adicionar um segundo horário sequencialmente com os valores de borda abaixo.
2. Clicar em "Adicionar Horário" para cada tentativa.
3. Verificar se o sistema aceita ou rejeita o horário conforme o intervalo calculado.

###  Dados de Entrada

- **Limite definido:** Intervalo mínimo de **4 horas** (240 minutos) entre doses do mesmo medicamento.
- **Borda Inválida (Imediatamente abaixo do limite):** `11:59` — intervalo de 3h59min em relação a `08:00`.
- **Borda Válida (No limite exato):** `12:00` — intervalo de exatamente 4 horas em relação a `08:00`.
- **Borda Válida (Imediatamente acima do limite):** `12:01` — intervalo de 4h01min em relação a `08:00`.

###  Resultado Esperado

- **Para `11:59`:** O sistema deve rejeitar o horário, exibindo mensagem de erro indicando que o intervalo mínimo de 4 horas entre doses não foi respeitado. A falha F15 é prevenida.
- **Para `12:00` e `12:01`:** O sistema deve aceitar o horário e adicioná-lo à grade do medicamento com sucesso.

---

##  Detalhamento do Teste de API — Análise de Valor de Borda

**Endpoint:** `POST /api/medicamentos/{medicamentoId}/horarios`  
**Horário base já cadastrado:** `08:00`  
**Campo Validado:** `horario` (intervalo mínimo entre doses)

### Mapeamento de Fronteira (Intervalo Mínimo: 4 horas)

| ID Cenário   | Horário Testado | Intervalo a partir de 08:00 | Classificação  | Resultado Esperado                      | HTTP Status     |
| ------------ | --------------- | --------------------------- | -------------- | --------------------------------------- | --------------- |
| **CTF10.1**  | `11:59`         | 3h59min                     | Borda Inválida | Erro: Intervalo mínimo não respeitado   | 400 Bad Request |
| **CTF10.2**  | `12:00`         | 4h00min                     | Borda Válida   | Horário adicionado com sucesso          | 201 Created     |
| **CTF10.3**  | `12:01`         | 4h01min                     | Borda Válida   | Horário adicionado com sucesso          | 201 Created     |

---

### JSON Payloads de Requisição

#### CTF10.1 — Horário `11:59` (Bloqueio — Intervalo abaixo do mínimo)

- **Body (JSON):**

```json
{
  "horario": "11:59"
}
```

**Resultado Esperado:** `HTTP 400 Bad Request` — O intervalo entre doses deve ser de no mínimo 4 horas. O horário `11:59` está a apenas 3h59min do horário `08:00` já cadastrado.

#### CTF10.2 — Horário `12:00` (Sucesso — No limite exato)

- **Body (JSON):**

```json
{
  "horario": "12:00"
}
```

**Resultado Esperado:** `HTTP 201 Created` — Horário adicionado com sucesso. Intervalo de exatamente 4 horas respeitado.

#### CTF10.3 — Horário `12:01` (Sucesso — Imediatamente acima do limite)

- **Body (JSON):**

```json
{
  "horario": "12:01"
}
```

**Resultado Esperado:** `HTTP 201 Created` — Horário adicionado com sucesso. Intervalo de 4h01min está dentro do permitido.
