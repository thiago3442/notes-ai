---
description: Revisão mensal ativa de cada arquivo em AIOS/00-Identity/.
  Provoca o owner a revalidar beliefs.
---

# /identity-review

1. Para cada arquivo em `AIOS/00-Identity/`:
   a. Verifique `last_reviewed` no frontmatter.
   b. Se >30 dias: marque para revisão.

2. Apresente ao owner, um arquivo por vez:
   ```
   📋 Reviewing: [[<arquivo>]]
   Last reviewed: <data> (XX dias atrás)
   Current version: <X.Y>

   <conteúdo do arquivo>

   Perguntas:
   1. Você ainda assinaria isso hoje?
   2. Exemplo recente que sustenta?
   3. Exemplo recente que contradiz?
   ```

3. Capture respostas. Se houver mudanças, invoque @memory-curator.

4. Atualize `last_reviewed` mesmo se nenhuma mudança (registra que foi
   revisado e mantido).

5. Reporte: arquivos revisados, mudanças aplicadas, próxima revisão.
