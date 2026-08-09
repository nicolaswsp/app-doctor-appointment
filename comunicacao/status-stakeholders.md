# Relatório de Status do Projeto e Alinhamento Estratégico

**De**: Gerência de Projetos  
**Para**: Comitê Executivo de Stakeholders e Patrocinadores do Projeto  
**Assunto**: Status da Fase Intermediária, Gestão de Riscos e Tomada de Decisão – Aplicativo de Agendamento Médico  
**Data**: Agosto de 2026  

---

## 1. Visão Geral e Contexto Atual

Gostaríamos de compartilhar a evolução do desenvolvimento do nosso **Aplicativo Móvel para Agendamento de Consultas Médicas**. 

O projeto encontra-se em sua **fase intermediária**, com avanços significativos nas funcionalidades centrais:
- ✅ Módulos de cadastro de usuários e perfis médicos concluídos.
- ✅ Interface visual de navegação e busca de especialidades validada.
- ✅ Estrutura do módulo de agendamento de horários desenvolvida.
- ✅ Sistema de notificações (lembretes de consulta) em fase final de homologação.

Contudo, para garantirmos a entrega de um produto seguro, funcional e de alta qualidade aos nossos médicos e pacientes, precisamos alinhar pontos críticos que surgiram nas últimas semanas referentes à **integração com o sistema externo de prontuários**, às **novas solicitações de regras de negócio** e à **capacidade produtiva da equipe**.

---

## 2. Principais Desafios e Impactos Identificados

Identificamos três frentes de atenção que exigem ação imediata:

1. **Instabilidade no Sistema Externo de Prontuário Eletrônico**:
   - *O que acontece*: A comunicação com a API do sistema externo apresentou falhas imprevisíveis e mudanças de formato sem aviso prévio.
   - *Impacto*: Trata-se de uma funcionalidade vital para o app. A instabilidade impede a conclusão da sincronização do histórico do paciente no prazo inicialmente estimado.

2. **Novos Requisitos no Fluxo de Agendamento**:
   - *O que acontece*: Foram solicitadas novas regras de validação (como checagem avançada de convênios e restrições de cancelamento de última hora).
   - *Impacto*: Embora agreguem valor ao negócio, a inclusão dessas regras com o desenvolvimento em andamento gera refatoração de código e consome capacidade produtiva planejada para outras entregas.

3. **Capacidade Operacional da Equipe**:
   - *O que acontece*: Nosso time é composto por 4 desenvolvedores e 1 especialista em qualidade (QA). A sobreposição de retrabalho com a resolução de problemas de terceiros gerou aumento excessivo na carga de trabalho.
   - *Impacto*: Risco de redução da qualidade técnica e de perda de produtividade por esgotamento profissional.

---

## 3. Ações Concretas Já em Andamento

Para conter esses impactos e proteger os objetivos do projeto, nossa equipe já adotou as seguintes medidas:

- 🛡️ **Simulador de Integração (Mock)**: Criamos um ambiente temporário que simula o sistema externo de prontuário, permitindo que nossos desenvolvedores continuem construindo as demais telas do aplicativo sem ficarem parados esperando o parceiro externo.
- 🛑 **Congelamento Temporário de Mudanças (Scope Freeze)**: Pausamos a inclusão de novas alterações no fluxo de agendamento durante o ciclo atual para estabilizar o código já escrito.
- 🧪 **Reforço na Qualidade pelo Time Técnico**: Os desenvolvedores assumiram a escrita de testes automatizados adicionais para apoiar o nosso especialista em QA no fluxo de validação.

---

## 4. Pontos de Decisão Solicitados aos Stakeholders

Para garantirmos o sucesso do lançamento com o menor impacto possível para o negócio, solicitamos a **apreciação e decisão do Comitê Executivo** quanto à escolha de uma das opções de estratégia abaixo:

### Opção A: Lançamento Faseado (Recomendado) 🌟
- **Descrição**: Lançar a **Versão 1.0 (MVP)** na data original com Agendamento Completo + Notificações, mantendo o histórico de prontuário sincronizado localmente. A sincronização em tempo real com o sistema externo de prontuário será liberada no **Lançamento 1.1** (3 semanas após o lançamento inicial).
- **Vantagens**: Cumpre o prazo de ida ao mercado (*Time-to-Market*), alivia a pressão sobre a equipe e concede tempo para o fornecedor externo estabilizar sua API.

### Opção B: Reprogramação do Prazo Final (Manutenção do Escopo Integral)
- **Descrição**: Adiar a data final de entrega do aplicativo em **3 semanas**, mantendo o escopo completo (incluindo a integração com o prontuário no primeiro dia de lançamento) e incorporando as novas validações solicitadas.
- **Vantagens**: Entrega o escopo 100% completo na primeira versão, porém requer flexibilização da data de lançamento institucional.

---

## 5. Próximos Passos e Calendário de Acompanhamento

1. **Até 12/Agosto**: Definição da opção adotada pelo Comitê Executivo (Opção A ou Opção B).
2. **14/Agosto**: Reunião técnica decisiva com os responsáveis pelo Sistema Externo de Prontuário para assinatura do contrato de SLA e apoio técnico.
3. **21/Agosto**: Apresentação da demonstração funcional (*Demo*) do fluxo de agendamento para homologação das regras de negócio congeladas.

Estamos à disposição para sanar quaisquer dúvidas e agendar uma sessão de alinhamento com a diretoria.

Atenciosamente,

**Gerência de Projetos**  
*Projeto Aplicativo Móvel de Agendamento Médico*
