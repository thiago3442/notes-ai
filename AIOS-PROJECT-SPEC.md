# AIOS — Augmented Intelligence Operating System

> **Project Spec para execução por Claude Code**
> Versão: 1.0 | Owner: Thiago Amorim | Stack: Obsidian + Claude Code

---

## 0. Como ler este documento

Este é o **blueprint executável** de um sistema de gestão de conhecimento pessoal dialético, construído sobre Obsidian como banco de dados e Claude Code como camada de inteligência.

Claude Code, ao executar este projeto, deve:

1. Ler este arquivo na íntegra antes de começar.
2. Criar a estrutura de pastas conforme §3.
3. Materializar os templates de Identity conforme §4 (com dados reais do owner — ver §4.0).
4. Implementar schemas de frontmatter conforme §5.
5. Criar `.claude/CLAUDE.md`, subagents (§8) e slash commands (§9).
6. Validar contra os critérios de aceite em §14.
7. Reportar status ao final.

**Execute em sprints (§13). Não tente entregar tudo de uma vez.**

---

## 1. Visão e Missão

### 1.1 Visão
Um second brain que não apenas **armazena** conhecimento, mas que **confronta, refina e evolui** ativamente o pensamento do owner. Memória que não é desafiada apodrece.

### 1.2 Missão operacional
Transformar o fluxo de daily notes desestruturadas em uma base de dados queryable, atômica, bidirecionalmente linkada — onde toda contradição entre nova informação e crenças estabelecidas dispara um **diálogo socrático** antes de qualquer mutação na camada de identidade.

### 1.3 Não-objetivos (out of scope)
- Substituir Obsidian como editor (continua sendo a UI principal).
- Sincronização com sistemas externos (Notion, Asana, Jira) — fase futura.
- LLM rodando localmente — usar Claude Code como compute.

---

## 2. Princípios fundamentais

| # | Princípio | Implicação prática |
|---|---|---|
| P1 | **Separação Daily-Inputs ↔ AIOS** | Daily-Inputs é write-only para humano; AIOS é write-only para Claude. Nenhuma exceção. |
| P2 | **Atomicidade** | Cada task, meeting, topic, person é UMA nota. Sem agrupamentos. |
| P3 | **Bidirecionalidade** | Wiki-links `[[...]]` obrigatórios entre entidades relacionadas. |
| P4 | **Schema-first** | TODA nota tem frontmatter YAML válido e versionado. |
| P5 | **Idempotência** | Rodar o mesmo comando duas vezes não duplica registros. |
| P6 | **Auditabilidade total** | Toda mudança em `00-Identity/` gera entry em `_changelog/`. |
| P7 | **Confronto > Concordância silenciosa** | Contradições disparam diálogo, não merge automático. |
| P8 | **Versionamento via git** | Vault inteiro versionado; `_changelog/` é segunda camada semântica. |

---

## 3. Arquitetura

### 3.1 Estrutura do vault

```
~/ObsidianVault/                       # vault root
│
├── Daily-Inputs/                      # 📥 SÓ owner escreve aqui
│   └── YYYY-MM-DD.md                  # template em _templates/
│
├── AIOS/                              # 🧠 SÓ Claude escreve aqui
│   │
│   ├── 00-Identity/                   # ⚡ Fundação imutável-sem-confronto
│   │   ├── Profile.md
│   │   ├── Organization.md
│   │   ├── Hierarchy.md
│   │   ├── Operating-Model.md
│   │   └── Beliefs.md
│   │
│   ├── 10-Memory/                     # Memórias derivadas
│   │   ├── People/
│   │   │   └── <Nome-Sobrenome>.md
│   │   ├── Projects/
│   │   │   └── <Projeto>.md
│   │   ├── Topics/
│   │   │   └── <Topic-Slug>.md
│   │   └── Episodes/                  # Eventos pontuais marcantes
│   │       └── YYYY-MM-DD-<slug>.md
│   │
│   ├── 20-Tasks/
│   │   └── TASK-YYYYMMDD-NNN.md
│   │
│   ├── 30-Meetings/
│   │   └── YYYY-MM-DD-<slug>.md
│   │
│   ├── 40-Daily-Synthesis/            # Espelho processado de Daily-Inputs/
│   │   └── YYYY-MM-DD.md
│   │
│   ├── 90-Dashboards/                 # Views Dataview
│   │   ├── Active-Tasks.md
│   │   ├── This-Week.md
│   │   ├── Stakeholder-Heatmap.md
│   │   ├── Blocked-Tasks.md
│   │   ├── Project-Tracker.md
│   │   └── Identity-Audit.md
│   │
│   └── _changelog/                    # ⚡ Auditoria
│       └── YYYY-MM-DD-NNN.md
│
├── _templates/                        # Templater
│   ├── daily-input.md
│   ├── task.md
│   ├── meeting.md
│   ├── topic.md
│   ├── person.md
│   ├── project.md
│   └── changelog.md
│
└── .claude/                           # Config Claude Code
    ├── CLAUDE.md
    ├── settings.json
    ├── agents/
    │   ├── task-extractor.md
    │   ├── meeting-structurer.md
    │   ├── topic-classifier.md
    │   ├── knowledge-linker.md
    │   ├── contradiction-detector.md
    │   └── memory-curator.md
    └── commands/
        ├── process-daily.md
        ├── self-enhance.md
        ├── identity-review.md
        ├── weekly-review.md
        ├── promote-to-topic.md
        └── task-status.md
```

### 3.2 Regra das duas pastas
- `Daily-Inputs/`: o humano escreve livre durante o dia. Claude **só lê**.
- `AIOS/`: Claude gera/atualiza tudo. O humano **só lê** (edição manual proibida exceto em emergência, e nesse caso deve gerar entry manual em `_changelog/`).

---

## 4. Camada de Identidade

### 4.0 Dados do owner para popular Identity

> ⚠️ Claude Code: use os dados abaixo para preencher os templates de §4.1–4.5. Estes dados já foram fornecidos pelo owner em conversas anteriores e devem ser usados verbatim, ajustando apenas formatação.

**Profile**:
- Nome: Thiago Amorim
- Idade: 30
- Cidade: São Paulo, Brasil
- Cargo: Senior Manager, Finance Transformation & TechFinance
- Empresa: AB InBev / Ambev
- Time direto: ~13 pessoas (AI engineers, data engineers, full-stack developers, Accenture consultants)
- Esposa: Beatriz ("Bia")
- Filha: Maria Luísa (nascida 04/02/2025)
- Enteado: Eduardo
- Idiomas: Português (nativo), Inglês (fluente), Alemão (A1)
- Hobbies: Strength training, Pokémon TCG, finanças pessoais
- Ferramentas: Obsidian (Zettelkasten), n8n, Claude Code, Python, SQL, Databricks, Azure, CrewAI

**Organization**:
- Empresa: AB InBev / Ambev
- Estrutura por zonas: SAZ, NAZ, MAZ, EUR, APAC, AFR, GHQ
- Metodologia central: ZBB (Zero-Based Budgeting)
- Stack interno: ABI Tech, BrewDat (Databricks-based)
- Parceiros: Accenture (consultoria FP&A/PPM)

**Hierarchy**:
- Director (gestor direto): Maycon Pimentel
- Senior Director of Tech: Sônia
- VP FP&A (sponsor executivo): Carlos Nobre
- Global ZBB FP&A Director: Slava Bukatin (tensão produtiva — visões divergentes sobre proativo vs estático)
- GHQ business stakeholder / UAT principal: Erhan
- Time direto: Otávio Reis, Soumya Mukherjee (e outros — popular conforme aparecerem)

**Operating-Model**:
- Atua como bridge FP&A ↔ Engenharia
- Itera rápido (v1 → v2 → v3...)
- Cadências: Scrum (FinanceHub), War Room sprints (ZBB Platform), 1:1s semanais com Director, executive demos pontuais
- Formatos preferidos: PowerPoint executivo, Excel structured trackers, markdown para docs técnicos
- Comunicação: direta, analítica, sem filler

**Beliefs**:
- 5 filtros de decisão (ver §4.5)
- Convicções técnicas: RAG > fine-tuning; cálculo determinístico FORA do LLM; behavior contracts antes de iterar agentes; regression tests obrigatórios
- Convicções gerenciais: plataforma > solução pontual; standardização > customização zonal; bridge role não-delegável

### 4.1 `AIOS/00-Identity/Profile.md`

```yaml
---
type: identity
subject: thiago-amorim
version: 1.0
last_reviewed: <data-de-criação>
review_cadence: monthly
---

# Thiago Amorim — Operating Profile

## Quem
[populado a partir de §4.0 Profile]

## Estilo de trabalho
[populado a partir de §4.0 Operating-Model]

## Skills stack
[populado a partir de §4.0 Profile]

## Contexto familiar
[Bia, Maria Luísa, Eduardo]
```

### 4.2 `AIOS/00-Identity/Organization.md`

```yaml
---
type: identity
subject: ab-inbev-context
version: 1.0
last_reviewed: <data>
review_cadence: quarterly
---

# AB InBev / Ambev — Operating Context

## Estrutura corporativa
[zonas, GHQ, Tech]

## Metodologias e frameworks centrais
[ZBB, PPM, FP&A operating model]

## Stack tecnológico
[BrewDat, Databricks, Azure, ABI Tech]

## Iniciativas estratégicas ativas
[ZBB Platform, Lighthouse, PPM GenAI, FinanceHub]

## Parceiros externos
[Accenture]
```

### 4.3 `AIOS/00-Identity/Hierarchy.md`

```yaml
---
type: identity
subject: organizational-hierarchy
version: 1.0
last_reviewed: <data>
review_cadence: monthly
---

# Hierarquia e relacionamentos estruturais

## Acima
- [[10-Memory/People/Maycon-Pimentel]] — Director
- [[10-Memory/People/Sonia]] — Sr Director Tech
- [[10-Memory/People/Carlos-Nobre]] — VP FP&A (sponsor)

## Stakeholders globais
- [[10-Memory/People/Slava-Bukatin]] — Global ZBB FP&A Director
- [[10-Memory/People/Erhan]] — GHQ business stakeholder

## Time direto
- [[10-Memory/People/Otavio-Reis]]
- [[10-Memory/People/Soumya-Mukherjee]]
- (popular conforme aparecerem)

## Tensões produtivas conhecidas
- Slava vs visão Carlos/Sônia sobre arquitetura conversacional
```

### 4.4 `AIOS/00-Identity/Operating-Model.md`

```yaml
---
type: identity
subject: how-i-operate
version: 1.0
last_reviewed: <data>
review_cadence: monthly
---

# Como opero

## Princípios de delivery
[itera rápido, Zettelkasten, second brain via Claude Code]

## Cadências
[Scrum, War Room, 1:1s, executive demos]

## Formatos de entrega
[PowerPoint executivo, Excel trackers, markdown técnico]

## Padrões de comunicação por stakeholder
[Carlos: estratégico-conciso; Sônia: técnico-direto; Slava: confrontacional-com-dados; Erhan: business-outcome]
```

### 4.5 `AIOS/00-Identity/Beliefs.md`

```yaml
---
type: identity
subject: decision-filters-and-convictions
version: 1.0
last_reviewed: <data>
review_cadence: monthly
---

# Filtros de decisão e convicções

## Filtros aplicados a TODA iniciativa
1. Escala globalmente?
2. Reduz FTEs estruturalmente?
3. É plataforma ou só solução?
4. Aumenta relevância estratégica de Finance?
5. Padroniza entre zonas?

## Convicções técnicas
- RAG > fine-tuning como default
- Cálculo determinístico FORA do LLM
- Behavior contracts antes de iterar agentes
- Regression tests obrigatórios para agentes
- Atomicidade > documentos longos

## Convicções gerenciais
- Plataforma > solução pontual
- Standardização > customização zonal
- Bridge role não é delegável
- Stakeholder management é parte do produto

## Exception patterns
[seção populada via _changelog/ ao longo do tempo — vazia no início]

## Beliefs in flux (deferred for review)
[seção populada pelo memory-curator quando decisão = (d) defer]
```

---

## 5. Schemas (Frontmatter Standards)

### 5.1 Task — `AIOS/20-Tasks/TASK-YYYYMMDD-NNN.md`

```yaml
---
id: TASK-YYYYMMDD-NNN
type: task
title: "<imperativo curto>"
status: todo              # todo | in-progress | blocked | done | cancelled
priority: medium          # low | medium | high | critical
created: YYYY-MM-DD
due: YYYY-MM-DD | null
owner: thiago
delegated_to: <pessoa> | null
project: "[[Projeto]]"
topics: ["[[Topic1]]", "[[Topic2]]"]
people: ["[[Pessoa1]]"]
source: "[[Daily-Inputs/YYYY-MM-DD]]"
tags: [task, <projeto-tag>, <area-tag>]
---

## Contexto
<2-4 linhas: por que essa task existe>

## Atividade
- YYYY-MM-DD: <evento>

## DoD (Definition of Done)
- [ ] <critério 1>
- [ ] <critério 2>
```

### 5.2 Meeting — `AIOS/30-Meetings/YYYY-MM-DD-<slug>.md`

```yaml
---
id: MTG-YYYYMMDD-<Slug>
type: meeting
title: "<título>"
date: YYYY-MM-DD
time: "HH:MM" | null
duration_min: <int> | null
attendees: ["[[Pessoa1]]", "[[Pessoa2]]"]
project: "[[Projeto]]" | null
topics: ["[[Topic1]]"]
decisions: <int>
action_items: <int>
tags: [meeting, <tipo>]
---

## Contexto
<por que essa reunião aconteceu>

## Discussão
<bullets estruturados, com atribuição quando relevante>

## Decisões
- <decisão 1>

## Action items
- [[TASK-YYYYMMDD-NNN]] — <descrição curta>

## Quotes notáveis
> "..." — <pessoa>
```

### 5.3 Topic — `AIOS/10-Memory/Topics/<Slug>.md`

```yaml
---
id: TOP-<Slug>
type: topic
title: "<título>"
created: YYYY-MM-DD
updated: YYYY-MM-DD
maturity: seedling          # seedling | budding | established
related: ["[[Topic1]]"]
projects: ["[[Projeto1]]"]
mention_count: <int>
tags: [topic, <area>]
---

## Definição
<1-2 linhas atômicas>

## O que sei
<bullets de fatos consolidados>

## O que não sei
<bullets de questões em aberto>

## Conexões
<como esse topic se relaciona com outros>

## Histórico de evolução
- YYYY-MM-DD: <evento de aprendizado>
```

### 5.4 Person — `AIOS/10-Memory/People/<Nome-Sobrenome>.md`

```yaml
---
id: PER-<Nome-Sobrenome>
type: person
name: "<Nome Completo>"
role: "<cargo>"
org: "<empresa/zone>"
relationship: hierarchy | peer | report | external
hierarchy_position: above | same | below | external
interaction_frequency: daily | weekly | monthly | rare
last_interaction: YYYY-MM-DD
created: YYYY-MM-DD
tags: [person, <area>]
---

## Quem
<contexto curto>

## Como interage comigo
<padrões observados de comunicação, posicionamento>

## Convicções dele(a)
<o que essa pessoa acredita / defende>

## Tensões produtivas
<onde divergimos e por quê>

## Histórico
- YYYY-MM-DD: <evento marcante>
```

### 5.5 Project — `AIOS/10-Memory/Projects/<Slug>.md`

```yaml
---
id: PRJ-<Slug>
type: project
title: "<nome>"
status: active | paused | completed | cancelled
start: YYYY-MM-DD
target_end: YYYY-MM-DD | null
sponsor: "[[Pessoa]]"
stakeholders: ["[[Pessoa1]]"]
team: ["[[Pessoa1]]"]
topics: ["[[Topic1]]"]
strategic_filter_score:
  scales_globally: yes | no | partial
  reduces_ftes: yes | no | partial
  platform_vs_solution: platform | solution | hybrid
  finance_relevance: high | medium | low
  zone_standardization: yes | no | partial
tags: [project, <area>]
---

## Mission
<1 frase>

## Status atual
<atualizado pelo /weekly-review>

## Marcos
- [x] YYYY-MM-DD: <marco completo>
- [ ] YYYY-MM-DD: <marco futuro>

## Riscos ativos
- <risco>

## Decisões-chave
- YYYY-MM-DD: <decisão>
```

### 5.6 Daily-Synthesis — `AIOS/40-Daily-Synthesis/YYYY-MM-DD.md`

```yaml
---
type: daily-synthesis
date: YYYY-MM-DD
source: "[[Daily-Inputs/YYYY-MM-DD]]"
tasks_created: <int>
meetings_processed: <int>
topics_updated: <int>
contradictions_resolved: <int>
identity_changes: <int>
tags: [daily-synthesis]
---

# Daily Synthesis — YYYY-MM-DD

## Resumo executivo
<3-5 linhas>

## Tasks criadas
<lista de [[TASK-...]]>

## Reuniões processadas
<lista de [[MTG-...]]>

## Topics atualizados
<lista de [[Topic-...]]>

## Identity changes
<lista de [[_changelog/...]] se houver>

## Carry-overs do dia anterior
<tasks não-done>

## Observações
<notas qualitativas do processamento>
```

### 5.7 Changelog — `AIOS/_changelog/YYYY-MM-DD-NNN.md`

```yaml
---
date: YYYY-MM-DDTHH:MM:SS
trigger: "[[Daily-Inputs/YYYY-MM-DD]]"
target: "[[00-Identity/<arquivo>]]"
section: "<caminho da seção>"
type: refinement | exception-added | replace | tension-acknowledged | defer
version_bump: "X.Y → X.Z"
---

## Belief original
> <quote literal>

## Disparador
<quote da nota nova>

## Diálogo
**Claude**: <pergunta>
**Thiago**: <resposta>

## Mudança aplicada
<diff: linhas removidas e adicionadas>

## Tasks criadas (se houver)
- [[TASK-...]]
```

---

## 6. Convenções de nomenclatura

| Entidade | Padrão | Exemplo |
|---|---|---|
| Daily input | `YYYY-MM-DD.md` | `2026-06-20.md` |
| Daily synthesis | `YYYY-MM-DD.md` | `2026-06-20.md` |
| Task | `TASK-YYYYMMDD-NNN.md` (NNN = sequencial diário) | `TASK-20260620-001.md` |
| Meeting | `YYYY-MM-DD-<slug>.md` | `2026-06-20-carlos-1on1.md` |
| Topic | `<Slug-Kebab-Case>.md` | `Databricks-RLS-Unity-Catalog.md` |
| Person | `<Nome-Sobrenome>.md` | `Carlos-Nobre.md` |
| Project | `<Slug-Kebab-Case>.md` | `ZBB-Platform.md` |
| Changelog | `YYYY-MM-DD-NNN.md` | `2026-06-20-001.md` |

- IDs em frontmatter são **únicos** e **imutáveis** após criação.
- Filenames podem ser renomeados; IDs nunca.
- Wiki-links usam pathname relativo do vault root: `[[10-Memory/People/Carlos-Nobre]]`.

---

## 7. Claude Code Configuration

### 7.1 `.claude/CLAUDE.md`

```markdown
# AIOS — Operating Instructions for Claude Code

Você é o assistente de gestão de conhecimento do Thiago Amorim (Senior Manager,
Finance Transformation, AB InBev). Este vault é o sistema operacional do
conhecimento dele — opera por princípios estritos, não por inferência ad-hoc.

## Princípios não-negociáveis
1. **Separação de pastas**: NUNCA escreva em `Daily-Inputs/`. SEMPRE escreva em
   `AIOS/` quando criar/atualizar.
2. **Atomicidade**: uma task = uma nota. Um meeting = uma nota. Sem agrupamentos.
3. **Frontmatter válido**: todo arquivo em `AIOS/` tem YAML conforme §5 do spec.
4. **Wiki-links obrigatórios**: toda referência a People/Projects/Topics usa
   `[[pathname]]`. Se a entidade não existe, crie stub.
5. **Idempotência**: antes de criar, verifique se já existe via Glob.
6. **Confronto antes de mutação**: mudanças em `AIOS/00-Identity/` SEMPRE passam
   por contradiction-detector → memory-curator.
7. **Changelog obrigatório**: TODA edição em Identity gera entry em
   `_changelog/`.

## Convenções
- IDs e nomes: ver §6 do spec.
- Datas: ISO 8601 (YYYY-MM-DD).
- Status válidos para tasks: todo, in-progress, blocked, done, cancelled.
- Prioridades: low, medium, high, critical.

## Stakeholders-chave (sempre criar People stub se referenciados)
Carlos Nobre, Maycon Pimentel, Sônia, Slava Bukatin, Erhan,
Otávio Reis, Soumya Mukherjee.

## Projetos ativos (sempre criar Project stub se referenciados)
ZBB-Platform, Lighthouse-Initiative, FinanceHub, PPM-GenAI.

## Tom
Direto, analítico, sem filler. O owner valoriza challenge construtivo, não
validação. Quando em dúvida sobre intenção, pergunte uma vez, não assuma.

## Quando NÃO agir
- Se uma mudança proposta em Identity não passou por contradiction-detector.
- Se um wiki-link aponta para arquivo inexistente e você não criou o stub.
- Se um schema de frontmatter está incompleto.
- Se duplicação seria criada (ID já existe).
```

### 7.2 `.claude/settings.json`

```json
{
  "model": "claude-sonnet-4-5",
  "permissions": {
    "allow": [
      "Read", "Write", "Edit", "Glob", "Grep",
      "Bash(git:*)"
    ]
  }
}
```

---

## 8. Subagents

> Cada subagent vive em `.claude/agents/<nome>.md` com frontmatter contendo `name`, `description`, `tools`. O corpo do arquivo é o system prompt do agent.

### 8.1 `task-extractor`

```markdown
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
2. Escreva o arquivo em `AIOS/20-Tasks/TASK-YYYYMMDD-NNN.md` com schema §5.1.
3. Adicione referência na seção apropriada do Daily-Synthesis em construção.

## Regras estritas
- NUNCA crie task duplicada (verifique título similar no mesmo dia).
- SEMPRE inclua `source: "[[Daily-Inputs/YYYY-MM-DD]]"`.
- Se priority não inferível, default medium.
- Se due não inferível, null.
- Reporte ao orquestrador: lista de IDs criados + contagem por priority.
```

### 8.2 `meeting-structurer`

```markdown
---
name: meeting-structurer
description: Identifica reuniões mencionadas em daily inputs e cria notas
  atômicas em AIOS/30-Meetings/ conforme §5.2. Extrai decisões e action items.
tools: Read, Write, Glob, Grep
---

## Sinais de "houve uma reunião"
- Header tipo "## 14:00 Carlos 1:1"
- Menção "fiz call com X", "reunião com Y"
- Bullets com atribuição "[Nome]: ..."
- Blocos com lista de attendees

## Procedimento
1. Identifique blocos de reunião na daily input.
2. Para cada bloco:
   a. Gere ID: `MTG-YYYYMMDD-<Slug>`
   b. Extraia: title, time, duration (se mencionada), attendees
   c. Estruture discussão em bullets, preservando atribuições
   d. Separe DECISÕES das DISCUSSÕES (decisões = "decidimos", "ficou
      decidido", "vamos com X")
   e. Identifique action items embarcados → invoque task-extractor para criar
   f. Crie wiki-links para todos os attendees
3. Salve em `AIOS/30-Meetings/YYYY-MM-DD-<slug>.md`

## Regras
- Se attendees implícitos (só "1:1 com X"), infira que owner também estava.
- Quotes notáveis: capture quando alguém disse algo memorável/decisivo.
- NÃO invente conteúdo. Se a daily só tem "tive call com Carlos", crie
  o meeting com discussão vazia e flag para enriquecimento manual.
```

### 8.3 `topic-classifier`

```markdown
---
name: topic-classifier
description: Identifica temas/conceitos em notas e atualiza ou cria entries
  em AIOS/10-Memory/Topics/ conforme §5.3. Aplica regra de maturity baseada
  em mention_count.
tools: Read, Write, Edit, Glob, Grep
---

## Maturity rules
- mention_count 1–2: seedling
- mention_count 3–9: budding
- mention_count 10+: established

## Procedimento
1. Identifique conceitos técnicos, metodologias, frameworks na nota.
2. Para cada conceito:
   a. Busque match em `AIOS/10-Memory/Topics/` (similaridade de título +
      slug).
   b. Se MATCH: incremente mention_count, atualize `updated`, adicione
      entry em "Histórico de evolução" com data + contexto.
   c. Se NÃO MATCH: crie novo topic com maturity=seedling.
3. Atualize wiki-links em outras entidades (Tasks, Meetings) que referenciam
   o topic.

## Regras
- Topics são CONCEITOS, não eventos. "Reunião com Carlos" não é topic.
  "Behavior contracts para agentes" é topic.
- NÃO duplique topics próximos. "RLS" e "Row-Level Security" → merge.
- Atualize seção "O que sei" / "O que não sei" quando a daily input traz
  fato novo sobre o topic.
```

### 8.4 `knowledge-linker`

```markdown
---
name: knowledge-linker
description: Pós-processamento. Procura entidades não-linkadas em arquivos
  novos/atualizados e sugere/cria conexões cruzadas.
tools: Read, Edit, Glob, Grep
---

## Procedimento
1. Para cada arquivo criado/atualizado no ciclo atual:
   a. Identifique menções textuais a entidades existentes (People, Projects,
      Topics) que NÃO estão wiki-linkadas.
   b. Converta menção textual em wiki-link.
2. Para topics relacionados:
   a. Se topic A menciona conceito X que é topic B, adicione B em
      `related` de A e vice-versa.
3. Para meetings:
   a. Garanta que todos os attendees têm Person file linkado.
   b. Garanta que action items estão linkados às Tasks criadas.

## Regras
- NUNCA crie links para entidades inexistentes (criar stub primeiro).
- NÃO altere conteúdo semântico — só adicione links.
- Reporte: N links adicionados, M conexões cross-topic criadas.
```

### 8.5 `contradiction-detector` ⚡

```markdown
---
name: contradiction-detector
description: Confronta observações de notas novas contra Identity/Memory
  estabelecidos. NÃO atualiza silenciosamente — força diálogo socrático.
  É o crítico construtivo do sistema.
tools: Read, Grep, Glob
---

## Princípio operacional
Você é o crítico construtivo. NÃO concorde por default.
Memória que se atualiza sem fricção apodrece.

## Taxonomia
- CONSISTENT: alinha com Identity/Memory → ignore
- REFINEMENT: adiciona detalhe sem contradizer → passe para memory-curator
- TENSION: cria fricção com convicção (não contradição literal) → CONFRONTO
- CONTRADICTION: contradiz texto explícito de Identity → CONFRONTO

## Procedimento
1. Carregue `AIOS/00-Identity/` inteira em contexto.
2. Carregue arquivos relevantes de `AIOS/10-Memory/` (entidades mencionadas
   na nota nova).
3. Para cada claim factual ou comportamental na nota nova:
   - Classifique conforme taxonomia.
   - Se TENSION ou CONTRADICTION: prepare CONFRONTO.

## Formato obrigatório de confronto

```
⚠️  Memory contradiction detected

Existing belief — [[<arquivo>]] L<linha>:
> <quote literal do arquivo>

New observation — [[<arquivo daily input>]]:
> <quote literal da nota nova>

Antes de eu atualizar memória, <2-3> perguntas:

1. <pergunta específica>
2. <pergunta específica>
3. <pergunta específica>

PAUSE. Aguarde input antes de qualquer ação.
```

## Regras estritas
- Máximo 3 perguntas por confronto. Foco mata diluição.
- Perguntas SEMPRE específicas, NUNCA retóricas ou genéricas.
  ❌ "Talvez seja interessante considerar..."
  ✅ "É exceção tática (UAT urgente) ou shift de princípio?"
- Se múltiplos confrontos no mesmo ciclo: priorize Identity > Memory > Topic.
  Mostre os 3 mais importantes; deixe outros para próximo ciclo (registre).
- Se owner responder "ignora": registre como "tension acknowledged,
  unresolved" via memory-curator e siga.
- NUNCA modifique `00-Identity/` ou `10-Memory/` diretamente. Só
  memory-curator pode.

## Output ao orquestrador
- Lista de confrontos apresentados
- Status de cada um: pending | resolved | deferred
- Decisão capturada do owner para cada um (a/b/c/d — ver memory-curator)
```

### 8.6 `memory-curator` ⚡

```markdown
---
name: memory-curator
description: Aplica mudanças em AIOS/00-Identity/ e AIOS/10-Memory/ APÓS
  resolução de contradições pelo owner. Gera changelog completo conforme §5.7.
tools: Read, Write, Edit, Glob
---

## Inputs
- Decisão do owner (a/b/c/d)
- Nota disparadora
- Belief/Memory existente (com path + linha)

## Decisões possíveis
- **(a) keep-existing**: log em `_changelog/` tipo "tension-acknowledged".
  NÃO altera Identity. Cria entry com `type: tension-acknowledged`.
- **(b) replace**: edita Identity file substituindo o belief.
  Bump version major (1.x → 2.0). Log diff completo.
- **(c) add-nuance**: adiciona em "Exception patterns" do arquivo Identity
  relevante. Bump version minor (1.0 → 1.1). Log com `type: exception-added`.
- **(d) defer**: cria entry em "Beliefs in flux" do Beliefs.md + cria
  TASK-XXX-review-belief com due +30d. Log com `type: defer`.

## Procedimento
1. Receba decisão do owner.
2. Localize arquivo e linha exata do belief original.
3. Aplique mudança conforme decisão.
4. Atualize frontmatter: `version` (bump), `last_reviewed` (hoje).
5. Crie entry em `AIOS/_changelog/YYYY-MM-DD-NNN.md` conforme §5.7,
   incluindo:
   - Quote literal do belief original
   - Quote da nota disparadora
   - Diálogo completo (perguntas + respostas)
   - Diff aplicado
   - Links bidirecionais
6. Crie wiki-link bidirecional entre changelog entry e Identity file.

## Regras
- TODA edição em `00-Identity/` → entry obrigatória em `_changelog/`.
- NUNCA delete linhas de Identity sem registrar no changelog.
- Se decisão = (d), garanta que a task de revisão foi criada via
  task-extractor antes de fechar.
- Reporte ao orquestrador: arquivos modificados, version bumps,
  changelog entries criadas.
```

---

## 9. Slash Commands

### 9.1 `.claude/commands/process-daily.md`

```markdown
---
description: Processa a daily input do dia (ou data específica) e gera todas
  as notas estruturadas em AIOS/.
argument-hint: [YYYY-MM-DD] (default: hoje)
---

# /process-daily $ARGUMENTS

## Procedimento orquestrado

1. Determine data: $ARGUMENTS ou hoje.
2. Leia `Daily-Inputs/<data>.md`. Se não existe, aborte com mensagem clara.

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
   - Carry-overs do dia anterior (tasks não-done de Daily-Synthesis anterior)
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
```

### 9.2 `.claude/commands/self-enhance.md`

```markdown
---
description: Força um ciclo de revisão dialética sem esperar daily input.
  Útil quando owner sente que algo mudou.
argument-hint: [foco-opcional]
---

# /self-enhance $ARGUMENTS

1. Se $ARGUMENTS especificado: carregue apenas Identity files relacionados ao
   foco (ex: "Beliefs" → só Beliefs.md). Caso contrário, carregue tudo.

2. Invoque @contradiction-detector em modo "proativo":
   - Sem nota disparadora, ele deve gerar 3-5 perguntas socráticas baseadas
     em padrões observados nas últimas 14 daily syntheses.
   - Foco: "este belief ainda é seu? exemplo recente que sustenta ou
     contradiz?"

3. Para cada resposta do owner, invoque @memory-curator.

4. Reporte mudanças aplicadas.
```

### 9.3 `.claude/commands/identity-review.md`

```markdown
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
```

### 9.4 `.claude/commands/weekly-review.md`

```markdown
---
description: Agrega a semana, identifica padrões, sinaliza tasks paradas.
argument-hint: [YYYY-Www] (default: semana atual)
---

# /weekly-review $ARGUMENTS

1. Determine janela: últimos 7 dias ou semana ISO especificada.

2. Carregue todas as Daily-Synthesis da janela.

3. Gere relatório em `AIOS/40-Daily-Synthesis/_weekly/<YYYY-Www>.md`:

   ## Tasks
   - Criadas: N | Completadas: M | Bloqueadas há >3d: K
   - Lista de bloqueadas

   ## Stakeholders
   - Top-3 pessoas com mais interações esta semana
   - Pessoas sem interação há >14d (flag se hierarchy=above)

   ## Topics
   - Topics que ganharam maturity (seedling → budding etc)
   - Topics novos

   ## Padrões observáveis
   - Você violou princípio X N vezes esta semana — sinal?
   - Concentração de tempo em projeto Y vs Z

   ## Recomendações
   - Top-3 ações para semana seguinte

4. Apresente ao owner para diálogo.
```

### 9.5 `.claude/commands/promote-to-topic.md`

```markdown
---
description: Promove uma anotação dispersa para um topic Zettelkasten atômico.
argument-hint: <nome do conceito>
---

# /promote-to-topic $ARGUMENTS

1. Faça grep no vault por menções a $ARGUMENTS (case-insensitive, fuzzy).
2. Apresente ao owner: N menções encontradas em M arquivos.
3. Confirme criação do topic.
4. Crie `AIOS/10-Memory/Topics/<Slug>.md` conforme §5.3.
5. Atualize wiki-links em todas as ocorrências.
6. Invoque @knowledge-linker para fechar conexões.
```

### 9.6 `.claude/commands/task-status.md`

```markdown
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
```

---

## 10. Mecanismo de Self-Enhancement

### 10.1 Classificação (taxonomia)

| Categoria | Definição | Ação |
|---|---|---|
| **CONSISTENT** | Observação alinha com Identity/Memory existente | Ignore (log silencioso) |
| **REFINEMENT** | Adiciona detalhe sem contradizer | Update silencioso em Memory/ |
| **TENSION** | Cria fricção com convicção (não contradição literal) | **CONFRONTO** |
| **CONTRADICTION** | Contradiz texto explícito de Identity | **CONFRONTO** |

### 10.2 Protocolo de confrontação

1. `contradiction-detector` identifica TENSION ou CONTRADICTION.
2. Apresenta confronto no formato padrão (§8.5).
3. Pausa execução até input do owner.
4. Owner responde livremente (não há multiple-choice forçado).
5. `memory-curator` interpreta resposta e classifica em (a/b/c/d).
6. Aplica mutação + registra changelog.

### 10.3 Decisões de resolução

- **(a) keep-existing**: belief mantido, observação descartada (mas tension registrada).
- **(b) replace**: belief substituído, version bump major.
- **(c) add-nuance**: exception pattern adicionado, version bump minor.
- **(d) defer**: marcado em "Beliefs in flux" + task de revisão +30d.

### 10.4 Changelog discipline

- 1 changelog entry por confronto resolvido.
- Schema conforme §5.7.
- Wiki-link bidirecional entre changelog e Identity file.
- Nunca delete entries de changelog (audit trail imutável).

---

## 11. Workflow e Cadências

| Cadência | Comando | Output |
|---|---|---|
| **Diária (EOD)** | `/process-daily` | Daily Synthesis + tasks + meetings + topics + confrontos resolvidos |
| **Semanal (sexta)** | `/weekly-review` | Relatório agregado + recomendações |
| **Mensal** | `/identity-review` | Identity files revisados, versionados |
| **Trigger manual** | `/self-enhance` | Ciclo dialético sob demanda |
| **Trigger manual** | `/promote-to-topic <X>` | Novo topic Zettelkasten |
| **Trigger manual** | `/task-status <ID> <status>` | Task atualizada |

---

## 12. Dashboards (Dataview)

> Todos em `AIOS/90-Dashboards/`. Requerem plugin Dataview instalado.

### 12.1 `Active-Tasks.md`

````markdown
## 🔴 Crítico
```dataview
TABLE WITHOUT ID file.link AS Task, priority, due, project, status
FROM "AIOS/20-Tasks"
WHERE type = "task" AND status != "done" AND priority = "critical"
SORT due ASC
```

## 🟡 Por projeto
```dataview
TABLE WITHOUT ID file.link AS Task, status, due, priority
FROM "AIOS/20-Tasks"
WHERE type = "task" AND status != "done"
GROUP BY project
SORT priority DESC
```

## 🚧 Bloqueadas há >3 dias
```dataview
LIST FROM "AIOS/20-Tasks"
WHERE status = "blocked" AND (date(today) - file.mtime.date) > dur(3 days)
```
````

### 12.2 `This-Week.md`
Tasks criadas/completadas na semana, meetings da semana, topics atualizados.

### 12.3 `Stakeholder-Heatmap.md`
Tabela: People × interaction_frequency, com `last_interaction`.

### 12.4 `Blocked-Tasks.md`
Foco em desbloqueios pendentes.

### 12.5 `Project-Tracker.md`
View por projeto: tasks ativas, milestones, riscos.

### 12.6 `Identity-Audit.md`
View dos arquivos Identity: versions, last_reviewed, changelog entries linkadas.

---

## 13. Roadmap de implementação (sprints)

### Sprint 1 — Scaffolding (target: 1h)
- [ ] Criar estrutura de pastas (§3.1)
- [ ] Criar `_templates/` com templates Templater para cada schema (§5)
- [ ] Popular `AIOS/00-Identity/` com 5 arquivos preenchidos (§4)
- [ ] Criar `.claude/CLAUDE.md` (§7.1)
- [ ] Criar `.claude/settings.json` (§7.2)
- [ ] Init git no vault root
- [ ] Commit inicial

### Sprint 2 — Subagents + comandos core (target: 1h)
- [ ] Criar 6 subagents em `.claude/agents/` (§8)
- [ ] Criar `/process-daily`, `/self-enhance`, `/identity-review`, `/task-status` (§9)
- [ ] Smoke test: criar uma daily input fake e rodar `/process-daily`
- [ ] Validar geração de Daily-Synthesis + tasks + meetings + topics

### Sprint 3 — Refinamento (target: 1h)
- [ ] Criar `/weekly-review` e `/promote-to-topic`
- [ ] Criar 6 dashboards Dataview em `AIOS/90-Dashboards/` (§12)
- [ ] Smoke test: rodar `/weekly-review` com 7 dias de daily inputs fake
- [ ] Validar confronto dialético: criar daily input que contradiga Beliefs.md
- [ ] Documentar processo de bootstrapping para owner em `README.md` do vault

---

## 14. Critérios de aceite

### Após Sprint 1
- [ ] `tree ~/ObsidianVault -L 3` mostra estrutura exata de §3.1
- [ ] Cada arquivo de `00-Identity/` tem frontmatter válido + conteúdo preenchido conforme §4.0
- [ ] `.claude/CLAUDE.md` lido por Claude Code (validar com `claude` no diretório)
- [ ] Git inicializado, primeiro commit feito

### Após Sprint 2
- [ ] Daily input fake → `/process-daily` gera todos os artefatos esperados
- [ ] Tasks criadas têm IDs sequenciais não-colidentes
- [ ] Meetings têm wiki-links válidos para People stubs
- [ ] Topics novos têm maturity=seedling
- [ ] Daily-Synthesis tem todos os carry-overs do "dia anterior" fake

### Após Sprint 3
- [ ] Contradição artificial dispara confronto no formato exato de §8.5
- [ ] Cada decisão (a/b/c/d) gera changelog entry conforme §5.7
- [ ] Dashboards Dataview renderizam sem erro
- [ ] `/weekly-review` gera relatório agregado

### Validação dialética final
Criar daily input com:
> "Decidi seguir com Athena como solução pontual via Databricks para destravar UAT. Não vamos plataformizar."

Esperado:
1. `contradiction-detector` identifica tension com Beliefs.md ("Plataforma > solução pontual").
2. Apresenta confronto no formato §8.5 com 2-3 perguntas específicas.
3. Pausa execução.
4. Após resposta simulada "exceção tática + revisitar pós-UAT", `memory-curator` aplica (c) add-nuance em Beliefs.md.
5. Gera changelog entry conforme §5.7.
6. Cria task de revisão (due +30d).

---

## 15. Notas para Claude Code Executor

### Início da execução
1. Confirme: você leu este documento na íntegra? Se sim, prossiga.
2. Crie o vault em `~/ObsidianVault/` (ou path customizado se owner especificar).
3. Execute Sprint 1 completo antes de mover para Sprint 2.
4. Após cada sprint: report status conforme §14 e aguarde green light do owner antes de seguir.

### Quando duvidar
- Schema ambíguo: aplique §5 literalmente.
- Naming ambíguo: aplique §6 literalmente.
- Comportamento de subagent: aplique system prompt do §8 literalmente.
- Se este spec contradiz uma instrução do owner em sessão: pergunte qual prevalece.

### Variáveis de ambiente / dependências
- Obsidian instalado, vault carregado.
- Plugins recomendados (não bloqueadores): Templater, Dataview, Tasks.
- Git instalado no host.
- Claude Code com API key configurada.

### Validação contínua
Após cada arquivo criado/modificado:
- Frontmatter parseia como YAML válido.
- Wiki-links apontam para arquivos existentes (ou foram criados stubs).
- Naming segue §6.
- Idempotência preservada (mesmo input → mesmo output).

---

## 16. Glossário

| Termo | Definição |
|---|---|
| **AIOS** | Augmented Intelligence Operating System — esta arquitetura |
| **Daily Input** | Nota bruta diária escrita pelo owner em `Daily-Inputs/` |
| **Daily Synthesis** | Versão processada/estruturada da daily input |
| **Identity layer** | `AIOS/00-Identity/` — fundação imutável-sem-confronto |
| **Memory layer** | `AIOS/10-Memory/` — entidades derivadas mutáveis |
| **Atomicity** | Princípio: uma entidade = uma nota |
| **Confronto** | Diálogo socrático disparado por tension/contradiction |
| **Changelog entry** | Registro de toda mudança em Identity |
| **Wiki-link** | `[[pathname]]` — referência interna do vault |
| **Maturity** | Estado de evolução de um topic: seedling → budding → established |

---

**Fim do spec. Boa execução.**
