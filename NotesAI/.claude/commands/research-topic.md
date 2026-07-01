---
description: Extrai conteúdo limpo de uma URL usando defuddle e alimenta o
  @topic-classifier para criar ou atualizar um Topic no vault.
argument-hint: "<URL> [--topic \"nome do conceito\"]"
---

# /research-topic $ARGUMENTS

## Propósito

Permite capturar conhecimento de fontes externas (artigos, documentação,
relatórios) diretamente como Topics estruturados, sem passar pelo Daily-Input.
Usa `defuddle` para remover boilerplate antes do processamento — reduz
~70% do ruído de HTML bruto.

## Parse de argumentos

- `<URL>`: obrigatório — URL do conteúdo a pesquisar
- `--topic "<nome>"`: opcional — nome sugerido para o Topic. Se omitido,
  o agente infere o conceito principal do conteúdo extraído.

## Procedimento

1. **Extraia o conteúdo com defuddle**:
   Use a habilidade `defuddle` para processar a URL. Isso remove: menus de
   navegação, anúncios, footers, sidebars, e outros elementos não-editoriais.
   Resultado: texto limpo com título, autor (se disponível), e corpo do artigo.

2. **Apresente o resumo ao owner**:
   ```
   URL: <url>
   Título extraído: "<título>"
   Autor / fonte: <autor ou domínio>
   Conteúdo (~N tokens após defuddle)
   Topic sugerido: "<conceito principal inferido>"
   
   Prosseguir? [S/N]
   ```
   PAUSE e aguarde confirmação antes de escrever no vault.

3. **Verifique se o Topic já existe**:
   Glob `AIOS/10-Memory/Topics/<nome>*.md` (usando o nome confirmado pelo owner).
   
   **Caso A — Topic existente**:
   - Leia o arquivo atual
   - Invoque @topic-classifier com o conteúdo extraído no modo "update":
     - Adicione novos fatos à seção "O que sei"
     - Adicione perguntas novas à seção "O que não sei"
     - Incremente `mention_count` em +1
     - Atualize `updated:` para hoje
     - Adicione a URL como fonte em nova seção `## Fontes`:
       `- [<título>](<url>) — <data>`
   
   **Caso B — Topic novo**:
   - Invoque `/promote-to-topic <conceito>` passando o conteúdo extraído
     como contexto de bootstrapping (não apenas menções do vault)
   - O topic-classifier cria o arquivo com `maturity: seedling`,
     `mention_count: 1`, e popula "O que sei / O que não sei" com os
     pontos-chave do artigo

4. **Reporte**:
   ```
   ✓ Topic atualizado: [[10-Memory/Topics/<Topic>]]
     Fatos adicionados: N
     Perguntas abertas: M
     Maturity: seedling → budding (se aplicável)
   ```
   ou
   ```
   ✓ Topic criado: [[10-Memory/Topics/<Topic>]]
     Maturity: seedling
     Fonte: <url>
   ```

## Regras
- SEMPRE confirmar com o owner antes de escrever (passo 2 — PAUSE obrigatório).
- Não suporte URLs que requerem autenticação — informe e encerre.
- Se defuddle retornar conteúdo < 100 tokens, provavelmente é uma página de
  erro ou paywall — informe o owner.
- Não adicione fatos que são opiniões não atribuídas ou sem base factual.
  Prefira "segundo <fonte>, X" a afirmar X diretamente.
