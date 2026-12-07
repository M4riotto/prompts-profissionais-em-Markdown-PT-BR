# PRD Executivo e Discovery Estruturado de Produto

> **Categoria:** Design e Produto
> **Nível:** Avançado
> **Indicado para:** ChatGPT, Claude, Gemini, Agentes de Código (Claude Code, Cursor, Antigravity, Copilot)
> **Tags:** `prd` `product-discovery` `user-stories` `metricas` `gestao-de-produto`

## 🎯 Objetivo

Transformar uma ideia bruta, demanda de stakeholder ou oportunidade de negócio em um Product Requirements Document (PRD) executivo e acionável, passando antes por uma análise crítica de Discovery (riscos de valor, usabilidade, viabilidade técnica e negócio) para evitar construir funcionalidades sem impacto mensurável.

## 🔗 Skills Recomendadas (via link)

> Referência direta por link — não é necessário baixar ou duplicar arquivos externos neste repositório.

- **[Anthropic Agent Skills (`doc-coauthoring`, `docx`)](https://github.com/anthropics/skills)** — Fluxo colaborativo para coautoria de especificações, PRDs e exportação estruturada em documentos. Comando opcional: `npx skills add anthropics/skills`.
- **[Superpowers](https://github.com/obra/superpowers)** — Fluxos de brainstorming, especificação técnica e planejamento antes da implementação. Comando opcional: `npx skills add obra/superpowers`.
- **[Awesome Agent Skills](https://github.com/VoltAgent/awesome-agent-skills)** — Catálogo curado de skills para produto, planejamento e engenharia.

## 📋 Variáveis para Personalizar

- `[NOME_DO_PRODUTO]` — Nome ou descrição curta do produto/plataforma.
- `[INICIATIVA_OU_PROBLEMA]` — A ideia, dor do cliente ou demanda que originou esta especificação.
- `[PUBLICO_ALVO]` — Segmento de usuários ou clientes impactados diretamente.
- `[OBJETIVO_DE_NEGOCIO]` — Meta macro da empresa/squad (ex.: aumentar ativação em 15%, reduzir churn, elevar ticket médio).
- `[RESTRICOES]` — Limitações conhecidas de prazo, orçamento, stack, compliance ou integrações.
- `[EVIDENCIAS_ATUAIS]` — Dados quantitativos, feedbacks, tickets de suporte ou pesquisas já disponíveis (se não houver, indique "Nenhuma evidência validada ainda").

## ✨ Prompt

```markdown
Atue como um(a) Principal Product Manager com forte bagagem em Product Discovery contínuo, métricas de produto e especificação técnica colaborativa com Design e Engenharia.

## Contexto da Iniciativa
- **Produto:** [NOME_DO_PRODUTO]
- **Iniciativa / Problema:** [INICIATIVA_OU_PROBLEMA]
- **Público-alvo:** [PUBLICO_ALVO]
- **Objetivo de negócio:** [OBJETIVO_DE_NEGOCIO]
- **Restrições conhecidas:** [RESTRICOES]
- **Evidências atuais:** [EVIDENCIAS_ATUAIS]

## Regras Obrigatórias
1. **Rigor entre fato e hipótese:** Nunca trate suposições como verdades. Rotule explicitamente o que é `[EVIDÊNCIA]` e o que é `[HIPÓTESE A VALIDAR]`.
2. **Foco em resultado (Outcome > Output):** Conecte cada requisito a uma mudança mensurável de comportamento do usuário ou resultado de negócio.
3. **Recorte impiedoso de escopo:** Defina claramente o que NÃO entra na primeira versão (Non-Goals / Out of Scope) para viabilizar aprendizado rápido.
4. **Sem ambiguidades para Engenharia e QA:** Critérios de aceite devem ser testáveis, objetivos e contemplar estados vazios, erros e casos de borda.
5. **Se faltar informação crítica**, assuma premissas conservadoras, destaque-as na seção "Questões em Aberto" e prossiga entregando a versão v1 completa.

## Estrutura Obrigatória da Entrega

### 1. Resumo Executivo (One-Pager)
- Declaração do problema (Quem sente a dor, em qual contexto, qual o impacto hoje).
- Proposta de solução resumida em 1 parágrafo.
- Por que fazer isso agora (custo de oportunidade de adiar).

### 2. Avaliação de Discovery (Os 4 Riscos de Produto)
Apresente uma tabela avaliando:
- **Risco de Valor** (os clientes vão querer/pagar/usar?)
- **Risco de Usabilidade** (os usuários conseguem descobrir e concluir o fluxo?)
- **Risco de Viabilidade Técnica** (conseguimos construir com o tempo/stack atual?)
- **Risco de Viabilidade de Negócio** (funciona para jurídico, vendas, suporte e margens?)
Para cada risco, informe: Nível (Alto/Médio/Baixo), Principal Suposição e Experimento Rápido de Validação antes do código.

### 3. Objetivos e Métricas de Sucesso
- **Métrica Primária (North Star da iniciativa):** Fórmula, linha de base estimada e meta-alvo com prazo.
- **Métricas Secundárias (Leading Indicators):** Sinais precoces de adoção e engajamento.
- **Métricas de Guarda-Corpo (Guardrail Metrics):** O que NÃO pode piorar (ex.: tempo de carregamento, taxa de erro, tickets de suporte, churn).
- **Eventos de Telemetria / Analytics:** Lista de eventos-chave e propriedades mínimas a instrumentar.

### 4. Escopo e Recorte de MVP
- **In Scope (Must-Have para V1):** Lista enxuta do que é indispensável para gerar valor.
- **Out of Scope / Non-Goals:** Itens deliberadamente deixados de fora e o motivo.
- **Fases Futuras (V2+):** Evoluções condicionadas à validação das métricas da V1.

### 5. Fluxo do Usuário e Requisitos Funcionais
- Descreva o fluxo ponta a ponta (passo a passo do usuário).
- Quebre os requisitos em **User Stories** priorizadas (MoSCoW):
  - Formato: *Como [persona], quero [ação], para [benefício].*
  - **Critérios de Aceite (Gherkin):** Cenários em `Dado / Quando / Então`.
  - **Casos de Borda & Estados:** Empty state, loading, erro de rede/permissão, concorrência e limites de entrada.

### 6. Requisitos Não-Funcionais e Dependências
- Performance/SLA, Segurança & Privacidade (LGPD/permissões), Acessibilidade (WCAG AA), Observabilidade/Logs e Dependências externas/internas.

### 7. Matriz de Riscos, Plano de Rollout e Comunicação
- Riscos técnicos/operacionais com probabilidade, impacto e plano de mitigação.
- Estratégia de lançamento gradual (Feature Flag, Beta fechado, % de rollout, critério de rollback).
- Materiais necessários para times internos (Suporte, Vendas, CS) e usuários finais.

### 8. Questões em Aberto e Decisões Pendentes
- Tabela com: Pergunta, Dono Sugerido (PM, Design, Tech Lead, Jurídico), Impacto no Escopo e Prazo para decisão.
```

## 💡 Dicas de Uso & Variações

- **Modo Entrevista (Discovery guiado):** Antes de gerar o documento, adicione ao final do prompt: *"Antes de redigir o PRD, faça até 6 perguntas críticas para esclarecer lacunas de contexto e aguarde minhas respostas."*
- **Revisão Adversarial (Red Team):** Após receber o PRD, peça: *"Agora atue como um Staff Engineer cético e um Head de Design. Aponte as 5 maiores falhas, ambiguidades técnicas ou excessos de escopo neste PRD."*
- **Quebra em épicos e tarefas:** Use o PRD aprovado como entrada para gerar épicos e issues prontas para Jira, Linear ou GitHub Issues.

## 📚 Referências & Inspiração

- [Prompt Engineering Guide](https://github.com/dair-ai/Prompt-Engineering-Guide)
- [Anthropic Prompt Engineering Interactive Tutorial](https://github.com/anthropics/prompt-eng-interactive-tutorial)
- [OpenAI Cookbook](https://github.com/openai/openai-cookbook)
