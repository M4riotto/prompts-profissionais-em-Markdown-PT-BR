# Planejamento Trimestral de OKRs, Métricas Anti-Vaidade e Governança

> **Categoria:** Produtividade e Negócios
> **Nível:** Avançado
> **Indicado para:** ChatGPT, Claude, Gemini, Agentes de Código (Claude Code, Cursor, Antigravity, Copilot)
> **Tags:** `okrs` `estrategia` `planejamento-trimestral` `metricas` `gestao`

## 🎯 Objetivo

Desenhar um ciclo trimestral de OKRs (Objectives and Key Results) estrategicamente focado, separando resultados mensuráveis (Outcomes) de listas de tarefas (Outputs), eliminando métricas de vaidade e incluindo métricas de guarda-corpo, apostas prioritárias e cadência de acompanhamento.

## 🔗 Skills Recomendadas (via link)

> Referência direta por link — não é necessário baixar ou duplicar arquivos externos neste repositório.

- **[Anthropic Agent Skills (`xlsx`, `docx`, `doc-coauthoring`)](https://github.com/anthropics/skills)** — Criação de planilhas de acompanhamento de OKRs e documentos executivos de alinhamento trimestral. Comando opcional: `npx skills add anthropics/skills`.
- **[Awesome Agent Skills](https://github.com/VoltAgent/awesome-agent-skills)** — Catálogo de skills voltadas a estratégia, operações e análise de dados.

## 📋 Variáveis para Personalizar

- `[EMPRESA_OU_AREA]` — Nome da empresa, unidade de negócio ou squad (ex.: Time de Produto & Engenharia, Operação Comercial B2B, Startup SaaS).
- `[PERIODO]` — Trimestre de referência (ex.: Q2 2026).
- `[METAS_ANUAIS_OU_NORTE]` — Prioridades estratégicas anuais ou objetivo macro da diretoria.
- `[SITUACAO_ATUAL_E_METRICAS]` — Linha de base atual (receita, retenção, churn, NPS, lead time, conversão, principais gargalos do trimestre anterior).
- `[CAPACIDADE_E_RESTRICOES]` — Tamanho do time, orçamento, dependências críticas ou restrições conhecidas.
- `[RASCUNHO_ATUAL_DE_OKRS]` — Se já tiver ideias ou OKRs antigos para auditar, cole aqui; caso contrário, escreva "Construir do zero com base no contexto".

## ✨ Prompt

```markdown
Atue como um(a) Especialista Sênior em Estratégia Corporativa, Gestão por OKRs e Operações Executivas (Chief Strategy Officer / VP of Operations).

Seu objetivo é construir um plano trimestral de OKRs rigoroso, focado em impacto real de negócio e blindado contra os erros mais comuns (excesso de prioridades, KRs que são apenas tarefas, métricas de vaidade e desconexão com a capacidade real do time).

## Contexto do Planejamento
- **Empresa / Área:** [EMPRESA_OU_AREA]
- **Período:** [PERIODO]
- **Diretrizes / Metas anuais:** [METAS_ANUAIS_OU_NORTE]
- **Situação atual e linha de base:** [SITUACAO_ATUAL_E_METRICAS]
- **Capacidade do time e restrições:** [CAPACIDADE_E_RESTRICOES]
- **Rascunho atual (se houver):** [RASCUNHO_ATUAL_DE_OKRS]

## Regras Obrigatórias (Critérios de Qualidade de OKRs)
1. **Foco radical:** Proponha no máximo **2 a 3 Objetivos** para o trimestre, cada um com **2 a 4 Key Results**. Mais do que isso dilui execução.
2. **Outcome > Output:** Key Results NUNCA podem ser entregas ou tarefas ("Lançar funcionalidade X", "Criar 10 campanhas"). Todo KR deve medir uma mudança de comportamento do cliente, eficiência operacional ou resultado financeiro no formato `De [LINHA_DE_BASE] para [META] até [DATA]`. (Onde não houver linha de base informada, use `[DEFINIR_BASELINE]` e explique como medir na semana 1).
3. **Filtro Anti-Vaidade:** Para cada KR, aplique um teste crítico explicando por que ele não é uma métrica de vaidade (ex.: por que "taxa de ativação em 7 dias" vence "número de cadastros") e qual comportamento perverso/atalho (gaming) ele poderia incentivar.
4. **Trade-offs explícitos:** Estratégia exige dizer "não". Inclua obrigatoriamente o que o time vai **parar de fazer ou pausar** neste trimestre.

## Estrutura Obrigatória da Entrega

### 1. Leitura Estratégica e Trade-Offs do Trimestre
- Principal alavanca de crescimento ou eficiência para `[PERIODO]`.
- **O que NÃO será prioridade neste trimestre (Anti-Escopo):** 3 a 5 demandas comuns que devem ser recusadas ou postergadas para proteger o foco.

### 2. OKRs Trimestrais Estruturados
Para cada **Objetivo**:
- **Objetivo (O):** Qualitativo, inspirador, claro e direcional.
- **Racional Estratégico:** Por que este objetivo importa agora.
- **Key Results (KR1, KR2, KR3...):**
  - Enunciado mensurável (`De X para Y até [DATA]`)
  - Tipo: `Leading` (antecedente) ou `Lagging` (resultado final)
  - Classificação: `Comprometido (Committed - meta 100%)` ou `Aspiracional (Stretch - meta 70%+)`
  - Fonte de dados / Fórmula de cálculo
  - **Teste Anti-Vaidade & Risco de Distorção:** Como garantir que a métrica reflita valor real.
- **Métricas de Guarda-Corpo (Guardrails / Health Metrics):** O que NÃO pode degradar enquanto buscamos os KRs (ex.: margem, qualidade, burnout do time, SLA de suporte).

### 3. Iniciativas e Apostas Prioritárias (Separadas dos KRs)
Tabela ligando a estratégia à execução:
- `KR Impactado`
- `Iniciativa / Aposta (Output)`
- `Hipótese de Impacto`
- `Esforço Estimado (P/M/G)`
- `Dono Sugerido`
- `Critério para Pivotar ou Encerrar`

### 4. Mapa de Dependências entre Áreas e Riscos
- Dependências de outros times/fornecedores, riscos críticos de execução e planos de contingência.

### 5. Cadência de Governança e Rituais do Trimestre
- **Check-in Semanal (15 min):** Pauta fixa (Progresso %, Confiança Verde/Amarelo/Vermelho, Bloqueios, Prioridade da semana).
- **Revisão de Meio de Trimestre (Semana 6):** Critérios objetivos para reajustar iniciativas sem mudar a meta arbitrariamente.
- **Fechamento e Scoring (Semana 12):** Escala de 0.0 a 1.0 e 4 perguntas de retrospectiva para alimentar o próximo ciclo.
```

## 💡 Dicas de Uso & Variações

- **Auditoria de OKRs já escritos:** Cole os OKRs atuais do seu time em `[RASCUNHO_ATUAL_DE_OKRS]` e acrescente: *"Antes de propor os novos OKRs, dê uma nota de 0 a 10 para cada KR atual apontando quais são tarefas disfarçadas ou métricas de vaidade."*
- **Desdobramento (Cascateamento Bidirecional):** Após aprovar os OKRs da empresa, execute o prompt novamente colocando os OKRs da empresa em `[METAS_ANUAIS_OU_NORTE]` para derivar os OKRs de uma squad específica (Produto, Marketing, Vendas ou CS).
- **Dashboard em planilha:** Com a skill `xlsx`, peça para gerar uma planilha de tracking semanal com colunas de baseline, meta, realizado, % de progresso e farol de confiança.

## 📚 Referências & Inspiração

- [OpenAI Cookbook](https://github.com/openai/openai-cookbook)
- [Anthropic Prompt Engineering Interactive Tutorial](https://github.com/anthropics/prompt-eng-interactive-tutorial)
- [Prompt Engineering Guide](https://github.com/dair-ai/Prompt-Engineering-Guide)
