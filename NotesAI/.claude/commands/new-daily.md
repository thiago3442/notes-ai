---
description: Cria o arquivo de daily input do dia (ou data específica) e injeta
  contexto matinal — carry-overs, tasks com prazo, stakeholders sem contato.
argument-hint: "[YYYY-MM-DD] (default: hoje)"
---

# /new-daily $ARGUMENTS

## Procedimento

1. **Determine a data**: $ARGUMENTS ou hoje (ISO 8601).

2. **Verifique se já existe**:
   Glob `Daily-Inputs/<data>.md`.
   - Se existir: responda "Daily já criado — [[Daily-Inputs/<data>]]" e PARE.

3. **Crie o arquivo**:
   - Primário: `obsidian create name="<data>" template="daily-input" silent`
     (usa o Obsidian CLI para criar a partir do template oficial; não abre o
     arquivo na UI graças ao flag `silent`)
   - Fallback (Obsidian não rodando): escreva diretamente em
     `Daily-Inputs/<data>.md` usando o conteúdo de `_templates/daily-input.md`
     como base, substituindo `YYYY-MM-DD` pela data correta.
   
   **NOTA**: `/new-daily` é o ÚNICO comando autorizado a escrever em
   `Daily-Inputs/`. Agentes de processamento (process-daily, task-extractor,
   etc.) NUNCA escrevem aqui.

4. **Injete contexto matinal** (append no arquivo criado):

```markdown
---
## Contexto matinal — <data>

### ⚡ Tasks com prazo hoje ou vencidas
<!-- gerado por /new-daily -->
<lista de AIOS/20-Tasks/ com due == <data> ou due < <data>, status != done>

### 🔁 Carry-overs críticos / high (de ontem)
<!-- da síntese anterior AIOS/40-Daily-Synthesis/<data-1>.md, seção carry-overs -->
<máximo 5 items high/critical ainda abertos>

### 👥 Stakeholders acima sem contato recente (>14 dias)
<!-- People com hierarchy_position: above E last_interaction < <data> - 14d ou null -->
<lista com nome, role, dias desde último contato>
---
```

   Para popular o contexto matinal:
   - Tasks com prazo: Grep `AIOS/20-Tasks/` por `due: <data>` ou
     `due:` < data de hoje, filtre `status: todo|in-progress|blocked`
   - Carry-overs: Leia `AIOS/40-Daily-Synthesis/<ontem>.md`, seção
     "Carry-overs" — extraia itens com prioridade high/critical
   - Stakeholders: Glob `AIOS/10-Memory/People/` → filtre
     `hierarchy_position: above` + (`last_interaction: null` OU
     `last_interaction` < <data> - 14 dias)

5. **Reporte**:
   ```
   ✓ Daily criada: [[Daily-Inputs/<data>]]
   ✓ Tasks com prazo hoje: N
   ✓ Carry-overs injetados: M (X critical, Y high)
   ✓ Stakeholders acima sem contato: K pessoas
   
   Pronto para preencher. Rode /process-daily <data> ao final do dia.
   ```
