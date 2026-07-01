---
description: Processa a daily input do dia (ou data específica) e gera todas
  as notas estruturadas em AIOS/.
argument-hint: "[YYYY-MM-DD] (default: hoje)"
---

# /process-daily $ARGUMENTS

## Procedimento orquestrado

1. Determine data: $ARGUMENTS ou hoje.
2. Leia `Daily-Inputs/<data>.md`. Se não existe, aborte com mensagem clara.

2b. **Reconcile checkbox ⇄ status** (o board é a fonte de verdade para "done"):
   Para cada task em `AIOS/20-Tasks/` cuja linha canônica `## Task` esteja
   marcada (`- [x]`) mas o frontmatter ainda diga `status: todo|in-progress|blocked`,
   atualize `status: done` (e registre data). Inversamente, se foi desmarcada e
   o status era `done`, volte para `todo`. Isso mantém os dashboards Dataview
   (Active-Tasks, This-Week, weekly-review) coerentes com o que você marcou.

3. **Fase 1 — Confronto** (PRIMEIRO):
   Invoque @contradiction-detector com a daily input.
   Se confrontos forem apresentados, PAUSE e aguarde input do owner.
   Para cada confronto resolvido, invoque @memory-curator.

4. **Fase 2 — Extração**:
   - Invoque @task-extractor → tasks em AIOS/20-Tasks/
   - Invoque @meeting-structurer → meetings em AIOS/30-Meetings/
   - Invoque @topic-classifier → topics em AIOS/10-Memory/Topics/

5. **Fase 3 — Linking**:
   Invoque @knowledge-linker para fechar conexões.

6. **Fase 4 — Síntese**:
   Gere `AIOS/40-Daily-Synthesis/<data>.md` conforme §5.6 com:
   - Resumo executivo (3-5 linhas)
   - Links para tudo criado
   - Carry-overs do dia anterior (tasks não-done de Daily-Synthesis anterior);
     tasks estagnadas >12 dias devem aparecer num bloco:
     ```
     > [!warning] Estagnadas (12+ dias)
     > Resolver ou cancelar — acúmulo sinaliza priorização errada.
     - [[20-Tasks/TASK-...]]
     ```
   - Identity changes (lista de changelog entries do ciclo)

7. **Reporte final**:
   ```
   ✓ Daily processed: <data>
   ✓ Tasks created: N (X critical, Y high, Z medium, W low)
   ✓ Meetings processed: M
   ✓ Topics updated: K (J new)
   ✓ Contradictions resolved: A (B replaced, C nuanced, D deferred)
   ✓ Changelog entries: [[_changelog/...]] + ...
   ✓ Synthesis: [[40-Daily-Synthesis/<data>]]
   ```
