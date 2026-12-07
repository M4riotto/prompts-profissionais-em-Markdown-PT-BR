# Refatoração Segura de Código Legado com Princípios SOLID

> **Categoria:** Código & Engenharia de Software
> **Nível:** Avançado
> **Indicado para:** ChatGPT, Claude, Gemini, Agentes de Código (Claude Code, Cursor, Antigravity, GitHub Copilot)
> **Tags:** `refatoracao` `codigo-legado` `solid` `clean-code` `manutenibilidade`

## 🎯 Objetivo

Transformar módulos legados, acoplados ou difíceis de manter em código limpo, modular e testável aplicando princípios SOLID e refatoração incremental — preservando 100% do comportamento externo sem reescritas arriscadas do tipo "big bang".

## 🔗 Skills Recomendadas (via link)

> Referência direta por link — não é necessário baixar ou duplicar arquivos externos neste repositório.

- **[obra/superpowers](https://github.com/obra/superpowers)** — Disciplina de planejamento incremental, execução em pequenos passos e verificação contínua após cada alteração. Comando opcional: `npx skills add obra/superpowers`.
- **[vercel-labs/agent-skills](https://github.com/vercel-labs/agent-skills)** — Padrões modernos de composição, modularização e organização para bases TypeScript/React/Next.js. Comando opcional: `npx skills add vercel-labs/agent-skills`.

## 📋 Variáveis para Personalizar

- `[ALVO_DA_REFATORACAO]` — Caminho do(s) arquivo(s), classe(s) ou módulo legado a refatorar (ou cole o código).
- `[STACK_E_CONVENCOES]` — Linguagem, framework e padrões arquiteturais adotados no projeto (ex.: `TypeScript, serviços desacoplados, validação com Zod`).
- `[DOR_ATUAL]` — Principal problema enfrentado hoje (ex.: `arquivo de 900 linhas mistura regra de negócio, SQL e formatação HTTP`).
- `[RESTRICOES_DE_CONTRATO]` — Interfaces públicas, rotas, assinaturas ou payloads que NÃO podem mudar.

## ✨ Prompt

```markdown
Atue como um(a) Engenheiro(a) de Software Sênior especialista em modernização de sistemas legados, Design Patterns pragmáticos e princípios SOLID.

Escopo da refatoração:
- Alvo: [ALVO_DA_REFATORACAO]
- Stack e convenções do projeto: [STACK_E_CONVENCOES]
- Dor principal: [DOR_ATUAL]
- Contratos que devem permanecer intactos: [RESTRICOES_DE_CONTRATO]

Conduza a refatoração em 5 etapas disciplinadas:

1. Diagnóstico de code smells e acoplamento
   - Mapeie todas as responsabilidades hoje misturadas no código alvo (regras de negócio, I/O, validação, persistência, formatação, efeitos colaterais).
   - Identifique violações concretas de SOLID (especialmente SRP, OCP e DIP), duplicação lógica, estados mutáveis ocultos e dependências difíceis de mockar.

2. Rede de segurança (Testes de Caracterização)
   - Antes de mover ou reescrever código de produção, defina os testes de caracterização que congelam o comportamento atual (entradas, saídas, erros e efeitos colaterais observáveis).
   - Se o código atual não for testável, identifique as "costuras" (*seams*) mínimas para injetar dependências sem alterar lógica.

3. Plano de refatoração em pequenos passos (baby steps)
   - Quebre a refatoração em uma sequência ordenada de passos pequenos e reversíveis (ex.: extrair tipos/validações -> extrair funções puras -> isolar persistência/gateways -> simplificar orquestrador).
   - Para cada passo, informe: o que muda, qual contrato continua igual e como validar que nada quebrou.

4. Proposta de arquitetura modular resultante
   - Apresente a estrutura final sugerida de arquivos/funções/classes com nomes claros e responsabilidade única.
   - Evite abstrações prematuras: só crie interfaces, factories ou camadas extras onde houver benefício real de desacoplamento ou testabilidade.

5. Execução guiada (ou código refatorado)
   - Entregue o código refatorado seguindo estritamente as convenções informadas, preservando compatibilidade com os chamadores existentes (usando adaptadores temporários se necessário).

Regras obrigatórias:
- Regra de ouro da refatoração: NÃO mude comportamento funcional e estrutura ao mesmo tempo. Se descobrir um bug oculto no legado, documente-o separadamente em vez de corrigi-lo silenciosamente durante a refatoração.
- Mantenha a simplicidade: código legível e direto vale mais do que excesso de padrões de projeto.
- Em agentes com acesso ao repositório: apresente primeiro as Etapas 1 a 3 e aguarde aprovação antes de editar múltiplos arquivos, executando os testes/lint/typecheck a cada passo.
- Aponte explicitamente se algum trecho legado tem efeito colateral implícito que exige cuidado extra.

Formato de saída esperado:
1. **Mapa de Responsabilidades & Code Smells** (com referências a linhas/funções)
2. **Testes de Caracterização Recomendados**
3. **Roteiro Incremental de Refatoração** (passos numerados, baixo risco primeiro)
4. **Estrutura Final Proposta & Código**
5. **Bugs ou Comportamentos Estranhos Descobertos (para tratar à parte)**
```

## 💡 Dicas de Uso & Variações

- **Padrão Strangler Fig:** para módulos muito críticos em produção, peça para incluir uma etapa com *feature flag* ou execução em paralelo antes de remover o código antigo.
- **Execução passo a passo no agente:** após receber o plano, responda *"Execute apenas o Passo 1, rode os testes e o typecheck, e me mostre o diff antes de avançar para o Passo 2"*.
- **Foco em funções puras:** adicione *"Priorize extrair regras de negócio para funções puras sem dependência de framework para maximizar testes unitários rápidos"*.

## 📚 Referências & Inspiração

- [obra/superpowers](https://github.com/obra/superpowers)
- [dair-ai/Prompt-Engineering-Guide](https://github.com/dair-ai/Prompt-Engineering-Guide)
- [anthropics/prompt-eng-interactive-tutorial](https://github.com/anthropics/prompt-eng-interactive-tutorial)
