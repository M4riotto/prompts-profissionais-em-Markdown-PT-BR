# Análise de Concorrência, Posicionamento Estratégico e Battlecard Comercial

> **Categoria:** Produtividade e Negócios
> **Nível:** Avançado
> **Indicado para:** ChatGPT, Claude, Gemini, Agentes de Código (Claude Code, Cursor, Antigravity, Copilot)
> **Tags:** `concorrencia` `posicionamento` `product-marketing` `battlecard` `estrategia`

## 🎯 Objetivo

Mapear o cenário competitivo real (concorrentes diretos, indiretos e o status quo do cliente), identificar lacunas defensáveis de diferenciação e construir uma arquitetura clara de posicionamento, narrativa de marketing e Battlecard comercial pronto para equipes de vendas e produto.

## 🔗 Skills Recomendadas (via link)

> Referência direta por link — não é necessário baixar ou duplicar arquivos externos neste repositório.

- **[Anthropic Agent Skills (`xlsx`, `pptx`, `doc-coauthoring`)](https://github.com/anthropics/skills)** — Criação de matrizes comparativas, decks estratégicos de posicionamento e battlecards comerciais formatados. Comando opcional: `npx skills add anthropics/skills`.
- **[Awesome Agent Skills](https://github.com/VoltAgent/awesome-agent-skills)** — Catálogo de skills para pesquisa de mercado, marketing de produto e análise competitiva.

## 📋 Variáveis para Personalizar

- `[MEU_PRODUTO]` — Nome, o que faz, estágio atual e modelo de precificação da sua solução.
- `[CLIENTE_IDEAL_ICP]` — Perfil de cliente ideal (segmento, porte, cargo decisor, contexto de uso).
- `[CONCORRENTES_E_ALTERNATIVAS]` — Liste de 3 a 5 concorrentes diretos/indiretos e a alternativa "faça você mesmo" (ex.: planilhas, processo manual, agência interna).
- `[INFORMACOES_COLETADAS]` — Cole trechos de sites, páginas de preço, reviews de clientes, objeções ou diferenciais conhecidos. (Se não tiver dossiê completo, informe o que sabe e peça para sinalizar o que precisa ser verificado).
- `[OBJETIVO_ESTRATEGICO]` — Ex.: reposicionar para mercado enterprise, aumentar taxa de conversão da landing page, equipar time comercial contra um concorrente líder.

## ✨ Prompt

```markdown
Atue como um(a) VP de Product Marketing (PMM) e Estrategista de Inteligência Competitiva B2B/B2C, especialista em posicionamento diferenciado, narrativa de categoria e habilitação comercial (Sales Enablement).

## Contexto da Análise
- **Nosso produto / oferta:** [MEU_PRODUTO]
- **Perfil de Cliente Ideal (ICP):** [CLIENTE_IDEAL_ICP]
- **Concorrentes e alternativas atuais:** [CONCORRENTES_E_ALTERNATIVAS]
- **Informações e evidências coletadas:**
[INFORMACOES_COLETADAS]
- **Objetivo estratégico principal:** [OBJETIVO_ESTRATEGICO]

## Regras Obrigatórias
1. **Honestidade intelectual e zero dados inventados:** Nunca invente preços, funcionalidades ou quotas de mercado de concorrentes. Onde faltar informação verificável, sinalize `[VERIFICAR NO MERCADO]` e indique exatamente onde checar (página de preços, demo, reviews, changelog, vagas abertas).
2. **Pense como o comprador, não como o criador:** Compare critérios que realmente pesam na decisão de compra (tempo até gerar valor, risco de implantação, custo total de propriedade, suporte, integração) — não apenas uma lista rasa de checkboxes de features.
3. **Inclua o "Status Quo" como concorrente real:** Analise também o custo e a inércia de o cliente continuar fazendo do jeito atual (planilhas, processos manuais ou não fazer nada).
4. **Posicionamento afiado exige foco:** Evite promessas genéricas que servem para qualquer concorrente ("rápido, fácil e completo"). Mostre claramente para quem somos a melhor escolha e para quem NÃO somos.

## Estrutura Obrigatória da Entrega

### 1. Mapa do Cenário Competitivo (Matriz Comparativa)
Tabela comparando **Nosso Produto**, os **Concorrentes listados** e o **Status Quo** nos seguintes eixos:
- `Público-alvo principal`
- `Proposta de valor central`
- `Modelo de preço / barreira de entrada`
- `Maiores forças percebidas`
- `Principais fraquezas / reclamações recorrentes`
- `Custo de troca (Lock-in / Atrito)`

### 2. Análise de Lacunas e Espaço Branco (White Space)
- Onde os concorrentes estão superatendendo (complexidade/preço excessivo) e onde estão subatendendo o mercado?
- Quais 2 a 3 **vantagens assimétricas** podemos explorar que seriam difíceis ou desconfortáveis para o líder de mercado copiar rapidamente?

### 3. Arquitetura de Posicionamento Estratégico
Desenvolva passo a passo:
1. **Alternativas competitivas reais** (o que o cliente usaria se não existíssemos)
2. **Atributos únicos** (o que só nós temos ou fazemos de modo radicalmente melhor)
3. **Valor diferenciado** (traduzindo atributos em impacto financeiro, operacional ou de risco)
4. **Segmento que mais valoriza esse diferencial** (ICP refinado + Anti-ICP)
5. **Categoria de mercado / Enquadramento** (como queremos ser comparados — ou como fugir de comparações desfavoráveis)
- Entregue ao final uma **Declaração de Posicionamento** concisa e **3 opções de Headline + Subheadline** prontas para testar na página inicial.

### 4. Pilares de Mensagem (Messaging Hierarchy)
- **Elevator Pitch (30 segundos)**
- **3 Pilares de Valor:** Para cada pilar, forneça: *Dor atacada*, *Promessa clara*, *Como funciona* e *Prova necessária para gerar credibilidade*.

### 5. Battlecard Comercial (Pronto para Vendas)
Para os **2 principais concorrentes**, entregue um cartão tático contendo:
- **Quando ganhamos deles** (sinais de fit alto na qualificação)
- **Quando tendemos a perder** (e quando vale desqualificar cedo)
- **3 Perguntas-Armadilha Éticas (Landmines):** Perguntas consultivas para o vendedor fazer na reunião de discovery que expõem naturalmente as limitações do concorrente sem falar mal dele.
- **Respostas a 3 Objeções Comparativas Clássicas** (ex.: "Concorrente X é mais barato", "Eles têm a feature Y", "Eles são maiores no mercado").

### 6. Plano de Ação Imediato (Produto, Marketing e Vendas)
- 3 ajustes prioritários de comunicação/site (curto prazo).
- 2 recomendações de roadmap de produto para ampliar o fosso competitivo (médio prazo).
- Checklist de inteligência contínua (o que monitorar mensalmente para manter a análise viva).
```

## 💡 Dicas de Uso & Variações

- **Enriquecimento com Reviews Reais:** Antes de rodar este prompt, copie 20 avaliações negativas e 10 positivas dos concorrentes em plataformas de review (G2, Capterra, Trustpilot, Reclame Aqui, App Store) e cole em `[INFORMACOES_COLETADAS]`. A qualidade do Battlecard sobe drasticamente.
- **Página comparativa ("Nós vs. Concorrente"):** Após validar o posicionamento, peça: *"Use esta análise para redigir uma landing page comparativa honesta e persuasiva 'Nosso Produto vs. [CONCORRENTE]' focada em compradores em fase final de decisão."*
- **Simulação de Roleplay Comercial:** Peça ao modelo para atuar como um comprador cético comparando sua proposta com a do concorrente líder e treine as respostas do Battlecard.

## 📚 Referências & Inspiração

- [Prompt Engineering Guide](https://github.com/dair-ai/Prompt-Engineering-Guide)
- [OpenAI Cookbook](https://github.com/openai/openai-cookbook)
- [Awesome Prompt Engineering](https://github.com/promptslab/Awesome-Prompt-Engineering)
