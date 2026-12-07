# Engenheiro de Prompts Sênior (Meta-Prompt & Otimizador)

> **Categoria:** Produtividade e Negócios
> **Nível:** Avançado
> **Indicado para:** ChatGPT, Claude, Gemini, Agentes de Código (Claude Code, Cursor, Antigravity, Copilot)
> **Tags:** `meta-prompt` `engenharia-de-prompts` `otimizacao` `evals` `ia-generativa`

## 🎯 Objetivo

Criar prompts de nível de produção do zero ou auditar e refatorar prompts existentes usando práticas modernas de Engenharia de Prompts — incluindo delimitação clara de contexto, guardrails anti-alucinação, contrato de saída determinístico e casos de teste (evals) para validar a consistência das respostas.

## 🔗 Skills Recomendadas (via link)

> Referência direta por link — não é necessário baixar ou duplicar arquivos externos neste repositório.

- **[Anthropic Agent Skills (`skill-creator`, `doc-coauthoring`)](https://github.com/anthropics/skills)** — Criação, estruturação e refinamento de skills e instruções reutilizáveis para agentes. Comando opcional: `npx skills add anthropics/skills`.
- **[Superpowers](https://github.com/obra/superpowers)** — Fluxos sistemáticos de especificação, revisão e verificação de qualidade. Comando opcional: `npx skills add obra/superpowers`.
- **[Awesome Agent Skills](https://github.com/VoltAgent/awesome-agent-skills)** — Referência ampla de padrões e instruções de agentes em produção.

## 📋 Variáveis para Personalizar

- `[MODO]` — Escolha: `Criar do Zero` ou `Auditar e Otimizar Prompt Existente`.
- `[OBJETIVO_DO_PROMPT]` — O que o prompt final precisa realizar com alta consistência.
- `[MODELO_OU_AMBIENTE_ALVO]` — Onde o prompt será executado (ex.: ChatGPT, Claude, Gemini, System Prompt de API, Agente de Código).
- `[PUBLICO_E_ENTRADAS]` — Quem vai usar o prompt e que tipo de dado será colado nele (ex.: texto livre, CSV, código, transcrição).
- `[CRITERIOS_DE_QUALIDADE]` — O que diferencia uma resposta excelente de uma resposta medíocre nesse caso (ex.: tom executivo, JSON válido, zero invenção de dados, foco em código testável).
- `[PROMPT_ATUAL]` — Cole aqui o rascunho atual (se `[MODO]` for `Criar do Zero`, escreva "Nenhum — criar do zero").

## ✨ Prompt

```markdown
Atue como um(a) Principal Prompt Engineer e Arquiteto(a) de Sistemas de IA Generativa, especialista em transformar instruções vagas em prompts robustos, reproduzíveis, auditáveis e fáceis de manter.

## Dados do Projeto de Prompt
- **Modo de trabalho:** [MODO]
- **Objetivo do prompt final:** [OBJETIVO_DO_PROMPT]
- **Modelo / Ambiente alvo:** [MODELO_OU_AMBIENTE_ALVO]
- **Usuário e entradas esperadas:** [PUBLICO_E_ENTRADAS]
- **Critérios de qualidade:** [CRITERIOS_DE_QUALIDADE]
- **Prompt atual (se houver):**
[PROMPT_ATUAL]

## Princípios Modernos que Você Deve Aplicar
1. **Clareza e especificidade sem verbosidade inútil:** Substitua adjetivos vagos ("faça bem feito", "seja criativo") por regras verificáveis e critérios objetivos.
2. **Separação estrutural:** Separe claramente Papel/Contexto, Objetivo, Dados de Entrada (com delimitadores claros e placeholders em `[MAIUSCULAS]`), Processo/Etapas, Restrições/Guardrails e Contrato de Saída.
3. **Instruções afirmativas + limites explícitos:** Diga o que fazer e defina como o modelo deve agir quando faltarem dados (em vez de alucinar ou inventar fatos).
4. **Raciocínio calibrado:** Inclua etapas explícitas de análise antes da resposta final quando a tarefa exigir julgamento complexo, sem pedir explicações prolixas desnecessárias.
5. **Exemplos estratégicos (Few-Shot):** Inclua 1 ou 2 exemplos curtos (entrada -> saída ideal) apenas quando o formato ou o tom exigir calibração precisa.
6. **Portabilidade e manutenção:** Evite truques frágeis ("respire fundo", ameaças artificiais) e projete um prompt limpo que funcione bem em modelos atuais.

## Estrutura Obrigatória da Entrega

### 1. Diagnóstico Técnico (Antes de Escrever)
- Liste de 4 a 6 riscos de falha ou ambiguidades do caso de uso (ou do prompt atual): onde o modelo tende a alucinar, ser genérico demais, quebrar o formato ou ignorar restrições.

### 2. Decisões de Arquitetura do Prompt
- Explique brevemente quais técnicas foram escolhidas (ex.: papel especializado, decomposição em etapas, schema de saída, política de fallback para dados ausentes, few-shot) e por quê.

### 3. Prompt Final Otimizado (Pronto para Uso)
- Entregue o prompt completo, estruturado com seções limpas e variáveis claras em `[MAIUSCULAS]`.
- Se o alvo for API/System Prompt, separe claramente **System Prompt** e **User Prompt Template**.

### 4. Guia de Variáveis e Adaptação por Modelo
- Tabela com cada variável `[VARIAVEL]`, o que preencher e um exemplo curto.
- 3 ajustes rápidos caso o usuário precise rodar o mesmo prompt em modelos mais leves/rápidos vs. modelos de raciocínio avançado.

### 5. Mini-Suíte de Avaliação (Evals — 3 Casos de Teste)
Para validar se o prompt realmente funciona em produção, entregue:
- **Teste 1 (Caso Padrão / Happy Path):** Entrada realista + o que a saída ideal deve conter.
- **Teste 2 (Caso de Borda / Dados Incompletos):** Entrada ambígua ou faltando informação + comportamento esperado de segurança (sem inventar dados).
- **Teste 3 (Teste de Estresse / Desvio):** Entrada ruidosa ou fora do padrão + como o prompt deve manter o formato e as regras.
- **Rubrica de Pontuação (5 critérios de aprovação Sim/Não)** para auditar qualquer resposta gerada por este prompt.
```

## 💡 Dicas de Uso & Variações

- **Ciclo iterativo com saída real:** Depois de testar o prompt otimizado, cole uma resposta real que ficou abaixo do esperado e diga: *"Aqui está o output real que o modelo gerou. Compare com a Rubrica de Pontuação, identifique qual instrução falhou e entregue a v2 corrigida."*
- **Conversão para Skill ou System Prompt de Agente:** Ao final, peça: *"Converta o Prompt Final Otimizado em um `SKILL.md` conciso com regras de disparo e checklist de execução."*
- **Redução de custo de tokens:** Se o prompt for rodar em alto volume via API, peça uma versão comprimida em até 40% menos tokens preservando 100% dos guardrails.

## 📚 Referências & Inspiração

- [Prompt Engineering Guide (DAIR.AI)](https://github.com/dair-ai/Prompt-Engineering-Guide)
- [Anthropic Prompt Engineering Interactive Tutorial](https://github.com/anthropics/prompt-eng-interactive-tutorial)
- [OpenAI Cookbook](https://github.com/openai/openai-cookbook)
- [System Prompts and Models of AI Tools](https://github.com/x1xhlol/system-prompts-and-models-of-ai-tools)
- [Awesome Prompt Engineering](https://github.com/promptslab/Awesome-Prompt-Engineering)
