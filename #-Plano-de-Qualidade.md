## 1. Índice de Qualidade Pretendido

Os atributos de qualidade a seguir, foram considerados relevantes para o projeto e elaborado com os índices pretendidos.

* Adequação funcional: 95% 
* Eficiência de desempenho: 85%
* Compatibilidade: 80%
* Usabilidade: 90%
* Confiabilidade: 95%
* Segurança: 95%
* Manutenibilidade: 80%
* Portabilidade: 75%

## 2. Atributos de Qualidade e Justificativa

Os atributos de qualidade foram definidos com base no modelo da ISO/IEC 25010, considerando as necessidades do sistema LabFarma.

* Adequação funcional: essencial para garantir que o sistema atenda corretamente às funcionalidades de cadastro, controle e acompanhamento de medicamentos.
* Eficiência de desempenho: importante para garantir respostas rápidas, principalmente no acesso às informações de medicação.
* Compatibilidade: necessária para funcionamento em diferentes dispositivos (celular e computador).
* Usabilidade: fundamental, pois o sistema será utilizado por idosos e cuidadores, exigindo interface simples e intuitiva.
* Confiabilidade: garante que o sistema funcione corretamente sem falhas, evitando perda de dados importantes.
* Segurança: protege dados sensíveis relacionados à saúde dos usuários.
* Manutenibilidade: importante para facilitar futuras melhorias e correções.
* Portabilidade: permite adaptação do sistema para diferentes ambientes.

## 3. Metas Quantitativas (Critérios Mensuráveis)

* Adequação funcional: ≥ 95% dos requisitos implementados corretamente
* Eficiência de desempenho: tempo de resposta ≤ 2 segundos
* Compatibilidade: funcionamento em ≥ 90% dos navegadores modernos
* Usabilidade: taxa de sucesso do usuário ≥ 90% em tarefas básicas
* Confiabilidade: disponibilidade ≥ 95%
* Segurança: 0 falhas críticas identificadas
* Manutenibilidade: tempo médio de correção ≤ 48h
* Portabilidade: execução em pelo menos 2 ambientes distintos

## 4. Metodologia de Validação

A validação da qualidade será realizada por meio de:

* Testes funcionais baseados nos requisitos do sistema
* Testes de usabilidade com usuários simulados
* Testes de desempenho para medir tempo de resposta
* Revisões de código
* Testes manuais durante o desenvolvimento

Em um ambiente profissional, seriam utilizados também:

* Testes automatizados (unitários e de integração)
* Testes de carga com múltiplos usuários simultâneos
* Auditorias de segurança
* Monitoramento contínuo (logs e métricas em tempo real)

## 5. Métricas Utilizadas

* Taxa de sucesso em testes (%)
* Tempo médio de resposta (ms)
* Taxa de Conclusão de Tarefa (TCT)
* Número de falhas encontradas
* Tempo médio de correção (MTTR)
* Disponibilidade do sistema (%)
* Número de vulnerabilidades detectadas

## 6. Ferramentas e Procedimentos de Medição

No contexto do projeto (faculdade):
* Testes manuais no sistema
* Uso de console do navegador (F12) para medir tempo de resposta
* Checklists de requisitos
* Avaliação entre membros do grupo
Em um cenário profissional:
* Ferramentas de teste automatizado (ex: JUnit, Selenium)
* Ferramentas de performance (ex: JMeter)
* Análise de código (ex: SonarQube)
* Monitoramento (ex: Grafana, Prometheus)
* Testes de segurança (ex: OWASP ZAP)

## 7. Métodos Não Viáveis no Projeto Acadêmico

Alguns métodos não são viáveis no contexto da disciplina, mas seriam aplicados em um cenário real:

* Testes de carga em larga escala: simular milhares de usuários simultâneos
* Auditorias completas de segurança: realizadas por especialistas
* Monitoramento contínuo em produção
* Testes com usuários reais em grande escala

No contexto profissional, esses métodos seriam fundamentais para garantir escalabilidade, segurança e confiabilidade do sistema.