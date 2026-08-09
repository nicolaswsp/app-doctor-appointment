# Etapa 1 — Identificação de Riscos

Nesta etapa, é realizada a identificação detalhada dos riscos que impactam o projeto de desenvolvimento do aplicativo móvel de agendamento de consultas médicas, com base nos desafios enfrentados na fase intermediária.

---

## 📋 Lista de Riscos Identificados

| ID | Nome do Risco | Categoria | Severidade Potencial |
|---|---|---|---|
| **R01** | Instabilidade e Incompatibilidade na Integração com API do Prontuário | Técnico / Integração | **Alta** |
| **R02** | Retrabalho por Alteração Frequente de Requisitos e Validações | Escopo / Processo | **Alta** |
| **R03** | Sobrecarga de Trabalho e Queda de Produtividade da Equipe | Recursos Humanos | **Alta** |
| **R04** | Gargalo na Garantia da Qualidade (QA) e Testes do Aplicativo | Qualidade | **Média** |
| **R05** | Descumprimento do Cronograma e Atraso na Entrega Final | Cronograma / Negócio | **Alta** |

---

## 🔍 Descrição Detalhada e Contexto dos Riscos

### 1. R01 — Instabilidade e Incompatibilidade na Integração com API do Prontuário
- **Descrição**: Falhas de comunicação, alterações não notificadas na API externa de prontuários eletrônicos e falta de documentação clara e atualizada dos endpoints do sistema parceiro.
- **Contexto em que pode ocorrer**: Ocorre durante o desenvolvimento e integração da camada de serviço e sincronização de dados médicos. À medida que os desenvolvedores tentam realizar requisições para o ambiente do sistema externo, deparam-se com parâmetros modificados, falhas de resposta (Timeouts / Erros 5xx) e falta de especificações dos contratos de dados (payloads JSON/XML).

### 2. R02 — Retrabalho por Alteração Frequente de Requisitos e Validações
- **Descrição**: Modificações solicitadas pelos stakeholders nas regras de negócio e validações do fluxo de agendamento de consultas médicas em plena fase intermediária de desenvolvimento.
- **Contexto em que pode ocorrer**: Ocorre durante a sprint ou ciclo de entrega do fluxo de agendamento. Quando as telas e regras de validação já construídas precisam ser alteradas (ex.: regras de cancelamento com antecedência mínima, validações de convênio e bloqueio de horários duplicados), gerando refatoração de código front-end e back-end.

### 3. R03 — Sobrecarga de Trabalho e Queda de Produtividade da Equipe
- **Descrição**: Aumento excessivo da carga de trabalho dos 4 desenvolvedores e 1 tester devido a prazos pressionados, retrabalho e dependências externas travadas.
- **Contexto em que pode ocorrer**: Ocorre de forma contínua durante o avanço do projeto quando a equipe tenta compensar o atraso da integração externa e a implementação de novos requisitos trabalhando horas extras ou acelerando estimativas, resultando em estresse, erros de codificação, desmotivação e eventual burnout.

### 4. R04 — Gargalo na Garantia da Qualidade (QA) e Testes do Aplicativo
- **Descrição**: Incapacidade de realizar testes completos de regressão, segurança e integração dentro do prazo estipulado por contar com apenas 1 profissional de testes para 4 desenvolvedores.
- **Contexto em que pode ocorrer**: Ocorre na fase final de cada funcionalidade ou sprint. Com o acúmulo de alterações nos fluxos de agendamento e mudanças de API, o volume de cenários de testes manuais e automatizados supera a capacidade operacional do único tester, levando ao risco de envio de falhas graves para produção.

### 5. R05 — Descumprimento do Cronograma e Atraso na Entrega Final
- **Descrição**: Não atingimento dos marcos (milestones) acordados e possível atraso na data final de lançamento da primeira versão do aplicativo móvel.
- **Contexto em que pode ocorrer**: Ocorre como efeito cascata decorrente da soma da instabilidade da API externa (R01), adição descontrolada de escopo (R02) e capacidade reduzida de entrega do time sobrecarregado (R03).
