---
type: dashboard
title: Active Tasks
---

# Active Tasks

> Requer o plugin **Dataview** instalado e habilitado.

## 🔴 Crítico
```dataview
TABLE WITHOUT ID file.link AS Task, priority, due, project, status
FROM "AIOS/20-Tasks"
WHERE type = "task" AND status != "done" AND priority = "critical"
SORT due ASC
```

## 🟡 Por projeto
```dataview
TABLE WITHOUT ID file.link AS Task, status, due, priority
FROM "AIOS/20-Tasks"
WHERE type = "task" AND status != "done"
GROUP BY project
SORT priority DESC
```

## 🚧 Bloqueadas há >3 dias
```dataview
LIST FROM "AIOS/20-Tasks"
WHERE status = "blocked" AND (date(today) - file.mtime.date) > dur(3 days)
```
