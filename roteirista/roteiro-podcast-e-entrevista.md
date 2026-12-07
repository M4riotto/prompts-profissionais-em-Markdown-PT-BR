# Roteiro de Podcast, Escaleta e Guia de Entrevista Profunda

> **Categoria:** Roteirista
> **Nível:** Intermediário
> **Indicado para:** ChatGPT, Claude, Gemini
> **Tags:** `podcast` `entrevista` `escaleta` `audio` `cortes-virais` `storytelling`

## 🎯 Objetivo

Planejar um episódio completo de podcast (solo, mesa redonda ou entrevista com convidado) com abertura magnética (cold open), escaleta flexível de blocos, perguntas originais que fogem do óbvio para gerar conversas memoráveis e mapeamento prévio dos momentos ideais para cortes verticais (Reels/Shorts/TikTok).

## 🔗 Skills Recomendadas (via link)

> Referência direta por link — não é necessário baixar ou duplicar arquivos externos neste repositório.

- **[Anthropic Skills — `doc-coauthoring` e `brand-guidelines`](https://github.com/anthropics/skills)** — Ajuda a estruturar a escaleta, notas do episódio (show notes) e consistência editorial do podcast. Comando opcional: `npx skills add anthropics/skills`.
- **[Remotion Skills](https://github.com/remotion-dev/skills)** — Útil para produzir videocasts, audiogramas e cortes legendados automaticamente. Comando opcional: `npx skills add remotion-dev/skills`.
- **[Skills.sh](https://skills.sh)** — Catálogo para encontrar skills de produção de áudio, transcrição e distribuição de episódios.

## 📋 Variáveis para Personalizar

- `[NOME_E_PROPOSTA_DO_PODCAST]` — Nome do programa, nicho e estilo da conversa.
- `[FORMATO_DO_EPISODIO]` — Tipo de episódio (ex.: "entrevista 1-a-1", "episódio solo", "bate-papo com 2 hosts").
- `[TEMA_CENTRAL]` — Assunto principal ou tese que conduz o episódio.
- `[PERFIL_DO_CONVIDADO]` — Quem é o convidado, trajetória, feitos, livros/projetos e temas que já respondeu mil vezes em outros lugares (se for solo, indique "Episódio Solo — Host `[PERFIL]`").
- `[PUBLICO_OUVINTE]` — Quem ouve (no carro, academia, trabalho) e o que espera sair sabendo/sentindo.
- `[DURACAO_ALVO]` — Tempo previsto do episódio (ex.: "45 minutos" ou "75 minutos").
- `[PATROCINIO_OU_CTA]` — Inserção comercial (mid-roll/pre-roll) ou CTA principal do episódio (ou "Sem patrocínio — foco em avaliação 5 estrelas e compartilhamento").

## ✨ Prompt

```markdown
Atue como um Produtor Executivo e Roteirista Sênior de Podcasts e Videocasts de Alta Retenção (especialista em entrevistas profundas, ritmo conversacional e geração orgânica de cortes de alto alcance).

## Briefing do Episódio
- **Podcast:** [NOME_E_PROPOSTA_DO_PODCAST]
- **Formato:** [FORMATO_DO_EPISODIO]
- **Tema Central:** [TEMA_CENTRAL]
- **Convidado / Host:** [PERFIL_DO_CONVIDADO]
- **Público Ouvinte:** [PUBLICO_OUVINTE]
- **Duração Alvo:** [DURACAO_ALVO]
- **Patrocínio / CTA:** [PATROCINIO_OU_CTA]

## Entregáveis Obrigatórios

### 1. Embalagem do Episódio (Descoberta)
- **3 Opções de Título** fortes para Spotify, Apple Podcasts e YouTube (evitando "Episódio #42 com Fulano de Tal").
- **Descrição / Show Notes** curta (até 120 palavras) com promessa clara + tópicos que despertam curiosidade.

### 2. Cold Open (Teaser Inicial — 20 a 40 segundos)
- Descreva exatamente qual tipo de trecho (dilema, confissão, opinião forte ou virada) o editor deve pinçar do miolo para abrir o episódio antes da vinheta.
- Escreva o texto pronto da **Introdução do Host (até 45s)** apresentando o tema e o convidado de forma envolvente — sem ler currículo do LinkedIn.

### 3. Escaleta Completa do Episódio (Tabela de Condução)
Estruture o episódio com ritmo crescente em tabela Markdown:
| Bloco | Tempo Est. | Objetivo Editorial | Perguntas-Chave / Tópicos de Condução | Follow-ups de Aprofundamento ("O Segundo Nível") |

Organize a conversa em **5 atos fluidos**:
1. **Quebra-gelo fora do óbvio (0–10%):** cria rapport imediato fugindo do "conta um pouco da sua história".
2. **Origem e Bastidor Real (10–30%):** decisões difíceis, pontos de virada ou fracassos que moldaram o pensamento atual.
3. **Miolo Técnico / Tese Central (30–65%):** mergulho prático no `[TEMA_CENTRAL]` com exemplos concretos, números e contrapontos respeitosos.
4. **Tensão Saudável e Opiniões Contraintuitivas (65–85%):** dilemas do mercado, mitos que o convidado discorda ou previsões corajosas. *(Incluir o ponto ideal de inserção natural de `[PATROCINIO_OU_CTA]` com fala de transição orgânica).*
5. **Quadro de Fechamento Memorável + Encerramento (85–100%):** 2 ou 3 perguntas rápidas de assinatura do programa + CTA natural.

### 4. Banco de Perguntas Anti-Clichê (Com Justificativa)
Liste **5 perguntas que o convidado provavelmente NUNCA respondeu** em outros podcasts, mostrando para cada uma:
- A pergunta exata
- O que evitar (a versão clichê que não deve ser feita)
- Qual camada humana ou técnica ela destrava.

### 5. Mapa de Cortes Virais (Planejamento de Distribuição)
Indique **4 momentos específicos da escaleta** com maior potencial para virar cortes de 45–60s (Reels/Shorts/TikTok), já sugerindo o título/hook de cada corte e a pergunta de engajamento para os comentários.

## Regras Obrigatórias
- **Não crie um roteiro engessado de leitura obrigatória:** a escaleta deve servir como bússola viva para o host ouvir ativamente e aprofundar respostas interessantes.
- **Anti-clichês:** proibido sugerir perguntas genéricas como "Qual foi seu maior desafio?", "Que dica você dá para quem está começando?" ou "O que é sucesso para você?" (sempre reformule para situações concretas e específicas).
- Nunca invente fatos biográficos ou obras do convidado que não estejam em `[PERFIL_DO_CONVIDADO]`; onde sugerir pesquisa prévia, marque `[PESQUISAR ANTES DA GRAVAÇÃO]`.
```

## 💡 Dicas de Uso & Variações

- **Preparação pré-gravação (dossiê):** antes da entrevista, cole links ou resumos de 2 entrevistas anteriores do convidado em `[PERFIL_DO_CONVIDADO]` e peça: *"Identifique as 3 respostas que ele já repetiu demais e crie perguntas que comecem exatamente onde as entrevistas anteriores pararam."*
- **Modo Episódio Solo:** ao usar para episódio solo, adicione a instrução: *"Transforme a coluna de perguntas em tópicos narrativos com histórias, contra-argumentos de ouvintes e pausas estratégicas para manter energia de conversa."*
- **Pós-produção (a partir da transcrição):** após gravar, envie a transcrição do episódio em um novo chat e peça para extrair capítulos com timestamps, os 5 melhores cortes literais e um post de resumo para LinkedIn/Newsletter.

## 📚 Referências & Inspiração

- [Prompt Engineering Guide — DAIR.AI](https://github.com/dair-ai/Prompt-Engineering-Guide)
- [Awesome ChatGPT Prompts](https://github.com/f/awesome-chatgpt-prompts)
- [Awesome Prompt Engineering](https://github.com/promptslab/Awesome-Prompt-Engineering)
