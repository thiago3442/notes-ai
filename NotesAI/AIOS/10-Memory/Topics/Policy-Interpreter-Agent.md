---
id: TOP-Policy-Interpreter-Agent
type: topic
title: "ZBB Compass (ex-Cost Allocation Advisor / Policy Interpreter)"
created: 2026-06-22
updated: 2026-06-30
maturity: seedling
related: ["[[10-Memory/Topics/Databricks-Genie]]", "[[10-Memory/Topics/Insights-Copilot]]"]
projects: ["[[10-Memory/Projects/ZBB-Platform]]", "[[10-Memory/Projects/PPM-GenAI]]"]
mention_count: 3
tags: [topic, genai, rag, policy-interpreter, insights-copilots, zbb-compass]
---

## Definição
Agente de RAG de interpretação de políticas de alocação de custo no ZBB
Platform. Renomeado de "Cost Allocation Advisor" para **ZBB Compass** em
2026-06-29. Distinto de [[10-Memory/Topics/Databricks-Genie]] — Genie trata
da geração de regras de compliance/red-flags via Databricks; este topic trata
da infraestrutura de hospedagem e operação do próprio agente RAG de
interpretação de política.

Plataforma de hospedagem: o agente foi desenvolvido inicialmente no
**Microsoft Co-Pilot** e está sendo migrado para o **IC (Insights Copilot)**
da companhia — decisão tomada após o Co-Pilot parar de aceitar novas políticas
anexadas.

## O que sei
- 2026-06-29: ZBB Compass confirmado pelo owner como **novo nome oficial** do
  agente (rename de Cost Allocation Advisor). A plataforma de destino passa
  a ser o **IC (Insights Copilot)** e não o Microsoft Co-Pilot. Call com
  [[10-Memory/People/Soumya-Mukherjee]] e [[10-Memory/People/Rahul]] alinhou
  próximos passos: (1) owner envia documentação do agente; (2) owner envia
  documentação das políticas; (3) Soumya conecta com Rahul async; (4) Soumya e
  Rahul marcam call para cronograma e rotinas de FUP
  ([[30-Meetings/2026-06-29-call-soumya-rahul-ic]]).
- O agente hospedado no Microsoft Co-Pilot parou de aceitar novas políticas
  anexadas — bloqueando ajustes solicitados por
  [[10-Memory/People/Slava-Bukatin]] no model. Isso motivou a decisão de
  migrar para o IC.
- Conversas preparatórias já tiveram lugar com
  [[10-Memory/People/Rahul]] (Tech PM do projeto) e com o PM local sobre a
  viabilidade do shipping para o IC.
- Em 2026-06-18, o link do agente de Policy Interpretation foi enviado a
  [[10-Memory/People/Erhan]] para teste
  ([[30-Meetings/2026-06-18-corporate-tech-weekly]]).
- 2026-06-30: Bloqueios do MS CoPilot confirmados definitivamente: (a) impossível
  compartilhar o agente com usuários não-Premium MS365; (b) impossível fazer
  upload de políticas. Esses dois pontos consolidam a decisão de migrar para o
  IC. [[10-Memory/People/Soumya-Mukherjee]] deu prazo de 1 semana para avaliar
  a viabilidade técnica do deploy no IC ([[Daily-Inputs/2026-06-30]]).

## O que não sei
- Se o IC suporta o mesmo padrão de RAG/anexos que o Co-Pilot, ou se será
  necessário reescrever parte da lógica do agente.
- Cronograma estimado para integração (a ser definido após call Soumya/Rahul).
- Resultado do teste de shipping (pendente — ver
  [[20-Tasks/TASK-20260622-006]]).

## Conexões
- Relacionado a [[10-Memory/Topics/Databricks-Genie]] — ambos fazem parte do
  workstream de Compliance/Policy do [[10-Memory/Projects/ZBB-Platform]] e
  [[10-Memory/Projects/PPM-GenAI]], mas tratam de camadas diferentes (regras
  de compliance vs infraestrutura de hospedagem do agente RAG).
- [[20-Tasks/TASK-20260622-002]] — Ver o ponto do Slava no Cost Allocation
  Advisor sobre mexer no model.
- [[20-Tasks/TASK-20260622-006]] — Testar shipping do agente dentro do
  Insights CoPilots.

## Histórico de evolução
- 2026-06-22: Primeira menção como topic próprio — agente no Co-Pilot parou
  de aceitar novas políticas anexadas, bloqueando ajustes pedidos por Slava;
  ideia de shipping para o Insights CoPilots, com conversas já feitas com
  [[10-Memory/People/Rahul|Rahul]] e PM local
  ([[Daily-Inputs/2026-06-22]],
  [[20-Tasks/TASK-20260622-002]], [[20-Tasks/TASK-20260622-006]]).
- 2026-06-29: Branding "ZBB Compass" confirmado em call com Soumya e Rahul.
  Próximos passos para integração no IC alinhados (envio de docs pelo owner →
  connect Soumya/Rahul async → call de cronograma/FUP). mention_count: 1 → 2.
  Maturity permanece seedling ([[Daily-Inputs/2026-06-29]]).
- 2026-06-30: Bloqueios do MS CoPilot confirmados definitivamente — (a) não é
  possível compartilhar o agente com usuários não-Premium MS365; (b) não é
  possível fazer upload de políticas. Causa raiz esclarecida. [[10-Memory/People/Soumya-Mukherjee|Soumya]] deu prazo
  de 1 semana para avaliação de viabilidade do deploy no IC. mention_count:
  2 → 3. Maturity permanece seedling ([[Daily-Inputs/2026-06-30]]).
