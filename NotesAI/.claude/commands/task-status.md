---
description: Atualiza status de uma task com log de timestamp.
argument-hint: <TASK-ID> <novo-status> [comentário]
---

# /task-status $ARGUMENTS

1. Parse argumentos: TASK-ID, status (todo|in-progress|blocked|done|cancelled),
   comentário opcional.
2. Localize `AIOS/20-Tasks/<TASK-ID>.md`.
3. Atualize frontmatter `status`.
4. Adicione entry em seção "Atividade" com timestamp + status + comentário.
5. Se status=done: registre data de conclusão em frontmatter.
6. Reporte: task atualizada + link.
