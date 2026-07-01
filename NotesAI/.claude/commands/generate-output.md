---
description: Gera documentos executivos (one-pagers, status updates) ou mapas
  visuais de projeto em canvas. Escreve em AIOS/50-Outputs/ ou
  AIOS/90-Dashboards/.
argument-hint: "<mode> \"<título>\" [--audience <pessoa>] | canvas <projeto>"
---

# /generate-output $ARGUMENTS

## Modos

### Modo A — Documento executivo
`/generate-output one-pager "<título>" --audience <pessoa>`
`/generate-output status-update "<projeto>"`
`/generate-output handover "<contexto>"`

### Modo B — Canvas de projeto
`/generate-output canvas <projeto>`

---

## MODO A: Documento executivo

### Procedimento

1. **Parse**: extraia modo, título, e `--audience` se presente.

2. **Carregue contexto do audience** (se `--audience`):
   Leia `AIOS/10-Memory/People/<pessoa>.md` → determine estilo de comunicação:
   - `hierarchy_position: above` → conciso, conclusão primeiro, sem jargão técnico
   - peer → balanceado, pode incluir mais detalhe operacional
   - `interaction_frequency: high` → pode ser mais direto

3. **Carregue dados do vault**:
   - Grep `AIOS/20-Tasks/` por keywords do título → tasks relevantes
   - Grep `AIOS/30-Meetings/` por keywords → meetings relevantes
   - Leia Project file correspondente se identificável

4. **Gere `AIOS/50-Outputs/OUT-<YYYYMMDD>-<slug>.md`**:

```yaml
---
id: OUT-YYYYMMDD-<slug>
type: output
title: "<título>"
date: YYYY-MM-DD
audience: "[[10-Memory/People/<pessoa>]]"  # ou null
project: "[[10-Memory/Projects/<proj>]]"   # ou null
tags: [output, <modo>]
---
```

```markdown
> [!info] Para: <audience> | De: Thiago Amorim | <data>

# <Headline — 1 frase de impacto que resume o "so what">

## O que foi feito
- <fato 1 com métrica/resultado se disponível>
- <fato 2>

> [!decision] Próximo passo / Decisão solicitada
- <ação clara com responsável e data se conhecido>

## Timeline
| Marco | Data | Status |
|-------|------|--------|
| <marco 1> | <data> | ✅ / 🔄 / ⏳ |

> [!warning] Riscos / Dependências críticas
- <máx 3 bullets — omita seção se nenhum>
```

5. **Reporte**: `✓ Output criado: [[50-Outputs/OUT-<date>-<slug>]]`

---

## MODO B: Canvas de projeto

### Procedimento

1. **Resolva o projeto**: Glob `AIOS/10-Memory/Projects/<nome>*.md`

2. **Carregue todos os backlinks**:
   - Tasks abertas: Grep `AIOS/20-Tasks/` por `project:` contendo o projeto
   - Meetings recentes (últimos 60d): Grep `AIOS/30-Meetings/` por projeto
   - Pessoas: campo `stakeholders:` + `team:` do Project file
   - Topics: campo `topics:` do Project file

3. **Gere `AIOS/90-Dashboards/<Projeto>-Map.canvas`** usando formato JSON Canvas:

   Layout:
   - **Centro**: nó do projeto (tipo `text`, cor `#4a90d9`)
   - **Direita**: tasks abertas por prioridade
     - critical → `#e74c3c` (vermelho)
     - high → `#e67e22` (laranja)
     - medium/low → `#95a5a6` (cinza)
   - **Esquerda**: People / stakeholders (`#27ae60` verde)
   - **Abaixo**: Topics (`#8e44ad` roxo)
   - **Edges**: task → meeting de origem (se `meeting:` preenchido),
     task → person responsável (se `delegated_to:` preenchido)

   Cada nó deve conter: título curto, link wiki para o arquivo original.
   Posicionamento automático (grid simples): separação de 250px entre nós.

4. **Reporte**: `✓ Canvas criado: [[90-Dashboards/<Projeto>-Map]]`
   Dica: abra no Obsidian (Canvas view) para visualizar o mapa interativo.

---

## Regras
- IDs de output: `OUT-YYYYMMDD-NNN` (NNN = sequencial do dia se >1).
- Nunca invente dados. Use apenas o que está no vault.
- Se dados insuficientes para o título pedido: informe o que falta e pare.
- One-pagers devem caber em 1 página (~400 palavras max).
