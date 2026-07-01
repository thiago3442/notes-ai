---
description: Gera um briefing executivo de 20 linhas no terminal sem criar
  arquivos. Mostra tasks do dia, bloqueadas, stakeholders sem contato, e
  carry-overs críticos. Complementar ao /new-daily.
argument-hint: "[YYYY-MM-DD] (default: hoje)"
---

# /morning-brief $ARGUMENTS

## Propósito

Read-only. Não cria nem modifica nenhum arquivo. Substitui o ritual de abrir
3-4 dashboards no Obsidian por uma saída estruturada de terminal.

## Procedimento

1. **Data**: $ARGUMENTS ou hoje.

2. **Tasks com prazo hoje ou vencidas**:
   - Primário: `obsidian tasks daily todo` (lista tasks do daily note de hoje
     marcadas no plugin Tasks)
   - Complementar: Grep `AIOS/20-Tasks/` por `due: <data>` ou `due:` < hoje,
     `status: todo|in-progress|blocked`, ordene por priority

3. **Tasks bloqueadas >3 dias**:
   Grep `AIOS/20-Tasks/` por `status: blocked`.
   Para cada uma, calcule dias desde `created:` (ou desde o último edit se
   possível). Priorize as mais antigas.

4. **Stakeholders acima sem contato >14 dias**:
   Glob `AIOS/10-Memory/People/` → filtre `hierarchy_position: above`.
   Para cada um: calcule `hoje - last_interaction`. Flag os com >14 dias
   ou `last_interaction: null`.

5. **Carry-overs críticos / high**:
   Leia `AIOS/40-Daily-Synthesis/` → arquivo mais recente.
   Extraia seção "Carry-overs" → filtre prioridade critical / high, status
   não-done. Máximo 5 items.

6. **Gere o brief no terminal**:

```
════════════════════════════════════════
  Morning Brief — <data>
════════════════════════════════════════

⚡ TASKS COM PRAZO HOJE / VENCIDAS (<N>)
  [🔺] TASK-... · <título> · via <projeto>
  [⏫] TASK-... · <título> · via <projeto>

🚧 BLOQUEADAS >3 DIAS (<N>)
  TASK-... · <título> · bloq. há Xd · <prioridade>

👥 ACIMA SEM CONTATO >14D (<N>)
  <Nome> (<role>) · Xd sem contato · last: YYYY-MM-DD

🔁 CARRY-OVERS CRÍTICOS / HIGH (<N>)
  [🔺] TASK-... · <título>
  [⏫] TASK-... · <título>

💡 FOCO SUGERIDO
  <1 linha baseada no padrão: se há tasks críticas vencidas, priorize X;
   se stakeholder acima sem contato >30d, considere Y; etc.>

════════════════════════════════════════
Quer criar o daily de hoje? → /new-daily
════════════════════════════════════════
```

## Regras
- Se nenhuma task com prazo: "Sem tasks com prazo hoje ✓"
- Se nenhuma task bloqueada: omitir seção
- Se nenhum stakeholder acima sem contato: "Todos os stakeholders acima com
  contato recente ✓"
- Máximo 5 items por seção para manter a saída escaneável
