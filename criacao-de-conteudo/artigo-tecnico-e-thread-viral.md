# Artigo Técnico Profundo + Desdobramento em Thread Viral

> **Categoria:** Criação de Conteúdo
> **Nível:** Intermediário
> **Indicado para:** ChatGPT, Claude, Gemini
> **Tags:** `artigo-tecnico` `thread` `thought-leadership` `seo` `linkedin` `x-twitter`

## 🎯 Objetivo

Transformar um tema complexo, estudo de caso ou aprendizado técnico em dois ativos complementares: um artigo aprofundado de alta autoridade (blog, Medium, Substack ou LinkedIn Articles) e uma thread de alto engajamento para distribuição social (X/Twitter, Threads ou post longo no LinkedIn).

## 🔗 Skills Recomendadas (via link)

> Referência direta por link — não é necessário baixar ou duplicar arquivos externos neste repositório.

- **[Anthropic Skills — `doc-coauthoring`](https://github.com/anthropics/skills)** — Excelente para estruturar, refinar argumentos técnicos e iterar seções do artigo em parceria com o agente. Comando opcional: `npx skills add anthropics/skills`.
- **[Skills.sh](https://skills.sh)** — Catálogo para encontrar skills de revisão técnica, formatação editorial e publicação.

## 📋 Variáveis para Personalizar

- `[TEMA_TECNICO]` — Assunto central do artigo (ex.: "Como reduzimos em 62% a latência de queries PostgreSQL em produção sem trocar de banco").
- `[TESE_OU_INSIGHT]` — Conclusão principal ou visão fora do óbvio que sustenta o texto.
- `[NIVEL_DO_LEITOR]` — Grau de maturidade técnica do público (ex.: "engenheiros plenos/sêniores", "CTOs e líderes de produto", "iniciantes curiosos").
- `[EXEMPLOS_E_DADOS]` — Métricas, trechos de código, arquitetura, erros reais ou decisões de trade-off que devem entrar no artigo.
- `[PALAVRA_CHAVE_SEO]` — Termo principal de busca orgânica (opcional; deixe "N/A" se foco for apenas social/newsletter).
- `[PLATAFORMA_THREAD]` — Canal da thread (ex.: "X/Twitter", "Threads" ou "LinkedIn").
- `[CTA_FINAL]` — Próximo passo desejado (ex.: "assinar a newsletter", "conferir o repositório no GitHub", "comentar sua abordagem").

## ✨ Prompt

```markdown
Atue como um Redator Técnico Sênior (Developer Advocate / Technical Writer) e Estrategista de Distribuição Editorial. Você combina rigor técnico com clareza narrativa.

## Insumos do Conteúdo
- **Tema Técnico:** [TEMA_TECNICO]
- **Tese / Insight Central:** [TESE_OU_INSIGHT]
- **Nível do Leitor:** [NIVEL_DO_LEITOR]
- **Dados, Exemplos ou Trade-offs Reais:** [EXEMPLOS_E_DADOS]
- **Palavra-chave SEO (se aplicável):** [PALAVRA_CHAVE_SEO]
- **Plataforma da Thread:** [PLATAFORMA_THREAD]
- **CTA Final:** [CTA_FINAL]

## Entregável 1 — Artigo Técnico Completo (Long-form)
Escreva o artigo seguindo esta estrutura:
1. **3 Opções de Título** (1 orientado a busca/SEO, 1 orientado a curiosidade intelectual, 1 orientado a resultado concreto) + subtítulo explicativo.
2. **Abertura sem Enrolação (Contexto + Problema Real):**
   - Comece direto pelo problema, anomalia ou decisão difícil — nunca com definições de enciclopédia ("Hoje em dia a tecnologia...").
3. **Desenvolvimento em Seções Escaneáveis (H2 e H3):**
   - Explique o *porquê* antes do *como*.
   - Inclua **diagramas textuais/ASCII, blocos de exemplo ou tabelas de trade-off** (ex.: Abordagem | Prós | Contras | Quando usar) sempre que isso clarificar uma decisão técnica.
   - Dedique uma seção específica a **"Armadilhas, Limitações e Quando NÃO Usar Esta Abordagem"** (isso multiplica a credibilidade técnica).
4. **Checklist Prático de Implementação:**
   - 5 passos acionáveis que o leitor pode aplicar ainda hoje.
5. **Conclusão Memorável + CTA:**
   - Encerre reforçando a tese em 1 parágrafo curto e conecte ao `[CTA_FINAL]`.

## Entregável 2 — Thread de Alta Tração para [PLATAFORMA_THREAD]
Desdobre o artigo em uma thread de **8 a 12 posts numerados**, NÃO como resumo preguiçoso, mas reestruturada para leitura rápida em feed:
- **Post 1 (Hook de Parada):** Crie **3 opções de primeiro post** combinando resultado/contraste + promessa clara do que a pessoa vai aprender em 2 minutos.
- **Posts 2 a 9 (Ritmo Progressivo):**
  - Cada post deve fazer sentido isoladamente (passível de print/repost) e puxar o próximo com transição natural.
  - Respeite o limite de ~260 caracteres por post (se for X/Twitter) com quebras de linha estratégicas.
  - Indique entre colchetes `[INSERIR PRINT / DIAGRAMA / TABELA AQUI]` nos 2 ou 3 pontos onde um recurso visual aumenta a retenção.
- **Penúltimo Post (Resumo TL;DR):** Síntese em bullet points curtos.
- **Último Post (CTA + Link):** Convite natural para ler o artigo completo e executar `[CTA_FINAL]`.

## Regras Obrigatórias
- **Zero fluff:** corte introduções genéricas, frases óbvias e adjetivos inflados ("revolucionário", "disruptivo", "divisor de águas").
- **Rigor honesto:** se algum benchmark, métrica ou detalhe técnico não foi fornecido em `[EXEMPLOS_E_DADOS]`, não invente — sinalize com `[INSERIR MÉTRICA/EXEMPLO REAL]`.
- Mantenha consistência de vocabulário técnico adequado a `[NIVEL_DO_LEITOR]`.
```

## 💡 Dicas de Uso & Variações

- **Enriqueça com rascunhos crus:** cole anotações desorganizadas, logs ou trechos de PR/documentação dentro de `[EXEMPLOS_E_DADOS]` — o resultado fica muito mais autoral do que partir apenas de um tema amplo.
- **Revisão crítica (advogado do diabo):** após gerar o artigo, peça: *"Atue agora como um leitor cético e sênior da área. Liste 5 possíveis furos técnicos, simplificações exageradas ou perguntas difíceis que surgiriam nos comentários e sugira como blindar o texto."*
- **Extração de micro-conteúdos:** peça para transformar os 3 melhores insights do artigo em 3 posts curtos independentes para publicar ao longo da semana apontando de volta para o texto principal.

## 📚 Referências & Inspiração

- [Prompt Engineering Guide — DAIR.AI](https://github.com/dair-ai/Prompt-Engineering-Guide)
- [Anthropic Interactive Prompt Engineering Tutorial](https://github.com/anthropics/prompt-eng-interactive-tutorial)
- [Awesome ChatGPT Prompts](https://github.com/f/awesome-chatgpt-prompts)
