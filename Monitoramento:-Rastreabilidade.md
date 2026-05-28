= Monitoramento: Rastreabilidade

A matriz de rastreabilidade foi elaborada com o objetivo de relacionar os requisitos funcionais, modos de falha e testes do sistema LabFarma.

A matriz permite acompanhar o estado de implementação e validação dos testes, garantindo cobertura dos requisitos e controle dos riscos identificados na análise FMEA.

Os estados utilizados são:

* P → Pendente
* C → Em construção
* I → Implementado
* A → Aprovado
* R → Reprovado
* * → Não se aplica

---

== Matriz de Rastreabilidade

{| class="wikitable"
! Teste
! RF1
! RF2
! RF3
! RF4
! F1
! F2
! F3
! F4
! F5
! F6
! F7
! F8
! F9
! F10

|-
| T1 – Cadastro de idoso válido

| A |
| - |
| - |
| - |
| - |
| A |
| A |
| - |
| - |
| - |
| - |
| - |
| - |
| - |

|-

| T2 – Cadastro de medicamento válido |
| ----------------------------------- |
| A                                   |
| -                                   |
| -                                   |
| -                                   |
| -                                   |
| -                                   |
| A                                   |
| A                                   |
| A                                   |
| A                                   |
| -                                   |
| -                                   |
| -                                   |

|-

| T3 – Registrar medicamento tomado |
| --------------------------------- |
| -                                 |
| A                                 |
| -                                 |
| -                                 |
| -                                 |
| -                                 |
| -                                 |
| -                                 |
| -                                 |
| -                                 |
| A                                 |
| A                                 |
| A                                 |

|-

| T4 – Visualizar histórico |
| ------------------------- |
| -                         |
| -                         |
| A                         |
| -                         |
| -                         |
| -                         |
| -                         |
| -                         |
| -                         |
| -                         |
| -                         |
| -                         |
| A                         |

|-

| TF1 – Validação de campos obrigatórios |
| -------------------------------------- |
| -                                      |
| -                                      |
| -                                      |
| -                                      |
| A                                      |
| A                                      |
| -                                      |
| -                                      |
| -                                      |
| -                                      |
| -                                      |
| -                                      |
| -                                      |

|-

| TF2 – Validação de horário inválido |
| ----------------------------------- |
| -                                   |
| -                                   |
| -                                   |
| -                                   |
| -                                   |
| -                                   |
| -                                   |
| A                                   |
| A                                   |
| -                                   |
| -                                   |
| -                                   |
| -                                   |

|-

| TF3 – Teste de duplicidade |
| -------------------------- |
| -                          |
| -                          |
| -                          |
| -                          |
| -                          |
| -                          |
| -                          |
| -                          |
| -                          |
| A                          |
| -                          |
| -                          |
| -                          |

|-

| TF4 – Persistência do registro |
| ------------------------------ |
| -                              |
| -                              |
| -                              |
| -                              |
| -                              |
| -                              |
| -                              |
| -                              |
| -                              |
| -                              |
| A                              |
| -                              |
| -                              |

|-

| TF5 – Teste de histórico |
| ------------------------ |
| -                        |
| -                        |
| A                        |
| -                        |
| -                        |
| -                        |
| -                        |
| -                        |
| -                        |
| -                        |
| -                        |
| -                        |
| A                        |
| }                        |

