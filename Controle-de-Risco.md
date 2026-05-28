# Controle de Risco

Esta página documenta as ações de controle baseadas em testes para mitigar os riscos lógicos, de consistência de dados e segurança identificados na análise FMEA do sistema de **Controle de Administração de Medicamentos para Idosos**.

Para consultar o mapeamento completo de Severidade, Ocorrência e Detecção que originou este plano, acesse a página: [Análise e Controle de Risco de Produto](LINK_DA_SUA_PAGINA_ANTERIOR_AQUI).

---

## 🛠️ Ações de Controle Baseadas em Testes

Abaixo estão detalhadas as ações de controle automatizadas e estruturadas para cada um dos 25 modos de falha mapeados no projeto.

#### Teste de Controle para F1 (Sistema não salva idoso)
* **Referência ao Modo de Falha:** F1 (RF1 - Cadastro de idoso)
* **Descrição Sucinta do Teste:** Teste de fumaça (Smoke Test) automatizado na API. O teste dispara uma requisição POST válida para `/api/idosos`. O critério de aceitação é o retorno do status HTTP `201 Created` e a confirmação de que o registro foi gerado com um ID válido.

#### Teste de Controle para F2 (Campos obrigatórios vazios são aceitos)
* **Referência ao Modo de Falha:** F2 (RF1 - Cadastro de idoso)
* **Descrição Sucinta do Teste:** Teste de validação de esquema de dados. Enviar uma requisição de cadastro omitindo propriedades obrigatórias como "nome" e "data_nascimento". O teste passa se o backend rejeitar com HTTP `400 Bad Request`.

#### Teste de Controle para F3 (Dados inválidos são aceitos)
* **Referência ao Modo de Falha:** F3 (RF1 - Cadastro de idoso)
* **Descrição Sucinta do Teste:** Teste de limite e tipo de payload. Tentar enviar strings em campos que deveriam receber formatos de data ou números complexos. O sistema deve barrar a requisição na camada de middleware antes de tocar o banco de dados.

#### Teste de Controle para F4 (Medicamento não é associado ao idoso)
* **Referência ao Modo de Falha:** F4 (RF2 - Cadastro de medicamentos)
* **Descrição Sucinta do Teste:** Teste de integridade referencial. Tentar cadastrar um medicamento enviando no corpo da requisição um `idoso_id` nulo ou inexistente. O teste valida se o banco dispara um erro de violação de Chave Estrangeira (FK).

#### Teste de Controle para F5 (Horário inválido é aceito) - *Risco Crítico*
* **Referência ao Modo de Falha:** F5 (RF2 - Cadastro de medicamentos)
* **Descrição Sucinta do Teste:** Teste unitário de validação lógica. O sistema tenta submeter strings de horários corrompidas ou impossíveis (ex: `26:00`, `12:65`, `texto`). O teste é bem-sucedido se o validador do backend bloquear o avanço da operação.

#### Teste de Controle para F6 (Sistema permite cadastro sem horário)
* **Referência ao Modo de Falha:** F6 (RF2 - Cadastro de medicamentos)
* **Descrição Sucinta do Teste:** Teste de regra de negócio (RN2). Tentar realizar o cadastro de um medicamento enviando a lista de horários vazia (`[]`). O sistema deve recusar o salvamento, exigindo pelo menos um horário válido.

#### Teste de Controle para F7 (Medicamento duplicado cadastrado)
* **Referência ao Modo de Falha:** F7 (RF2 - Cadastro de medicamentos)
* **Descrição Sucinta do Teste:** Teste de unicidade. Realizar duas requisições idênticas seguidas para cadastrar o mesmo remédio para o mesmo idoso. O backend deve identificar a duplicidade e retornar um aviso de conflito.

#### Teste de Controle para F8 (Dose não registrada) - *Risco Crítico*
* **Referência ao Modo de Falha:** F8 (RF3 - Registro de administração)
* **Descrição Sucinta do Teste:** Teste de integração de persistência. O script simula a confirmação de uma dose dada pelo cuidador. Em seguida, realiza uma consulta direta no banco de dados para garantir que o status mudou para "aplicado" de forma permanente.

#### Teste de Controle para F9 (Medicamento inexistente pode ser marcado)
* **Referência ao Modo de Falha:** F9 (RF3 - Registro de administração)
* **Descrição Sucinta do Teste:** Teste lógicos de chaves de associação (RN3). Tentar registrar um evento de administração passando um ID de medicamento aleatório que não existe no sistema. O backend deve interceptar e negar a gravação.

#### Teste de Controle para F10 (Registro salvo sem data/hora)
* **Referência ao Modo de Falha:** F10 (RF3 - Registro de administração)
* **Descrição Sucinta do Teste:** Teste de consistência temporal (RN4). Submeter o registro de uma dose sem preencher os campos de timestamp. O teste passa se o backend injetar e salvar a hora exata obtida diretamente do relógio do servidor, mitigando fraudes.

#### Teste de Controle para F11 (Registro salvo sem responsável)
* **Referência ao Modo de Falha:** F11 (RF3 - Registro de administração)
* **Descrição Sucinta do Teste:** Teste de segurança de auditoria. Submeter o registro de uma dose sem passar o ID do usuário que fez a ação. O sistema deve extrair o ID automaticamente a partir do Token JWT de sessão activa e rejeitar se não houver um.

#### Teste de Controle para F12 (Registro duplicado da dose) - *Risco Crítico*
* **Referência ao Modo de Falha:** F12 (RF3 - Registro de administração)
* **Descrição Sucinta do Teste:** Teste de interface (E2E) e concorrência. Simular via script dois cliques simultâneos no botão "Registrar Dose". O teste valida se a interface bloqueia o botão (`disabled`) após o primeiro milissegundo e se o backend ignora requisições idênticas consecutivas.

#### Teste de Controle para F13 (Histórico não carrega)
* **Referência ao Modo de Falha:** F13 (RF4 - Histórico de medicamentos)
* **Descrição Sucinta do Teste:** Teste de integração de rotas. Fazer uma chamada GET para a rota de histórico de um idoso. O teste valida se o tempo de resposta da listagem de dados está dentro do aceitável e se retorna o formato JSON esperado (`200 OK`).

#### Teste de Controle para F14 (Histórico mostra dados incorretos)
* **Referência ao Modo de Falha:** F14 (RF4 - Histórico de medicamentos)
* **Descrição Sucinta do Teste:** Teste de asserção de dados em consultas (JOINs). O teste insere dados controlados para o Idoso "A" e para o Idoso "B". Ao chamar o histórico do Idoso "A", o teste verifica se nenhum dado do Idoso "B" vazou na listagem.

#### Teste de Controle para F15 (Histórico pode ser alterado)
* **Referência ao Modo de Falha:** F15 (RF4 - Histórico de medicamentos)
* **Descrição Sucinta do Teste:** Teste de imutabilidade (RN6). Tentar disparar requisições dos métodos HTTP `PUT` ou `DELETE` contra endpoints de registros de históricos já consolidados. O sistema deve retornar o status `405 Method Not Allowed` ou `403 Forbidden`.

#### Teste de Controle para F16 (Dados não atualizam)
* **Referência ao Modo de Falha:** F16 (RF4 - Histórico de medicamentos)
* **Descrição Sucinta do Teste:** Teste de invalidação de cache. Registrar uma nova dose e chamar imediatamente a rota do histórico. O teste valida se a estratégia de cache do sistema limpa a consulta antiga e traz o dado recém-inserido sem exigir recarregamento manual (F5).

#### Teste de Controle para F17 (Sistema trava ao salvar)
* **Referência ao Modo de Falha:** F17 (RF1 - Cadastro de idoso)
* **Descrição Sucinta do Teste:** Teste de robustez de exceções. Simular uma falha de timeout em serviços internos durante o salvamento. O teste valida se os blocos estruturados de captura de erro (`try/catch`) impedem o encerramento inesperado do processo do backend.

#### Teste de Controle para F18 (Banco perde conexão durante cadastro) - *Risco Crítico*
* **Referência ao Modo de Falha:** F18 (RF2 - Cadastro de medicamentos)
* **Descrição Sucinta do Teste:** Teste de infraestrutura resiliente. Cortar momentaneamente a comunicação com o container do banco de dados no momento da chamada de uma API. O teste valida se o sistema efetua o Rollback de transações inacabadas e tenta reconectar de forma automática.

#### Teste de Controle para F19 (Sistema registra horário incorreto)
* **Referência ao Modo de Falha:** F19 (RF3 - Registro de administração)
* **Descrição Sucinta do Teste:** Teste de consistência de fuso horário. Disparar requisições simulando usuários acessando de diferentes Timezones (fusos locais). O teste garante que o backend converte e armazena de maneira padronizada em formato UTC.

#### Teste de Controle para F20 (Histórico exibe medicamento errado) - *Risco Crítico*
* **Referência ao Modo de Falha:** F20 (RF4 - Histórico de medicamentos)
* **Descrição Sucinta do Teste:** Teste automatizado de mapeamento de entidades (ORM). O script valida se o ID relacional gravado no evento mapeia exatamente o nome, dosagem e propriedades corretas da tabela de medicamentos original através de asserções rígidas.

#### Teste de Controle para F21 (Sistema aceita dosagem negativa)
* **Referência ao Modo de Falha:** F21 (RF2 - Cadastro de medicamentos)
* **Descrição Sucinta do Teste:** Teste de limite numérico. Tentar realizar a inserção de um medicamento com campo de dosagem ou quantidade igual a `0` ou `-5`. O teste passa se o validador numérico do backend acusar que os parâmetros estão fora do intervalo aceito.

#### Teste de Controle para F22 (Caracteres especiais quebram sistema)
* **Referência ao Modo de Falha:** F22 (RF1 - Cadastro de idoso)
* **Descrição Sucinta do Teste:** Teste de sanitização e injeção de scripts (XSS). Tentar cadastrar o nome de um idoso contendo tags como `<script>alert(1)</script>`. O sistema deve escapar esses caracteres ou rejeitar a entrada de forma segura.

#### Teste de Controle para F23 (Dois usuários registram mesma dose) - *Risco Crítico*
* **Referência ao Modo de Falha:** F23 (RF3 - Registro de administração)
* **Descrição Sucinta do Teste:** Teste de concorrência massiva simultânea. Dois robôs de teste tentam salvar a confirmação della mesma dose e horário no mesmo milissegundo. O mecanismo de trava do sistema (`Lock`) deve processar um e rejeitar o outro.

#### Teste de Controle para F24 (Usuário sem permissão acessa histórico) - *Risco Crítico*
* **Referência ao Modo de Falha:** F24 (RF4 - Histórico de medicamentos)
* **Descrição Sucinta do Teste:** Teste de Controle de Acesso Baseado em Papéis (RBAC). Realizar uma requisição de leitura para a rota de históricos usando uma conta não autenticada ou sem privilégios elevados. O teste é bem-sucedido se receber resposta `401` ou `403`.

#### Teste de Controle para F25 (Sistema lento no cadastro)
* **Referência ao Modo de Falha:** F25 (RF2 - Cadastro de medicamentos)
* **Descrição Sucinta do Teste:** Teste de performance de rotas simples. Disparar uma bateria de cadastros contínuos e medir o tempo de resposta do servidor. O teste falha se a média de resposta (Response Time) ultrapassar o limite aceitável de degradação da experiência.