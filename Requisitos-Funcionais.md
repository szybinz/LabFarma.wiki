# Requisitos Funcionais (RF)

Esta página documenta os Requisitos Funcionais que descrevem as regras de negócio e os comportamentos esperados do sistema de Controle de Administração de Medicamentos para Idosos.

---

## 📋 RF1 - Cadastro de Idoso
* **Classificação:** Funcional
* **Referências:** HU1, RN1

### Descrição
O sistema deve permitir o cadastro de idosos contendo informações básicas, como nome, idade e observações médicas.

### 📌 Critério de Aceitação
| Cenário | Cadastro de idoso com sucesso |
| :--- | :--- |
| **Dado que** | O usuário está na tela de cadastro de idoso |
| **Quando** | Ele informar nome e idade válidos |
| **E** | Clicar em "Salvar" |
| **Então** | O sistema deve registrar o idoso e exibir uma confirmação de cadastro realizado. |

---

## 📋 RF2 - Cadastro de Medicamentos
* **Classificação:** Funcional
* **Referências:** HU2, RN2, RN5

### Descrição
O sistema deve permitir o cadastro de medicamentos associados a um idoso, incluindo nome do medicamento, dose e horário de administração.

### 📌 Critério de Aceitação
| Cenário | Cadastro de medicamento |
| :--- | :--- |
| **Dado que** | Um idoso está cadastrado no sistema |
| **Quando** | O usuário cadastrar um medicamento com nome e horário |
| **Então** | O sistema deve associar o medicamento ao idoso e salvar as informações no banco de dados. |

---

## 📋 RF3 - Registro de Administração de Medicamento
* **Classificação:** Funcional
* **Referências:** HU3, RN3, RN4

### Descrição
O sistema deve permitir que o usuário registre quando um medicamento foi administrado ao idoso.

### 📌 Critério de Aceitação
| Cenário | Registrar medicamento como tomado |
| :--- | :--- |
| **Dado que** | Existe um medicamento cadastrado |
| **Quando** | O usuário clicar em "Medicamento tomado" |
| **Então** | O sistema deve registrar a data e horário e salvar o registro no histórico. |

---

## 📋 RF4 - Visualização de Histórico de Medicamentos
* **Classificação:** Funcional
* **Referências:** HU4, RN6

### Descrição
O sistema deve permitir a visualização do histórico de medicamentos administrados para cada idoso cadastrado.

### 📌 Critério de Aceitação
| Cenário | Visualizar histórico |
| :--- | :--- |
| **Dado que** | Existem registros de medicamentos administrados |
| **Quando** | O usuário acessar a tela de histórico |
| **Então** | O sistema deve exibir a lista de medicamentos e suas respectivas datas e horários de administração. |

---

## 📋 RF5 - Controle de Nível de Acesso (Perfis de Usuário)
* **Classificação:** Funcional
* **Referências:** HU5, RN7

### Descrição
O sistema deve restringir as funcionalidades de alteração cadastral para administradores/supervisores, permitindo que usuários do tipo "Cuidador" apenas registrem as aplicações das doses.

### 📌 Critério de Aceitação
| Cenário | Bloqueio de acesso a funções administrativas por cuidadores |
| :--- | :--- |
| **Dado que** | O usuário está logado com o perfil de "Cuidador" |
| **Quando** | Ele tentar acessar a tela de exclusão de registros ou histórico global de auditoria |
| **Então** | O sistema deve bloquear a visualização, exibir uma mensagem de erro de permissão e retornar HTTP 403. |

---

## 📋 RF6 - Sistema de Alertas e Notificações de Horário
* **Classificação:** Funcional
* **Referências:** HU6, RN8

### Descrição
O sistema deve emitir um alerta visual/notificação na tela principal quando um medicamento estiver dentro da janela de horário de administração pendente.

### 📌 Critério de Aceitação
| Cenário | Disparo de alerta de medicação pendente |
| :--- | :--- |
| **Dado que** | Existe um medicamento agendado para o horário atual |
| **Quando** | O horário do sistema atingir a janela configurada e o status ainda estiver "Pendente" |
| **Então** | O sistema deve destacar o card do idoso em vermelho no painel central e emitir uma notificação em tempo real. |

---

## 📋 RF7 - Exportação de Relatório Médico
* **Classificação:** Funcional
* **Referências:** HU7, RN9

### Descrição
O sistema deve permitir a exportação em formato PDF do histórico completo de medicações de um idoso para que possa ser apresentado em consultas médicas.

### 📌 Critério de Aceitação
| Cenário | Exportação de relatório com sucesso |
| :--- | :--- |
| **Dado que** | O usuário está na página de histórico de um idoso específico |
| **Quando** | Ele selecionar um período de datas válido e clicar em "Exportar PDF" |
| **Então** | O sistema deve gerar um documento estruturado contendo a lista de doses aplicadas, falhas e observações clínicas daquele período. |

---

## 📋 RF8 - Alerta de Baixo Estoque de Medicamentos
* **Classificação:** Funcional
* **Referências:** HU8, RN10

### Descrição
O sistema deve debitar a quantidade total de comprimidos/doses do estoque a cada confirmação de administração e alertar quando o medicamento estiver próximo do fim.

### 📌 Critério de Aceitação
| Cenário | Notificação de medicamento acabando |
| :--- | :--- |
| **Dado que** | Um medicamento possui 1 comprimido restante no estoque |
| **Quando** | O cuidador registrar a administração da penúltima dose |
| **Então** | O sistema deve decrementar o estoque para 0 e exibir um aviso de "Estoque Crítico / Necessita de Compra". |