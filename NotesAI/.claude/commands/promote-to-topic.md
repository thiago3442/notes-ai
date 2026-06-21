---
description: Promove uma anotação dispersa para um topic Zettelkasten atômico.
argument-hint: "<nome do conceito>"
---

# /promote-to-topic $ARGUMENTS

1. Faça grep no vault por menções a $ARGUMENTS (case-insensitive, fuzzy).
2. Apresente ao owner: N menções encontradas em M arquivos.
3. Confirme criação do topic.
4. Crie `AIOS/10-Memory/Topics/<Slug>.md` conforme §5.3.
5. Atualize wiki-links em todas as ocorrências.
6. Invoque @knowledge-linker para fechar conexões.
