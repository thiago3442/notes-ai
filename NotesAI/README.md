# NotesAI — AIOS Vault

**Augmented Intelligence Operating System** — um second brain dialético sobre
Obsidian + Claude Code. Daily notes desestruturadas entram em `Daily-Inputs/`;
o Claude as transforma em notas atômicas, wiki-linkadas e schema-validadas em
`AIOS/`. Toda contradição com a camada de identidade dispara um **diálogo
socrático** antes de qualquer mutação de memória.

> Blueprint completo: [`../AIOS-PROJECT-SPEC.md`](../AIOS-PROJECT-SPEC.md)

---

## A regra das duas pastas (não-negociável)

| Pasta | Quem escreve | Quem lê |
|---|---|---|
| `Daily-Inputs/` | **Só você** (humano), livre durante o dia | Claude (só lê) |
| `AIOS/` | **Só o Claude** | Você (só lê; edição manual → registrar em `_changelog/`) |

---

## Setup (uma vez)

1. **Abra esta pasta (`NotesAI/`) como vault no Obsidian.**
2. **Instale e habilite os plugins da comunidade** (Settings → Community plugins):
   - **Dataview** — necessário para os dashboards em `AIOS/90-Dashboards/`.
   - **Templater** — para usar os modelos em `_templates/`.
   - **Tasks** (`obsidian-tasks-plugin`) — necessário para o
     [Task Board](AIOS/90-Dashboards/Task-Board.md) consolidado (checkboxes
     clicáveis). Já está pré-listado em `community-plugins.json`; instale-o pelo
     navegador de Community plugins para ativá-lo.
   - Sem esses plugins os arquivos existem mas dashboards/templates ficam inertes.
3. **Operação:** rode o Claude Code **de dentro desta pasta**:
   ```bash
   cd NotesAI
   claude
   ```
   Os subagents (`.claude/agents/`) e slash commands (`.claude/commands/`)
   só carregam quando o Claude roda a partir do vault.

---

## Cadências e comandos

| Cadência | Comando | Output |
|---|---|---|
| **Diária (EOD)** | `/process-daily [YYYY-MM-DD]` | Daily Synthesis + tasks + meetings + topics + confrontos resolvidos |
| **Semanal (sexta)** | `/weekly-review [YYYY-Www]` | Relatório agregado + recomendações |
| **Mensal** | `/identity-review` | Identity files revisados e versionados |
| **Sob demanda** | `/self-enhance [foco]` | Ciclo dialético manual |
| **Sob demanda** | `/promote-to-topic <conceito>` | Novo topic Zettelkasten |
| **Sob demanda** | `/task-status <TASK-ID> <status> [comentário]` | Task atualizada |

---

## Task Board (visão consolidada de tasks)

Página única para o fim do dia: [`AIOS/90-Dashboards/Task-Board.md`](AIOS/90-Dashboards/Task-Board.md).
Abra-a (recomendado: marque como bookmark), veja **todas as tasks em aberto
agrupadas pelo dia de origem**, cada uma em uma frase, com a **reunião de origem**
("via …") e o link para a task completa.

- **Marcar como concluída:** clique no checkbox direto no board. O plugin Tasks
  grava `- [x] … ✅ <data>` no arquivo da task. (O checkbox é a fonte de verdade
  do "done"; os dashboards Dataview e o `status` no frontmatter se reconciliam no
  próximo `/process-daily` ou via `/task-status`.)
- **Aprofundar uma task:** clique no ícone de link (🔗) ao lado do item.
- **Ver a origem:** clique em **"via [reunião]"** para abrir a meeting note.

Cada item do board vem do bloco `## Task` de um arquivo em `AIOS/20-Tasks/`
(uma linha de checkbox por task). O board é alimentado automaticamente sempre que
o `/process-daily` cria novas tasks a partir das daily notes.

---

## Estrutura

```
NotesAI/
├── Daily-Inputs/            # 📥 você escreve
├── AIOS/                    # 🧠 Claude escreve
│   ├── 00-Identity/         # fundação (Profile, Organization, Hierarchy, Operating-Model, Beliefs)
│   ├── 10-Memory/           # People / Projects / Topics / Episodes
│   ├── 20-Tasks/            # TASK-YYYYMMDD-NNN
│   ├── 30-Meetings/         # YYYY-MM-DD-<slug>
│   ├── 40-Daily-Synthesis/  # espelho processado (+ _weekly/)
│   ├── 90-Dashboards/       # views Dataview
│   └── _changelog/          # auditoria de Identity
├── _templates/              # modelos por schema
└── .claude/                 # CLAUDE.md, agents/, commands/, settings.json
```

---

## Primeiro teste (smoke test)

Já existe uma daily de exemplo em `Daily-Inputs/2026-06-20.md`. De dentro de
`NotesAI/`:

```
/process-daily 2026-06-20
```

Esperado: tasks atômicas (IDs sequenciais), uma meeting com links de People
válidos, ao menos um topic novo (`maturity: seedling`) e a Daily-Synthesis em
`AIOS/40-Daily-Synthesis/2026-06-20.md`.

---

## Teste de validação dialética

Crie uma daily input (ex.: `Daily-Inputs/2026-06-21.md`) contendo:

> "Decidi seguir com Athena como solução pontual via Databricks para destravar
> UAT. Não vamos plataformizar."

Rode `/process-daily 2026-06-21`. Esperado:

1. `contradiction-detector` identifica **tension** com `00-Identity/Beliefs.md`
   ("Plataforma > solução pontual").
2. Apresenta o confronto no formato padrão (§8.5) com 2–3 perguntas específicas
   e **PAUSA**.
3. Ao responder *"exceção tática (UAT urgente), revisitar pós-UAT"*,
   `memory-curator` aplica **(c) add-nuance** em `Beliefs.md` (bump de versão
   minor), grava entry em `_changelog/` e cria uma task de revisão com `due` +30d.
