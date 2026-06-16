## 1. Índice de Qualidade Pretendido

Os atributos de qualidade a seguir foram considerados relevantes para o projeto e elaborados com os índices de conformidade pretendidos:

* Adequação funcional: 95% 
* Eficiência de desempenho: 85%
* Compatibilidade: 80%
* Usabilidade: 90%
* Confiabilidade: 95%
* Segurança: 95%
* Manutenibilidade: 80%
* Portabilidade: 75%

## 2. Atributos de Qualidade e Justificativa

Os atributos de qualidade foram definidos com base no modelo da ISO/IEC 25010, considerando as necessidades específicas do sistema LabFarma:

* **Adequação funcional:** Essencial para garantir que o sistema atenda corretamente às funcionalidades de cadastro, controle e acompanhamento de medicamentos sem comportamentos imprevistos.
* **Eficiência de desempenho:** Importante para garantir respostas rápidas aos cuidadores, principalmente no acesso imediato às informações de medicação em situações de rotina.
* **Compatibilidade:** Necessária para o funcionamento harmônico em diferentes dispositivos (celular e computador) compartilhando a mesma base de dados.
* **Usabilidade:** Fundamental, pois o sistema será utilizado por pessoas de perfis diversos (incluindo potencialmente idosos e cuidadores familiares), exigindo interface simples, limpa e intuitiva.
* **Confiabilidade:** Garante que o sistema funcione corretamente sem interrupções ou falhas críticas, evitando a perda de históricos médicos importantes.
* **Segurança:** Protege dados sensíveis e registros relacionados à saúde dos usuários cadastrados.
* **Manutenibilidade:** Importante para garantir que o código seja modular e bem documentado, facilitando futuras melhorias e correções pelo grupo.
* **Portabilidade:** Permite a fácil adaptação e implantação do sistema em diferentes ambientes de hospedagem web.

## 3. Metas Quantitativas (Critérios Mensuráveis)

* **Adequação funcional:** ≥ 95% dos requisitos funcionais (RFs) implementados e homologados com sucesso.
* **Eficiência de desempenho:** Tempo de resposta da API e carregamento de telas ≤ 2 segundos em condições normais de rede.
* **Compatibilidade:** Funcionamento adequado e sem quebras de layout em ≥ 90% dos navegadores modernos (base Chromium e Gecko).
* **Usabilidade:** Taxa de sucesso do usuário ≥ 90% na execução de tarefas básicas de fluxo (ex: registrar dose tomada).
* **Confiabilidade:** Disponibilidade do ambiente de aplicação de ≥ 95% durante o período de avaliação.
* **Segurança:** 0 falhas críticas ou exposição de dados expostas em console ou URLs.
* **Manutenibilidade:** Tempo médio de correção de bugs impeditivos ≤ 48 horas após a identificação.
* **Portabilidade:** Execução e build validados com sucesso em pelo menos 2 ambientes distintos (Ambiente Local de Desenvolvimento e Ambiente de Nuvem/Homologação).

---

## 4. Metodologia de Validação (Processo, Ambiente e Ferramentas)

A garantia da qualidade do sistema LabFarma seguirá uma metodologia estruturada em três pilares fundamentais, adaptada para o escopo do projeto acadêmico, mantendo o rigor técnico de engenharia de software.

### 4.1. Processo de Garantia de Qualidade
A validação da qualidade ocorre de forma contínua ao longo do ciclo de desenvolvimento, estruturada nas seguintes etapas de processo:

1. **Revisão por Pares (*Peer Review*):** Antes de integrar qualquer nova funcionalidade à ramificação principal do repositório (`main`), o código gerado passa por uma revisão visual de outro membro do grupo para checar a legibilidade e aderência aos requisitos.
2. **Ciclo de Testes de Caixa-Preta (Funcionais):** Para cada Requisito Funcional (RF) finalizado, são executados manualmente os cenários definidos nos Critérios de Aceitação (BDD). Se o comportamento observado divergir do documento, a tarefa retorna para correção.
3. **Avaliação Heurística de Interface:** Inspeção visual da interface focando nas Heurísticas de Nielsen, priorizando a consistência de botões, prevenção de erros de digitação e clareza nas mensagens de feedback para o cuidador.

### 4.2. Ambiente de Testes
Para isolar o comportamento do sistema e garantir testes realistas, o processo de validação utiliza dois ambientes controlados:

* **Ambiente de Homologação (Staging):** O sistema é implantado de forma contínua em servidores de nuvem de livre acesso (ex: Render, Vercel ou Railway), simulando perfeitamente a execução real na web e o consumo do banco de dados remoto (ex: Supabase/MySQL nuvem).
* **Ambiente do Cliente (Dispositivos/Browsers):** A validação de layout e comportamento responsivo é feita nos navegadores **Google Chrome** e **Mozilla Firefox**, utilizando o simulador de dispositivos móveis integrado para checar resoluções de Desktop e Mobile (smartphones).

### 4.3. Ferramentas e Procedimentos de Medição
A tabela abaixo descreve as ferramentas gratuitas e acessíveis utilizadas pelo grupo para medir cada atributo da ISO 25010:

| Atributo de Qualidade | Ferramenta Utilizada | Procedimento Prático de Medição |
| :--- | :--- | :--- |
| **Adequação Funcional** | Matriz de Rastreabilidade / Checklist | Cruzamento manual dos Critérios de Aceitação com os resultados obtidos na interface (Passou/Falhou). |
| **Eficiência de Desempenho** | Chrome DevTools (Abas *Network* e *Lighthouse*) | Monitoramento do tempo de requisição de rede e auditoria automatizada do Lighthouse para certificar que o tempo está abaixo de 2s. |
| **Compatibilidade** | Modo de Inspeção Responsiva (DevTools) | Redimensionamento da janela simulando telas comuns de smartphones (ex: iPhone SE, Androids médios) para validar se o menu e tabelas se adaptam. |
| **Usabilidade** | Teste com Usuário Simulado (Cronometrado) | Convidar um terceiro (fora do desenvolvimento) para realizar tarefas como "Cadastrar um Medicamento", medindo a taxa de sucesso e dificuldades encontradas. |
| **Confiabilidade & Segurança** | Console do Navegador / Teste de Queda de Rede | Monitoramento de erros de runtime lançados no console (F12) e simulação de perda de conectividade (Modo *Offline* no navegador) para checar o comportamento do sistema. |

---

## 5. Plano de Coleta de Métricas

A coleta de dados será consolidada ao fim de cada entrega de sprint/iteração acadêmica através das seguintes fórmulas e indicadores:

* **Percentual de Sucesso de Requisitos (PSR):**
  $$PSR = \left( \frac{\text{Número de RFs Homologados com Sucesso}}{\text{Total de RFs Planejados para a Entrega}} \right) \times 100$$

* **Tempo Médio de Resposta (TMR):** Média aritmética obtida através do disparo de 5 requisições consecutivas de inserção/leitura de dados medidas pela aba *Network* do navegador.

* **Taxa de Conclusão de Tarefa (TCT):** Mapeamento binário (1 para sucesso sem auxílio, 0 para falha ou necessidade de ajuda técnica) aplicado aos testes de usabilidade com usuários.

* **Densidade de Defeitos:** Registro do número de inconformidades críticas de software mapeadas durante a iteração em relação ao volume de código e telas desenvolvidas, garantindo sua resolução antes da apresentação final.