---
type: dashboard
title: Blocked Tasks
---

# Blocked Tasks

> Requer o plugin **Dataview** instalado e habilitado.
> Foco em desbloqueios pendentes.

## 🚧 Todas as bloqueadas
```dataview
TABLE WITHOUT ID file.link AS Task, priority, project, due, (date(today) - file.mtime.date) AS "Parada há"
FROM "AIOS/20-Tasks"
WHERE type = "task" AND status = "blocked"
SORT file.mtime ASC
```

## 🔥 Bloqueadas há >3 dias (priorizar)
```dataview
TABLE WITHOUT ID file.link AS Task, priority, project, (date(today) - file.mtime.date) AS "Parada há"
FROM "AIOS/20-Tasks"
WHERE type = "task" AND status = "blocked" AND (date(today) - file.mtime.date) > dur(3 days)
SORT priority DESC, file.mtime ASC
```
