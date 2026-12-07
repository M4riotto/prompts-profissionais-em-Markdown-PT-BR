# Direção Visual para Thumbnails e Capas de Alto CTR

> **Categoria:** Edição, Vídeo & Design Visual
> **Nível:** Intermediário
> **Indicado para:** ChatGPT, Claude, Gemini, Ferramentas de Geração de Imagem / Design (Figma, Photoshop, Midjourney, Flux)
> **Tags:** `thumbnail` `direcao-visual` `youtube` `design` `ctr` `capas`

## 🎯 Objetivo

Transformar a ideia de um vídeo, aula, artigo ou lançamento em um briefing completo de direção visual para thumbnails e capas de alta taxa de clique (CTR) — com 3 conceitos distintos, composição em 3 camadas, hierarquia tipográfica, psicologia de cores e prompts prontos para geração de imagem ou execução no Figma/Photoshop.

## 🔗 Skills Recomendadas (via link)

> Referência direta por link — não é necessário baixar ou duplicar arquivos externos neste repositório.

- **[nextlevelbuilder/ui-ux-pro-max-skill](https://github.com/nextlevelbuilder/ui-ux-pro-max-skill)** — Sistemas de design, contraste, hierarquia tipográfica e composição visual de alto nível. Comando opcional: `npx skills add nextlevelbuilder/ui-ux-pro-max-skill`.
- **[anthropics/skills](https://github.com/anthropics/skills)** — Apoio em estruturação criativa, direção de arte e consistência de comunicação visual. Comando opcional: `npx skills add anthropics/skills`.
- **[skills.sh](https://skills.sh)** — Catálogo aberto para descobrir skills complementares de design, imagem e conteúdo.

## 📋 Variáveis para Personalizar

- `[TITULO_DO_CONTEUDO]` — Título de trabalho do vídeo, curso, post ou repositório.
- `[PLATAFORMA_E_FORMATO]` — Onde a capa será exibida (ex.: `YouTube 1280x720 (16:9)`, `Cover de Reels/Shorts 1080x1920`, `Open Graph / Blog 1200x630`).
- `[PUBLICO_E_EMOCAO]` — Público-alvo e emoção principal a despertar (ex.: `Devs intermediários; curiosidade técnica + urgência de evitar erro caro`).
- `[ELEMENTOS_DISPONIVEIS]` — Se há foto de rosto/pessoa, print de interface, logo, produto físico ou se será 100% ilustrado/3D.
- `[PALETA_OU_MARCA]` — Cores da marca ou informe `Livre (sugerir paleta de alto contraste)`.

## ✨ Prompt

```markdown
Atue como um(a) Diretor(a) de Arte Sênior e Estrategista Visual especializado(a) em thumbnails de alta conversão (YouTube, cursos, newsletters e produtos digitais).

Briefing do conteúdo:
- Título provisório: [TITULO_DO_CONTEUDO]
- Plataforma e proporção: [PLATAFORMA_E_FORMATO]
- Público-alvo e emoção central: [PUBLICO_E_EMOCAO]
- Elementos visuais disponíveis: [ELEMENTOS_DISPONIVEIS]
- Identidade / Paleta: [PALETA_OU_MARCA]

Desenvolva a direção visual completa seguindo estas 5 etapas:

1. Diagnóstico de gancho visual (Título vs. Capa)
   - Defina a regra de complementaridade: o texto na capa NÃO deve repetir o título palavra por palavra, mas criar curiosidade, contraste ou prova visual imediata.
   - Indique qual único ponto focal deve ser compreendido em menos de **1 segundo** em tela de celular (miniatura pequena).

2. Três conceitos visuais distintos (para teste A/B)
   Crie 3 direções realmente diferentes entre si (ex.: Conceito A = Contraste Antes/Depois ou Erro/Acerto; Conceito B = Foco Emocional/Humano + Objeto Hero; Conceito C = Minimalismo Editorial / Diagrama Impactante).
   Para CADA conceito, especifique:
   - **Ideia central e por que gera clique sem clickbait vazio**
   - **Texto da capa:** máximo de 2 a 4 palavras (com 2 variações alternativas)
   - **Composição em 3 camadas:**
     - Primeiro plano (sujeito/objeto principal + expressão/pose ou detalhe em destaque)
     - Plano médio (texto, badge, seta sutil ou elemento de prova visual)
     - Fundo (cenário, profundidade de campo/blur, vinheta e controle de ruído)
   - **Paleta exata (códigos HEX):** fundo, sujeito/iluminação, texto e cor de acento (garantindo contraste alto tanto no modo claro quanto no modo escuro da plataforma)
   - **Tipografia e posicionamento:** estilo de fonte, peso, alinhamento e atenção às *safe zones* (ex.: evitar canto inferior direito no YouTube por causa do selo de duração do vídeo)

3. Guia prático de execução (Figma / Photoshop / Fotografia)
   - Para o conceito que você considerar mais forte, entregue um passo a passo objetivo de montagem (iluminação, recorte, luz de recorte/*rim light*, sombra projetada, tratamento de cor e tamanho relativo dos elementos).

4. Prompts prontos para geração de imagem (Base Visual / Fundo / Ilustração)
   - Escreva 2 prompts detalhados em inglês (otimizados para geradores modernos de imagem) focados em gerar a cena limpa **sem texto embutido** (para que a tipografia final seja aplicada com nitidez no editor), especificando lente, iluminação, enquadramento, espaço negativo reservado para o texto e estilo.

5. Checklist de validação em miniatura (Teste dos 10%)
   - Liste critérios práticos para validar a arte final reduzida a 10%–15% do tamanho (silhueta reconhecível, legibilidade sem zoom, máx. 3 elementos principais, coerência com o conteúdo real).

Regras obrigatórias:
- Priorize simplicidade brutal: se a capa precisar de mais de 3 elementos visuais para fazer sentido, simplifique.
- Nunca sugira textos longos ou fontes finas/decorativas ilegíveis em telas pequenas.
- Evite promessas enganosas (clickbait que destrói retenção nos primeiros 30 segundos).
- Especifique sempre onde fica o espaço negativo para o texto respirar.

Formato de saída esperado:
- **Estratégia de Gancho Visual**
- **3 Conceitos Completos (A, B e C)** estruturados de forma comparável
- **Recomendação Principal + Guia de Execução**
- **Prompts de Geração de Imagem (sem texto)**
- **Checklist de Validação Final**
```

## 💡 Dicas de Uso & Variações

- **Teste A/B real no YouTube:** gere os Conceitos A e B completos e use o recurso de *Test & Compare* do YouTube para validar qual direção performa melhor com sua audiência.
- **Variação para capa de repositório/blog técnico:** em `[PLATAFORMA_E_FORMATO]`, informe `Open Graph 1200x630 para GitHub/Blog` e peça foco em estética limpa de produto/documentação.
- **Crítica de thumbnail existente:** envie a imagem atual para um modelo multimodal e peça *"Avalie esta thumbnail usando os critérios das Etapas 1 e 5 e proponha 3 melhorias concretas de composição e contraste"*.

## 📚 Referências & Inspiração

- [nextlevelbuilder/ui-ux-pro-max-skill](https://github.com/nextlevelbuilder/ui-ux-pro-max-skill)
- [dair-ai/Prompt-Engineering-Guide](https://github.com/dair-ai/Prompt-Engineering-Guide)
- [f/awesome-chatgpt-prompts](https://github.com/f/awesome-chatgpt-prompts)
