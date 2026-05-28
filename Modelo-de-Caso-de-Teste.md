# Modelo de Caso de Teste (Template)

Esta página define o padrão estrutural e as diretrizes que o grupo deve seguir para a documentação de todos os casos de teste (Aceite e Controle de Falha) do sistema de Controle de Medicamentos para Idosos.

---

## 📝 Template Padrão de Caso de Teste

| ID do Caso de Teste | [Ex: CT-01 ou CTF-01] |
| :--- | :--- |
| **Nome do Teste** | [Título sucinto do que está sendo testado] |
| **Referência FMEA / RF** | [Ex: Requisito R1 / Falha F5] |
| **Técnica Utilizada** | [Partição de Equivalência / Valor de Borda / Tabela de Decisão] |
| **Tipo de Teste** | [Aceite OU Controle de Falha] |

### 🔍 Pré-condições
* [O que o sistema ou banco precisa ter antes do teste começar]

### 🚀 Passos de Execução
1. [Passo 1]
2. [Passo 2]
3. [Passo 3]

### 📊 Dados de Entrada
* [Valores exatos digitados ou enviados no payload]

### 🎯 Resultado Esperado
* [O que o sistema deve retornar/fazer caso o teste passe]

---

## 💡 Instruções de Criação (Técnicas de Caixa-Preta)

Ao modelar novos testes para as páginas filhas, certifique-se de aplicar os conceitos de engenharia de software:

1. **Partição de Equivalência:** Divida os dados em classes válidas e inválidas. Teste apenas um representante de cada classe.
2. **Análise de Valor de Borda:** Foque nos limites numéricos ou textuais (mínimo, máximo, imediatamente antes, imediatamente depois).
3. **Tabela de Decisão:** Utilize quando uma combinação de diferentes condições lógicas de entrada gerar resultados/ações diferentes no sistema.