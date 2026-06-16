# Requisitos Funcionais (RF)

Esta página documenta os Requisitos Funcionais que descrevem as regras de negócio e os comportamentos esperados do sistema de Controle de Administração de Medicamentos para Idosos.

---

## RF1 - Cadastro de Idoso
* **Classificação:** Funcional
* **Referências:** HU1, RN1

### Descrição
O sistema deve permitir o cadastro de idosos contendo informações básicas, como nome, idade e observações médicas.

### Critério de Aceitação
| Cenário | Cadastro de idoso com sucesso |
| :--- | :--- |
| **Dado que** | O usuário está na tela de cadastro de idoso |
| **Quando** | Ele informar nome e idade válidos |
| **E** | Clicar em "Salvar" |
| **Então** | O sistema deve exibir uma mensagem de confirmação de cadastro realizado com sucesso. |

---

## RF2 - Cadastro de Medicamentos
* **Classificação:** Funcional
* **Referências:** HU2, RN2, RN5

### Descrição
O sistema deve permitir o cadastro de medicamentos associados a um idoso, incluindo nome do medicamento, dose e horário de administração.

### Critério de Aceitação
| Cenário | Cadastro de medicamento |
| :--- | :--- |
| **Dado que** | O usuário está na tela de cadastro de medicamento de um idoso |
| **Quando** | Ele informar o nome e o horário válidos |
| **E** | Clicar em "Salvar" |
| **Então** | O sistema deve exibir o novo medicamento listado no perfil do idoso correspondente. |

---

## RF3 - Registro de Administração de Medicamento
* **Classificação:** Funcional
* **Referências:** HU3, RN3, RN4

### Descrição
O sistema deve permitir que o usuário registre quando um medicamento foi administrado ao idoso.

### Critério de Aceitação
| Cenário | Registrar medicamento como tomado |
| :--- | :--- |
| **Dado que** | O usuário está visualizando a listagem de medicamentos pendentes do idoso |
| **Quando** | Ele clicar no botão "Medicamento tomado" |
| **Então** | O sistema deve atualizar o status do medicamento para "Administrado" com a data e horário atuais na tela. |

---

## RF4 - Visualização de Histórico de Medicamentos
* **Classificação:** Funcional
* **Referências:** HU4, RN6

### Descrição
O sistema deve permitir a visualização do histórico de medicamentos administrados para cada idoso cadastrado.

### Critério de Aceitação
| Cenário | Visualizar histórico |
| :--- | :--- |
| **Dado que** | Existem registros de medicamentos administrados para o idoso selecionado |
| **Quando** | O usuário acessar a tela de histórico |
| **Então** | O sistema deve exibir a lista cronológica contendo o nome dos medicamentos e suas respectivas datas e horários de administração. |

---

## RF5 - Controle de Nível de Acesso (Perfis de Usuário)
* **Classificação:** Funcional
* **Referências:** HU5, RN7

### Descrição
O sistema deve restringir as funcionalidades de alteração cadastral para administradores/supervisores, permitindo que usuários do tipo "Cuidador" apenas registrem as aplicações das doses.

### Critério de Aceitação
| Cenário | Bloqueio de acesso a funções administrativas por cuidadores |
| :--- | :--- |
| **Dado que** | O usuário está logado com o perfil de "Cuidador" |
| **Quando** | Ele tentar acessar a tela de exclusão de registros ou histórico global de auditoria |
| **Então** | O sistema deve redirecionar o usuário para uma página de erro de permissão (Acesso Negado). |

---

## RF6 - Sistema de Alertas e Notificações de Horário
* **Classificação:** Funcional
* **Referências:** HU6, RN8

### Descrição
O sistema deve emitir um alerta visual/notificação na tela principal quando um medicamento estiver dentro da janela de horário de administração pendente.

### Critério de Aceitação
| Cenário | Disparo de alerta de medicação pendente |
| :--- | :--- |
| **Dado que** | Existe um medicamento agendado cujo horário atual está dentro da janela configurada |
| **Quando** | O usuário estiver no painel central e o status da medicação ainda for "Pendente" |
| **Então** | O sistema deve destacar o card do idoso na cor vermelha e exibir uma notificação visual em tempo real. |

---

## RF7 - Exportação de Relatório Médico
* **Classificação:** Funcional
* **Referências:** HU7, RN9

### Descrição
O sistema deve permitir a exportação em formato PDF do histórico completo de medicações de um idoso para que possa ser apresentado em consultas médicas.

### Critério de Aceitação
| Cenário | Exportação de relatório com sucesso |
| :--- | :--- |
| **Dado que** | O usuário está na página de histórico de um idoso específico |
| **Quando** | Ele selecionar um período de datas válido e clicar em "Exportar PDF" |
| **Então** | O sistema deve iniciar o download do arquivo PDF estruturado contendo a lista de doses aplicadas, falhas e observações do período. |

---

## RF8 - Alerta de Baixo Estoque de Medicamentos
* **Classificação:** Funcional
* **Referências:** HU8, RN10

### Descrição
O sistema deve debitar a quantidade total de comprimidos/doses do estoque a cada confirmação de administração e alertar quando o medicamento estiver próximo do fim.

### Critério de Aceitação
| Cenário | Notificação de medicamento acabando |
| :--- | :--- |
| **Dado que** | Um medicamento possui apenas 1 unidade restante informada no estoque |
| **Quando** | O cuidador registrar a administração desta penúltima dose |
| **Então** | O sistema deve exibir na tela um aviso visual de "Estoque Crítico / Necessita de Compra". |