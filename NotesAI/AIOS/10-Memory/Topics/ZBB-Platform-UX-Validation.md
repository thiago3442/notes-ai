---
id: TOP-ZBB-Platform-UX-Validation
type: topic
title: "ZBB Platform UX Validation"
created: 2026-06-22
updated: 2026-06-26
maturity: budding
related: ["[[10-Memory/Topics/Insights-Copilot]]"]
projects: ["[[10-Memory/Projects/ZBB-Platform]]"]
mention_count: 4
tags: [topic, ux, zbb-platform, research, stakeholder-management, design-system]
---

## Definição
Tensão recorrente entre design de UI fundamentado em pesquisa de usuário
(estudo de personas/entrevistas conduzido pela UX Researcher
[[10-Memory/People/Dani]]) e convicções pessoais de stakeholders seniores
sobre como a interface deveria funcionar — especificamente o pedido de
[[10-Memory/People/Slava-Bukatin]] por um re-assessment da UI do ZBB
Platform, sob a alegação de que o usuário final não foi ouvido.

## O que sei
- Slava pediu um re-assessment da UI da ZBB Platform, argumentando que o
  usuário final não foi ouvido na concepção da proposta atual.
- Slava não é favorável à visão de ter os filtros dentro da aplicação — essa
  convicção já estava registrada antes de hoje em
  [[10-Memory/People/Slava-Bukatin]] ("Quer parar de usar Filters na PPM
  Application").
- Já existem protótipos construídos a partir de um estudo de personas
  conduzido por [[10-Memory/People/Dani]] (UX Researcher); a proposta atual
  não é 100% fruto desse estudo, mas bebe substancialmente dele.
- Tratado como tensão de Identity contra o belief "Standardização >
  customização zonal" ([[_changelog/2026-06-22-001]]) — decisão do owner foi
  **keep-existing**: a leitura adotada é que o pedido do Slava reflete a
  reiteração de uma convicção pessoal dele contra filtros, não um gap real de
  processo de research.
- Comentário relacionado do Slava na mesma reunião: durante apresentação de
  [[10-Memory/People/Ana-Julia|Ana]], ele notou que "toda hora aparece uma
  pessoa nova dentro do projeto" e pediu clareza de papéis/responsabilidades
  (RACI) — sinal de fricção mais ampla de governança do projeto, não só de UI.
- 2026-06-24: Plano de confronto com Slava definido na weekly com
  [[10-Memory/People/Ana-Julia]] — usar o Miro da [[10-Memory/People/Dani]]
  (material das entrevistas/personas) para demonstrar que existe fundamentação
  de research. Dois cenários: (a) se o material prova a proposta, seguir com
  o plano atual; (b) se não prova, apresentar alternativa de rodar novas
  rodadas de entrevistas em paralelo como enhancement para um momento 2.
- 2026-06-24: Design system de gráficos e visualizações estava on hold porque
  [[10-Memory/People/Ana-Julia]] estava focada em fechar a release 1.
  [[10-Memory/People/Ana-Julia]] vai marcar call com [[10-Memory/People/Dani]]
  para levar esses pontos para o Figma.
- 2026-06-24: Tópico estratégico introduzido por owner: em momento futuro, a
  aplicação ZBB terá chat de interação direto na Genie. A frente de
  [[10-Memory/Topics/Insights-Copilot]] (ZBB Policy Interpreter + IC como
  popup) foi compartilhada com [[10-Memory/People/Ana-Julia]] para documentação
  de Upstream.
- 2026-06-26: Touchpoint ZBB com [[10-Memory/People/Maycon-Pimentel]] —
  Enhancements levantados: (1) Variance Analysis como Home Page da aplicação
  (substituir tela inicial atual); (2) ocultar o chat inicial, tornando a
  entrada da aplicação mais direta.
- 2026-06-26: Problems identificados no mesmo touchpoint: (1) Global Story
  "voando" — comportamento inconsistente em DEV/STG/PROD (bug a trackear);
  (2) colapso de UI no hover da toolbar (problema de design system a corrigir).
- 2026-06-26: Enhancement de filtro de LE Version proposto por
  [[10-Memory/People/Maycon-Pimentel]] — decidido 100% pelo Maycon, sem
  validação com [[10-Memory/People/Slava-Bukatin]]. É o mesmo tipo de filtro
  ao qual Slava se opõe (convicção anti-filtros já documentada); não é uma
  distinção técnica diferente. Risco de conflito explicitamente registrado.
  Decisão: task de Enhancement não criada agora — suspensa até confronto UI
  com Slava ([[20-Tasks/TASK-20260622-005]]). Ver [[_changelog/2026-06-26-002]].

## O que não sei
- Se a revisão do material de entrevistas da Dani vai confirmar que a
  proposta atual está suficientemente fundamentada em research (pendente —
  ver [[20-Tasks/TASK-20260622-004]]).
- Como Maycon vai reagir à linha de defesa quando apresentada (pendente —
  ver [[20-Tasks/TASK-20260622-005]]).
- Se essa tensão vai se repetir em outras zonas (AFR, EUR) com pedidos
  similares de customização de UI.
- Cronograma da call que [[10-Memory/People/Ana-Julia]] vai marcar com
  [[10-Memory/People/Dani]] para levar gráficos/visualizações para o Figma.
- Nível de detalhe esperado para a documentação de Upstream sobre
  [[10-Memory/Topics/Insights-Copilot]] e ZBB Policy Interpreter como popup.

## Conexões
- Tensão de Identity registrada em [[_changelog/2026-06-22-001]] (belief
  "Standardização > customização zonal", decisão keep-existing).
- [[10-Memory/People/Slava-Bukatin]] — origem do pedido e das convicções
  pessoais contra filtros.
- [[10-Memory/People/Dani]] — fonte do research/personas que sustenta a
  proposta atual; responsável pelo Miro usado no plano de confronto e pelo
  Figma de gráficos/visualizações.
- [[10-Memory/People/Ana-Julia]] — PM, conduziu a weekly de 2026-06-24 onde o
  plano de confronto e os próximos passos de design system foram definidos.
- [[10-Memory/Topics/Insights-Copilot]] — visão estratégica apresentada à Ana
  na mesma weekly; impacta o escopo futuro de UX da aplicação ZBB.
- [[20-Tasks/TASK-20260622-004]] — Revisar material de entrevistas da Dani.
- [[20-Tasks/TASK-20260622-005]] — Definir defesa da UI com Maycon e Slava
  (pré-requisito para criação de task de Enhancement do filtro LE Version).
- [[20-Tasks/TASK-20260625-001]] — Review do Miro de UI/UX para entender e documentar o trabalho realizado (2026-06-25).
- [[10-Memory/People/Erick]] — Engineering/Corporate Tech; sugeriu buffer de
  validação na Sprint Planning (touchpoint ZBB 2026-06-26).
- [[10-Memory/People/Valeria]] — Banda IV Corporate Tech; recebe reports de
  Problems e Enhancements na weekly de [[10-Memory/People/Maycon-Pimentel]].
- [[10-Memory/People/Maykel]] — Banda V Corporate Tech; nível acima de Valeria;
  recebe os mesmos reports na weekly de [[10-Memory/People/Maycon-Pimentel]].
- [[_changelog/2026-06-26-002]] — Risco filtro LE Version registrado; task de
  Enhancement suspensa até confronto UI com Slava.

## Histórico de evolução
- 2026-06-22: Primeira menção — pedido de re-assessment de UI por Slava,
  tratado como tensão de Identity (decisão keep-existing) e desdobrado em
  duas tasks de follow-up ([[Daily-Inputs/2026-06-22]],
  [[_changelog/2026-06-22-001]], [[20-Tasks/TASK-20260622-004]],
  [[20-Tasks/TASK-20260622-005]]).
- 2026-06-24: Maturity sobe de seedling para budding (mention_count 1 → 3).
  Weekly com [[10-Memory/People/Ana-Julia]] definiu: (1) plano de confronto
  com Slava usando Miro da Dani como evidência de research; (2) design system
  de gráficos e visualizações retoma (estava on hold durante release 1) — call
  a ser marcada entre Ana e Dani para levar para o Figma; (3) visão estratégica
  de [[10-Memory/Topics/Insights-Copilot]] (chat direto na Genie, ZBB Policy
  Interpreter + IC como popup) apresentada como ponto de Upstream
  ([[Daily-Inputs/2026-06-24]]). Tags atualizadas para incluir design-system.
  Conexão adicionada com [[10-Memory/Topics/Insights-Copilot]].
- 2026-06-26: mention_count 3 → 4. Touchpoint ZBB com
  [[10-Memory/People/Maycon-Pimentel]] trouxe: Enhancements (Variance Analysis
  como Home Page; ocultar chat inicial) e Problems (Global Story voando em
  DEV/STG/PROD; colapso UI no hover da toolbar). Enhancement de filtro LE
  Version proposto pelo Maycon identificado como colisão com convicção
  anti-filtros do Slava — task suspensa até confronto UI
  ([[20-Tasks/TASK-20260622-005]]). Novos stubs criados:
  [[10-Memory/People/Erick]], [[10-Memory/People/Valeria]],
  [[10-Memory/People/Maykel]]. Risco explicitamente documentado em
  [[_changelog/2026-06-26-002]].
