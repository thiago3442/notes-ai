---
description: Força um ciclo de revisão dialética sem esperar daily input.
  Útil quando owner sente que algo mudou.
argument-hint: "[foco-opcional]"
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
