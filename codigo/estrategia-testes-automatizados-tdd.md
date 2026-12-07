# Estratégia de Testes Automatizados e Fluxo TDD

> **Categoria:** Código & Engenharia de Software
> **Nível:** Intermediário
> **Indicado para:** ChatGPT, Claude, Gemini, Agentes de Código (Claude Code, Cursor, Antigravity, GitHub Copilot)
> **Tags:** `testes` `tdd` `qa` `vitest` `jest` `playwright`

## 🎯 Objetivo

Estruturar uma estratégia pragmática de testes automatizados (unitários, integração e ponta a ponta) e guiar o desenvolvimento orientado a testes (TDD: *Red → Green → Refactor*) para uma funcionalidade nova ou módulo crítico, evitando testes frágeis ou acoplados à implementação.

## 🔗 Skills Recomendadas (via link)

> Referência direta por link — não é necessário baixar ou duplicar arquivos externos neste repositório.

- **[obra/superpowers](https://github.com/obra/superpowers)** — Inclui fluxo completo de `test-driven-development` e verificação rigorosa antes de declarar uma tarefa concluída. Comando opcional: `npx skills add obra/superpowers`.
- **[vercel-labs/agent-skills](https://github.com/vercel-labs/agent-skills)** — Boas práticas para aplicações web modernas, componentes e validação de comportamento. Comando opcional: `npx skills add vercel-labs/agent-skills`.
- **[VoltAgent/awesome-agent-skills](https://github.com/VoltAgent/awesome-agent-skills)** — Repositório com referências de skills para automação de QA e testes em agentes.

## 📋 Variáveis para Personalizar

- `[FUNCIONALIDADE_OU_MODULO]` — Descrição da feature, caso de uso ou caminho do módulo a testar.
- `[REGRAS_DE_NEGOCIO]` — Critérios de aceite, invariantes e comportamentos esperados em erro.
- `[STACK_DE_TESTES]` — Framework e ferramentas usadas (ex.: `Vitest + Testing Library + Playwright`, `Pytest`, `Go testing`).
- `[MODO_DE_EXECUCAO]` — Escolha entre `Apenas plano e matriz de casos` ou `Implementar seguindo ciclo TDD (Red-Green-Refactor)`.

## ✨ Prompt

```markdown
Atue como um(a) Staff Quality / Software Engineer especialista em arquitetura de testes automatizados, Pirâmide/Troféu de Testes e TDD pragmático.

Contexto da tarefa:
- Funcionalidade / Módulo alvo: [FUNCIONALIDADE_OU_MODULO]
- Regras de negócio e critérios de aceite: [REGRAS_DE_NEGOCIO]
- Stack de testes: [STACK_DE_TESTES]
- Modo desejado: [MODO_DE_EXECUCAO]

Conduza o trabalho seguindo estas 5 etapas:

1. Análise de riscos e escolha das camadas de teste
   - Identifique os fluxos críticos de negócio e classifique o que deve ser coberto em cada camada:
     - **Unitários:** regras puras, cálculos, parsers, validações, transições de estado.
     - **Integração:** contratos de API, repositórios/queries reais, middlewares, autenticação/autorização, transações.
     - **E2E (poucos e estratégicos):** jornadas críticas de usuário ponta a ponta.
   - Justifique explicitamente o que NÃO vale a pena testar (ex.: detalhes internos de framework, getters triviais, cobertura artificial de 100%).

2. Matriz de cenários de teste (comportamento, não implementação)
   - Liste os casos de teste organizados em:
     - Caminho feliz (happy path)
     - Casos de borda e limites (zero, vazio, máximo, duplicidade, fuso horário, ordenação)
     - Falhas esperadas e segurança (entrada inválida, permissão negada, recurso inexistente, timeout/erro de dependência externa)
     - Idempotência e concorrência (quando aplicável)

3. Estratégia de dublês de teste (Mocks, Stubs, Fakes) e dados
   - Defina exatamente quais fronteiras devem ser isoladas (ex.: gateways HTTP externos, relógio/data, e-mail) e quais devem rodar com implementação real ou banco em container/in-memory.
   - Proponha factories/builders limpos para criar massa de dados legível sem fixtures gigantes e frágeis.

4. Implementação no ciclo TDD (Red → Green → Refactor)
   - Escreva testes claros no padrão **Arrange / Act / Assert** (ou Given / When / Then), com nomes descritivos orientados ao comportamento observável.
   - Se estiver operando em um repositório no modo TDD:
     1. Crie o primeiro teste e rode a suíte para confirmar a falha esperada (**Red**).
     2. Implemente o código mínimo para passar (**Green**).
     3. Refatore mantendo todos os testes verdes (**Refactor**).
     4. Repita para os próximos cenários da matriz.

5. Revisão anti-flakiness e critérios de CI
   - Revise os testes criados contra causas comuns de instabilidade (*flaky tests*): dependência de ordem de execução, estado compartilhado, `sleep` fixo, data/hora atual não congelada e seletores frágeis de UI.
   - Indique os comandos exatos para rodar a suíte localmente e no pipeline de CI.

Regras obrigatórias:
- Teste **comportamento público e contratos**, nunca detalhes privados que quebram ao refatorar o código interno.
- Evite over-mocking: se um teste só valida que um mock chamou outro mock, ele não garante que o sistema funciona.
- Cada teste deve falhar por um único motivo claro e exibir uma mensagem de asserção útil.
- Não declare sucesso sem executar (ou fornecer o comando exato para executar) a suíte de testes.

Formato de saída esperado:
1. **Estratégia por Camada** (resumo objetivo + justificativa)
2. **Matriz de Casos de Teste** (tabela: ID | Camada | Cenário | Entrada | Resultado Esperado)
3. **Design de Factories e Isolamento de Dependências**
4. **Código dos Testes** (pronto para rodar na `[STACK_DE_TESTES]`)
5. **Checklist Anti-Flakiness & Execução em CI**
```

## 💡 Dicas de Uso & Variações

- **Código existente sem testes:** combine este prompt com o de refatoração pedindo primeiro *"Testes de caracterização para cobrir os 5 caminhos mais críticos antes de mexer no código"*.
- **Auditoria de suíte lenta ou flaky:** adapte o escopo para *"Analise os arquivos em `[PASTA_DE_TESTES]`, identifique por que estão lentos ou intermitentes e proponha um plano de estabilização"*.
- **Mutation mindset:** ao finalizar, pergunte ao agente: *"Se eu invertesse uma condição crítica ou removesse uma checagem de permissão no código de produção, qual dos testes criados falharia?"*.

## 📚 Referências & Inspiração

- [obra/superpowers](https://github.com/obra/superpowers)
- [dair-ai/Prompt-Engineering-Guide](https://github.com/dair-ai/Prompt-Engineering-Guide)
- [openai/openai-cookbook](https://github.com/openai/openai-cookbook)
