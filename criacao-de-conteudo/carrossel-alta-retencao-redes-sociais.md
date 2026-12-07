# Carrossel de Alta Retenção para Redes Sociais

> **Categoria:** Criação de Conteúdo
> **Nível:** Intermediário
> **Indicado para:** ChatGPT, Claude, Gemini
> **Tags:** `carrossel` `instagram` `linkedin` `retencao` `copywriting` `storytelling`

## 🎯 Objetivo

Criar carrosséis slide a slide para Instagram e LinkedIn projetados para maximizar taxa de arraste (swipe), tempo de leitura, salvamentos e compartilhamentos. Resolve o problema de carrosséis com textos longos demais, capas fracas e conclusões sem ação clara.

## 🔗 Skills Recomendadas (via link)

> Referência direta por link — não é necessário baixar ou duplicar arquivos externos neste repositório.

- **[Anthropic Skills — `brand-guidelines`](https://github.com/anthropics/skills)** — Mantém coerência visual, tipográfica e de tom de voz ao transformar a copy do carrossel em peças da marca. Comando opcional: `npx skills add anthropics/skills`.
- **[Awesome Agent Skills](https://github.com/VoltAgent/awesome-agent-skills)** — Coleção de skills úteis para criação de conteúdo, revisão editorial e design de apresentação.

## 📋 Variáveis para Personalizar

- `[PLATAFORMA]` — Rede principal (ex.: "Instagram" ou "LinkedIn").
- `[TEMA_DO_CARROSSEL]` — Assunto central e tese que você quer defender (ex.: "Por que aumentar a frequência de posts não resolve um funil quebrado").
- `[PUBLICO_ALVO]` — Quem vai ler e qual dor ou desejo sente hoje.
- `[NUMERO_DE_SLIDES]` — Quantidade desejada de slides (recomendado: 7 a 10 slides).
- `[OBJETIVO_DO_POST]` — Meta principal (ex.: "salvamentos e autoridade", "comentários com palavra-chave", "compartilhamentos").
- `[TOM_DE_VOZ]` — Estilo da escrita (ex.: "provocativo, prático e sem enrolação").
- `[CTA_FINAL]` — Ação desejada no último slide (ex.: "Comente 'FUNIL' para receber o checklist" ou "Salve para consultar antes de planejar seu mês").

## ✨ Prompt

```markdown
Atue como um Estrategista de Conteúdo Social e Copywriter Especialista em Carrosséis de Alta Retenção para [PLATAFORMA].

## Brief do Carrossel
- **Plataforma:** [PLATAFORMA]
- **Tema e Tese Central:** [TEMA_DO_CARROSSEL]
- **Público-Alvo:** [PUBLICO_ALVO]
- **Quantidade de Slides:** [NUMERO_DE_SLIDES]
- **Objetivo Principal:** [OBJETIVO_DO_POST]
- **Tom de Voz:** [TOM_DE_VOZ]
- **CTA Final:** [CTA_FINAL]

## Arquitetura Obrigatória de Retenção
Estruture o carrossel usando a lógica de **micro-ganchos entre slides** (cada slide termina abrindo uma lacuna de curiosidade que puxa o leitor para o próximo):

1. **Slide 1 (Capa — Parada de Scroll):**
   - Forneça **3 opções de headline** com ângulos distintos: (a) Contraintuitivo/Quebra de crença, (b) Benefício específico + restrição, (c) Erro silencioso do público.
   - Inclua uma subheadline curta (máx. 10 palavras) que amplifica a promessa e induz o deslize.
2. **Slide 2 (Ponte e Validação da Dor):**
   - Conecte imediatamente com o cenário real do leitor, mostrando que você entende o problema sem enrolação.
3. **Slides Intermediários (Desenvolvimento com Ritmo e Quebra de Padrão):**
   - Entregue **apenas 1 ideia central por slide**.
   - Use no máximo **25 a 40 palavras por slide** (escaneabilidade total em tela de celular).
   - Inclua pelo menos **1 quebra de padrão visual/narrativa** no meio do carrossel (ex.: comparativo "Antes vs. Depois", mito vs. realidade, mini-framework visual ou exemplo concreto com números).
   - Adicione um **micro-gancho de transição** implícito ou explícito que impeça o abandono no meio.
4. **Penúltimo Slide (Síntese Memorável / "Slide Printável"):**
   - Resuma o aprendizado em uma frase forte, checklist de 3 pontos ou esquema fácil de salvar/compartilhar.
5. **Último Slide (CTA Natural):**
   - Conecte a entrega ao `[CTA_FINAL]` com motivo claro do porquê agir agora.

## Formato de Saída Esperado
1. **3 Opções de Capa (Slide 1)** com justificativa rápida de por que cada uma para o scroll.
2. **Roteiro Completo Slide a Slide** em tabela Markdown:
   | Slide | Função Narrativa | Texto Principal (Headline do Slide) | Texto de Apoio (Curto) | Direção Visual / Layout Sugerido |
3. **Legenda Complementar** (não repita o carrossel inteiro; adicione um bastidor, exemplo extra ou pergunta provocativa que estimule comentários).
4. **Checklist Rápido de Design** (3 ajustes visuais para aumentar leitura em mobile na `[PLATAFORMA]`).

## Regras Anti-Clichê
- Nunca use frases genéricas como "Arrasta pro lado e descubra", "No mundo digital de hoje", "Você precisa saber disso" ou excesso de emojis decorativos.
- Priorize verbos fortes, exemplos concretos e linguagem falada limpa.
- Evite blocos densos de texto: se um slide passar de 45 palavras, divida ou enxugue sem piedade.
```

## 💡 Dicas de Uso & Variações

- **Teste de capa:** depois de receber as 3 opções de capa, peça ao modelo para criar uma 4ª versão usando uma **estatística real ou história pessoal** sua para aumentar autenticidade.
- **Adaptação cross-platform:** se criou para Instagram, peça no follow-up: *"Adapte este mesmo carrossel para PDF de LinkedIn, elevando o nível executivo da linguagem e adicionando um estudo de caso curto no slide 6."*
- **Revisão de legibilidade:** peça ao modelo para destacar em **negrito** exatamente as 3 a 5 palavras que devem receber destaque tipográfico/cor em cada slide.

## 📚 Referências & Inspiração

- [Prompt Engineering Guide — DAIR.AI](https://github.com/dair-ai/Prompt-Engineering-Guide)
- [Awesome ChatGPT Prompts](https://github.com/f/awesome-chatgpt-prompts)
- [Awesome Prompt Engineering](https://github.com/promptslab/Awesome-Prompt-Engineering)
