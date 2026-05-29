# Caso de Teste: CTF-15

| ID do Caso de Teste      | CTF-15                                                                  |
| ------------------------ | ----------------------------------------------------------------------- |
| **Nome do Teste**        | Tratamento de Falha no Envio de Notificação Crítica de Dose             |
| **Referência FMEA / RF** | Requisito R6 / Falha F19 (Notificação crítica não enviada sem alerta)   |
| **Técnica Utilizada**    | Tabela de Decisão                                                       |
| **Tipo de Teste**        | Controle de Falha                                                        |

---

###  Pré-condições

- Ambiente configurado com idoso ativo, medicamento com dose no horário atual e cuidador com notificações habilitadas.
- Possibilidade de simular falha no serviço de envio de notificações (ex: mock de erro no provedor de push/e-mail).

###  Matriz de Condições e Ações

| Condições                                                  | Regra 1               | Regra 2                          | Regra 3                               |
| ---------------------------------------------------------- | --------------------- | -------------------------------- | ------------------------------------- |
| O serviço de envio de notificações está disponível?        | **Sim**               | **Não** (Timeout/Erro de rede)   | **Não** (Erro de rede)                |
| O número de tentativas de reenvio já atingiu o limite?     | -                     | **Não** (Abaixo de 3 tentativas) | **Sim** (Igual ou acima de 3)         |
| **Ações / Resultados do Sistema**                          |                       |                                  |                                       |
| Envia a notificação com sucesso?                           |  Sim                 |  Não (Realiza nova tentativa)   |  Não                                 |
| Registra o erro no log interno do sistema?                 | Não (Sucesso)         | Sim (Tentativa X de 3)           | Sim (Falha crítica — limite atingido) |
| Exibe alerta de falha no painel do administrador?          | Não                   | Não                              |  Sim (Alerta vermelho no painel)     |
| Status da notificação no sistema                           | `Enviada`             | `Aguardando reenvio`             | `Falha crítica — intervenção manual`  |

###  Passos de Execução

1. Simular a **Regra 1**: Com o serviço de notificação disponível, verificar o envio bem-sucedido e o status atualizado.
2. Simular a **Regra 2**: Forçar indisponibilidade do serviço de notificações antes do horário da dose (ex: via mock/stub). Verificar que o sistema tenta o reenvio automático e registra o log.
3. Simular a **Regra 3**: Manter a indisponibilidade até que o número de tentativas ultrapasse o limite de 3. Verificar se o alerta crítico é exibido no painel do administrador e se a notificação é marcada como falha crítica.

###  Resultado Esperado

- **Regra 1:** A notificação é enviada com sucesso e o status é atualizado para `Enviada` no log do sistema.
- **Regra 2:** O sistema não entrega a notificação, mas não abandona silenciosamente a operação: tenta o reenvio automático e registra cada tentativa no log interno. A falha F19 (notificação perdida sem registro) é prevenida.
- **Regra 3:** Após esgotar as tentativas, o sistema marca a notificação como `Falha crítica`, exibe um alerta visível em vermelho no painel do administrador e não realiza novas tentativas automáticas — exigindo intervenção manual para que nenhuma dose crítica passe despercebida.

---

##  Detalhamento dos Cenários por Regra

### CTF15 — Regra 1 (Serviço disponível — Envio normal)

- **Estado simulado:** Serviço de push/e-mail operacional.
- **Resultado esperado:** `HTTP 200 OK` — Notificação entregue. Log registra `status: "enviada"`.

### CTF15 — Regra 2 (Serviço indisponível — Reenvio automático em curso)

- **Estado simulado:** Mock de erro `503 Service Unavailable` no provedor de notificações. Tentativa número 1 ou 2.
- **Resultado esperado:** Sistema agenda reenvio automático após intervalo de backoff. Log registra `status: "aguardando_reenvio"` com contador de tentativas. Nenhum alerta exibido ao administrador ainda.

### CTF15 — Regra 3 (Limite de tentativas esgotado — Falha crítica)

- **Estado simulado:** Mock de erro `503 Service Unavailable` persistente. Contador de tentativas atingiu 3.
- **Resultado esperado:** Sistema para de tentar o reenvio automático. Log registra `status: "falha_critica"`. Alerta vermelho exibido no painel do administrador com os detalhes da notificação não entregue (idoso, medicamento, horário da dose), prevenindo a ocorrência da Falha F19.
