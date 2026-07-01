---
id: OUT-vacation-handover-2026-07
type: output
title: "Vacation Handover — Thiago Amorim (01–15 Jul 2026)"
created: 2026-06-30
owner: thiago
tags: [output, handover, vacation]
---

# Vacation Handover — Thiago Amorim
**Período de férias:** 01/07/2026 – 15/07/2026

---

## ZBB Platform

**Responsáveis durante as férias:**
- **Ana Julia Tillman** — PO do projeto. Responsável pelo gerenciamento de equipe, sprints, releases e todas as tasks de produto no Azure DevOps.
- **Vivian Dalcoletto (Vivi)** — Assume o papel de Thiago. Responsável por ser a ponte entre o time e o **Maycon Pimentel** (sponsor executivo), comunicar as principais entregas materiais e apoiar os QA testers no momento de medir a performance das queries.

### Testes e Validações
O processo de validação consiste em medir os cards e tabelas das releases contra o ZBB360 (Power BI) e contra o **ZBB LightHouse (Genie do Erhan)**. O LightHouse tem sido um aliado estratégico: é possível requisitar os valores desejados diretamente na Genie, extrair o SQL que gerou os dados e compartilhar esse código com o time técnico, dando clareza sobre como as tabelas devem ser consolidadas (já que as fontes de dados são as mesmas).

Ponto de atenção do Maycon: **Release 2 deve ter um teste completo — com números batendo, com filtros funcionando e com o AI na forma prevista para release — até uma data próxima ao dia 09/07** (antes das férias do Maycon). Vivian é o ponto focal para coordenar essa entrega com o time técnico.

### FUP de Acompanhamentos
Os tópicos abaixo não devem perder tracking durante as férias:

1. **Demo Release 1 + Release 2 (09/07):** O time de Engenharia precisa ter uma demo rodando em 09/07 para o **Vezza**. Em um segundo momento, essa mesma demo vai para o **David Almeida**. Ana Julia deve alinhar com Engenharia o compromisso com essa data.

2. **User Access Management:** Está em andamento a iniciativa de replicar o modelo de gerenciamento de acesso do ZBB360 dentro da ZBB Platform via **MyAccessHub** (discussões já iniciadas). Há também um segundo caminho a explorar: a **solução de RLS da Radhika (BrewDat)** pode suprir a mesma demanda dentro da ZBB Platform. Os dois caminhos precisam ser avaliados para definição de rota. Referência: task de backlog de acesso via zona já registrada.

3. **Plots e Visualizações (Release 5):** Não perder o tracking com **Dani (UI/UX)** para garantir que tudo estará pronto para desenvolvimento na Release 5.

4. **Páginas das Zonas — SAZ:** Iniciar com a SAZ um mapeamento de requerimentos do que a página precisa ser adaptada para a zona. Confrontar com os outputs do Workshop ZBB de SAZ (realizado em 30/06).

5. **Enhancements e Problems:** Novos itens subiram no touchpoint com Maycon de 30/06. Ana Julia deve acompanhar o backlog no Azure DevOps.

---

## Global Use Cases

**Contexto geral:** A maioria dos cases continuará sendo tocada pelos integrantes do time global — Erick, Soumya (ponto focal principal: Jesse), Vivian e Erhan quando necessário.

### Compliance Check
Claudia e Anton (Global FP&A) iniciaram discussões e já produziram bons resultados no processo. A proposta é que eles assumam a liderança do use case, por terem maior contexto de negócio. Próximos passos pendentes para quando Thiago retornar (ou para delegação antecipada):

- **Formalizar com Global FP&A** que Claudia e Anton tocam o processo da forma como estão fazendo.
- **Setar rotina Bi-Weekly com o time de EUR** para acompanhamento. **Naji (CorpTech EUR)** deve ser o ponto focal e a ponte entre os times.
- **Prover ferramental** para o time avançar na POC: dar acesso ao **Codex**, à **base de dados Global ZBB no Databricks** diretamente, e possivelmente ao **Athena** (a confirmar).

Últimos acontecimentos: Engajamento com time de Control (Willem e Marcos) foi iniciado; benchmark da EUR (estrutura de dados por categoria, prompt library) está como referência; planilha PO-level enviada para Erhan e Slava para revisão de regras de non-compliance.

### LE Suggestion (Forecasting)
**Status:** Parcialmente em andamento, aguardando dados. **Jesse** recebeu o to do de conduzir uma EDA de série temporal dos dados de LE (granularidade de zona e package, visualizações, extração de training/test set a partir de janeiro de 2023, benchmark de modelos, métricas de erro como MAPE), a ser entregue como Python Notebook no Databricks. Em paralelo, **Erhan** ficou de trazer uma base de dados de ACT mais preparada para forecasting. O trabalho da Jesse pode avançar enquanto a base definitiva não chega.

ADO: https://dev.azure.com/99827109/PPM%20Gen%20AI%20-%20MVPs/_boards/board/t/PPM%20Gen%20AI%20-%20MVPs%20Team/Initiatives

Próximos passos: FUP com Jesse sobre andamento da EDA; aguardar base do Erhan; benchmark com time do GAC (pedido do Erhan).

### LE R&O (Risk & Opportunities)
**Status:** On Hold. Também aguarda a base de dados pré-preparada do Erhan (mesmo bloqueador do LE Suggestion). Não há definição de resultado esperado ainda. Nenhum passo pode avançar antes da base estar disponível.

### ZBB Compass (ex-Policy Interpreter / Cost Allocation Advisor)
O agente foi renomeado de "Cost Allocation Advisor" para **ZBB Compass**. O deploy via Microsoft CoPilot foi descartado por dois bloqueios: (1) impossível compartilhar o agente com usuários não-Premium do MS365, e (2) impossível fazer upload das políticas para o agente. A solução adotada é fazer o deploy dentro do **Insights Copilot (IC)** — ferramenta agnóstica da ABI para agentes, onde Marketing, LCA e outras áreas já estão deployando seus agentes.

**Soumya** está em contato com o time do IC para entender o esforço de desenvolvimento e se o time dela tem expertise para o deploy. Ela deu o prazo de **uma semana** para um "ou seja" de viabilidade. Thiago enviou documentação do agente e das políticas antes das férias (tasks 001 e 002 de 29/06).

Próximos passos: aguardar retorno da Soumya sobre viabilidade. Nenhuma ação imediata necessária durante as férias.

---

## Zone Use Cases

### SAZ
O **Workshop ZBB focado em SAZ** foi realizado em 30/06. O output do workshop precisa ser compilado em um "ou seja" e apresentado para **Sônia**. Esse material também será insumo para o one pager que vai para **Carlos Nobre** no touchpoint de quinta-feira (03/07). Adicionalmente, deve-se iniciar um mapeamento de requerimentos do que a página do ZBB Platform precisa ser adaptada para a SAZ.

### AFR
O time da AFR irá comunicar quais serão as prioridades para eles no assunto de ZBB para que o time possa entender como trabalhar junto. Existem tasks abertas de acesso ao Genie para Raksha e Eon (AFR), bem como treinamento para o time AFR no Genie. Esses pontos devem ser acompanhados pelo responsável durante as férias.

### Solution GHQ (LightHouse / Lighthouse Initiative)
**Maycon enviou e-mail** solicitando acesso à ferramenta para Edu e Denize. **Slava** concordou com o acesso. **Erhan** teve ressalvas e quer discutir melhor antes de liberar. Ponto aguardando resolução de Erhan — sem novidades.

### NAZ
**Jason** explicou que o NAZ use case é essencialmente um **template padronizado de T&M (Time & Materials) para os donos de pacote**. O próximo passo é comunicar com Global via touchpoint para entender se esse modelo deve ser escalado (ou não) para outras zonas.

---

*Documento gerado em 2026-06-30. Preencha os nomes em branco e ajuste conforme necessário.*
