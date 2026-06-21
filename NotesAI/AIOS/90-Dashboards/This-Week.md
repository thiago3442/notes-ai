---
type: dashboard
title: This Week
---

# This Week

> Requer o plugin **Dataview** instalado e habilitado.

## ✅ Tasks criadas (últimos 7 dias)
```dataview
TABLE WITHOUT ID file.link AS Task, priority, status, project
FROM "AIOS/20-Tasks"
WHERE type = "task" AND created >= date(today) - dur(7 days)
SORT created DESC
```

## 🏁 Tasks completadas (últimos 7 dias)
```dataview
TABLE WITHOUT ID file.link AS Task, project, due
FROM "AIOS/20-Tasks"
WHERE type = "task" AND status = "done" AND file.mtime >= date(today) - dur(7 days)
SORT file.mtime DESC
```

## 🤝 Reuniões da semana
```dataview
TABLE WITHOUT ID file.link AS Meeting, date, attendees, decisions, action_items
FROM "AIOS/30-Meetings"
WHERE type = "meeting" AND date >= date(today) - dur(7 days)
SORT date DESC
```

## 🌱 Topics atualizados (últimos 7 dias)
```dataview
TABLE WITHOUT ID file.link AS Topic, maturity, mention_count, updated
FROM "AIOS/10-Memory/Topics"
WHERE type = "topic" AND updated >= date(today) - dur(7 days)
SORT updated DESC
```
