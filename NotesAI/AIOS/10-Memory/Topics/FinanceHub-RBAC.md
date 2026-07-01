---
id: TOP-FinanceHub-RBAC
type: topic
title: "FinanceHub RBAC (Finance Access Management)"
created: 2026-06-24
updated: 2026-06-26
maturity: seedling
related: ["[[10-Memory/Topics/Databricks-RLS-Unity-Catalog]]"]
projects: ["[[10-Memory/Projects/ZBB-Platform]]", "[[10-Memory/Projects/FinanceHub]]"]
mention_count: 2
tags: [topic, rbac, access-management, financehub, security, zbb-platform]
---

## Definição
Protótipo de controle de acesso baseado em papéis (RBAC — Role-Based Access
Control) exclusivo para o domínio Finance, a ser desenvolvido como feature de
Access Management dentro do [[10-Memory/Projects/FinanceHub|FinanceHub]]. O [[10-Memory/Projects/FinanceHub|FinanceHub]] é a ferramenta de ZBB em
desenvolvimento. O RBAC de Finance parte de uma necessidade identificada de
não depender de um RBAC genérico corporativo, mas de uma lógica de permissões
adequada à estrutura de papéis e dados do universo Finance (packages, zonas,
cost centers, entre outros).

## O que sei
- 2026-06-24: Primeira menção — owner identificou a necessidade de fazer uma
  proposta e um deep-dive de possíveis formas de começar um protótipo de RBAC
  exclusivo para Finance dentro do [[10-Memory/Projects/FinanceHub|FinanceHub]]
  ([[Daily-Inputs/2026-06-24]]).
- O tema vai de encontro a uma possível feature nova de Access Management
  dentro da ferramenta de ZBB ([[10-Memory/Projects/FinanceHub|FinanceHub]]).
- Ainda é uma exploração inicial; não há arquitetura definida nem decisão
  tomada sobre abordagem.
- 2026-06-26: [[10-Memory/People/Maycon-Pimentel]] sinalizou necessidade de
  requerimento de acesso via My Access Hub + Backend para segregação por zona
  — deve entrar no backlog de produto em paralelo ao desenvolvimento atual.
  Isso introduz uma dimensão de processo corporativo (requisição via portal
  My Access Hub) além da lógica técnica de RBAC.

## O que não sei
- Quais papéis (roles) seriam inicialmente mapeados (zonas, packages,
  cost centers, squads?).
- Se o RBAC de Finance seria uma camada sobre o Unity Catalog / Databricks
  RLS já existente ou uma lógica separada na camada de aplicação.
- Quem são os stakeholders internos a consultar para validar o escopo (Control
  Team, IT Security, Corp Tech?).
- Se existe algum esboço técnico ou ADR prévio sobre Access Management no
  [[10-Memory/Projects/FinanceHub|FinanceHub]].
- Como o fluxo de requisição via My Access Hub se integra tecnicamente com o
  backend de segregação por zona — se é um portal de onboarding externo que
  dispara provisionamento ou se há integração direta via API.
- Qual o cronograma para entrada do item My Access Hub + Backend no backlog
  de produto do [[10-Memory/Projects/FinanceHub|FinanceHub]].

## Conexões
- [[10-Memory/Projects/ZBB-Platform]] — contexto de produto onde o Access
  Management está sendo considerado.
- [[10-Memory/Projects/FinanceHub]] — nome da ferramenta de ZBB onde a feature
  de RBAC seria implementada.
- [[10-Memory/Topics/Databricks-RLS-Unity-Catalog]] — camada de controle de
  acesso de dados já existente no stack Databricks; potencial ponto de
  integração ou de contraste com o RBAC de aplicação do Finance.
- [[10-Memory/People/Maycon-Pimentel]] — sinalizou requisito de My Access Hub
  + Backend para segregação por zona (2026-06-26).
- [[20-Tasks/TASK-20260626-005]] — task de backlog criada para requerimento de acesso My Access Hub + Backend para segregação por zona.

## Histórico de evolução
- 2026-06-24: Primeira menção — owner registrou necessidade de proposta e
  deep-dive sobre protótipo de RBAC para Finance dentro do [[10-Memory/Projects/FinanceHub|FinanceHub]]
  ([[Daily-Inputs/2026-06-24]]). Maturity: seedling.
- 2026-06-26: mention_count 1 → 2. [[10-Memory/People/Maycon-Pimentel]]
  sinalizou requisito de requerimento de acesso via My Access Hub + Backend
  para segregação por zona — item a entrar no backlog de produto em paralelo.
  Maturity permanece seedling. Duas questões abertas adicionadas sobre
  integração técnica e cronograma de backlog.
