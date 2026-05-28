# Monitoramento: Rastreabilidade

Esta página apresenta a **Matriz de Rastreabilidade** do sistema de Controle de Administração de Medicamentos para Idosos. O objetivo desta matriz é garantir o monitoramento completo do ciclo de vida do software, correlacionando os Requisitos (R) e os Modos de Falha (F) aos seus respectivos Testes de Aceite (T) e Testes de Controle de Falha (TF).

### 📋 Legenda dos Estados dos Testes
* **P:** Pendente (Planejado, mas sem código inicial)
* **C:** Em construção (Desenvolvimento do script de teste em andamento)
* **I:** Implementado (Teste escrito e pronto para rodar)
* **A:** Aprovado (Teste executado e passou com sucesso)
* **R:** Reprovado (Teste executado, mas a aplicação falhou/bug encontrado)
* **- :** Não se aplica (O teste não possui relação com o requisito ou falha)

---

## 📌 Especificação de Requisitos Monitorados (R1 a R8)

A matriz cobre os fluxos principais mapeados nos Requisitos Funcionais do sistema:

* **R1 (RF1):** Cadastro de Idoso (Nome, idade e observações médicas).
* **R2 (RF2):** Cadastro de Medicamentos (Associação do remédio, dose e horários ao idoso).
* **R3 (RF3):** Registro de Administração de Medicamento (Confirmação de dose tomada com data/hora).
* **R4 (RF4):** Visualização de Histórico de Medicamentos (Listagem de aplicações por idoso).
* **R5 (RF5):** Controle de Nível de Acesso (Perfis restritos para Cuidadores e Administradores).
* **R6 (RF6):** Sistema de Alertas e Notificações de Horário (Avisos visuais de doses pendentes).
* **R7 (RF7):** Exportação de Relatório Médico (Geração de histórico consolidado em PDF).
* **R8 (RF8):** Alerta de Baixo Estoque de Medicamentos (Baixa automatizada e aviso de fim de insumo).

---

## 📊 Matriz de Rastreabilidade

*Nota: Para garantir uma exibição perfeita e sem quebras de layout na Wiki do GitHub, a matriz foi dividida em duas seções horizontais (Cobertura de Requisitos e Cobertura de Falhas).*

### Parte 1: Cobertura de Requisitos Funcionais (R1 a R8)

Nesta seção, os **25 Testes de Aceite (T1 a T25)** validam a aderência do software aos requisitos do negócio.

| Teste | R1 | R2 | R3 | R4 | R5 | R6 | R7 | R8 |
| :---: | :-: | :-: | :-: | :-: | :-: | :-: | :-: | :-: |
| **T1** | A | - | - | - | - | - | - | - |
| **T2** | A | - | - | - | - | - | - | - |
| **T3** | I | - | - | - | - | - | - | - |
| **T4** | C | - | - | - | - | - | - | - |
| **T5** | P | - | - | - | - | - | - | - |
| **T6** | - | A | - | - | - | - | - | - |
| **T7** | - | A | - | - | - | - | - | - |
| **T8** | - | I | - | - | - | - | - | - |
| **T9** | - | C | - | - | - | - | - | - |
| **T10** | - | P | - | - | - | - | - | - |
| **T11** | - | - | A | - | - | - | - | - |
| **T12** | - | - | A | - | - | - | - | - |
| **T13** | - | - | I | - | - | - | - | - |
| **T14** | - | - | - | A | - | - | - | - |
| **T15** | - | - | - | I | - | - | - | - |
| **T16** | - | - | - | - | A | - | - | - |
| **T17** | - | - | - | - | C | - | - | - |
| **T18** | - | - | - | - | - | A | - | - |
| **T19** | - | - | - | - | - | I | - | - |
| **T20** | - | - | - | - | - | - | A | - |
| **T21** | - | - | - | - | - | - | C | - |
| **T22** | - | - | - | - | - | - | - | I |
| **T23** | - | - | - | - | - | - | - | P |
| **T24** | A | - | - | - | - | - | - | - |
| **T25** | - | A | - | - | - | - | - | - |
| **TF1 a TF25** | *Ver Parte 2* | | | | | | | |

---

### Parte 2: Cobertura dos Modos de Falha da FMEA (F1 a F25)

Nesta seção, os **25 Testes de Controle de Falha (TF1 a TF25)** garantem que os riscos técnicos listados no plano de mitigação estão sendo cobertos.

| Teste de Controle | F1 | F2 | F3 | F4 | F5 | F6 | F7 | F8 | F9 | F10 | F11 | F12 | F13 | F14 | F15 | F16 | F17 | F18 | F19 | F20 | F21 | F22 | F23 | F24 | F25 |
| :---: | :-: | :-: | :-: | :-: | :-: | :-: | :-: | :-: | :-: | :-: | :-: | :-: | :-: | :-: | :-: | :-: | :-: | :-: | :-: | :-: | :-: | :-: | :-: | :-: | :-: |
| **TF1** | A | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - |
| **TF2** | - | A | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - |
| **TF3** | - | - | A | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - |
| **TF4** | - | - | - | I | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - |
| **TF5** | - | - | - | - | A | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - |
| **TF6** | - | - | - | - | - | I | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - |
| **TF7** | - | - | - | - | - | - | C | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - |
| **TF8** | - | - | - | - | - | - | - | A | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - |
| **TF9** | - | - | - | - | - | - | - | - | I | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - |
| **TF10** | - | - | - | - | - | - | - | - | - | A | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - |
| **TF11** | - | - | - | - | - | - | - | - | - | - | I | - | - | - | - | - | - | - | - | - | - | - | - | - | - |
| **TF12** | - | - | - | - | - | - | - | - | - | - | - | A | - | - | - | - | - | - | - | - | - | - | - | - | - |
| **TF13** | - | - | - | - | - | - | - | - | - | - | - | - | I | - | - | - | - | - | - | - | - | - | - | - | - |
| **TF14** | - | - | - | - | - | - | - | - | - | - | - | - | - | I | - | - | - | - | - | - | - | - | - | - | - |
| **TF15** | - | - | - | - | - | - | - | - | - | - | - | - | - | - | C | - | - | - | - | - | - | - | - | - | - |
| **TF16** | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | A | - | - | - | - | - | - | - | - | - |
| **TF17** | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | I | - | - | - | - | - | - | - | - |
| **TF18** | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | R | - | - | - | - | - | - | - |
| **TF19** | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | I | - | - | - | - | - | - |
| **TF20** | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | A | - | - | - | - | - |
| **TF21** | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | I | - | - | - | - |
| **TF22** | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | A | - | - | - |
| **TF23** | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | A | - | - |
| **TF24** | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | I | - |
| **TF25** | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | C |