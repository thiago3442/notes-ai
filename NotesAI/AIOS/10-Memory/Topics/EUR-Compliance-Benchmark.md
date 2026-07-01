---
id: TOP-EUR-Compliance-Benchmark
type: topic
title: "EUR Compliance Benchmark"
created: 2026-06-23
updated: 2026-06-30
maturity: budding
related: ["[[10-Memory/Topics/Databricks-Genie]]"]
projects: ["[[10-Memory/Projects/ZBB-Platform]]"]
mention_count: 4
tags: [topic, compliance, eur, benchmark, zbb-platform]
---

## Definição
Lógica de compliance check construída internamente pela zona EUR (própria,
fora do Genie central), desenvolvida por um intern, usada como benchmark
externo para o workstream de red flags de compliance do ZBB Platform.

## O que sei
- EUR estruturou e separou os dados de compliance check por categoria:
  Payrolls, Goods, Vendor Invoices, Employee Express, entre outras.
- Usam colunas de apoio para enriquecer a análise: `text`, `vend_name`,
  `material_description`, `quantity`.
- Mantêm uma prompt library com pelo menos dois prompts:
  - **Anomaly Detection Prompt** — tratado como fallback genérico.
  - **Payroll Specific Prompt** — com scope definido (BU, reporting unit,
    etc.), específico para a categoria Payroll.
- Endgame declarado pelo owner: falar com o Control Team para entender quais
  são as transações de maior risco a destacar a partir do agente — mesmo
  objetivo da task de engajamento do Control Team já em andamento (ver
  Conexões).

- 2026-06-25: Evento correlato (Global Control) — planilha com sample da tabela
  de transações a nível de PO foi enviada ao Control Team (Global Control
  Compliance Check). Time vai analisar a base para identificar regras do lado de
  controladoria que sinalizem non-compliant. FUP marcado para 2026-07-01.
  Registrado aqui por ausência de topic dedicado ao Global Control; se o tema
  ganhar volume próprio, mover para topic separado.

- 2026-06-29: BrewDat EUR identificado como base de dados relevante para o use
  case de Compliance Check na zona EUR ([[10-Memory/People/Naji|Naji]], Corp Tech EUR). A menção
  aparece no contexto dos MVPs/POCs em andamento durante a cobertura de férias
  do owner ([[Daily-Inputs/2026-06-29]]).
- 2026-06-30: [[10-Memory/People/Claudia|Claudia]] e [[10-Memory/People/Anton|Anton]] (Global FP&A) confirmados como os líderes do
  processo de Compliance Check daqui em diante. Next steps definidos: (1) propor
  agenda para o Global FP&A; (2) setar rotina EUR Bi-Weekly de compliance com
  [[10-Memory/People/Naji]] como ponto focal; (3) dar acesso Codex e Databricks
  ao time ([[Daily-Inputs/2026-06-30]]).

## O que não sei
- Quem é o intern ou o time responsável pela manutenção dessa lógica na EUR.
- Se a lógica da EUR roda sobre Genie/Databricks ou sobre stack própria da
  zona (a daily não especifica a infraestrutura subjacente).
- Se há intenção formal de replicar/adaptar esse benchmark para outras zonas
  do ZBB Platform, ou se serve apenas como referência pontual.

## Conexões
- [[10-Memory/Topics/Databricks-Genie]] — mesmo domínio de compliance
  check/red flags, mas tratado como topic distinto: Genie é a ferramenta
  central usada pelo owner no ZBB Platform, enquanto este topic documenta uma
  lógica paralela e própria da zona EUR, usada como benchmark externo.
- [[20-Tasks/TASK-20260618-001]] — Engajar Control Team (via Erhan/Slava)
  para validar lista de red flags de compliance; o benchmark da EUR foi
  incorporado ao Contexto dessa task como referência concreta para o mesmo
  endgame (entender transações de maior risco via Control Team).
- Relacionado ao workstream de Compliance Check do
  [[10-Memory/Projects/ZBB-Platform]].
- [[20-Tasks/TASK-20260629-004]] — Conectar com [[10-Memory/People/Naji]] (Corp Tech EUR) para mapear a base BrewDat EUR e viabilizar o use case de Compliance Check na zona EUR.

## Histórico de evolução
- 2026-06-23: Primeira menção, daily input — owner registra o benchmark da
  EUR (estrutura de dados por categoria, colunas de apoio, prompt library com
  Anomaly Detection fallback e prompt específico de Payroll) como referência
  para o endgame de identificar transações de alto risco junto ao Control
  Team ([[Daily-Inputs/2026-06-23]], [[20-Tasks/TASK-20260618-001]]).
- 2026-06-25: Evento Global Control registrado como correlato — planilha de
  transações a nível de PO enviada ao Control Team para análise de regras de
  non-compliance; FUP 2026-07-01 ([[Daily-Inputs/2026-06-25]]). mention_count
  2 → maturity permanece seedling.
- 2026-06-29: BrewDat EUR confirmado como base de dados para o use case
  de Compliance Check da Corp Tech [[10-Memory/People/Naji|Naji]] EUR (mencionado no contexto de
  MVPs/POCs em cobertura de férias). mention_count: 2 → 3. Maturity:
  seedling → budding ([[Daily-Inputs/2026-06-29]]).
- 2026-06-30: [[10-Memory/People/Claudia|Claudia]] e [[10-Memory/People/Anton|Anton]] (Global FP&A) confirmados como líderes do
  processo. Rotina EUR Bi-Weekly estabelecida com [[10-Memory/People/Naji|Naji]] como ponto focal.
  Next steps: propor agenda ao Global FP&A; dar acesso Codex + Databricks ao
  time. mention_count: 3 → 4. Maturity permanece budding
  ([[Daily-Inputs/2026-06-30]]).
