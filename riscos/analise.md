# Etapa 2 — Análise dos Riscos

Nesta etapa, realiza-se a **análise qualitativa dos riscos** identificados na Etapa 1. Avaliam-se a Probabilidade (P) e o Impacto (I) de cada risco em uma escala de 1 a 5, gerando o Nível de Risco (Severidade = P × I), acompanhado da explicação dos impactos e dos fatores condicionantes (causas e gatilhos).

---

## 📊 Matriz de Escala Utilizada

- **Probabilidade (P)**: 1 (Muito Baixa) | 2 (Baixa) | 3 (Média) | 4 (Alta) | 5 (Muito Alta)
- **Impacto (I)**: 1 (Muito Baixo) | 2 (Baixo) | 3 (Médio) | 4 (Alto) | 5 (Muito Alto)
- **Severidade (P × I)**:
  - 🟢 **Baixo**: 1 a 6
  - 🟡 **Médio**: 8 a 12
  - 🟠 **Alto**: 15 a 16
  - 🔴 **Crítico**: 20 a 25

---

## 🧮 Tabela Estruturada de Análise Qualitativa

| ID | Risco Identificado | Probabilidade (P) | Impacto (I) | Severidade (P × I) | Nível de Risco |
|---|---|:---:|:---:|:---:|:---:|
| **R01** | Instabilidade e Incompatibilidade na API do Prontuário | 5 (Muito Alta) | 5 (Muito Alto) | **25** | 🔴 **Crítico** |
| **R02** | Retrabalho por Alteração de Requisitos e Validações | 4 (Alta) | 4 (Alto) | **16** | 🟠 **Alto** |
| **R03** | Sobrecarga de Trabalho e Burnout da Equipe | 4 (Alta) | 4 (Alto) | **16** | 🟠 **Alto** |
| **R04** | Gargalo na Garantia da Qualidade (QA) | 3 (Média) | 4 (Alto) | **12** | 🟡 **Médio** |
| **R05** | Descumprimento do Cronograma e Atraso na Entrega | 4 (Alta) | 5 (Muito Alto) | **20** | 🔴 **Crítico** |

---

## 💥 Explicação Detalhada dos Impactos

### R01 — Instabilidade na API do Prontuário (Nível Crítico - 25)
- **Impacto no Negócio**: Impedimento total do lançamento da funcionalidade core do produto (histórico de saúde e sincronização de consultas).
- **Impacto Técnico**: Bloqueio de tarefas da equipe de desenvolvimento, horas de investigação sem resultado e falhas operacionais em ambiente de testes.
- **Impacto no Usuário**: Experiência frustrante com perda de dados ou consultas não sincronizadas no prontuário médico.

### R02 — Retrabalho por Alteração de Requisitos (Nível Alto - 16)
- **Impacto no Cronograma**: Desperdício de horas de desenvolvimento e testes em funcionalidades já aprovadas anteriormente.
- **Impacto Financeiro**: Aumento do custo do projeto devido ao esforço adicional para refatoração do código.
- **Impacto na Qualidade**: Inserção de regressões (bugs em código antigo) devido a alterações de fluxo de última hora.

### R03 — Sobrecarga de Trabalho da Equipe (Nível Alto - 16)
- **Impacto na Operação**: Queda substancial no rendimento e na motivação da equipe.
- **Impacto na Retenção**: Risco de rotatividade (turnover) dos desenvolvedores seniores.
- **Impacto no Código**: Aumento da taxa de erros (bugs) provocados por fadiga e pressa no cumprimento de prazos.

### R04 — Gargalo na Garantia da Qualidade (Nível Médio - 12)
- **Impacto na Confiança**: Liberação de builds para homologação com inconsistências de usabilidade ou regras de negócio quebradas.
- **Impacto no Suporte**: Acúmulo de débito técnico e sobrecarga do QA no final de cada entrega.

### R05 — Descumprimento do Cronograma (Nível Crítico - 20)
- **Impacto Estratégico**: Perda da janela de oportunidade no mercado, descontentamento grave dos patrocinadores do projeto e penalidades contratuais de entrega.

---

## ⚙️ Fatores Condicionantes (Causas Raízes e Gatilhos)

1. **Dependência Externa Sem Acordo de Nível de Serviço (SLA)**: A ausência de um canal direto ou SLA formalizado de suporte com a equipe responsável pelo sistema externo de prontuário acelera a ocorrência do risco **R01**.
2. **Falta de Governança de Alterações de Escopo**: Ausência de um processo formal de solicitação de mudança (Change Request) e avaliação de impacto antes de aceitar alterações dos stakeholders intensifica o risco **R02**.
3. **Dimensionamento de Equipe Assimétrico**: A proporção de 4 desenvolvedores para 1 único tester (4:1) sem automação de testes é o principal fator condicionante para o risco **R04**.
4. **Estimativas Pressionadas por Prazos Rígidos**: Estimativas de esforço realizadas com premissas otimistas sem margem de contingência agravam o risco **R03** e **R05**.
