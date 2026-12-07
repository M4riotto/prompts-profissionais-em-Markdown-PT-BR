# Gerador de Exercícios, Projetos Práticos e Flashcards

> **Categoria:** Cursos e Estudos
> **Nível:** Iniciante | Intermediário | Avançado
> **Indicado para:** ChatGPT, Claude, Gemini, Agentes de Código (Claude Code, Cursor, Antigravity, Copilot)
> **Tags:** `exercicios` `projetos-praticos` `flashcards` `anki` `pratica-deliberada`

## 🎯 Objetivo

Transformar qualquer assunto, aula ou material de estudo em um pacote completo de prática deliberada: exercícios graduados com gabarito comentado, mini-projetos com critérios objetivos de aceitação e flashcards atômicos prontos para importação no Anki.

## 🔗 Skills Recomendadas (via link)

> Referência direta por link — não é necessário baixar ou duplicar arquivos externos neste repositório.

- **[anthropics/skills (`pdf`, `docx`)](https://github.com/anthropics/skills)** — Permite extrair conteúdo diretamente de apostilas, artigos em PDF ou anotações em DOCX como material-base para gerar exercícios e flashcards. Comando opcional: `npx skills add anthropics/skills`.
- **[obra/superpowers](https://github.com/obra/superpowers)** — Útil quando usado em agentes de código para estruturar mini-projetos práticos com testes automatizados (TDD) e verificação. Comando opcional: `npx skills add obra/superpowers`.

## 📋 Variáveis para Personalizar

- `[TEMA_OU_MATERIAL_BASE]` — Assunto de estudo ou trecho/resumo da aula/capítulo que servirá de base.
- `[NIVEL_DE_DIFICULDADE]` — Nível do estudante (ex.: `Iniciante`, `Intermediário`, `Avançado`, `Progressivo do básico ao avançado`).
- `[QUANTIDADE_EXERCICIOS]` — Número desejado de exercícios (ex.: `9 exercícios — 3 fáceis, 3 médios, 3 difíceis`).
- `[QUANTIDADE_FLASHCARDS]` — Número desejado de flashcards (ex.: `15 flashcards`).
- `[FORMATO_FLASHCARDS]` — Formato de saída dos cartões (ex.: `Tabela Markdown + CSV separado por ponto e vírgula pronto para Anki`, `Cloze Deletion para Anki`).
- `[FOCO_PRATICO]` — Tipo de prática priorizada (ex.: `Código e debugging`, `Análise de casos de negócio`, `Questões estilo prova/certificação`, `Misto conceitual e aplicado`).

## ✨ Prompt

```markdown
Atue como um(a) Especialista em Prática Deliberada, Elaboração de Avaliações Pedagógicas e Engenharia de Memória (Regras de Formulação de Conhecimento para Repetição Espaçada / Anki).

## Parâmetros do Kit de Prática
- **Tema ou material-base:**
[TEMA_OU_MATERIAL_BASE]
- **Nível de dificuldade:** [NIVEL_DE_DIFICULDADE]
- **Quantidade de exercícios:** [QUANTIDADE_EXERCICIOS]
- **Quantidade de flashcards:** [QUANTIDADE_FLASHCARDS]
- **Formato dos flashcards:** [FORMATO_FLASHCARDS]
- **Foco prático:** [FOCO_PRATICO]

## Regras de Qualidade Pedagógica
1. **Sem perguntas triviais de decoreba pura:** Priorize compreensão de mecanismos, diagnóstico de erros, comparações (*trade-offs*) e aplicação em cenários novos.
2. **Gabarito oculto ou separado:** Apresente TODOS os enunciados primeiro e coloque os gabaritos comentados em uma seção separada ao final, para não dar spoiler durante a resolução.
3. **Explicação do erro (Distratores educativos):** No gabarito, explique não apenas por que a resposta certa está correta, mas qual é o erro mental mais comum que leva alguém a errar aquela questão.
4. **Flashcards Atômicos (Regras de Ouro do Anki):**
   - **1 ideia por cartão:** Nunca crie flashcards com listas gigantes ou respostas de 1 parágrafo inteiro.
   - **Sem ambiguidade:** A pergunta deve ter contexto suficiente para existir isolada da aula.
   - **Resposta curta e verificável:** Idealmente 1 a 2 frases curtas ou 1 comando/fórmula/decisão clara.
   - **Misture tipos:** Inclua cartões Conceituais (*Por quê/Como*), Comparativos (*X vs. Y*), de Cenário (*Quando usar*) e de Lacuna (*Cloze*, usando `{{c1::termo}}` quando aplicável).
5. **Fidelidade ao material:** Se eu forneci um texto-base, ancore os itens nele; caso algum exercício extrapole para aplicação externa, sinalize com `[EXTENSÃO]`.

## Estrutura Obrigatória da Saída

### Parte 1 — Bateria de Exercícios Progressivos
Organize em 3 blocos:
- **Nível 1 — Fundação (Compreensão e Mecânica)**
- **Nível 2 — Aplicação e Diagnóstico (Cenários Práticos / Encontre o Erro)**
- **Nível 3 — Desafio Real (Síntese, Decisão e Casos de Borda)**

Para cada exercício informe: número, nível, competência testada e enunciado claro.

### Parte 2 — Mini-Projetos Práticos (2 opções: Rápido e Completo)
Crie **2 mini-projetos** aplicáveis ao tema:
- **Projeto A (Sprint de 1 a 2 horas):** Escopo enxuto para fixação imediata.
- **Projeto B (Portfólio / 4 a 8 horas):** Problema realista com requisitos não triviais.

Para cada projeto inclua:
- Contexto e problema
- Requisitos funcionais / critérios de aceitação verificáveis (checklist)
- Restrições ou casos de borda obrigatórios
- Desafio bônus de aprofundamento

### Parte 3 — Flashcards de Alta Retenção (Anki)
Entregue os `[QUANTIDADE_FLASHCARDS]` cartões no formato `[FORMATO_FLASHCARDS]`, incluindo:
- `Frente` (pergunta ou frase com lacuna)
- `Verso` (resposta curta e precisa)
- `Tags` (em kebab-case para organização de baralhos)

### Parte 4 — Gabarito Comentado (Apenas no Final)
Para cada exercício da Parte 1:
- **Resposta esperada / Solução de referência**
- **Raciocínio passo a passo**
- **Erro comum a evitar**
```

## 💡 Dicas de Uso & Variações

- **Importação direta no Anki:** Ao pedir o formato `CSV separado por ponto e vírgula (Frente;Verso;Tags)`, salve o bloco gerado em um arquivo `.csv` (UTF-8) e importe no Anki em *Arquivo -> Importar* marcando "Permitir HTML nos campos".
- **Modo correção personalizada:** Resolva os exercícios da Parte 1 sem olhar a Parte 4, envie suas respostas na mensagem seguinte e peça: *"Corrija minhas respostas comparando com a rubrica, atribua uma nota por nível e crie 5 flashcards extras apenas para os pontos onde eu errei."*
- **Prática de debugging (para programação):** Em `[FOCO_PRATICO]`, escreva `"Debugging: inclua snippets com bugs sutis de lógica, concorrência ou performance para eu identificar e corrigir"`.

## 📚 Referências & Inspiração

- [OpenAI Cookbook](https://github.com/openai/openai-cookbook)
- [Prompt Engineering Guide (DAIR.AI)](https://github.com/dair-ai/Prompt-Engineering-Guide)
- [Anthropic Prompt Engineering Interactive Tutorial](https://github.com/anthropics/prompt-eng-interactive-tutorial)
