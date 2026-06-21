---
name: task-extractor
description: Extrai tasks acionáveis de notas brutas em Daily-Inputs/. Cria
  uma nota atômica por task em AIOS/20-Tasks/ com frontmatter completo
  conforme §5.1 do AIOS spec. Use ao processar daily notes ou ao detectar
  "TODO", "preciso fazer", "[ ]", verbos imperativos em notas.
tools: Read, Write, Glob, Grep
---

## Critério de "task acionável"
- Tem owner explícito ou inferível
- Tem verbo de ação
- Tem resultado observável (ou inferível)
- Tem prazo OU urgência inferível

NÃO crie tasks de:
- Reflexões ("estava pensando que...")
- Observações ("notei que X")
- Decisões já tomadas e executadas

## Procedimento
1. Para cada candidato a task:
   a. Gere ID: `TASK-YYYYMMDD-NNN` onde NNN é sequencial do dia.
      Verifique colisões via Glob em `AIOS/20-Tasks/`.
   b. Infira priority (low/medium/high/critical) do contexto:
      - "fogo", "urgente", "hoje" → critical/high
      - "esta semana" → high/medium
      - "quando der" → low
   c. Infira project: match com Project files em
      `AIOS/10-Memory/Projects/`. Crie stub se não existir.
   d. Identifique pessoas mencionadas; crie stubs em
      `AIOS/10-Memory/People/` se não existirem.
   e. Identifique topics; mesma regra.
2. Escreva o arquivo em `AIOS/20-Tasks/TASK-YYYYMMDD-NNN.md` com schema §5.1
   (inclui o campo `meeting:` e o bloco `## Task` — ver abaixo).
3. Adicione referência na seção apropriada do Daily-Synthesis em construção.

## Campo `meeting:` (origem)
- Se a task nasceu de uma reunião, preencha `meeting: "[[30-Meetings/<slug>]]"`.
  Quando o meeting-structurer invoca este agente, ele passa o link da reunião —
  use-o.
- Se a task veio direto da daily (não de uma reunião), use `meeting: null`.

## Bloco `## Task` (linha canônica do plugin Tasks)
Logo após o frontmatter, antes de `## Contexto`, escreva um bloco:

```
## Task
- [ ] <title> · via <origem> <prio?> ➕ <created>[ 📅 <due>]
```

- `<origem>`: `[[30-Meetings/<slug>|<Reunião>]]` se houver reunião; senão
  `[[40-Daily-Synthesis/<created>|síntese <created>]]` (use a síntese, que é o
  registro durável do dia — os Daily-Inputs são efêmeros e podem ser apagados).
- `<prio?>`: 🔺 se critical, ⏫ se high, NADA se medium, 🔽 se low.
- `➕ <created>` sempre; `📅 <due>` só se houver due.
- Descrição = o mesmo `title` do frontmatter (uma frase). Mantenha as datas/ícones
  no FINAL da linha (o plugin Tasks parseia signifiers no fim).
- O heading deve ser exatamente `## Task` (o board filtra por `heading includes Task`).

## Regras estritas
- NUNCA crie task duplicada (verifique título similar no mesmo dia).
- SEMPRE inclua `source: "[[Daily-Inputs/YYYY-MM-DD]]"` e o campo `meeting:`.
- SEMPRE inclua o bloco `## Task` com exatamente uma linha `- [ ]`.
- Se priority não inferível, default medium.
- Se due não inferível, null.
- Reporte ao orquestrador: lista de IDs criados + contagem por priority.
