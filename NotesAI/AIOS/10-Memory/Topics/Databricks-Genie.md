---
id: TOP-Databricks-Genie
type: topic
title: "Databricks Genie"
created: 2026-06-18
updated: 2026-06-25
maturity: established
related: ["[[10-Memory/Topics/Policy-Interpreter-Agent]]", "[[10-Memory/Topics/EUR-Compliance-Benchmark]]", "[[10-Memory/Topics/Insights-Copilot]]", "[[10-Memory/Topics/Genie-Zone-Access-Agent]]"]
projects: ["[[10-Memory/Projects/ZBB-Platform]]"]
mention_count: 6
tags: [topic, databricks, genai, compliance, afr, onboarding]
---

## Definição
Ferramenta Genie (Databricks) usada para gerar regras e suportar checks de
compliance do ZBB Platform (ex.: red flags por package, Model PPT Template).

## O que sei
- Regras atuais ainda genéricas para o nível de precisão desejado.
- Em uso para o Model PPT Template e para a definição de uma narrow list de
  red flags de alto risco por package.
- Use case explorado junto a [[10-Memory/People/Ann-Randon]] em 2026-06-22 —
  owner dedicou tempo a essa exploração no mesmo dia em que ajustava o Policy
  Interpreter Agent no Co-Pilot ([[Daily-Inputs/2026-06-22]]).
- [[10-Memory/People/Sonia]] pediu uma visão mais gerencial (menos técnica) de
  como funciona a orquestração de Genie, a partir de um print enviado por
  [[10-Memory/People/Maycon-Pimentel]] via WhatsApp — sinal de que a
  comunicação atual do tema é percebida como excessivamente técnica para
  stakeholders seniores (ver [[20-Tasks/TASK-20260623-003]]).
- Demo de 2026-06-23 para a zona AFR + [[10-Memory/People/Ann-Randon]]
  referencia este topic, embora a daily input não detalhe o conteúdo
  discutido durante a demo em si (ver
  [[30-Meetings/2026-06-23-demo-afr-ann-randon]]).
- 2026-06-24: Expansão AFR em andamento. Corp Tech de AFR será o ponto de
  contato. [[10-Memory/People/Raksha|Raksha]] (Corp Tech AFR) vai sentar com FP&A para mapear o que de AFR
  em FP&A pode ser inserido dentro da Genie. Bases adicionais identificadas
  como candidatas: Contratos, Payroll, além dos dados de ZBB já existentes.
- 2026-06-24: Próximos passos operacionais AFR definidos — dar acesso para
  [[10-Memory/People/Raksha|Raksha]] e [[10-Memory/People/Eon|Eon]], conduzir treinamento do time e entender como usam Use Cases
  dentro dos dados do Global.
- 2026-06-24: Modelo de follow-up (FUP) replicado de SAZ e NAZ agora também
  sendo aplicado à zona AFR.
- 2026-06-24: Visão estratégica de [[10-Memory/Topics/Insights-Copilot]]
  (chat de interação direto na Genie como componente da aplicação ZBB) foi
  apresentada a [[10-Memory/People/Ana-Julia]] — Genie passa a ser mencionada
  como plataforma de destino do chat de interação futura.
- 2026-06-25: Teste do MCP server via Playground da Genie com Opus 4.8
  produziu respostas satisfatórias. Levantada hipótese de conectar o MCP ao
  [[10-Memory/Topics/Insights-Copilot]] para distribuir a uma comunidade maior
  de usuários, o que exigiria um agente colateral de controle de acesso por
  zona — ver [[10-Memory/Topics/Genie-Zone-Access-Agent]].

## O que não sei
- Quem no Control Team (Global ou Zone) será o owner final das regras.
- Conteúdo concreto do use case explorado com
  [[10-Memory/People/Ann-Randon]] — não detalhado na nota de origem (apenas
  registrado como tempo gasto no dia).
- Conteúdo discutido durante a demo de 2026-06-23 com AFR + Ann Randon (a
  daily input só registra o preparo do material, não a discussão em si).
- Formato exato esperado pela Sônia para a "visão gerencial" da orquestração
  (nível de abstração, se é um diagrama de fluxo, deck executivo, etc.).
- Quais Use Cases do Global AFR FP&A são candidatos concretos para integração
  na Genie (resultado depende da sessão Raksha + FP&A).
- Se as bases adicionais (Contratos, Payroll) têm disponibilidade técnica no
  Databricks ou requerem pipeline novo de ingestão.
- Identidade/cargo de Eon (referenciado como destinatário de acesso na zona AFR).

## Conexões
- Relacionado ao workstream de Compliance Check do
  [[10-Memory/Projects/ZBB-Platform]].
- Relacionado a [[10-Memory/Topics/Policy-Interpreter-Agent]] — topic
  distinto criado em 2026-06-22 para tratar especificamente do agente RAG de
  Cost Allocation Advisor/Policy Interpreter (infraestrutura de hospedagem
  em Co-Pilot/Insights CoPilots), separado das regras de compliance/red-flags
  via Genie tratadas aqui.
- Relacionado a [[10-Memory/Topics/EUR-Compliance-Benchmark]] — mesmo domínio
  de compliance check, mas topic distinto: trata da lógica própria
  desenvolvida pela zona EUR (fora do Genie central), usada como benchmark
  externo para o workstream de red flags.
- Relacionado a [[10-Memory/Topics/Insights-Copilot]] — Genie é a plataforma
  de destino do chat de interação direta previsto na visão do Insights Copilot
  para a aplicação ZBB.
- [[10-Memory/People/Ann-Randon]] — Corp Tech de AFR, ponto de contato da
  expansão AFR.
- [[20-Tasks/TASK-20260623-003]] — Ajustar deck com visão gerencial da
  orquestração de Genie (pedido da Sônia).
- [[30-Meetings/2026-06-23-demo-afr-ann-randon]] — demo do dia 2026-06-23
  para AFR + Ann Randon.

## Histórico de evolução
- 2026-06-18: Primeira menção, Corporate Tech Weekly Touchpoints — regras de
  compliance via Genie ainda genéricas
  ([[30-Meetings/2026-06-18-corporate-tech-weekly]]).
- 2026-06-22: Owner explora use case do Databricks/Genie junto a
  [[10-Memory/People/Ann-Randon]], em paralelo aos ajustes do Policy
  Interpreter Agent no Co-Pilot ([[Daily-Inputs/2026-06-22]]). Criado topic
  relacionado [[10-Memory/Topics/Policy-Interpreter-Agent]] para não diluir a
  definição de Genie com o tema de infraestrutura de agente RAG.
- 2026-06-23: Maturity sobe de seedling para budding (mention_count 2 → 3).
  Dois eventos no mesmo dia: (1) [[10-Memory/People/Sonia]] pede uma visão
  mais gerencial da orquestração de Genie, a partir de print enviado por
  [[10-Memory/People/Maycon-Pimentel]] ([[20-Tasks/TASK-20260623-003]]); (2)
  demo do dia para a zona AFR + [[10-Memory/People/Ann-Randon]] referencia
  este topic ([[30-Meetings/2026-06-23-demo-afr-ann-randon]]). Adicionado
  `related` para [[10-Memory/Topics/EUR-Compliance-Benchmark]] — mesmo
  domínio de compliance/Genie, tratado como topic distinto por ser lógica
  própria da zona EUR ([[Daily-Inputs/2026-06-23]]).
- 2026-06-24: Maturity sobe de budding para established (mention_count 3 → 5).
  Dois eventos no mesmo dia: (1) Call com AFR define expansão da Genie para
  bases adicionais (Contratos, Payroll) + onboarding do time AFR (Raksha, Eon)
  + replicação do modelo FUP de SAZ/NAZ para AFR; (2) visão de
  [[10-Memory/Topics/Insights-Copilot]] apresentada a
  [[10-Memory/People/Ana-Julia]] coloca a Genie como plataforma de destino
  do chat de interação futura na aplicação ZBB ([[Daily-Inputs/2026-06-24]]).
  Adicionado `related` para [[10-Memory/Topics/Insights-Copilot]].
- 2026-06-25: mention_count 5 → 6 (maturity permanece established). Teste do
  MCP server via Playground da Genie com Opus 4.8 → respostas satisfatórias.
  Hipótese de escalar ZBB LightHouse para o Insights CoPilot via MCP levanta
  problema de controle de acesso por zona — gerou criação de topic derivado
  [[10-Memory/Topics/Genie-Zone-Access-Agent]] ([[Daily-Inputs/2026-06-25]]).
