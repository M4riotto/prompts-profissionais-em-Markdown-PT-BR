# Auditoria Completa de Projeto (Somente Leitura)

> **Categoria:** Código & Engenharia de Software
> **Nível:** Intermediário
> **Indicado para:** Agentes de Código (Claude Code, Cursor, Antigravity, GitHub Copilot, Codex)
> **Tags:** `auditoria` `code-review` `seguranca` `arquitetura` `somente-leitura`

## 🎯 Objetivo

Fazer um diagnóstico técnico completo de qualquer repositório antes de alterar uma única linha de código. Ideal ao assumir um projeto legado, iniciar uma refatoração ou revisar a saúde geral de uma base de código com segurança total.

## 🔗 Skills Recomendadas (via link)

> Referência direta por link — não é necessário baixar arquivos neste repositório.

- **[obra/superpowers](https://github.com/obra/superpowers)** — Fluxo estruturado de planejamento, diagnóstico e revisão de engenharia para agentes. Comando opcional: `npx skills add obra/superpowers`.
- **[vercel-labs/agent-skills](https://github.com/vercel-labs/agent-skills)** — Boas práticas de arquitetura e performance para projetos React/Next.js/Web. Comando opcional: `npx skills add vercel-labs/agent-skills`.

## 📋 Variáveis para Personalizar

- Nenhuma variável obrigatória — pronto para copiar e executar na raiz de qualquer projeto.
- *(Opcional)* Adicione ao final um foco extra, como: `"Dê atenção especial à camada de autenticação e consultas ao banco de dados."`

## ✨ Prompt

```markdown
Faça uma varredura completa neste projeto antes de alterar qualquer arquivo.

Quero que você analise o repositório de ponta a ponta e me entregue um relatório objetivo, priorizado por impacto, dividido em:

1. Visão geral
   - Arquitetura adotada, fluxo principal de dados, tecnologias/frameworks utilizados e organização das pastas.
   - Pontos de entrada da aplicação e dependências centrais.

2. Problemas críticos (classifique como Crítico / Alto / Médio)
   - Bugs prováveis, condições de corrida, erros silenciosos ou tratamentos de exceção falhos.
   - Falhas de segurança (injeção, autorização quebrada, CORS aberto, dados sensíveis em logs, credenciais ou segredos expostos no código/histórico).
   - Gargalos claros de performance (queries N+1, vazamentos de memória, bloqueios de I/O, re-renderizações excessivas).

3. Qualidade de código e manutenibilidade
   - Trechos duplicados, acoplamento excessivo e arquivos/funções difíceis de manter.
   - Dependências desatualizadas, vulneráveis ou sem uso.
   - Lacunas de tipagem, validação de entrada e cobertura de testes.

4. Melhorias rápidas (quick wins)
   - Ações de baixo risco e alto retorno que podem ser aplicadas imediatamente, ordenadas por esforço vs. impacto.

Regras obrigatórias:
- Apenas leia e analise primeiro; NÃO modifique, crie ou apague nenhum arquivo ainda.
- Não execute comandos destrutivos nem instale pacotes durante a análise.
- Cite sempre o caminho exato dos arquivos e o intervalo de linhas relevantes para cada achado.
- Se não tiver certeza sobre um problema, marque como "hipótese a validar" em vez de afirmar sem evidência.
- Ao final, apresente um resumo executivo (top 5 prioridades) e pergunte quais itens eu quero que você corrija primeiro.
```

## 💡 Dicas de Uso & Variações

- **Projetos grandes (monorepos):** delimite o escopo na primeira frase (ex.: *"Faça uma varredura completa na pasta `apps/api` antes de alterar qualquer arquivo"*).
- **Continuidade:** após o relatório, responda com *"Corrija os itens 2.1 e 4.2 criando testes para validar cada ajuste"* para manter o agente disciplinado.
- **Segurança:** peça explicitamente para checar arquivos `.env*`, workflows de CI/CD e configurações de permissões se o repositório for público.

## 📚 Referências & Inspiração

- [OWASP Top 10](https://owasp.org/www-project-top-ten/)
- [dair-ai/Prompt-Engineering-Guide](https://github.com/dair-ai/Prompt-Engineering-Guide)
