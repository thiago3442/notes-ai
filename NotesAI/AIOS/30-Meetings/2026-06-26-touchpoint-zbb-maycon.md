---
id: MTG-2026-06-26-touchpoint-zbb-maycon
type: meeting
title: "Touchpoint ZBB com Maycon — Enhancements, Problems e Zone Use Cases"
date: 2026-06-26
participants: ["[[10-Memory/People/Maycon-Pimentel]]", "[[10-Memory/People/Erick]]"]
projects: ["[[10-Memory/Projects/ZBB-Platform]]"]
tags: [meeting, zbb-platform, product, sprint]
---

## Contexto

Touchpoint de status do [[10-Memory/Projects/ZBB-Platform|ZBB Application]] com [[10-Memory/People/Maycon-Pimentel|Maycon]]. [[10-Memory/People/Erick]] (engenheiro/dev — Corporate Tech) participou e contribuiu com proposta de processo para Sprint Planning.

Nota de coordenação de engenharia: [[10-Memory/People/Valeria]] (Banda IV) e [[10-Memory/People/Maykel]] (Banda V) gerenciam projetos de engenharia em Corporate Tech e fazem weekly toda terça com Maycon — são o canal de referência para escalada e acompanhamento dos itens de development abaixo.

## Discussão

### Enhancements

- **[Aprovado]** Ocultar página de chat inicial e manter Variance Analysis como única Home Page do ZBB Application. → [[20-Tasks/TASK-20260626-001]]
- **[Suspenso]** Filtro de LE Version: proposto pelo [[10-Memory/People/Maycon-Pimentel|Maycon]], suspenso — risco de conflito com a convicção do [[10-Memory/People/Slava-Bukatin|Slava]] sobre posicionamento de UI/filtros ([[20-Tasks/TASK-20260622-005]] pendente). Nao criar task ainda; aguardar o confronto de UI com Slava ser resolvido antes de avançar.

### Problems

- **[DEV/STG/PROD]** Remover componente Global Story da pagina de Insights em todos os tres ambientes (DEV, STG, PROD). → [[20-Tasks/TASK-20260626-002]]
- **[UX — Bug]** Componente de UI que colapsa com hover na toolbar esquerda — identificado como bug de produto, afeta usabilidade. → [[20-Tasks/TASK-20260626-003]]

### Processo

- [[10-Memory/People/Erick|Erick]]: Sugestao de buffer de validacao na Sprint Planning com check final do [[10-Memory/People/Maycon-Pimentel|Maycon]] antes de fechar cada sprint — mecanismo de prevencao de retrabalho pos-sprint nao planejado. → [[20-Tasks/TASK-20260626-004]]

### Backlog

- Acesso via My Access Hub + Backend para segregacao por zona. Item de backlog priorizado para futura sprint. → [[20-Tasks/TASK-20260626-005]]

### Zone Use Cases

- Montar documento de WoW "so far" com use cases por zona; validar com [[10-Memory/People/Erhan|Erhan]] e [[10-Memory/People/Slava-Bukatin|Slava]]; implementar governanca zona-first como padrao. → [[20-Tasks/TASK-20260626-006]]

## Decisoes / Outcomes

- Enhancement de ocultar chat page **aprovado** para desenvolvimento.
- Filtro de LE Version **suspenso** enquanto o confronto de convicção de UI com [[10-Memory/People/Slava-Bukatin|Slava]] nao for resolvido — TASK-20260622-005 e o gate para essa decisao.
- Processo de Sprint Planning ganha buffer de validacao proposto pelo [[10-Memory/People/Erick|Erick]], com check final do [[10-Memory/People/Maycon-Pimentel|Maycon]].
- [[10-Memory/People/Valeria]] e [[10-Memory/People/Maykel]] identificados como canais de escalada de engenharia para os itens de Problems e Enhancements (weekly toda terca).

## Action Items

| Task | Titulo | Prio |
|------|--------|------|
| [[20-Tasks/TASK-20260626-001]] | [Enhancement] Ocultar pagina chat inicial — Variance Analysis como Home Page | high |
| [[20-Tasks/TASK-20260626-002]] | [Problem] Remover componente Global Story da pagina de Insights (DEV/STG/PROD) | high |
| [[20-Tasks/TASK-20260626-003]] | [Problem] Componente de UI que colapsa com hover na toolbar esquerda | medium |
| [[20-Tasks/TASK-20260626-004]] | [Processo] Implementar buffer de validacao na Sprint Planning + check final Maycon | medium |
| [[20-Tasks/TASK-20260626-005]] | [Backlog] Acesso My Access Hub + Backend para segregacao por zona | low |
| [[20-Tasks/TASK-20260626-006]] | [Zone Use Cases] Montar WoW "so far", validar com Erhan/Slava, governanca zona-first | high |
