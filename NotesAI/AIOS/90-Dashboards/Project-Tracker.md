---
type: dashboard
title: Project Tracker
---

# Project Tracker

> Requer o plugin **Dataview** instalado e habilitado.

## 📦 Projetos ativos
```dataview
TABLE WITHOUT ID file.link AS Projeto, status, sponsor, target_end
FROM "AIOS/10-Memory/Projects"
WHERE type = "project" AND status = "active"
SORT file.name ASC
```

## 📋 Tasks ativas por projeto
```dataview
TABLE WITHOUT ID file.link AS Task, status, priority, due
FROM "AIOS/20-Tasks"
WHERE type = "task" AND status != "done" AND status != "cancelled"
GROUP BY project
SORT priority DESC
```

## 🎯 Strategic filter score
```dataview
TABLE WITHOUT ID file.link AS Projeto,
  strategic_filter_score.scales_globally AS "Escala?",
  strategic_filter_score.reduces_ftes AS "FTEs?",
  strategic_filter_score.platform_vs_solution AS "Plataforma?",
  strategic_filter_score.finance_relevance AS "Fin. rel.",
  strategic_filter_score.zone_standardization AS "Padroniza?"
FROM "AIOS/10-Memory/Projects"
WHERE type = "project"
SORT file.name ASC
```
