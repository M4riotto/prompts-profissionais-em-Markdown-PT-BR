# Roteiro de Documentário Curto e Storytelling Cinematográfico

> **Categoria:** Roteirista
> **Nível:** Avançado
> **Indicado para:** ChatGPT, Claude, Gemini
> **Tags:** `documentario` `storytelling` `roteiro-cinematografico` `narrativa` `audiovisual`

## 🎯 Objetivo

Criar o roteiro literário e técnico de um mini-documentário ou vídeo de storytelling cinematográfico (5 a 15 minutos) com arco dramático sólido, tensão narrativa, uso inteligente de silêncio, sound design e linguagem visual ("mostre, não apenas conte"). Ideal para documentários de marca, perfis humanos, investigações culturais, tecnologia ou canais narrativos no YouTube.

## 🔗 Skills Recomendadas (via link)

> Referência direta por link — não é necessário baixar ou duplicar arquivos externos neste repositório.

- **[HeyGen Hyperframes](https://github.com/heygen-com/hyperframes)** — Ajuda a estruturar sequências visuais, storyboard e composição de cenas. Comando opcional: `npx skills add heygen-com/hyperframes`.
- **[Remotion Skills](https://github.com/remotion-dev/skills)** — Útil para mapas animados, linhas do tempo, recorte de manchetes/arquivos e gráficos documentais. Comando opcional: `npx skills add remotion-dev/skills`.
- **[Anthropic Skills — `doc-coauthoring`](https://github.com/anthropics/skills)** — Excelente para revisar arco dramático, subtexto e escaleta cena a cena. Comando opcional: `npx skills add anthropics/skills`.

## 📋 Variáveis para Personalizar

- `[HISTORIA_OU_TEMA]` — Evento, personagem, mistério, invenção ou bastidor que será retratado.
- `[PROTAGONISTA_OU_SUJEITO]` — Pessoa, grupo, lugar ou objeto central da narrativa.
- `[CONFLITO_CENTRAL]` — O obstáculo, dilema moral, mistério ou virada que sustenta a tensão.
- `[DURACAO_ALVO]` — Duração estimada (ex.: "8 minutos" ou "12 minutos").
- `[ATMOSFERA_E_TOM]` — Clima emocional e estético (ex.: "intimista e melancólico", "investigativo e tenso", "inspirador mas pé no chão").
- `[FONTES_E_MATERIAIS]` — Entrevistas, arquivos de época, documentos, trechos reais ou cenários disponíveis para gravação.
- `[MENSAGEM_OU_RESONANCIA]` — A pergunta ou sensação que deve ficar ecoando na mente do espectador após os créditos.

## ✨ Prompt

```markdown
Atue como um Diretor e Roteirista Premiado de Documentários Curtos e Narrativas Visuais (combinando rigor jornalístico, arco dramático clássico e sensibilidade estética).

## Briefing Narrativo
- **História / Tema:** [HISTORIA_OU_TEMA]
- **Protagonista / Sujeito Central:** [PROTAGONISTA_OU_SUJEITO]
- **Conflito Central / Pergunta Dramática:** [CONFLITO_CENTRAL]
- **Duração Alvo:** [DURACAO_ALVO]
- **Atmosfera e Tom:** [ATMOSFERA_E_TOM]
- **Fontes, Arquivos ou Entrevistados Disponíveis:** [FONTES_E_MATERIAIS]
- **Ressonância Final Desejada:** [MENSAGEM_OU_RESONANCIA]

## Etapas Obrigatórias

### Etapa 1 — Tratamento Narrativo e Arco Dramático
Defina antes do roteiro:
- **Logline** (1 a 2 frases que resumem protagonista, conflito e o que está em jogo).
- **A Pergunta Dramática** (o que o espectador precisa descobrir até o fim).
- **Estrutura em 4 Movimentos** com curva emocional:
  1. *Cold Open (Prólogo in medias res)* — entra no momento de maior tensão ou beleza antes de explicar o contexto.
  2. *Ato I (Mundo Comum + Incidente Incitante)* — quem é o sujeito e o que rompe o equilíbrio.
  3. *Ato II (Escalada, Obstáculos e Virada Central)* — complicações crescentes, um momento de dúvida/fracasso e a reviravolta inesperada.
  4. *Ato III (Clímax + Epílogo Reflexivo)* — resolução honesta (sem lição de moral forçada) e imagem final que espelha a abertura.

### Etapa 2 — Roteiro Completo Audiovisual (Duas Colunas + Trilha/SFX)
Escreva o roteiro completo cena a cena na tabela abaixo, aplicando rigorosamente **"Show, Don't Tell"** (use imagens, gestos, sons ambiente e silêncios no lugar de narração redundante):
| Cena / Tempo | Imagem & Direção de Fotografia (Enquadramento, Movimento, Arquivo/B-Roll) | Áudio: Narração (VO), Falas de Entrevista (Sot) & Subtexto | Trilha Sonora, Sound Design (SFX) & Ritmo |

Inclua ao longo do roteiro:
- Pelo menos **2 momentos de "respiro/silêncio intencional"** (onde a narração cala por 3–5 segundos e o som ambiente ou olhar carrega a emoção).
- **Transições sonoras (J-cuts e L-cuts)** conectando entrevistas, arquivos e cenas externas.
- Marcações claras onde entram falas reais de entrevistados: `[INSERIR SONORA REAL SOBRE: ...]` — **nunca fabrique falas atribuídas a pessoas reais**.

### Etapa 3 — Guia de Entrevistas e Lista de Planos Essenciais (Shot List)
- **5 Perguntas de Entrevista de Alta Profundidade** desenhadas para extrair histórias concretas e emoção genuína (evitando perguntas fechadas de "sim/não").
- **Top 8 Planos Visuais Obrigatórios (Shot List)** que elevam o valor cinematográfico mesmo com equipe enxuta.

## Regras de Qualidade e Anti-Clichê
- **Proibido** tom de "redação escolar" ou documentário genérico ("Desde os primórdios da humanidade...", "Uma jornada incrível de superação...", "No final, todos aprenderam uma valiosa lição...").
- A narração (Voice Over) deve ser enxuta, poética na medida certa e precisa — nunca descreva em voz o que já está óbvio na imagem.
- Trate os conflitos com nuance e complexidade humana, evitando vilões caricatos ou finais artificialmente perfeitos.
```

## 💡 Dicas de Uso & Variações

- **Sem equipe de filmagem (estilo ensaio visual/YouTube):** informe em `[FONTES_E_MATERIAIS]` que você usará apenas *"narração em off + imagens de arquivo, mapas, documentos, recortes de jornal e motion graphics"* para que o roteiro adapte toda a coluna visual a esse formato.
- **Refinamento de ritmo (table read):** após receber o roteiro, peça: *"Revise apenas a coluna de Narração (VO) cortando 20% das palavras para deixar o texto mais cinematográfico, rítmico e espaçado para o respiro da trilha sonora."*
- **Teaser de divulgação:** peça para extrair do roteiro um **trailer vertical de 30 segundos** (sem entregar a virada do Ato III) para promover o mini-documentário nas redes.

## 📚 Referências & Inspiração

- [Prompt Engineering Guide — DAIR.AI](https://github.com/dair-ai/Prompt-Engineering-Guide)
- [Anthropic Interactive Prompt Engineering Tutorial](https://github.com/anthropics/prompt-eng-interactive-tutorial)
- [Awesome Prompt Engineering](https://github.com/promptslab/Awesome-Prompt-Engineering)
