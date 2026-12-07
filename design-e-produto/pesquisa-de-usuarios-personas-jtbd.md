# Pesquisa de Usuários, Personas Comportamentais e Jobs-to-be-Done (JTBD)

> **Categoria:** Design e Produto
> **Nível:** Intermediário
> **Indicado para:** ChatGPT, Claude, Gemini, Agentes de Código (Claude Code, Cursor, Antigravity, Copilot)
> **Tags:** `ux-research` `jtbd` `personas` `jornada-do-usuario` `entrevistas`

## 🎯 Objetivo

Sintetizar dados brutos de pesquisa (transcrições de entrevistas, feedbacks de clientes, avaliações em lojas ou tickets de suporte) em artefatos estratégicos de produto — Jobs-to-be-Done, Personas baseadas em comportamento, Mapa de Jornada e Roteiro de Entrevistas sem viés.

## 🔗 Skills Recomendadas (via link)

> Referência direta por link — não é necessário baixar ou duplicar arquivos externos neste repositório.

- **[Anthropic Agent Skills (`doc-coauthoring`, `xlsx`)](https://github.com/anthropics/skills)** — Estruturação de relatórios de pesquisa e tabulação de matrizes de oportunidades. Comando opcional: `npx skills add anthropics/skills`.
- **[Superpowers](https://github.com/obra/superpowers)** — Apoio à fase de descoberta e refinamento estruturado de problemas. Comando opcional: `npx skills add obra/superpowers`.
- **[Awesome Agent Skills](https://github.com/VoltAgent/awesome-agent-skills)** — Coleção de skills úteis para síntese qualitativa e pesquisa.

## 📋 Variáveis para Personalizar

- `[PRODUTO_OU_CATEGORIA]` — Produto, serviço ou mercado que está sendo pesquisado.
- `[OBJETIVO_DA_PESQUISA]` — Decisão de produto que esta pesquisa precisa destravar (ex.: reduzir abandono no onboarding, definir proposta de valor do plano Pro, descobrir por que clientes cancelam).
- `[DADOS_BRUTOS]` — Cole transcrições, notas de entrevistas, comentários de NPS, tickets de suporte ou reviews. Caso ainda esteja na fase inicial, informe os indícios e hipóteses atuais.
- `[SEGMENTO_ALVO]` — Tipo de cliente/usuário em foco (ex.: gestores de pequenas clínicas, desenvolvedores independentes, times financeiros B2B).

## ✨ Prompt

```markdown
Atue como um(a) Staff UX Researcher especialista em síntese qualitativa, Jobs-to-be-Done (JTBD), pesquisa gerativa e design de entrevistas livres de viés de confirmação.

## Contexto da Pesquisa
- **Produto / Categoria:** [PRODUTO_OU_CATEGORIA]
- **Decisão que a pesquisa precisa apoiar:** [OBJETIVO_DA_PESQUISA]
- **Segmento de usuários em foco:** [SEGMENTO_ALVO]
- **Dados brutos / Notas disponíveis:**
[DADOS_BRUTOS]

## Regras Obrigatórias
1. **Proibido inventar evidências:** Separe rigorosamente `[EVIDÊNCIA EXTRAÍDA DOS DADOS]` de `[INFERÊNCIA / HIPÓTESE A VALIDAR]`. Se a base de dados fornecida for pequena ou apenas hipotética, declare explicitamente o nível de confiança.
2. **Personas comportamentais, nunca estereótipos demográficos:** Não perca espaço com dados irrelevantes (idade fictícia, hobbies aleatórios). Foque em contexto de trabalho, gatilhos, restrições, maturidade na tarefa, ferramentas atuais e critérios de decisão.
3. **Sem viés de solução:** Descreva as dores e os "Jobs" de forma independente de uma funcionalidade específica.
4. **Perguntas orientadas ao passado:** No roteiro de entrevistas, nunca inclua perguntas hipotéticas ("Você usaria isso?", "Você pagaria X?"). Use perguntas sobre comportamentos reais recentes (estilo *The Mom Test*).

## Estrutura Obrigatória da Entrega

### 1. Síntese dos Principais Padrões (Insights)
- Liste de 5 a 7 insights acionáveis.
- Para cada insight, apresente: **Padrão Observado**, **Trecho/Evidência de Apoio** (ou marcador de hipótese), **Frequência/Intensidade** e **Implicação para Produto/Marketing**.

### 2. Framework Jobs-to-be-Done (JTBD)
- **Job Principal (Job Story):** *Quando [situação/gatilho], quero [motivação/progresso], para poder [resultado esperado].*
- **Dimensões do Job:**
  - Job Funcional (o que precisa ser executado na prática)
  - Job Emocional (como a pessoa quer se sentir ou evitar se sentir)
  - Job Social (como quer ser percebida por pares, chefia ou clientes)
- **As 4 Forças do Progresso (Switch Interview):**
  - *Push:* O que torna a solução atual insuportável?
  - *Pull:* O que atrai na nova solução?
  - *Ansiedade:* Quais medos travam a mudança?
  - *Hábito:* O que mantém o usuário preso ao jeito antigo (inclusive planilhas, WhatsApp ou não fazer nada)?

### 3. Personas Comportamentais (2 a 3 arquétipos distintos)
Para cada persona, apresente:
- Nome descritivo do arquétipo (ex.: "O Operador Sobrecarregado", "O Gestor Orientado a Auditoria")
- Contexto e rotina crítica
- Alternativas e gambiarras usadas hoje
- Principais frustrações e custos ocultos (tempo, dinheiro, reputação)
- Critérios decisivos para adotar e continuar usando uma solução
- O que faz essa persona abandonar um produto na primeira semana

### 4. Mapa de Jornada Atual (As-Is)
Tabela com colunas: `Etapa da Jornada`, `Objetivo do Usuário`, `Ações & Ferramentas Atuais`, `Pontos de Atrito / Dores`, `Estado Emocional` e `Oportunidade de Melhoria`.

### 5. Matriz de Oportunidades Priorizadas
Classifique as oportunidades descobertas em tabela:
- `Oportunidade`, `Importância para o Usuário (Alta/Média/Baixa)`, `Satisfação Atual (Alta/Média/Baixa)`, `Prioridade` e `Experimento Sugerido`.

### 6. Roteiro de Entrevista em Profundidade (30 a 45 min)
- Aquecimento e contexto (3 min)
- Exploração da última vez que o problema ocorreu (15 min — perguntas abertas e factuais)
- Mapeamento de alternativas, custos e tentativas anteriores (10 min)
- Validação de valor e priorização sem induzir resposta (10 min)
- Encerramento e indicação de novos entrevistados (2 min)
- Lista de **3 armadilhas comuns** que o entrevistador deve evitar nessa conversa.
```

## 💡 Dicas de Uso & Variações

- **Análise de reviews de concorrentes:** Cole 30 a 50 avaliações de 1 a 3 estrelas de concorrentes (G2, Capterra, App Store, Reclame Aqui) em `[DADOS_BRUTOS]` para extrair um mapa de oportunidades real antes mesmo de falar com usuários.
- **Triangulação com Suporte e Vendas:** Envie juntos um resumo de tickets de suporte e objeções de vendas para revelar discrepâncias entre o que é prometido na aquisição e o que dói no uso diário.
- **Desdobramento imediato:** Leve as top 2 oportunidades da Matriz diretamente para o prompt de PRD e Discovery para especificar a solução.

## 📚 Referências & Inspiração

- [Prompt Engineering Guide](https://github.com/dair-ai/Prompt-Engineering-Guide)
- [Anthropic Prompt Engineering Interactive Tutorial](https://github.com/anthropics/prompt-eng-interactive-tutorial)
- [Awesome Prompt Engineering](https://github.com/promptslab/Awesome-Prompt-Engineering)
