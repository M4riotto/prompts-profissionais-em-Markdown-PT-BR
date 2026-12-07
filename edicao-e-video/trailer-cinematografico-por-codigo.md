# Trailer Cinematográfico de Lançamento 100% por Código

> **Categoria:** Edição & Vídeo Programático
> **Nível:** Avançado
> **Indicado para:** Agentes de Código com HyperFrames e Node.js
> **Tags:** `trailer` `motion-design` `hyperframes` `gsap` `web-audio-api` `video-por-codigo`

## 🎯 Objetivo

Produzir um filme cinematográfico de lançamento de 18 segundos em resolução 2K (2560×1440, 60 fps) construído 100% por código — HTML, CSS, SVG, Canvas, GSAP e trilha sonora sintetizada via Web Audio API — sem nenhuma imagem, vídeo de banco ou sample externo.

## 🔗 Skills Recomendadas (via link)

> Referência direta por link — não é necessário baixar arquivos neste repositório.

- **[heygen-com/hyperframes](https://github.com/heygen-com/hyperframes)** — Framework open-source HTML-to-Video e skills oficiais para composição com GSAP e renderização determinística. Comando opcional: `npx skills add heygen-com/hyperframes`.
- **[anthropics/skills](https://github.com/anthropics/skills)** — Referência de skills criativas como `canvas-design` e `algorithmic-art` (`https://github.com/anthropics/skills`).

## 📋 Variáveis para Personalizar

- `[NOME_DO_PRODUTO_OU_MODELO]` — Nome do produto, plataforma, versão ou modelo de IA que será revelado no clímax (ex.: `Claude Opus`, `Minha Plataforma 2.0`).
- `[FATOS_VERDADEIROS]` — Lista curta de características reais que o filme pode destacar sem exageros.
- `[PALETA_DE_CORES]` — *(Opcional)* Substitua as cores padrão (`#F0EEE6`, `#1F1E1D`, `#D97757`) caso queira usar a identidade da sua própria marca.

## ✨ Prompt

```markdown
Crie um trailer cinematográfico de lançamento de 18 segundos para [NOME_DO_PRODUTO_OU_MODELO], construído inteiramente no HyperFrames e renderizado em MP4, com resolução de 2560 × 1440 pixels e 60 quadros por segundo.

Contexto verdadeiro sobre o lançamento:
[FATOS_VERDADEIROS]

Tudo que aparecer na tela deve ser criado por código, usando HTML, CSS, SVG, Canvas e GSAP. Não use imagens, vídeos de banco ou mídia gerada por IA.

Crie também toda a trilha sonora por código usando a Web Audio API. Renderize o áudio com OfflineAudioContext, exporte em WAV e incorpore ao MP4 final. Não utilize arquivos de áudio externos nem samples.

Você é responsável pela direção criativa. Escolha o conceito, a narrativa e os elementos visuais. O resultado deve parecer um verdadeiro filme de lançamento de um grande laboratório de tecnologia, com identidade própria e acabamento cinematográfico.

## REGRAS OBRIGATÓRIAS

1. Veracidade
   - Apresente apenas informações verdadeiras e verificáveis sobre [NOME_DO_PRODUTO_OU_MODELO].
   - Não invente resultados de benchmarks, funcionalidades inexistentes ou afirmações infundadas de superioridade. Se não puder confirmar uma informação, não a inclua.

2. Texto e Tipografia
   - Use textos grandes e curtos: poucas palavras por momento, nunca parágrafos.
   - Cada frase deve ser compreendida instantaneamente por alguém assistindo pela primeira vez.

3. Identidade Visual
   - Paleta base (ou ajuste para [PALETA_DE_CORES]): creme quente (`#F0EEE6`), preto de tinta (`#1F1E1D`) e laranja argila (`#D97757`) como cor de destaque.
   - Combine uma fonte serifada elegante para os títulos com uma fonte sem serifa limpa para textos de apoio.
   - Estética contida, sofisticada, editorial e confiante.

4. Estrutura Narrativa (18 segundos)
   - Abra com um momento visual que prenda a atenção nos primeiros 2 segundos.
   - Construa a tensão progressivamente, elevando ritmo e densidade visual até o clímax em que música e imagem atingem o auge juntas.
   - Revele o nome "[NOME_DO_PRODUTO_OU_MODELO]" no pico emocional e encerre com uma composição final limpa que permaneça na tela por pelo menos 2 segundos.
   - Preserve tempo confortável de leitura em cada batida narrativa.

5. Movimento e Transições
   - Use curvas de aceleração e desaceleração (easing) em todos os movimentos, com antecipação e ultrapassagem sutil (overshoot) quando fizer sentido.
   - Evite velocidades lineares constantes e cenas congeladas; durante pausas de leitura, mantenha micro-movimentos discretos que preservem a legibilidade.
   - Crie profundidade com escala, desfoque e paralaxe.
   - As transições devem nascer dos próprios elementos da cena (match cuts, máscaras, deslocamentos rápidos ou metamorfoses geométricas). Evite dissoluções genéricas.

6. Ritmo e Legibilidade
   - Apresente uma ideia por vez. Nada deve desaparecer antes de o espectador conseguir ler e assimilar.

7. Design de Som
   - Escolha um andamento musical (BPM) claro e sincronize cortes e movimentos-chave diretamente na batida.
   - Construa um desenho sonoro cinematográfico com graves profundos (sub-bass), risers de tensão com ruído filtrado, um motivo melódico memorável e um impacto forte na revelação com cauda sonora prolongada.
   - Não use narração.
   - Entregue uma mixagem limpa e impactante, sem saturação, clipping, distorção ou compressão excessiva.

## FLUXO DE EXECUÇÃO

1. Antes de codar, escreva um roteiro técnico conciso com tabela de intervalos de tempo (em segundos/quadros), o que aparece na tela, o que o espectador deve compreender e o que acontece no áudio.
2. Implemente o projeto completo e renderize o vídeo em MP4.
3. Verificação final obrigatória: inspecione quadros-chave e o vídeo renderizado conferindo duração exata (18s), resolução (2560×1440), fluidez (60 fps), legibilidade, sincronização áudio-vídeo e ausência de falhas visuais.
4. Corrija eventuais problemas e renderize novamente até atingir acabamento consistente com a proposta.

Entregue o MP4 final e todos os arquivos reproduzíveis em uma pasta organizada. Caso alguma limitação do ambiente impeça uma etapa, informe exatamente o que ficou pendente.
```

## 💡 Dicas de Uso & Variações

- **Versão vertical para redes sociais:** troque a resolução para `1080 × 1920` e peça adaptação da tipografia para leitura em tela de celular.
- **Auto-apresentação de modelo:** se quiser testar o desafio clássico de auto-apresentação de IA, preencha `[NOME_DO_PRODUTO_OU_MODELO]` com o próprio nome do modelo que está executando o prompt e peça que ele fale apenas fatos verificáveis sobre si mesmo.

## 📚 Referências & Inspiração

- [heygen-com/hyperframes](https://github.com/heygen-com/hyperframes)
- [GSAP Easing Visualizer](https://gsap.com/docs/v3/Eases/)
- [MDN Web Audio API (OfflineAudioContext)](https://developer.mozilla.org/en-US/docs/Web/API/OfflineAudioContext)
