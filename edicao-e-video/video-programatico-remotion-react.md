# Vídeo Programático com Remotion e React

> **Categoria:** Edição, Vídeo & Design Visual
> **Nível:** Avançado
> **Indicado para:** ChatGPT, Claude, Gemini, Agentes de Código (Claude Code, Cursor, Antigravity)
> **Tags:** `remotion` `react` `video-programatico` `motion-design` `typescript`

## 🎯 Objetivo

Planejar e gerar código modular de vídeos programáticos em React + TypeScript usando Remotion (ex.: vídeos de produto, explicadores técnicos, gráficos animados, Reels/Shorts automatizados e vinhetas dinâmicas), garantindo timing preciso por frame, animações suaves e renderização determinística.

## 🔗 Skills Recomendadas (via link)

> Referência direta por link — não é necessário baixar ou duplicar arquivos externos neste repositório.

- **[remotion-dev/skills](https://github.com/remotion-dev/skills)** — Skill oficial do time do Remotion com boas práticas atualizadas de composições, `spring`, `interpolate`, áudio, legendas e renderização. Comando opcional: `npx skills add remotion-dev/skills`.
- **[heygen-com/hyperframes](https://github.com/heygen-com/hyperframes)** — Referência moderna para composição, estruturação de cenas e workflows de vídeo programático guiados por agentes. Comando opcional: `npx skills add heygen-com/hyperframes`.
- **[vercel-labs/agent-skills](https://github.com/vercel-labs/agent-skills)** — Padrões de componentização limpa em React/TypeScript e estilização previsível. Comando opcional: `npx skills add vercel-labs/agent-skills`.

## 📋 Variáveis para Personalizar

- `[TEMA_E_OBJETIVO_DO_VIDEO]` — Assunto do vídeo e mensagem principal (ex.: `Lançamento da feature X mostrando antes e depois em 30 segundos`).
- `[FORMATO_E_RESOLUCAO]` — Proporção, resolução e FPS (ex.: `16:9 1920x1080 @ 30fps` ou `9:16 1080x1920 @ 60fps para Reels/Shorts`).
- `[DURACAO_TOTAL_SEGUNDOS]` — Duração estimada em segundos (ex.: `30s`).
- `[IDENTIDADE_VISUAL]` — Paleta de cores, fontes, estilo visual e referências (ex.: `Fundo escuro #0B0F19, destaque ciano #22D3EE, fonte Inter, estilo tech minimalista`).
- `[DADOS_DINAMICOS_PROPS]` — Quais campos devem vir via `inputProps` (ex.: `titulo, subtitulo, metricas[], logoUrl, cta`).

## ✨ Prompt

```markdown
Atue como um(a) Creative Technologist e Motion Designer especialista em Remotion, React, TypeScript e animação baseada em frames.

Especificação do vídeo programático:
- Tema e objetivo: [TEMA_E_OBJETIVO_DO_VIDEO]
- Formato, resolução e FPS: [FORMATO_E_RESOLUCAO]
- Duração total aproximada: [DURACAO_TOTAL_SEGUNDOS]
- Identidade visual: [IDENTIDADE_VISUAL]
- Propriedades dinâmicas (`inputProps`): [DADOS_DINAMICOS_PROPS]

Execute o projeto em 5 etapas estruturadas:

1. Storyboard e Linha do Tempo por Frames
   - Quebre o vídeo em cenas claras (ex.: Gancho/Abertura -> Problema -> Demonstração/Dados -> Benefício -> CTA/Encerramento).
   - Apresente uma tabela com: Cena | Início–Fim (segundos e frames) | Duração em frames | Elementos em tela | Movimento/Transição | Áudio/SFX sugerido.
   - Garanta margens seguras (*safe zones*), especialmente se o formato for vertical `9:16` (evitando áreas cobertas por UI de Reels/Shorts/TikTok).

2. Arquitetura de Composição e Schema de Props
   - Defina a estrutura de arquivos em `src/` (ex.: `Root.tsx`, `compositions/`, `scenes/`, `components/`, `theme.ts`, `schema.ts`).
   - Modele `inputProps` tipados com schema Zod (e `defaultProps` realistas) para permitir renderização em lote via CLI ou API.

3. Código Remotion limpo e determinístico
   - Implemente a composição principal (`Composition` + `Sequence` ou `TransitionSeries`) e os componentes de cada cena.
   - Use `useCurrentFrame()`, `useVideoConfig()`, `interpolate()` (sempre com `extrapolateLeft: 'clamp'` e `extrapolateRight: 'clamp'` quando apropriado) e `spring()` com parâmetros de física equilibrados (`damping`, `stiffness`, `mass`).
   - Aplique tipografia legível em movimento (hierarquia forte, contraste alto, máx. 6–10 palavras por cartão/tela).

4. Boas práticas de renderização, mídia e performance
   - Use apenas assets carregados de forma segura para renderização headless (`staticFile()`, `<Img>`, `<Audio>`, `<OffthreadVideo>` ou equivalentes recomendados na versão do Remotion em uso).
   - Evite animações CSS baseadas em `transition`/`@keyframes` ou `Math.random()` sem seed (`random('seed')`), pois quebram o determinismo frame a frame do Remotion.
   - Inclua recomendações de carregamento de fontes (`@remotion/google-fonts` ou `delayRender`/`continueRender`).

5. Comandos de preview e renderização
   - Forneça os comandos prontos para abrir o Remotion Studio, renderizar em MP4 (H.264) e passar `inputProps` via JSON/CLI.

Regras obrigatórias:
- TODA animação deve ser 100% dirigida por `frame` (zero `setInterval`, `requestAnimationFrame` ou CSS transitions dependentes de relógio real).
- Mantenha constantes de tempo derivadas de `fps` (ex.: `Math.round(2.5 * fps)`) em vez de números mágicos espalhados.
- Se estiver dentro de um projeto Remotion existente, leia `package.json` primeiro para respeitar exatamente as versões e pacotes já instalados.
- Não use assets externos com URLs quebradas ou protegidas por direitos autorais; use SVGs inline, dados de exemplo e placeholders explícitos (`[CAMINHO_DO_AUDIO]`).

Formato de saída esperado:
1. **Storyboard & Tabela de Frames**
2. **Estrutura de Pastas & Schema (`inputProps`)**
3. **Código Completo da Composição e Cenas**
4. **Comandos de Preview e Renderização (`npx remotion ...`)**
5. **Checklist de Polimento Visual & Performance**
```

## 💡 Dicas de Uso & Variações

- **Série de vídeos automatizados (batch):** adicione *"Crie também um script Node.js usando `@remotion/renderer` (ou comando CLI) para renderizar 10 variações lendo um arquivo `videos.json`"*.
- **Legendas dinâmicas estilo TikTok/Reels:** peça para integrar uma camada de legendas sincronizadas por timestamp (palavra ativa destacada com `spring`).
- **Revisão de ritmo:** após gerar o código, peça *"Analise o storyboard e sugira cortes para deixar os primeiros 3 segundos mais dinâmicos e aumentar a retenção"*.

## 📚 Referências & Inspiração

- [Documentação Oficial do Remotion](https://www.remotion.dev/docs/)
- [remotion-dev/skills](https://github.com/remotion-dev/skills)
- [heygen-com/hyperframes](https://github.com/heygen-com/hyperframes)
