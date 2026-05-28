# Análise e Controle de Risco de Produto (FMEA)

Esta página documenta a análise **FMEA (Failure Mode and Effects Analysis)** focada exclusivamente nas características de design do software **LabFarm Web**, mitigando riscos lógicos, arquiteturais, de segurança e de consistência de dados. Foram desconsiderados aspectos puramente operacionais, de gestão ou processos fabris. A análise foi dividida igualmente entre os 5 integrantes do grupo, totalizando 25 modos de falha.

O cálculo do RPN (Número de Prioridade de Risco) segue a fórmula:
$$\text{RPN} = \text{Severidade (S)} \times \text{Ocorrência (O)} \times \text{Detecção (D)}$$

---

## 1. Tabela FMEA de Produto

| ID | Componente / Função de Software | Modo de Falha Potencial | Efeito Potencial no Sistema | S | Causa Potencial do Bug | O | Controles Atuais de Projeto | D | RPN | Ação Recomendada (Mitigação) |
| :---: | :--- | :--- | :--- | :---: | :--- | :---: | :--- | :---: | :---: | :--- |
| **F1** | Autenticação (JWT) | Token gerado sem tempo de expiração definido. | Sessões eternas ativas, permitindo sequestro de conta se o dispositivo for exposto. | **8** | Omissão do parâmetro `expiresIn` na biblioteca do backend. | **3** | Revisão de código manual simples. | **5** | **120** | Configurar expiração para 1h e implementar refresh tokens. |
| **F2** | Cadastro de Usuários | Envio de payload com injeção de scripts (XSS). | Execução de códigos maliciosos no navegador de outros gestores do LabFarm. | **9** | Falta de higienização de inputs de texto no servidor. | **4** | Filtros nativos superficiais do framework. | **4** | **144** | Adicionar middlewares de sanitização (`express-validator`). |
| **F3** | Dashboard Central | Travamento na renderização ao carregar histórico massivo. | Tela do navegador congela, impedindo o monitoramento dos indicadores. | **6** | Busca de dados sem paginação ou limites de query no banco. | **5** | Filtros de data básicos na interface. | **4** | **120** | Implementar paginação forçada (`LIMIT` e `OFFSET`) na API. |
| **F4** | Módulo de Receitas/Fórmulas | Concorrência falha ao atualizar a mesma receita. | Sobrescrita de dados lógicos, gerando fórmulas agrícolas inconsistentes. | **7** | Ausência de isolamento transacional (ACID) nas queries SQL. | **3** | Tratamento básico de erro na Promise do Node.js. | **5** | **105** | Implementar transações isoladas (`BEGIN TRANSACTION`) no banco. |
| **F5** | Controle de Lotes | Registro de data de colheita/validade retroativa. | Quebra de integridade cronológica de insumos e safras. | **6** | Falta de validação lógica no esquema de dados do backend. | **5** | Validação cosmética em HTML5 no frontend. | **3** | **90** | Inserir validação rígida de intervalo usando Zod ou Joi. |
| **F6** | Banco de Dados | Queda de conexões sob picos de acessos concorrentes. | Erro 500 para os usuários, causando indisponibilidade geral. | **8** | Pool de conexões do banco de dados mal dimensionado. | **4** | Logs básicos de erro impressos no console. | **4** | **128** | Configurar e monitorar um Connection Pool resiliente. |
| **F7** | Relatórios em PDF | Estouro de memória (Out of Memory) em relatórios longos. | Derruba a instância do servidor backend, afetando todos os usuários online. | **8** | Carregamento do dataset completo na memória RAM de uma vez. | **3** | Nenhum controle prévio. | **6** | **144** | Alterar a geração de relatórios para Streams de dados. |
| **F8** | Integração API Externa | Bloqueio ou falha de timeout ao buscar dados do clima. | Congelamento do painel ou quebra no planejamento agrícola. | **6** | Falta de timeout explícito configurado na biblioteca HTTP (Axios). | **5** | Captura genérica de erro em bloco try/catch. | **4** | **120** | Definir timeout de 5s e implementar dados em cache de fallback. |
| **F9** | Módulo de Estoque | Quantidade de insumos cadastrada com valor negativo. | Quebra lógica do balanço de sementes e defensivos. | **7** | Ausência de validação de balanço antes de decrementar item. | **3** | Máscara de entrada visual na interface gráfica. | **4** | **84** | Inserir uma constraint `CHECK (quantidade >= 0)` nas tabelas. |
| **F10** | Upload de Arquivos (Laudos) | Upload de scripts executáveis disfarçados (ex: `.exe`). | Execução de código arbitrário e sequestro do servidor de arquivos. | **9** | Validação baseada exclusivamente na extensão textual do arquivo. | **2** | Atributo `accept` configurado na tag input do HTML. | **7** | **126** | Validar os arquivos verificando os Magic Numbers do binário. |
| **F11** | Links/Rotas Internas | Exposição de IDs sequenciais na URL (ex: `/lote/10`). | Invasão e visualização de lotes alheios mudando o ID (IDOR). | **9** | Falta de validação de escopo e posse do registro na rota da API. | **4** | Ocultação estética de botões no frontend baseado em perfil. | **5** | **180** | Substituir chaves sequenciais por UUIDs e validar o dono. |
| **F12** | Notificações por E-mail | Loop infinito de envio em caso de falha de conexão SMTP. | Bloqueio do servidor por SPAM e estouro de processamento. | **5** | Ausência de teto limite de retentativas na fila de mensagens. | **4** | Monitoramento básico de falha na fila. | **3** | **60** | Utilizar filas com Dead Letter Queue (DLQ) limitadas a 3 retiras. |
| **F13** | Painel de Configurações | Perda de parâmetros ao reiniciar o contêiner/servidor. | Sistema desconfigura, resetando as regras globais do LabFarm. | **8** | Variáveis globais voláteis em memória guardando dados fixos. | **2** | Instrução manual de infraestrutura para não reiniciar. | **6** | **96** | Persistir as configurações de ambiente em tabela de banco. |
| **F14** | Módulo de Clientes | Exposição de dados de produtores na API pública sem token. | Vazamento de informações e violação direta das diretrizes da LGPD. | **9** | Rota construída sem passar pelo middleware de validação de sessão. | **3** | Proteção implementada apenas nas rotas do Frontend. | **5** | **135** | Aplicar barreira de autenticação global e centralizada na API. |
| **F15** | Responsividade Mobile | Elementos e botões sobrepostos em resoluções menores. | Produtor em campo fica impossibilitado de interagir com o app. | **5** | Uso de dimensões fixas (px) em vez de malhas fluidas (rem/%). | **6** | Verificação visual restrita à tela do desenvolvedor. | **4** | **120** | Ajustar CSS com Flexbox/Grid e testes de media queries. |
| **F16** | Consumo de CPU Backend | Loop síncrono bloqueante em processamento massivo. | Servidor trava a thread principal e para de responder requisições. | **8** | Uso de métodos síncronos pesados dentro de laços de repetição. | **3** | O sistema opera normalmente em testes locais de baixa carga. | **6** | **144** | Migrar funções complexas para assíncronas ou Worker Threads. |
| **F17** | Módulo de Auditoria | Modificação direta de logs históricos por usuário comum. | Perda completa da rastreabilidade e integridade das ações. | **7** | Endpoints de UPDATE/DELETE liberados na tabela de auditoria. | **2** | Bloqueio visual dos botões de edição na interface. | **6** | **84** | Remover permissões lógicas de escrita de mutação nesta tabela. |
| **F18** | Controle de Acesso (RBAC) | Usuário básico acessando painéis exclusivos de supervisor. | Alteração maliciosa ou indevida de parâmetros operacionais. | **8** | Verificação de privilégios feita apenas ocultando menus no React. | **4** | Validação puramente estética na interface. | **4** | **128** | Implementar verificação de papéis (Roles) em cada controller. |
| **F19** | Busca e Filtros | SQL Injection através de strings nos inputs de pesquisa. | Extração forçada de tabelas ou destruição do banco de dados. | **10** | Concatenação direta de texto para a montagem de queries SQL. | **2** | Filtros básicos de caracteres especiais no frontend. | **6** | **120** | Substituir por consultas parametrizadas obrigatoriamente. |
| **F20** | Cache do Sistema | Exibição de dados obsoletos de estoque de insumos. | Operador aplica insumo indisponível devido a leitura atrasada. | **6** | Tempo de expiração (TTL) do cache excessivamente longo. | **5** | Recomendação de atualização manual de página (F5). | **3** | **90** | Forçar invalidação ativa de cache em requisições POST/PUT. |
| **F21** | Formulários Web | Duplo envio de requisição (Double Submit) em cliques rápidos. | Duplicação desnecessária de cadastros de lotes idênticos. | **5** | Falta de bloqueio temporário do botão durante o processamento. | **6** | Varredura e exclusão manual de duplicados no banco. | **3** | **90** | Bloquear botão (`disabled={loading}`) logo no primeiro clique. |
| **F22** | Sessão de Usuário | Roubo de tokens de sessão por falta de flags protetivas. | Invasão de conta e falsificação de requisições paralelas. | **8** | Cookies gerados sem as diretivas HttpOnly e Secure configuradas. | **3** | Mecanismo padrão de cookies adotado pelo framework nativo. | **5** | **120** | Ativar obrigatoriamente `httpOnly: true` e `secure: true` no cookie. |
| **F23** | Módulo de Clima | Crash na rota devido a formato inesperado de JSON externo. | Quebra de tela geral do painel principal por erro de parseamento. | **6** | Presunção fixa de integridade da estrutura da API climática parceira. | **4** | Bloco simples de código sem verificação de propriedades. | **4** | **96** | Envolver mapeamentos de APIs de terceiros em blocos try/catch. |
| **F24** | Exportação CSV | Injeção de fórmulas de planilhas (CSV Injection). | Execução de comandos arbitrários na máquina do gestor via Excel. | **7** | Exportação direta de entradas de texto iniciando com `=`, `+`, `-`. | **3** | Validação simples de tipo de caracteres na string. | **5** | **105** | Escapar caracteres matemáticos inserindo aspas simples no dump. |
| **F25** | Consumo de API (CORS) | Configuração de CORS aberta com curinga (`*`). | Portais externos conseguem extrair dados de sessões do usuário. | **8** | Configuração padrão de ambiente de desenvolvimento levada a produção. | **3** | Funcionamento normal e sem erros nos testes locais. | **5** | **120** | Declarar explicitamente os domínios homologados nas regras do CORS. |

---

## 2. Matriz FMEA (Severidade vs Ocorrência)

Representação gráfica matricial da distribuição dos riscos lógicos mapeados no produto LabFarm Web:

▲ SEVERIDADE (S)
       │
(Alta) █ 10 │ [F19]                                  │ 
 6-10  █  9 │ [F2, F10, F11, F14]                    │ 
       █  8 │ [F1, F6, F7, F13, F16, F18, F22, F25]  │ 
       █  7 │ [F4, F9, F17, F24]                     │ 
       █  6 │ [F3, F5, F8, F20, F23]                 │ 
       ├────┼────────────────────────────────────────┼──────────────────────────────
(Baixa)█  5 │ [F12]                                  │ [F15] 
  1-5  █  4 │                                        │ [F21] 
       █  3 │                                        │ 
       █  2 │                                        │ 
       █  1 │                                        │ 
       └────┴▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄┴▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄► OCORRÊNCIA (O)
             1    2    3    4    5                    6    7    8    9    10
             ◄───────── Baixa Ocorrência (1-5) ──────►◄──────── Alta Ocorrência (6-10) ──►