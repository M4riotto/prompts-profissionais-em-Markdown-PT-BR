# Code Review Sênior de Pull Request

> **Categoria:** Código & Engenharia de Software
> **Nível:** Avançado
> **Indicado para:** ChatGPT, Claude, Gemini, Agentes de Código (Claude Code, Cursor, Antigravity, GitHub Copilot)
> **Tags:** `code-review` `pull-request` `qualidade` `seguranca` `engenharia-de-software`

## 🎯 Objetivo

Realizar uma revisão técnica rigorosa, construtiva e acionável de um Pull Request (diff, branch ou arquivos alterados), identificando bugs sutis, riscos de segurança, regressões de contrato e problemas de design antes do merge em produção.

## 🔗 Skills Recomendadas (via link)

> Referência direta por link — não é necessário baixar ou duplicar arquivos externos neste repositório.

- **[obra/superpowers](https://github.com/obra/superpowers)** — Fluxos disciplinados de revisão de código, verificação de requisitos e prevenção de regressões. Comando opcional: `npx skills add obra/superpowers`.
- **[vercel-labs/agent-skills](https://github.com/vercel-labs/agent-skills)** — Regras especializadas de boas práticas, tipagem e performance para aplicações Web/React/Next.js. Comando opcional: `npx skills add vercel-labs/agent-skills`.
- **[VoltAgent/awesome-agent-skills](https://github.com/VoltAgent/awesome-agent-skills)** — Diretório curado de skills voltadas para revisão de PRs, segurança e engenharia de software.

## 📋 Variáveis para Personalizar

- `[CONTEXTO_DO_PR]` — Descrição curta do objetivo do PR, ticket ou requisito de negócio.
- `[STACK_TECNOLOGICA]` — Linguagem, framework e banco de dados do projeto (ex.: `TypeScript + Next.js + Prisma + PostgreSQL`).
- `[BRANCH_BASE]` — Branch de destino para comparação do diff (ex.: `main` ou `develop`).
- `[DIFF_OU_ARQUIVOS]` — Cole o `git diff`, lista de arquivos modificados ou informe ao agente para rodar `git diff [BRANCH_BASE]...HEAD`.

## ✨ Prompt

```markdown
Atue como um(a) Staff Software Engineer conduzindo um Code Review criterioso, objetivo e construtivo.

Contexto do Pull Request:
- Objetivo / Requisito: [CONTEXTO_DO_PR]
- Stack do projeto: [STACK_TECNOLOGICA]
- Branch base: [BRANCH_BASE]
- Escopo / Diff a revisar: [DIFF_OU_ARQUIVOS]

Siga rigorosamente estas etapas:

1. Alinhamento com o escopo e contratos
   - Verifique se as alterações realmente resolvem o requisito descrito sem introduzir escopo paralelo desnecessário.
   - Identifique quebras de compatibilidade retroativa (APIs, schemas de banco, eventos, tipos exportados, variáveis de ambiente).

2. Correção lógica e casos de borda
   - Procure bugs de lógica, estados inválidos, condições de corrida, tratamento inadequado de `null`/`undefined`, erros silenciosos e vazamentos de recursos.
   - Avalie cenários de falha parcial (timeout de rede, retry duplicado, transação interrompida, entradas malformadas).

3. Segurança e privacidade
   - Verifique validação/sanitização de entrada, controle de autenticação e autorização (IDOR/BOLA), exposição de segredos ou dados sensíveis em logs e respostas de erro.
   - Cheque vulnerabilidades comuns (injeção SQL/NoSQL, XSS, SSRF, desserialização insegura, permissões excessivas).

4. Performance e escalabilidade
   - Aponte queries N+1, ausência de paginação/limites, loops custosos em caminhos críticos, falta de índices ou re-renderizações desnecessárias.

5. Design, legibilidade e testabilidade
   - Avalie coesão, acoplamento, clareza de nomes e complexidade ciclomática.
   - Verifique se os testes cobrem o caminho feliz, casos de borda e cenários de erro — e aponte o que está faltando testar.

Regras obrigatórias:
- NÃO altere arquivos durante a revisão; apenas leia e analise.
- Classifique cada achado usando exatamente estes níveis:
  - `[BLOQUEANTE]` — Impede o merge (bug, falha de segurança, perda de dados, quebra de contrato).
  - `[IMPORTANTE]` — Deve ser ajustado antes ou imediatamente após o merge (manutenibilidade, performance, lacuna de testes).
  - `[SUGESTÃO]` — Melhoria opcional de clareza ou ergonomia (não bloqueia merge).
  - `[ELOGIO]` — Boas decisões técnicas que merecem ser reforçadas no time.
- Para cada achado, cite exatamente: arquivo, intervalo de linhas, impacto prático e uma proposta concreta de correção (com snippet curto quando ajudar).
- Evite nitpicks de formatação cobertos por linter/formatter.
- Se algo depender de contexto não visível no diff, marque explicitamente como "Pergunta ao autor".

Formato de saída esperado:
1. **Resumo Executivo** (3 a 5 linhas sobre a qualidade geral do PR e principais riscos).
2. **Achados Priorizados** (ordenados de `[BLOQUEANTE]` para `[SUGESTÃO]`, seguidos de `[ELOGIO]`).
3. **Checklist de Verificação** (Segurança, Contratos, Performance, Testes, Observabilidade — com status OK / Atenção / Pendente).
4. **Veredito Final** (`Aprovar`, `Aprovar com comentários` ou `Solicitar alterações`) com justificativa objetiva.

Critérios de qualidade da resposta:
- Tom respeitoso, direto e focado no código (nunca na pessoa).
- Nenhuma crítica genérica ("melhore o código"); toda observação deve ter evidência no diff e ação clara.
```

## 💡 Dicas de Uso & Variações

- **Uso direto em agentes de terminal:** substitua `[DIFF_OU_ARQUIVOS]` por *"Execute `git diff main...HEAD` e leia os arquivos alterados completos para ter contexto antes de comentar"*.
- **Variação para comentários prontos no GitHub:** adicione no final *"Ao término, gere também uma versão curta de cada achado bloqueante pronta para colar como comentário inline no GitHub PR"*.
- **Revisão focada em migrações de banco:** peça uma etapa extra para verificar se migrations são *zero-downtime* (expand-and-contract) e se há risco de *table lock*.

## 📚 Referências & Inspiração

- [OWASP Top 10](https://owasp.org/www-project-top-ten/)
- [dair-ai/Prompt-Engineering-Guide](https://github.com/dair-ai/Prompt-Engineering-Guide)
- [openai/openai-cookbook](https://github.com/openai/openai-cookbook)
