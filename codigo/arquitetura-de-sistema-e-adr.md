# Arquitetura de Sistema e Documento de Decisão (ADR)

> **Categoria:** Código & Engenharia de Software
> **Nível:** Avançado
> **Indicado para:** ChatGPT, Claude, Gemini, Agentes de Código (Claude Code, Cursor, Antigravity)
> **Tags:** `arquitetura` `adr` `system-design` `trade-offs` `documentacao`

## 🎯 Objetivo

Projetar ou evoluir a arquitetura de um sistema com clareza de requisitos, comparação explícita de alternativas e geração de um *Architecture Decision Record (ADR)* pronto para versionar no repositório. Ideal antes de escolher bancos, filas, provedores, padrões de comunicação ou dividir módulos/serviços.

## 🔗 Skills Recomendadas (via link)

> Referência direta por link — não é necessário baixar ou duplicar arquivos externos neste repositório.

- **[obra/superpowers](https://github.com/obra/superpowers)** — Metodologia estruturada de brainstorming técnico, design de arquitetura e planejamento antes da implementação. Comando opcional: `npx skills add obra/superpowers`.
- **[anthropics/skills](https://github.com/anthropics/skills)** — Boas práticas de documentação estruturada e especificação técnica de alta clareza. Comando opcional: `npx skills add anthropics/skills`.
- **[skills.sh](https://skills.sh)** — Catálogo aberto para descobrir skills especializadas em arquitetura, cloud e bancos de dados.

## 📋 Variáveis para Personalizar

- `[PROBLEMA_OU_DECISAO]` — Qual decisão arquitetural ou sistema precisa ser projetado (ex.: `Escolher estratégia de processamento assíncrono de webhooks`).
- `[REQUISITOS_FUNCIONAIS]` — Principais casos de uso que a solução precisa atender.
- `[REQUISITOS_NAO_FUNCIONAIS]` — Volume estimado, latência, disponibilidade, orçamento, compliance ou tamanho da equipe.
- `[STACK_E_RESTRICOES]` — Tecnologias já adotadas, limitações de infraestrutura ou prazos.
- `[NUMERO_ADR]` — Identificador sequencial do documento (ex.: `ADR-001`).

## ✨ Prompt

```markdown
Atue como um(a) Principal Software Architect especialista em design de sistemas distribuídos, modelagem de domínio e governança técnica.

Preciso tomar e documentar uma decisão arquitetural sólida com base no seguinte cenário:
- Decisão / Problema: [PROBLEMA_OU_DECISAO]
- Requisitos funcionais: [REQUISITOS_FUNCIONAIS]
- Requisitos não funcionais (escala, SLA, custo, equipe): [REQUISITOS_NAO_FUNCIONAIS]
- Stack atual e restrições: [STACK_E_RESTRICOES]
- Código do ADR: [NUMERO_ADR]

Execute a análise em 5 etapas sequenciais:

1. Clarificação de premissas e drivers arquiteturais
   - Liste os 3 a 5 atributos de qualidade mais críticos para este cenário (ex.: consistência, simplicidade operacional, latência, custo, observabilidade).
   - Explicite qualquer premissa assumida caso algum dado não tenha sido informado e indique quais perguntas poderiam mudar a decisão.

2. Proposta de alternativas reais (mínimo 3 opções)
   - Apresente pelo menos 3 abordagens viáveis, incluindo sempre uma opção mais simples/pragmática ("boring technology") e opções mais escaláveis quando fizer sentido.
   - Compare as opções em uma tabela objetiva considerando: Complexidade Operacional, Custo Estimado, Escalabilidade, Risco de Lock-in, Curva de Aprendizado e Tempo de Entrega.

3. Desenho da arquitetura recomendada
   - Descreva os componentes, responsabilidades, fluxo principal de dados e fronteiras de falha.
   - Inclua um diagrama em Mermaid (`flowchart TD` ou `sequenceDiagram`) claro e válido representando o fluxo principal e o tratamento de erro/retry.
   - Detalhe estratégia de observabilidade (logs estruturados, métricas-chave, alertas) e plano de contingência/rollback.

4. Análise de riscos e mitigação
   - Liste os principais modos de falha, gargalos futuros e o "gatilho de reavaliação" (qual métrica ou mudança de negócio justificaria revisitar esta decisão no futuro).

5. Documento ADR pronto para commit
   - Redija o documento completo no formato padrão de ADR (`[NUMERO_ADR]`), contendo: Título, Status (`Proposto`), Data (`[DATA]`), Contexto, Drivers de Decisão, Opções Consideradas, Decisão, Consequências Positivas, Consequências Negativas/Trade-offs e Plano de Migração/Implementação.

Regras obrigatórias:
- Evite over-engineering: justifique cada peça de infraestrutura adicional pelo problema real que ela resolve.
- Não trate trade-offs como defeitos escondidos — toda decisão tem custos, deixe-os transparentes.
- Use nomenclatura clara e padronizada, sem jargões vazios.
- Não invente benchmarks ou números exatos de performance sem marcá-los como "ordem de grandeza estimada".

Critérios de qualidade da resposta:
- Um engenheiro que entrar no projeto daqui a 12 meses deve entender perfeitamente *por que* essa decisão foi tomada e *o que* foi descartado.
- O bloco do ADR deve estar pronto para ser salvo diretamente em `docs/adr/[NUMERO_ADR]-titulo.md`.
```

## 💡 Dicas de Uso & Variações

- **Validação em repositório existente:** peça ao agente para ler primeiro a estrutura de pastas, `package.json`/manifestos e ADRs anteriores em `docs/adr/` antes de propor alternativas.
- **Revisão adversarial (Red Team):** em um segundo turno, peça: *"Agora atue como um arquiteto cético e critique a opção recomendada apontando os 5 cenários onde ela falharia em produção"*.
- **Desdobramento em tarefas:** após aprovar o ADR, peça para quebrar o "Plano de Implementação" em épicos e entregas incrementais com critérios de aceite.

## 📚 Referências & Inspiração

- [Architecture Decision Records (adr.github.io)](https://adr.github.io/)
- [dair-ai/Prompt-Engineering-Guide](https://github.com/dair-ai/Prompt-Engineering-Guide)
- [anthropics/prompt-eng-interactive-tutorial](https://github.com/anthropics/prompt-eng-interactive-tutorial)
