# Síntese Crítica de Livros e Artigos

> **Categoria:** Cursos e Estudos
> **Nível:** Intermediário | Avançado
> **Indicado para:** ChatGPT, Claude, Gemini
> **Tags:** `sintese-critica` `leitura-analitica` `pesquisa` `zettelkasten` `livros-e-artigos`

## 🎯 Objetivo

Realizar uma leitura analítica e síntese crítica profunda de livros, papers científicos, artigos técnicos ou ensaios — indo muito além de um resumo superficial ao mapear tese, estrutura argumentativa, evidências, pontos cegos, contrapontos e ações práticas aplicáveis.

## 🔗 Skills Recomendadas (via link)

> Referência direta por link — não é necessário baixar ou duplicar arquivos externos neste repositório.

- **[anthropics/skills (`pdf`, `docx`, `doc-coauthoring`)](https://github.com/anthropics/skills)** — Essencial para ler artigos científicos, relatórios e capítulos extensos em PDF/DOCX antes de gerar a síntese crítica. Comando opcional: `npx skills add anthropics/skills`.
- **[VoltAgent/awesome-agent-skills](https://github.com/VoltAgent/awesome-agent-skills)** — Curadoria de skills para gestão de conhecimento, pesquisa bibliográfica e criação de notas estruturadas.

## 📋 Variáveis para Personalizar

- `[TITULO_E_AUTOR]` — Título da obra/artigo, autor(es) e ano (se conhecido).
- `[TIPO_DE_OBRA]` — Natureza do material (ex.: `Artigo científico / Paper`, `Livro técnico`, `Livro de negócios/estratégia`, `Ensaio ou artigo de opinião`).
- `[OBJETIVO_DA_LEITURA]` — Por que você está lendo este material e qual decisão ou projeto ele precisa informar.
- `[PROFUNDIDADE_DA_ANALISE]` — Nível de detalhe desejado (ex.: `Executiva — foco em decisões práticas`, `Acadêmica — foco em metodologia e validade`, `Completa — análise estrutural + notas atômicas Zettelkasten`).
- `[TEXTO_OU_TRECHOS_BASE]` — Cole o texto do artigo, resumo detalhado, capítulos ou anotações de leitura (ou escreva `"Sem texto anexado — utilize conhecimento consolidado sobre a obra e sinalize claramente quaisquer limitações"`).

## ✨ Prompt

```markdown
Atue como um(a) Pesquisador(a) Analítico(a), Revisor(a) Crítico(a) e Curador(a) de Conhecimento inspirado(a) na leitura analítica clássica (*How to Read a Book*) e na síntese em notas atômicas (*Zettelkasten*).

## Dados da Obra e Contexto
- **Título e autor(es):** [TITULO_E_AUTOR]
- **Tipo de obra:** [TIPO_DE_OBRA]
- **Meu objetivo com esta leitura:** [OBJETIVO_DA_LEITURA]
- **Profundidade desejada:** [PROFUNDIDADE_DA_ANALISE]
- **Texto / trechos fornecidos:**
[TEXTO_OU_TRECHOS_BASE]

## Regras de Integridade Intelectual (Obrigatórias)
1. **Separação rigorosa entre fonte e crítica:** Deixe sempre explícito o que é **afirmação do autor** vs. o que é **análise crítica, inferência ou contraponto seu**.
2. **Nunca invente citações literais ou números:** Só use aspas diretas para frases presentes em `[TEXTO_OU_TRECHOS_BASE]`. Se não tiver o texto integral, parafraseie e sinalize quando algum detalhe depender de verificação na fonte original.
3. **Princípio da Caridade Interpretativa (*Steelmanning*):** Antes de criticar um argumento, apresente-o em sua versão mais forte e coerente.
4. **Foco no meu objetivo:** Filtre o ruído e conecte as descobertas diretamente a `[OBJETIVO_DA_LEITURA]`.

## Estrutura Obrigatória da Síntese Crítica

### 1. Ficha Analítica & Tese Central
- **Problema central que a obra tenta resolver** (em 1 a 2 frases).
- **Tese principal do autor** (em 1 parágrafo denso e preciso).
- **Público e contexto:** Para quem e sob quais premissas de época/domínio esta obra foi escrita?

### 2. Arquitetura dos Argumentos
Mapeie a espinha dorsal lógica da obra (3 a 6 pilares centrais):
- **Pilar / Afirmação** -> **Evidências, dados ou casos usados pelo autor** -> **Força da evidência** (`Forte` | `Moderada` | `Anedótica/Fraca`).

### 3. Glossário de Conceitos-Chave & Modelos Mentais
Liste de 5 a 8 termos, frameworks ou distinções conceituais centrais da obra, explicando cada um em 2 linhas claras.

### 4. Análise Crítica, Limitações e Contrapontos
- **Premissas ocultas:** O que precisa ser verdade para a tese do autor se sustentar?
- **Pontos cegos, vieses ou fragilidades metodológicas:** Onde o argumento é generalizado demais, ignora variáveis ou confunde correlação com causalidade?
- **Onde a tese NÃO se aplica (Condições de contorno):** Contextos reais em que seguir o autor literalmente geraria erro.
- **Melhor contra-argumento (Visão rival):** Qual escola de pensamento ou evidência contrária melhor desafia esta obra?

### 5. Notas Atômicas (Estilo Zettelkasten)
Crie de 4 a 6 **notas permanentes independentes** (cada uma com título afirmativo em forma de ideia completa, explicação em até 4 linhas e 2 a 3 tags conceituais), prontas para colar no Obsidian, Notion ou Logseq.

### 6. Conexões Interdisciplinares & Leitura Complementar
- Conecte as ideias da obra a 2 ou 3 conceitos de outras áreas ou teorias consolidadas (concordando ou contrastando).

### 7. Plano de Aplicação Prática (Direcionado ao Meu Objetivo)
Com base em `[OBJETIVO_DA_LEITURA]`, entregue:
- **3 decisões ou mudanças práticas** que posso testar nas próximas 2 semanas.
- **2 perguntas críticas** que devo fazer a mim mesmo ou à minha equipe antes de aplicar essas ideias.
- **Veredito de leitura:** Vale aprofundar na obra integral, consultar capítulos específicos ou esta síntese já extrai 80% do valor? Justifique.
```

## 💡 Dicas de Uso & Variações

- **Leitura sintópica (comparando obras):** Envie 2 ou 3 artigos sobre o mesmo tema em `[TEXTO_OU_TRECHOS_BASE]` e peça: *"Construa uma tabela comparando onde os autores concordam, onde entram em conflito direto e qual síntese emerge do confronto entre eles."*
- **Pré-leitura inteligente:** Antes de investir 10 horas em um livro técnico, use o prompt apenas com o sumário/índice e o prefácio para identificar quais capítulos realmente importam para seu objetivo atual.
- **Debate com o autor:** Após a síntese, diga: *"Agora assuma a persona intelectual rigorosa do autor desta obra e defenda a tese contra 3 objeções práticas que vou apresentar."*

## 📚 Referências & Inspiração

- [Prompt Engineering Guide (DAIR.AI)](https://github.com/dair-ai/Prompt-Engineering-Guide)
- [Anthropic Prompt Engineering Interactive Tutorial](https://github.com/anthropics/prompt-eng-interactive-tutorial)
- [OpenAI Cookbook](https://github.com/openai/openai-cookbook)
