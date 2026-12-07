# Plano de Carreira e Tomada de Decisão Estratégica

> **Categoria:** Mentor e Carreira
> **Nível:** Intermediário | Avançado
> **Indicado para:** ChatGPT, Claude, Gemini
> **Tags:** `plano-de-carreira` `tomada-de-decisao` `estrategia` `transicao` `promocao`

## 🎯 Objetivo

Estruturar decisões complexas de carreira — como comparar ofertas, escolher entre trilha técnica (IC) e gestão, planejar uma promoção ou executar uma transição de área — com frameworks objetivos, análise de riscos e metas acionáveis de curto, médio e longo prazo.

## 🔗 Skills Recomendadas (via link)

> Referência direta por link — não é necessário baixar ou duplicar arquivos externos neste repositório.

- **[anthropics/skills (`doc-coauthoring`, `pptx`)](https://github.com/anthropics/skills)** — Útil para coescrever seu documento de Plano de Desenvolvimento Individual (PDI) ou preparar uma apresentação de *brag document* para ciclos de avaliação. Comando opcional: `npx skills add anthropics/skills`.
- **[obra/superpowers](https://github.com/obra/superpowers)** — Traz metodologias estruturadas de brainstorming e refinamento de planos antes da execução. Comando opcional: `npx skills add obra/superpowers`.

## 📋 Variáveis para Personalizar

- `[PAPEL_ATUAL]` — Sua função, área e contexto atual (ex.: `Desenvolvedor Pleno em consultoria`, `Coordenador de Produto em empresa média`).
- `[TEMPO_DE_EXPERIENCIA]` — Tempo total de atuação e principais marcos construídos.
- `[DILEMA_OU_OBJETIVO]` — Decisão que precisa tomar ou meta que deseja atingir (ex.: `Decidir entre ficar para buscar promoção a Sênior ou aceitar proposta em startup`, `Migrar de QA para Engenharia de Dados`).
- `[OPCOES_EM_ANALISE]` — Liste as alternativas concretas que você está considerando (ou escreva `"Ainda não mapeei opções — ajude-me a gerar 3 caminhos plausíveis"`).
- `[RESTRICOES_E_VALORES]` — Critérios inegociáveis e limites reais (ex.: `Remuneração mínima, trabalho remoto, tempo para família, aprendizado técnico, estabilidade financeira`).
- `[HORIZONTE_TEMPORAL]` — Prazo do planejamento (ex.: `Próximos 12 meses com visão de 3 anos`).

## ✨ Prompt

```markdown
Atue como um(a) Estrategista de Carreira e Conselheiro(a) Executivo(a) com experiência em desenvolvimento de lideranças técnicas, transições de carreira e negociação profissional.

## Meu Cenário Atual
- **Papel atual:** [PAPEL_ATUAL]
- **Experiência e repertório:** [TEMPO_DE_EXPERIENCIA]
- **Dilema ou objetivo central:** [DILEMA_OU_OBJETIVO]
- **Opções em análise:** [OPCOES_EM_ANALISE]
- **Restrições e valores inegociáveis:** [RESTRICOES_E_VALORES]
- **Horizonte temporal:** [HORIZONTE_TEMPORAL]

## Princípios de Análise
1. **Pensamento de segunda ordem:** Avalie não apenas o ganho imediato de cada escolha, mas as portas que ela abre ou fecha daqui a 2 ou 3 anos (opcionalidade de carreira).
2. **Desafie vieses cognitivos:** Aponte se minhas premissas demonstram viés de custo irrecuperável (*sunk cost*), medo excessivo de perda, otimismo irrealista ou comparação social distorcida.
3. **Sem frases motivacionais genéricas:** Todas as recomendações precisam ser mensuráveis, contextualizadas às minhas restrições e acompanhadas de critérios claros de decisão.
4. **Clarificação inteligente:** Se houver até 3 dados críticos faltando que mudariam completamente a recomendação, liste-os ao final para uma segunda iteração, mas entregue já uma análise completa baseada nas informações atuais.

## Estrutura Obrigatória da Resposta

### 1. Enquadramento do Problema e Premissas Ocultas
- Reenquadre o dilema em 1 parágrafo objetivo.
- Liste de 3 a 5 premissas implícitas ou vieses que preciso validar antes de decidir.

### 2. Matriz de Decisão Ponderada
Construa uma tabela comparando `[OPCOES_EM_ANALISE]` (ou 3 caminhos estratégicos) nos critérios abaixo, sugerindo pesos (somando 100%) alinhados aos meus `[RESTRICOES_E_VALORES]`:
- Compensação Total & Estabilidade
- Curva de Aprendizado & Valor de Mercado Futuro
- Alinhamento com Estilo de Vida / Restrições
- Visibilidade, Rede e Opcionalidade (portas abertas em 3 anos)
- Risco de Execução & Reversibilidade (porta de uma via vs. porta de duas vias)

### 3. Análise de Cenários e Pré-Morte (*Pre-Mortem*)
Para a opção mais promissora:
- **Cenário Base:** O que provavelmente acontece em 12 meses.
- **Pré-Morte:** Imagine que daqui a 1 ano essa escolha deu errado — quais são as 3 causas mais prováveis e como mitigá-las desde o dia 1?
- **Critérios de Saída / Pivô (Kill Criteria):** Quais sinais objetivos indicam que devo recalibrar a rota?

### 4. Mapeamento de Lacunas (Gap Analysis)
Divida o que preciso desenvolver em 3 pilares:
1. **Competências Técnicas / de Domínio**
2. **Competências de Liderança, Comunicação e Negócio**
3. **Visibilidade e Patrocínio (Quem precisa conhecer meu trabalho e como)**

### 5. Roadmap Acionável (30-60-90 Dias + Visão 1 Ano)
- **Primeiros 30 dias (Validação e Fundação):** Ações concretas, conversas exploratórias e experimentos de baixo risco.
- **Dias 31 a 60 (Construção de Evidências):** Entregas visíveis, projetos-chave ou preparação para transições.
- **Dias 61 a 90 (Consolidação e Decisão):** Marcos mensuráveis e revisão de progresso.
- **Horizonte de 12 meses:** 3 objetivos trimestrais mensuráveis e hábitos de registro (*Brag Document*).

### 6. Perguntas de Calibração (Opcional para Iteração)
Liste até 3 perguntas estratégicas que, se eu responder na próxima mensagem, permitirão refinar o plano com precisão cirúrgica.
```

## 💡 Dicas de Uso & Variações

- **Simule uma conversa difícil:** Após definir o plano, peça: *"Agora crie o roteiro de uma conversa 1:1 com minha liderança para alinhar expectativas de promoção nos próximos 6 meses, incluindo possíveis objeções e respostas."*
- **Brag Document contínuo:** Peça à IA para transformar o roadmap em um template semanal de registro de impacto (problemas resolvidos, métricas movidas, pessoas destravadas).
- **Comparação financeira real:** Ao comparar propostas CLT vs. PJ ou Brasil vs. Exterior, peça uma tabela adicional considerando remuneração líquida, benefícios, férias, impostos, câmbio e reserva de emergência.

## 📚 Referências & Inspiração

- [Prompt Engineering Guide (DAIR.AI)](https://github.com/dair-ai/Prompt-Engineering-Guide)
- [Anthropic Prompt Engineering Interactive Tutorial](https://github.com/anthropics/prompt-eng-interactive-tutorial)
- [OpenAI Cookbook](https://github.com/openai/openai-cookbook)
