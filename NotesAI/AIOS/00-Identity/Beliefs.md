---
type: identity
subject: decision-filters-and-convictions
version: 1.1
last_reviewed: 2026-06-23
review_cadence: monthly
---

# Filtros de decisão e convicções

## Filtros aplicados a TODA iniciativa
1. Escala globalmente?
2. Reduz FTEs estruturalmente?
3. É plataforma ou só solução?
4. Aumenta relevância estratégica de Finance?
5. Padroniza entre zonas?

## Convicções técnicas
- **RAG > fine-tuning** como default
- **Cálculo determinístico FORA do LLM**
- **Behavior contracts** antes de iterar agentes
- **Regression tests** obrigatórios para agentes
- **Atomicidade** > documentos longos

## Convicções gerenciais
- **Plataforma > solução pontual**
- **Standardização > customização zonal**
- **Bridge role não é delegável**
- **Stakeholder management** é parte do produto

## Exception patterns
<!-- seção populada via _changelog/ ao longo do tempo — vazia no início -->

- **Visibilidade seletiva de estrutura de time com Slava/Erhan** (aplica-se a
  [[10-Memory/Projects/PPM-GenAI]] e [[10-Memory/Projects/ZBB-Platform]]): ao
  responder a pedidos funcionais de stakeholders seniores (ex.: RACI de
  papéis/responsabilidades pedido por
  [[10-Memory/People/Slava-Bukatin]] em 2026-06-22 — ver
  [[20-Tasks/TASK-20260618-003]]), a entrega cobre o que foi pedido (papéis,
  responsabilidades) sem expor a estrutura de equipe/headcount subjacente —
  tratada externamente como "Engineering Team", recurso interno gerenciado
  pelo time. Motivo: a contratação e montagem de infra desses produtos foi
  decidida pela diretoria no início de Q1 antes do upstream discovery estar
  pronto (sem case, escopo ou público definidos) — expor a estrutura agora
  arriscaria evidenciar essa fragilidade de sequenciamento estratégico, que
  foi uma decisão de cima, não uma falha de execução do owner. Não é ocultar
  performance do squad nem evitar accountability — é proteger contra leitura
  política de uma decisão de sequenciamento alheia.
  Registrado em [[_changelog/2026-06-23-001]].

## Beliefs in flux (deferred for review)
<!-- seção populada pelo memory-curator quando decisão = (d) defer -->
