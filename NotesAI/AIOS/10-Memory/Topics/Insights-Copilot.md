---
id: TOP-Insights-Copilot
type: topic
title: "Insights Copilot (Chat ZBB + Policy Interpreter)"
created: 2026-06-24
updated: 2026-06-29
maturity: budding
related: ["[[10-Memory/Topics/Policy-Interpreter-Agent]]", "[[10-Memory/Topics/Databricks-Genie]]", "[[10-Memory/Topics/ZBB-Platform-UX-Validation]]"]
projects: ["[[10-Memory/Projects/ZBB-Platform]]", "[[10-Memory/Projects/PPM-GenAI]]"]
mention_count: 4
tags: [topic, genai, copilot, chat, zbb-platform, policy-interpreter, ux, upstream]
---

## Definição
Insights CoPilot é uma plataforma corporativa agnóstica gerenciada por outro time
dentro da companhia — não um produto que o time de Finance Transformation está
construindo. Diversas áreas da empresa já deployam seus agentes diretamente no IC.
Quando as aplicações próprias precisam consumir a inteligência hospedada no IC, a
integração é feita via API endpoints expostos pela plataforma.

A arquitetura de integração com o ecossistema ZBB opera em três camadas:
1. **Genie MCP (ZBB LightHouse)** é deployado como agente dentro do Insights CoPilot.
2. **IC expõe um API endpoint** para esse agente.
3. **ZBB Platform consome via API** e exibe o resultado como popup na interface da
   aplicação.

O IC não compete com as aplicações próprias — é complementar: funciona como
intermediário de hosting e rollout sustentável enquanto as aplicações próprias
(ZBB Platform, etc.) ainda não têm a maturidade necessária para ser o "lugar oficial"
na companhia. Essa escolha não implica expansão de público-alvo, mas sim uma decisão
de plataforma de deployment.

Difere do topic [[10-Memory/Topics/Policy-Interpreter-Agent]] porque trata da
plataforma de hosting e da arquitetura de integração, não apenas da infraestrutura
do agente RAG.

## O que sei
- 2026-06-24: Primeira menção formal como visão estratégica — apresentada pelo
  owner para [[10-Memory/People/Ana-Julia]] durante a weekly, com pedido para
  documentação de Upstream que mapeie como ZBB Policy Interpreter + Insights
  Copilot + aplicação ZBB (popup) se conectam
  ([[Daily-Inputs/2026-06-24]]).
- O Insights Copilot é referenciado como ferramenta interna da companhia — já
  mencionado anteriormente no topic
  [[10-Memory/Topics/Policy-Interpreter-Agent]] como plataforma de destino do
  shipping do agente RAG (menção indireta em 2026-06-22).
- A visão posiciona a Genie como o mecanismo de chat conversacional dentro da
  aplicação ZBB, tornando o Insights Copilot um ponto de convergência entre o
  workstream de compliance/Genie e o workstream de Policy Interpretation.
- 2026-06-29: Call com [[10-Memory/People/Soumya-Mukherjee]] e
  [[10-Memory/People/Rahul]] confirmou integração do [[10-Memory/Topics/Policy-Interpreter-Agent|ZBB Compass (Policy
  Interpreter)]] no IC como próximo passo concreto. Próximos passos: owner envia
  documentação do agente e das políticas; Soumya conecta com Rahul async;
  Soumya e Rahul marcam call para definir cronograma, como será feito e rotinas
  de FUP ([[30-Meetings/2026-06-29-call-soumya-rahul-ic]], [[Daily-Inputs/2026-06-29]]).
- 2026-06-25: Confronto arquitetural resolvido pelo owner. IC é uma plataforma
  corporativa externa de outro time — não um produto que o Finance Transformation
  está construindo. A arquitetura real tem três camadas: Genie MCP deployado como
  agente dentro do IC → IC expõe API endpoint → ZBB Platform consome via API e
  exibe como popup. A direção não é invertida em relação à visão anterior: IC é
  o intermediário de hosting/rollout sustentável. A razão estratégica é que as
  aplicações próprias ainda não têm maturidade para ser o "lugar oficial" na
  companhia. Isso não é expansão de público-alvo — é escolha de plataforma de
  deployment. Ref: [[AIOS/_changelog/2026-06-25-001]].

## O que não sei
- Formato e escopo da documentação de Upstream esperada (diagrama de
  arquitetura, PRD, user story map?).
- Cronograma estimado para a agenda entre [[10-Memory/People/Ana-Julia]] e
  owner para detalhar os pontos principais da ideia.
- Se há aprovação ou alinhamento com [[10-Memory/People/Slava-Bukatin]] ou
  [[10-Memory/People/Maycon-Pimentel]] sobre essa direção estratégica.
- Cronograma estimado para integração do ZBB Compass no IC — será definido
  após call de cronograma/FUP entre [[10-Memory/People/Soumya-Mukherjee]] e
  [[10-Memory/People/Rahul]] (a ser agendada após connect async).

## Conexões
- [[10-Memory/Topics/Policy-Interpreter-Agent]] — componente central do
  Insights Copilot; o shipping do agente RAG para o Insights CoPilots
  (mencionado em 2026-06-22) é um passo anterior a esta integração.
- [[10-Memory/Topics/Databricks-Genie]] — plataforma de chat de interação
  dentro da visão do Insights Copilot; Genie fornece a camada conversacional.
- [[10-Memory/Topics/ZBB-Platform-UX-Validation]] — o Insights Copilot como
  popup impacta diretamente o escopo de UX da aplicação ZBB; documentação de
  Upstream foi solicitada à [[10-Memory/People/Ana-Julia]] na mesma weekly
  onde o plano de confronto com Slava foi definido.
- [[10-Memory/Projects/ZBB-Platform]] e [[10-Memory/Projects/PPM-GenAI]] —
  projetos que convergem nesta visão.
- [[10-Memory/People/Ana-Julia]] — PM responsável por conduzir a documentação
  de Upstream e a agenda de detalhamento.
- [[20-Tasks/TASK-20260625-005]] — Documentar arquitetura Genie MCP → Insights CoPilot → ZBB Platform (3 camadas); task derivada do confronto arquitetural de 2026-06-25.

## Histórico de evolução
- 2026-06-22: Menção indireta — topic [[10-Memory/Topics/Policy-Interpreter-Agent]]
  criado com referência ao "Insights CoPilots" como plataforma de destino do
  shipping do agente RAG ([[Daily-Inputs/2026-06-22]]). Neste momento ainda
  não havia um conceito unificado de produto.
- 2026-06-24: Primeira menção como visão estratégica integrada — owner
  apresentou a ideia a [[10-Memory/People/Ana-Julia]] na weekly: chat de
  interação direta na Genie + ZBB Policy Interpreter + IC como popup na
  aplicação ZBB; solicitada documentação de Upstream para mapear a integração
  ([[Daily-Inputs/2026-06-24]]). Maturity: seedling (mention_count: 2).
- 2026-06-25: Confronto arquitetural resolvido — owner esclareceu que IC é uma
  plataforma corporativa externa de outro time (não produto do Finance
  Transformation); arquitetura real de 3 camadas documentada (Genie MCP →
  IC API endpoint → ZBB Platform via API → popup); razão estratégica do
  rollout via IC clarificada (IC como lugar sustentável de deployment enquanto
  aplicações próprias ganham maturidade). Maturity: budding (mention_count: 3).
  Ref: [[AIOS/_changelog/2026-06-25-001]].
- 2026-06-29: Integração do [[10-Memory/Topics/Policy-Interpreter-Agent|ZBB Compass (Policy Interpreter)]] confirmada em
  call com [[10-Memory/People/Soumya-Mukherjee|Soumya]] e [[10-Memory/People/Rahul|Rahul]] — alinhamento de próximos passos concretos;
  cronograma a ser definido após connect async Soumya/Rahul.
  mention_count: 3 → 4. Maturity permanece budding ([[30-Meetings/2026-06-29-call-soumya-rahul-ic]], [[Daily-Inputs/2026-06-29]]).
