---
id: TOP-Genie-Zone-Access-Agent
type: topic
title: "Genie Zone-Based Access Agent"
created: 2026-06-25
updated: 2026-06-30
maturity: seedling
related: ["[[10-Memory/Topics/Databricks-Genie]]", "[[10-Memory/Topics/Insights-Copilot]]", "[[10-Memory/Topics/FinanceHub-RBAC]]"]
projects: ["[[10-Memory/Projects/ZBB-Platform]]"]
mention_count: 2
tags: [topic, genai, genie, access-control, zone, mcp]
---

## Definição
Ideia de um agente colateral ao ZBB LightHouse (Genie via MCP) que (1) entende
a zona do usuário e (2) filtra o contexto de ZBB que essa pessoa pode consultar.
Motivação: escalar o ZBB LightHouse para o [[10-Memory/Topics/Insights-Copilot]]
e distribuir para uma comunidade maior de usuários exige controle de acesso
granular por zona — o MCP server sozinho não resolve a camada de permissão.

## O que sei
- 2026-06-25: Origem da ideia — teste do MCP server via Playground da Genie com
  Opus 4.8 produziu respostas satisfatórias, levantando a hipótese de conectar
  o MCP ao [[10-Memory/Topics/Insights-Copilot]] para escalar para mais usuários.
- O problema de acesso identificado: diferentes usuários devem ver apenas o
  contexto de ZBB da sua zona, exigindo um filtro dinâmico por zona antes de
  passar o contexto ao modelo.
- Conceito análogo ao [[10-Memory/Topics/FinanceHub-RBAC]] — controle de acesso
  granular aplicado ao domínio de dados de ZBB/Genie.
- 2026-06-30: Discussão de scaling com [[10-Memory/People/Erhan]] e [[10-Memory/People/Radhika|Radhika]]
  (BrewDat) sobre como escalar o ZBB LightHouse. Decisão: limitar o rollout a
  ~50 usuários por zona (restrição imposta por [[10-Memory/People/Erhan|Erhan]]). [[10-Memory/People/Partik|Partik]] vai realizar
  onboarding da tabela Historical Rollback nesta semana. [[10-Memory/People/Erhan|Erhan]] solicitou uma
  perspectiva de custos de uso de tokens Azure/Databricks para suportar a
  decisão de escala ([[30-Meetings/2026-06-30-zbblighthouse-scale-erhan-radhika]]).

## O que não sei
- Se o filtro de zona seria implementado como um agente separado (orquestrador),
  como middleware no MCP server, ou como lógica dentro do próprio Genie.
- Quais zonas e permissões concretas precisariam ser modeladas.
- Se há infraestrutura de identidade/SSO disponível no Databricks que suporte
  esse filtro automaticamente.
- Se a ideia tem sponsor ou se é hipótese exploratória do owner.
- Nível concreto de custos Azure/Databricks (token usage) para escala de ~50
  usuários por zona — análise pendente solicitada por Erhan.
- Como a solução de RLS do BrewDat (Radhika) se integra à camada de acesso por
  zona do Genie/MCP — ponto ainda em aberto após a discussão de 2026-06-30.

## Conexões
- [[10-Memory/Topics/Databricks-Genie]] — plataforma base; o agente de acesso
  é uma camada colateral ao Genie/MCP server.
- [[10-Memory/Topics/Insights-Copilot]] — destino da distribuição ampliada;
  o agente de zona seria pré-requisito para escalar o MCP ao Insights CoPilot.
- [[10-Memory/Topics/FinanceHub-RBAC]] — topic análogo de controle de acesso
  granular em outro produto do portfolio, útil como referência de design.
- [[10-Memory/Projects/ZBB-Platform]] — projeto hospedeiro do ZBB LightHouse
  e do contexto de dados de ZBB que o agente filtraria.
- [[20-Tasks/TASK-20260625-004]] — Definir template de documentação de use cases do Genie por zona (NAZ → Global?); contexto imediato que motivou a ideia do agente de acesso zonal.
- [[20-Tasks/TASK-20260625-005]] — Documentar arquitetura Genie MCP → Insights CoPilot → ZBB Platform (3 camadas); a distribuição ampliada via IC é o gatilho que torna o controle de acesso por zona necessário.
- [[30-Meetings/2026-06-30-zbblighthouse-scale-erhan-radhika]] — reunião de
  scaling do ZBB LightHouse com Erhan e Radhika (BrewDat); definição do limite
  de ~50 usuários por zona e solicitação de análise de custos Azure/Databricks.

## Histórico de evolução
- 2026-06-25: Primeira menção — owner testa MCP server via Playground da Genie
  com Opus 4.8 e levanta a hipótese de distribuir via Insights CoPilot com
  controle de acesso por zona ([[Daily-Inputs/2026-06-25]]).
- 2026-06-30: Discussão de scaling com [[10-Memory/People/Erhan|Erhan]] e [[10-Memory/People/Radhika|Radhika]] (BrewDat). Limite de
  ~50 usuários por zona definido por [[10-Memory/People/Erhan|Erhan]]. [[10-Memory/People/Partik|Partik]] inicia onboarding da tabela
  Historical Rollback. [[10-Memory/People/Erhan|Erhan]] solicita análise de custos token Azure/Databricks.
  [[10-Memory/People/Radhika|Radhika]] também mencionada no contexto de Access Management (RLS solution) —
  integração com camada zonal ainda em aberto. mention_count: 1 → 2. Maturity
  permanece seedling ([[30-Meetings/2026-06-30-zbblighthouse-scale-erhan-radhika]]).
