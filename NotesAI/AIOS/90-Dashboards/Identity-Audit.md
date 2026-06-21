---
type: dashboard
title: Identity Audit
---

# Identity Audit

> Requer o plugin **Dataview** instalado e habilitado.

## 🪪 Estado dos arquivos de Identity
```dataview
TABLE WITHOUT ID file.link AS Arquivo, version, last_reviewed, review_cadence,
  (date(today) - last_reviewed) AS "Idade da revisão"
FROM "AIOS/00-Identity"
WHERE type = "identity"
SORT last_reviewed ASC
```

## ⏰ Revisão vencida (>30 dias)
```dataview
TABLE WITHOUT ID file.link AS Arquivo, version, last_reviewed
FROM "AIOS/00-Identity"
WHERE type = "identity" AND (date(today) - last_reviewed) > dur(30 days)
SORT last_reviewed ASC
```

## 📝 Changelog entries (auditoria de mudanças em Identity)
```dataview
TABLE WITHOUT ID file.link AS Entry, type, target, version_bump, date
FROM "AIOS/_changelog"
WHERE type != null
SORT date DESC
```
