# Etapa 3 — Definição de Estratégias de Resposta aos Riscos

Nesta etapa, são estabelecidas as **estratégias de resposta aos riscos** mapeados, utilizando as abordagens padrão de gerenciamento de projetos: **Evitar**, **Mitigar**, **Transferir** ou **Aceitar**, acompanhadas de justificativas e planos de ação práticos.

---

## 🎯 Quadro Resumo das Estratégias

| ID | Risco Identificado | Nível de Risco | Estratégia Escolhida | Ação Principal |
|---|---|:---:|---|---|
| **R01** | Instabilidade na API do Prontuário | 🔴 **Crítico** | **Mitigar & Evitar** | Criar camada de abstração (Mock Server) e pactuar SLA/Documentação com o fornecedor. |
| **R02** | Retrabalho por Requisitos | 🟠 **Alto** | **Mitigar** | Implementar Comitê de Controle de Mudanças (CCB) e congelar escopo da Sprint. |
| **R03** | Sobrecarga de Trabalho da Equipe | 🟠 **Alto** | **Mitigar** | Re-estimar a capacidade produtiva da equipe e redistribuir a carga de trabalho. |
| **R04** | Gargalo na Garantia da Qualidade | 🟡 **Médio** | **Mitigar** | Automatizar testes de regressão e envolver desenvolvedores em testes unitários/integração. |
| **R05** | Atraso no Cronograma | 🔴 **Crítico** | **Mitigar & Aceitar** | Propor estratégia de lançamento faseado (MVP) e realizar o *re-baselining* do cronograma. |

---

## 🛠️ Detalhamento por Risco

### 1. R01 — Instabilidade na API do Prontuário Eletrônico
- **Estratégia**: **Mitigar & Evitar**
- **Justificativa**: A integração é crítica para a entrega, impossibilitando a exclusão total da funcionalidade (*evitar* por completo). No entanto, podemos *evitar* o bloqueio do time criando contratos de API sintéticos (*mocks*) e *mitigar* falhas operacionais desacoplando os sistemas.
- **Ações Associadas**:
  1. **Ação Imediata**: Desenvolver uma API Fake (Mock Server) baseada em especificações Swagger/OpenAPI para permitir que os devs trabalhem de forma independente.
  2. **Ação Preventiva**: Agendar reunião técnica emergencial com os mantenedores do sistema externo para formalizar a documentação e estabelecer um ambiente de *Sandbox* estável.
  3. **Plano de Contingência**: Implementar arquitetura resiliente no app (fila de processamento assíncrono para gravações offline do prontuário).

### 2. R02 — Retrabalho por Alteração de Requisitos e Validações
- **Estratégia**: **Mitigar**
- **Justificativa**: Mudanças frequentes no fluxo de agendamento comprometem a eficiência do time. É necessário criar uma barreira de governança para filtrar solicitações inviáveis no curto prazo.
- **Ações Associadas**:
  1. **Ação Imediata**: Congelamento de Escopo (*Scope Freeze*) nas Sprints em andamento. Nenhuma alteração entra na Sprint atual.
  2. **Ação Preventiva**: Estabelecer fluxo formal de Solicitação de Mudança (*Change Request*), exigindo que os stakeholders assinem a avaliação de impacto em prazo e custo antes de aprovar novas validações.
  3. **Plano de Contingência**: Agrupar novas solicitações não críticas em um *Backlog de Fase 2* (pós-lançamento).

### 3. R03 — Sobrecarga de Trabalho e Burnout da Equipe
- **Estratégia**: **Mitigar**
- **Justificativa**: Proteger a equipe (4 devs + 1 tester) é indispensável para a sustentabilidade do projeto e para evitar demissões e erros graves de código.
- **Ações Associadas**:
  1. **Ação Imediata**: Realizar o alinhamento da velocidade real do time (*Team Velocity*) reduzindo o número de pontos de história alocados por Sprint.
  2. **Ação Preventiva**: Eliminar a exigência de horas extras contínuas e promover sessões de *Pair Programming* para resolver gargalos técnicos complexos.
  3. **Plano de Contingência**: Negociar alocação temporária de 1 desenvolvedor *part-time* ou estagiário para suporte em tarefas administrativas/suporte de testes.

### 4. R04 — Gargalo na Garantia da Qualidade (QA)
- **Estratégia**: **Mitigar**
- **Justificativa**: Um único tester não consegue absorver testes manuais de todo o fluxo de agendamento e integração.
- **Ações Associadas**:
  1. **Ação Imediata**: Exigir cobertura mínima de 70% em testes unitários e de integração escritos pelos próprios desenvolvedores antes do envio para QA (Critério de Pronto - *Definition of Done*).
  2. **Ação Preventiva**: Automatizar os cenários críticos de agendamento utilizando ferramentas de testes End-to-End (E2E).
  3. **Plano de Contingência**: Realizar testes focados de aceitação (*UAT*) com o Gerente de Produto / Stakeholders para validar funcionalidades prontas.

### 5. R05 — Descumprimento do Cronograma e Atraso na Entrega
- **Estratégia**: **Mitigar & Aceitar Gerenciadamente**
- **Justificativa**: Manter o prazo original inalterado diante dos atrasos técnicos da API externa e dos novos requisitos é irreal. A estratégia aceita que a data final precisará ser ajustada de forma transparente (*re-baselining*).
- **Ações Associadas**:
  1. **Ação Imediata**: Apresentar proposta de lançamento por fases: **Versão MVP (V1.0)** contendo Agendamento + Notificações e **Versão V1.1** contendo Integração Total de Prontuário.
  2. **Ação Preventiva**: Atualizar o Cronograma Geral do Projeto com margem de segurança (*buffer*) de 2 semanas para imprevistos finais.
