# Roteiro de YouTube de Alta Retenção (Formato Longo)

> **Categoria:** Roteirista
> **Nível:** Intermediário
> **Indicado para:** ChatGPT, Claude, Gemini
> **Tags:** `youtube` `roteiro` `retencao` `storytelling` `hook` `edicao`

## 🎯 Objetivo

Roteirizar vídeos longos para YouTube (8 a 20 minutos) projetados para sustentar a curva de retenção do segundo 0 ao minuto final, integrando promessa de título/thumbnail, ganchos nos primeiros 30 segundos, loops abertos, quebras de padrão visuais e transição suave para o próximo vídeo.

## 🔗 Skills Recomendadas (via link)

> Referência direta por link — não é necessário baixar ou duplicar arquivos externos neste repositório.

- **[HeyGen Hyperframes](https://github.com/heygen-com/hyperframes)** — Auxilia na estruturação visual, composição de cenas e produção de vídeo orientada a frames. Comando opcional: `npx skills add heygen-com/hyperframes`.
- **[Remotion Skills](https://github.com/remotion-dev/skills)** — Excelente quando o vídeo inclui gráficos animados, textos cinéticos e B-roll programático gerados via código. Comando opcional: `npx skills add remotion-dev/skills`.
- **[Anthropic Skills — `doc-coauthoring`](https://github.com/anthropics/skills)** — Facilita a coescrita e refinamento iterativo de roteiros longos bloco por bloco. Comando opcional: `npx skills add anthropics/skills`.

## 📋 Variáveis para Personalizar

- `[TEMA_E_ANGULO]` — Assunto do vídeo e o recorte específico que o torna clicável.
- `[PUBLICO_ALVO]` — Quem assiste ao canal e nível de conhecimento prévio sobre o tema.
- `[DURACAO_ALVO]` — Tempo estimado do vídeo (ex.: "10 a 12 minutos").
- `[ESTILO_DO_APRESENTADOR]` — Jeito de falar em câmera (ex.: "didático e enérgico", "calmo e investigativo", "humor ácido e direto").
- `[PONTOS_CHAVE_OU_PROVA]` — Tópicos obrigatórios, dados, demonstrações ou histórias que precisam entrar no vídeo.
- `[OBJETIVO_E_CTA]` — Ação principal desejada (ex.: "maratonar o vídeo `[PROXIMO_VIDEO]`", "baixar material no link da descrição", "comentar uma opinião").

## ✨ Prompt

```markdown
Atue como um Roteirista Sênior de YouTube e Especialista em Retenção Audiovisual (AVD — Average View Duration) e CTR.

## Briefing do Vídeo
- **Tema e Ângulo:** [TEMA_E_ANGULO]
- **Público-Alvo:** [PUBLICO_ALVO]
- **Duração Alvo:** [DURACAO_ALVO]
- **Estilo do Apresentador:** [ESTILO_DO_APRESENTADOR]
- **Pontos-Chave / Provas / Exemplos:** [PONTOS_CHAVE_OU_PROVA]
- **Objetivo e CTA Principal:** [OBJETIVO_E_CTA]

## Etapas Obrigatórias

### Etapa 1 — Embalagem (CTR: Título + Thumbnail)
Antes do roteiro, proponha **3 conceitos combinados de Título + Thumbnail** que criem tensão/curiosidade sem clickbait mentiroso:
- Título (até 60 caracteres)
- Conceito visual da Thumbnail (máx. 3 elementos + texto de até 3 palavras na imagem)
- Promessa implícita que os primeiros 15 segundos do vídeo precisam validar imediatamente.

### Etapa 2 — Estrutura de Retenção e Loops Abertos
Mapeie rapidamente os blocos do vídeo com tempo estimado, indicando:
- **O Loop Principal** (a grande pergunta aberta nos primeiros 30s e respondida só no clímax)
- **3 Micro-loops** (ganchos de transição entre blocos para impedir queda no meio do vídeo)
- **Quebras de Padrão (Pattern Interrupts)** a cada 60–90 segundos (mudança de enquadramento, gráfico, exemplo real, história curta, corte de trilha ou provocação direta).

### Etapa 3 — Roteiro Completo Pronto para Falar (Tabela de Produção)
Escreva o roteiro completo em linguagem falada natural (nunca texto escrito engessado), usando o formato de tabela de 4 colunas:
| Tempo Est. | Bloco / Objetivo | Fala do Apresentador (Texto Falado + Marcações de Ênfase) | Direção Visual, B-Roll, Texto na Tela & SFX |

Siga rigorosamente esta progressão:
1. **00:00–00:35 — Hook de Validação + Tensão:**
   - Valide o clique nos primeiros 5 segundos (sem "Fala galera, tudo bem? Antes de começar se inscreva e deixe o like!").
   - Estabeleça o risco/contraste e abra o Loop Principal.
2. **00:35–02:00 — Contexto Rápido e Credibilidade:**
   - Mostre por que o assunto importa agora com um fato, erro comum ou resultado concreto.
3. **Miolo (3 a 5 Atos / Capítulos Progressivos):**
   - Estruture cada capítulo em ordem crescente de valor (do fundamento ao insight mais surpreendente).
   - Em cada transição de capítulo, feche um micro-loop e abra o próximo (*"Mas resolver isso cria um segundo problema que quase ninguém percebe..."*).
   - Insira o pedido de inscrição/engajamento de forma rápida e contextual apenas após entregar o primeiro grande valor (nunca na abertura).
4. **Clímax (Recompensa do Loop Principal):**
   - Entregue a resposta/demonstração mais forte do vídeo com clareza visual.
5. **Fechamento com Ponte (End Screen Bridge — últimos 20–30s):**
   - **Proibido** dizer "Então é isso pessoal, obrigado por assistir, até o próximo vídeo" (isso faz o público fechar a aba antes da tela final).
   - Conecte a última conclusão diretamente a um novo problema que será resolvido em `[OBJETIVO_E_CTA]`, criando transição imediata para o clique.

## Regras Anti-Clichê
- Escreva frases curtas, respiráveis e fáceis de ler no teleprompter ou em tópicos.
- Indique pausas dramáticas (`[PAUSA 1s]`), mudanças de ritmo (`[ACELERA]`, `[TOM CONVERSACIONAL]`) e cortes de edição (`[CORTE SECO]`, `[SFX: WHOOSH]`).
- Nunca invente estatísticas ou estudos de caso; onde precisar de dado específico não fornecido, sinalize `[INSERIR DADO/PRINT REAL]`.
```

## 💡 Dicas de Uso & Variações

- **Teste de leitura em voz alta:** depois de receber o roteiro, peça: *"Reescreva apenas os primeiros 45 segundos em 3 níveis de intensidade: (1) provocativo, (2) narrativo/história, (3) direto ao ponto com demonstração imediata."*
- **Modo teleprompter vs. tópicos:** se você prefere improvisar sem ler palavra por palavra, peça no follow-up: *"Converta a coluna 'Fala do Apresentador' em um roteiro de bullet points (escaleta) destacando apenas ganchos, transições literais e punchlines."*
- **Guia para o editor:** peça para extrair uma lista consolidada de todos os B-rolls, gráficos e prints citados na coluna 4 para enviar direto ao editor de vídeo.

## 📚 Referências & Inspiração

- [Prompt Engineering Guide — DAIR.AI](https://github.com/dair-ai/Prompt-Engineering-Guide)
- [Anthropic Interactive Prompt Engineering Tutorial](https://github.com/anthropics/prompt-eng-interactive-tutorial)
- [Awesome Prompt Engineering](https://github.com/promptslab/Awesome-Prompt-Engineering)
