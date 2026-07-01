---
description: Gera um briefing pré-reunião com perfis dos participantes, tasks
  abertas, histórico de reuniões, e sugestão de pauta. Oferece criar rascunho
  do meeting note.
argument-hint: "<pessoa1> [pessoa2...] [--topic \"conceito\"]"
---

# /meeting-prep $ARGUMENTS

## Propósito

Comprime 10-15 minutos de traversal manual do vault num único comando.
Para cada pessoa informada, puxa: perfil, tasks abertas, últimas 3 reuniões,
topics relevantes → gera brief + pauta sugerida.

## Parse de argumentos

- Nomes de pessoas: tokens sem `--`
- `--topic "<hint>"`: filtra topics por esse hint
- Exemplo: `/meeting-prep Carlos-Nobre Maycon --topic "ZBB"`

## Procedimento

1. **Para cada pessoa mencionada**:
   a. Resolva para Person file: Glob `AIOS/10-Memory/People/<Nome>*.md`
      (case-insensitive, aceita primeiro match)
   b. Leia o arquivo completo — extraia: role, hierarchy_position,
      interaction_frequency, last_interaction, convicções, tensões produtivas
   c. Primário: `obsidian backlinks file="10-Memory/People/<Nome>"` → filtre
      resultados com `path includes 30-Meetings` e `date >= hoje - 90d`
   d. Fallback: Grep `AIOS/30-Meetings/` por `[[10-Memory/People/<Nome>]]`
   e. Carregue os últimos 3 meeting files encontrados → leia seções
      `> [!decision]` (decisões) e `## Action items` de cada um

2. **Tasks abertas por pessoa**:
   Grep `AIOS/20-Tasks/` por `[[10-Memory/People/<Nome>]]` no corpo ou
   `people:` no frontmatter + `status: todo|in-progress|blocked`.
   Ordene por priority DESC, due ASC.

3. **Topics relevantes** (se `--topic` fornecido):
   Glob `AIOS/10-Memory/Topics/<hint>*.md` + Grep Topics por menções ao hint.
   Leia `maturity` e "O que sei / O que não sei" de cada topic encontrado.
   
   Se `--topic` não fornecido: Grep Topics pelos nomes das pessoas para
   encontrar topics linkados a elas.

4. **Gere o briefing no terminal**:

```markdown
════════════════════════════════════════
  Meeting Brief — <participantes> — <hoje>
════════════════════════════════════════

> [!info] PERFIS

**<Nome>** · <role> · <hierarchy_position> · último contato: <last_interaction>
- Convicções-chave: <extraído de Person file>
- Como interage: <extraído de Person file>
- Tensões produtivas: <se existir>

---

> [!warning] OPEN TASKS COM ESTA PESSOA (<N>)

| Task | Título | Prioridade | Due |
|------|--------|-----------|-----|
| [[TASK-...]] | <título> | 🔺 critical | YYYY-MM-DD |

---

## ÚLTIMAS 3 REUNIÕES

### <título> — <data>
**Decisões**: <lista do callout [!decision]>
**Action items pendentes**: <items não-done>

---

## TOPICS RELEVANTES
- [[10-Memory/Topics/<Topic>]] · <maturity> · <1 linha do que sei>

---

> [!decision] SUGESTÃO DE PAUTA (gerada por IA)
1. <baseado em: open tasks prioritárias + última reunião + context do vault>
2. <...>
3. <...>

════════════════════════════════════════
```

5. **Oferta de criação**:
   Pergunte: "Deseja criar [[30-Meetings/<hoje>-<slug>]] com esta pauta como
   rascunho?"
   - Se sim: crie o meeting file usando `_templates/meeting.md`, pré-popule
     `participants:`, `date:`, e a seção `## Discussão` com os bullets da
     pauta sugerida, deixando as outras seções em branco para preenchimento.
   - Se não: encerre.

## Regras
- Se Person file não encontrado: crie stub mínimo e avise o owner.
- Se nenhuma reunião anterior: informe "Primeira reunião registrada com X".
- Se nenhuma task aberta: "Sem tasks abertas com X ✓".
- Limite o brief a ~50 linhas por pessoa para manter escaneabilidade.
