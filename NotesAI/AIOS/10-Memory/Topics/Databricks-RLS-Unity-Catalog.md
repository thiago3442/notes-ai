---
id: TOP-Databricks-RLS-Unity-Catalog
type: topic
title: "RLS no Unity Catalog (Databricks)"
created: 2026-06-20
updated: 2026-06-20
maturity: seedling
related: []
projects: ["[[10-Memory/Projects/ZBB-Platform]]"]
mention_count: 1
tags: [topic, databricks, security, zbb]
---

## Definição
Row-Level Security (RLS) configurada no Unity Catalog do Databricks para
isolar dados por zona no ZBB Platform.

## O que sei
- É o blocker atual da UAT do ZBB Platform — sem RLS, o dado por zona não
  isola corretamente.
- Erhan (GHQ) está pressionando por resolução via Maycon.
- Decisão de sprint: RLS antes de qualquer feature nova.

## O que não sei
- Prazo exato de fechamento da configuração.
- Se existe workaround temporário para destravar UAT parcial.

## Conexões
- Bloqueia entrega de features do [[10-Memory/Projects/ZBB-Platform]].

## Histórico de evolução
- 2026-06-20: Identificado como blocker crítico em 1:1 com Maycon
  ([[30-Meetings/2026-06-20-maycon-1on1]]); decisão de priorizar RLS antes de
  features.
