---
type: dashboard
title: Stakeholder Heatmap
---

# Stakeholder Heatmap

> Requer o plugin **Dataview** instalado e habilitado.

## Por frequência de interação
```dataview
TABLE WITHOUT ID file.link AS Pessoa, role, org, relationship, last_interaction
FROM "AIOS/10-Memory/People"
WHERE type = "person"
GROUP BY interaction_frequency
SORT interaction_frequency ASC
```

## ⚠️ Sem interação há >14 dias (hierarchy = above)
```dataview
TABLE WITHOUT ID file.link AS Pessoa, role, last_interaction
FROM "AIOS/10-Memory/People"
WHERE type = "person" AND hierarchy_position = "above"
  AND (last_interaction = null OR (date(today) - last_interaction) > dur(14 days))
SORT last_interaction ASC
```

## Todos os stakeholders
```dataview
TABLE WITHOUT ID file.link AS Pessoa, relationship, hierarchy_position, interaction_frequency, last_interaction
FROM "AIOS/10-Memory/People"
WHERE type = "person"
SORT hierarchy_position ASC, interaction_frequency ASC
```
