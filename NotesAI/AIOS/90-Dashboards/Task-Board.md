---
type: dashboard
title: Task Board
---

# 🗂️ Task Board

> Requer o plugin **Tasks** (`obsidian-tasks-plugin`) instalado e habilitado.
> Marque o checkbox aqui mesmo para concluir — a marcação é gravada no arquivo
> da task (adiciona ✅ com a data). Clique no ícone de link (🔗) ao lado de cada
> item para abrir a task completa; clique em **"via …"** para abrir a reunião de
> origem.
>
> Cada linha vem do bloco `## Task` de um arquivo em `AIOS/20-Tasks/`.
> Prioridade: 🔺 critical · ⏫ high · (sem ícone) medium · 🔽 low.

## 📥 Abertas — por dia de origem
```tasks
not done
path includes AIOS/20-Tasks/
heading includes Task
group by created reverse
sort by priority, due
```

## 📅 Com prazo (mais urgentes primeiro)
```tasks
not done
path includes AIOS/20-Tasks/
heading includes Task
has due date
sort by due
```

## 🚨 Críticas e altas em aberto
```tasks
not done
path includes AIOS/20-Tasks/
heading includes Task
(priority is highest) OR (priority is high)
sort by priority, due
```

## ✅ Concluídas recentemente
```tasks
done
path includes AIOS/20-Tasks/
heading includes Task
sort by done reverse
limit 30
group by done reverse
```
