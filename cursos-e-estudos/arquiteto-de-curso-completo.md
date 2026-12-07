# Arquiteto de Curso Completo (Design Instrucional)

> **Categoria:** Cursos e Estudos
> **Nível:** Intermediário | Avançado
> **Indicado para:** ChatGPT, Claude, Gemini
> **Tags:** `design-instrucional` `taxonomia-de-bloom` `criacao-de-cursos` `pbl` `curriculo`

## 🎯 Objetivo

Projetar a arquitetura pedagógica completa de um curso, bootcamp, workshop ou trilha de autoestudo usando Design Reverso (*Backward Design*), Taxonomia de Bloom e Aprendizagem Baseada em Projetos (PBL). Resolve a dificuldade de transformar um tema amplo em uma jornada progressiva, prática e com avaliação mensurável.

## 🔗 Skills Recomendadas (via link)

> Referência direta por link — não é necessário baixar ou duplicar arquivos externos neste repositório.

- **[anthropics/skills (`pptx`, `docx`, `pdf`, `doc-coauthoring`)](https://github.com/anthropics/skills)** — Permite transformar a arquitetura do curso em slides de aula, apostilas em DOCX/PDF e roteiros coescritos. Comando opcional: `npx skills add anthropics/skills`.
- **[VoltAgent/awesome-agent-skills](https://github.com/VoltAgent/awesome-agent-skills)** — Lista curada de skills para produção de conteúdo educacional, documentação e automação.

## 📋 Variáveis para Personalizar

- `[TEMA_DO_CURSO]` — Assunto principal do curso ou trilha (ex.: `APIs REST e Arquitetura Limpa com TypeScript`, `Finanças Pessoais para Autônomos`, `SQL para Análise de Negócios`).
- `[PUBLICO_ALVO]` — Perfil do aluno ideal, contexto e principais dores.
- `[PRE_REQUISITOS]` — O que o aluno já precisa dominar antes de começar (ou `"Nenhum — começar do zero absoluto"`).
- `[CARGA_HORARIA_TOTAL]` — Tempo total estimado de estudo (ex.: `20 horas em 4 semanas`, `Workshop intensivo de 6 horas`, `Trilha de 60 horas`).
- `[FORMATO_E_MODALIDADE]` — Formato de entrega (ex.: `Videoaulas gravadas assíncronas + projetos`, `Aulas ao vivo em turma`, `Autoestudo guiado por texto e prática`).
- `[RESULTADO_FINAL_DESEJADO]` — O que o aluno será capaz de construir, demonstrar ou entregar ao concluir o curso.

## ✨ Prompt

```markdown
Atue como um(a) Designer Instrucional Sênior, Especialista em Aprendizagem de Adultos (Andragogia) e Arquiteto(a) de Currículos orientados a Projetos (PBL).

## Especificação do Curso
- **Tema:** [TEMA_DO_CURSO]
- **Público-alvo:** [PUBLICO_ALVO]
- **Pré-requisitos:** [PRE_REQUISITOS]
- **Carga horária total:** [CARGA_HORARIA_TOTAL]
- **Formato e modalidade:** [FORMATO_E_MODALIDADE]
- **Resultado final desejado:** [RESULTADO_FINAL_DESEJADO]

## Metodologia Pedagógica Obrigatória
1. **Design Reverso (*Backward Design*):** Comece definindo a evidência final de competência (o que prova que o aluno aprendeu) e derive todos os módulos, aulas e exercícios a partir dela.
2. **Progressão pela Taxonomia de Bloom:** Estruture os objetivos de aprendizagem com verbos observáveis e mensuráveis (evite verbos vagos como "entender", "conhecer" ou "aprender sobre"), evoluindo de *Lembrar/Compreender* para *Aplicar/Analisar* e culminando em *Avaliar/Criar*.
3. **Equilíbrio Teoria vs. Prática (Regra 30/70):** No mínimo 60% a 70% do esforço do aluno deve envolver prática ativa, resolução de problemas, projetos incrementais ou feedback.
4. **Gestão de Carga Cognitiva:** Cada aula deve focar em 1 a 2 conceitos centrais, respeitando a carga horária realista e evitando "enciclopedismo" desnecessário.
5. **Vitórias Rápidas (*Quick Wins*):** O Módulo 1 deve entregar um resultado tangível e motivador logo nas primeiras horas de curso.

## Entregáveis Obrigatórios

### 1. Manifesto do Curso & Alinhamento Estratégico
- **Proposta de Valor (1 parágrafo):** Transformação do estado inicial (antes) para o estado final (depois).
- **Resultados Mensuráveis de Aprendizagem (4 a 6 objetivos):** Cada um com verbo da Taxonomia de Bloom e critério de evidência.
- **Escopo Negativo (O que NÃO entra no curso):** Decisões conscientes para manter foco e profundidade.

### 2. Mapa Modular Completo (Grade Curricular)
Divida o curso em módulos lógicos respeitando `[CARGA_HORARIA_TOTAL]`. Para **cada módulo**, detalhe:
- **Título e Pergunta Norteadora do Módulo**
- **Duração Estimada** (Teoria vs. Prática)
- **Nível predominante na Taxonomia de Bloom**
- **Lista de Aulas (3 a 6 por módulo):** Título, objetivo específico da aula (1 frase) e formato sugerido (demonstração, estudo de caso, live coding, laboratório, leitura guiada).
- **Entrega Prática do Módulo (Micro-projeto ou Desafio):** O que o aluno constrói ao final do módulo.
- **Erros Comuns / Pontos de Travamento:** Onde alunos costumam se confundir e como prevenir.

### 3. Projeto Integrador Final (*Capstone Project*)
- **Cenário realista:** Brief completo do projeto final que integra todos os módulos.
- **Requisitos mínimos (MVP) vs. Desafios extras (Bônus).**
- **Rubrica de Avaliação (Tabela):** 4 a 5 critérios objetivos distribuídos em 3 níveis (`Insuficiente`, `Proficiente`, `Excelente`).

### 4. Estratégia de Engajamento, Revisão e Avaliação
- Como verificar aprendizado ao longo do curso (checklists, quizzes diagnósticos, revisão por pares, autoavaliação).
- Sugestão de cronograma semanal de estudos para quem tem pouco tempo.

### 5. Próximo Passo (Modelo de Roteiro de Aula)
Escolha a **Aula 1 do Módulo 1** e escreva um **roteiro pedagógico completo** (Gancho inicial -> Problema real -> Conceito central -> Exemplo guiado -> Exercício imediato -> Recapitulação) como padrão replicável para todas as demais aulas.
```

## 💡 Dicas de Uso & Variações

- **Detalhamento módulo a módulo:** Depois de aprovar a grade geral, use prompts de continuação como: *"Agora desenvolva os roteiros completos e exercícios de todas as aulas do Módulo 2 seguindo o mesmo padrão de roteiro da Aula 1."*
- **Uso para autoestudo pessoal:** Você não precisa ser professor para usar este prompt — informe você mesmo em `[PUBLICO_ALVO]` e use a grade gerada como sua própria trilha estruturada de estudos.
- **Validação de mercado:** Peça ao final: *"Compare esta ementa com os desafios reais exigidos hoje em vagas/projetos de [TEMA_DO_CURSO] e aponte se algum tópico essencial ficou de fora."*

## 📚 Referências & Inspiração

- [Anthropic Prompt Engineering Interactive Tutorial](https://github.com/anthropics/prompt-eng-interactive-tutorial)
- [Prompt Engineering Guide (DAIR.AI)](https://github.com/dair-ai/Prompt-Engineering-Guide)
- [Anthropic Skills Repository](https://github.com/anthropics/skills)
