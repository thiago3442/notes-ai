---
description: Agrega a semana, identifica padrões, sinaliza tasks paradas.
argument-hint: "[YYYY-Www] (default: semana atual)"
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
