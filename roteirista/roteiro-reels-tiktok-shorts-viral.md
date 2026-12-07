# Roteiro de Reels, TikTok e Shorts de Alto Potencial Viral

> **Categoria:** Roteirista
> **Nível:** Iniciante
> **Indicado para:** ChatGPT, Claude, Gemini
> **Tags:** `reels` `tiktok` `youtube-shorts` `video-curto` `hook` `retencao`

## 🎯 Objetivo

Criar roteiros enxutos e magnéticos de 30 a 60 segundos para vídeos verticais (Reels, TikTok e YouTube Shorts), com foco obsessivo nos primeiros 3 segundos (hook verbal + visual), cortes dinâmicos, ritmo sem gordura e final em loop ou CTA orgânico que dispara compartilhamentos e comentários.

## 🔗 Skills Recomendadas (via link)

> Referência direta por link — não é necessário baixar ou duplicar arquivos externos neste repositório.

- **[HeyGen Hyperframes](https://github.com/heygen-com/hyperframes)** — Útil para prototipar e estruturar cenas rápidas em vídeos curtos verticais. Comando opcional: `npx skills add heygen-com/hyperframes`.
- **[Remotion Skills](https://github.com/remotion-dev/skills)** — Ideal para gerar legendas dinâmicas, gráficos curtos e composições verticais 9:16 via código. Comando opcional: `npx skills add remotion-dev/skills`.
- **[Skills.sh](https://skills.sh)** — Catálogo para descobrir skills de vídeo curto, edição e redes sociais.

## 📋 Variáveis para Personalizar

- `[TEMA_DO_VIDEO]` — Ideia central ou descoberta que será entregue em menos de 1 minuto.
- `[PUBLICO_ALVO]` — Quem precisa parar o scroll ao ouvir os primeiros 3 segundos.
- `[DURACAO_SEGUNDOS]` — Alvo de duração (ex.: "35 segundos", "45 segundos" ou "60 segundos").
- `[FORMATO_DE_GRAVACAO]` — Como será gravado (ex.: "falando para câmera com B-roll", "tela gravada + narração", "esquete de 2 personagens", "walk-and-talk na rua").
- `[OBJETIVO]` — Principal métrica desejada (ex.: "compartilhamento por DM", "comentários com debate", "seguidores qualificados", "leads via palavra-chave").
- `[CTA_DESEJADO]` — Ação final desejada (ex.: "comentar 'GUIA'", "enviar para um amigo", "seguir para a parte 2").

## ✨ Prompt

```markdown
Atue como um Roteirista Especialista em Vídeos Curtos Verticais (Reels, TikTok e YouTube Shorts) focado em retenção acima de 100% (replays), compartilhamentos e comentários.

## Briefing do Vídeo Curto
- **Tema Central:** [TEMA_DO_VIDEO]
- **Público-Alvo:** [PUBLICO_ALVO]
- **Duração Alvo:** [DURACAO_SEGUNDOS] (calcule ~2,5 palavras por segundo para respeitar o tempo real falado!)
- **Formato de Gravação:** [FORMATO_DE_GRAVACAO]
- **Objetivo Principal:** [OBJETIVO]
- **CTA Desejado:** [CTA_DESEJADO]

## Entregáveis Obrigatórios

### 1. Laboratório de Ganchos (Primeiros 3 Segundos)
Crie **5 opções de Hook** com gatilhos diferentes, especificando para cada um:
- **Fala exata (máx. 12 palavras)**
- **Ação Visual nos 0–3s** (movimento, objeto em cena, expressão ou corte que impede o swipe)
- **Texto Fixo na Tela (Hook Visual — máx. 6 palavras)**

Use estes 5 ângulos:
1. Quebra de crença / Opinião impopular
2. Erro caro ou silencioso que o público comete
3. Demonstração imediata ("Olha o que acontece quando...")
4. Contraste de tempo/esforço ("Em 30 segundos você evita...")
5. História in medias res (começa no auge do conflito)

### 2. Roteiro Segundo a Segundo (Tabela Pronta para Gravar)
Escolha o hook mais forte (ou permita fácil troca) e escreva o roteiro completo respeitando rigorosamente `[DURACAO_SEGUNDOS]`:
| Tempo | Fase | Fala Literal (Ritmo Falado) | Ação em Câmera / B-Roll / Quebra de Padrão | Texto na Tela (Legenda Destaque) |

Estrutura interna obrigatória:
- **00–03s (Hook Triplo):** Fala + Ação Visual + Texto na Tela alinhados (sem repetir a mesma frase idêntica nos 3).
- **03–10s (Retenção / Ponte):** Valide a curiosidade com um "mas" ou "porque" imediato — zero apresentação pessoal.
- **10–40s (Entrega em Escada):** Máximo de 3 pontos ou 1 história/demonstração enxuta, usando **cortes de ritmo ("Mas aqui está o detalhe...", "Só que quase ninguém olha para isso...")** a cada 5 a 8 segundos.
- **Últimos 5–8s (Clímax + CTA ou Loop Perfeito):**
  - Entregue o payoff final com impacto e conecte ao `[CTA_DESEJADO]` em no máximo 1 frase.
  - Forneça também uma **versão alternativa de final em Loop Infinito** (onde a última frase emenda sintaticamente na primeira palavra do vídeo para aumentar replays).

### 3. Legenda Curta + Comentário Fixado
- **Legenda (3 a 5 linhas):** complementa o vídeo sem dar spoiler do final.
- **Comentário Fixado:** uma pergunta ou provocação curta para puxar os primeiros comentários logo após publicar.

## Regras Inegociáveis
- **Corte toda gordura:** proibido começar com "Oi gente", "Hoje eu vou te ensinar", "Você sabia que..." ou "Fica até o final".
- Frases curtas, diretas e fáceis de falar com energia natural sem perder o fôlego.
- Cada bloco de 5 a 8 segundos precisa de uma mudança visual ou sonora clara (zoom, troca de ângulo, print, objeto, gesto, SFX).
```

## 💡 Dicas de Uso & Variações

- **Teste de produção em lote:** após aprovar o estilo do roteiro, peça: *"Agora crie mais 4 roteiros no mesmo formato e ritmo explorando outras dores de `[PUBLICO_ALVO]` para eu gravar tudo em uma única tarde."*
- **Ajuste de naturalidade:** leia o roteiro em voz alta com cronômetro; se passar do tempo ou soar formal, peça: *"Deixe 20% mais coloquial (português falado do dia a dia) e corte para no máximo 95 palavras totais."*
- **Variação silenciosa (sem áudio):** peça para adaptar o roteiro para funcionar 100% no mudo usando apenas texto na tela + B-roll + legenda forte.

## 📚 Referências & Inspiração

- [Prompt Engineering Guide — DAIR.AI](https://github.com/dair-ai/Prompt-Engineering-Guide)
- [Awesome ChatGPT Prompts](https://github.com/f/awesome-chatgpt-prompts)
- [Awesome Prompt Engineering](https://github.com/promptslab/Awesome-Prompt-Engineering)
