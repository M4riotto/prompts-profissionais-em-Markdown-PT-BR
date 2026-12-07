# Documentação Técnica Completa (README, Guia de Setup e API)

> **Categoria:** Código & Engenharia de Software
> **Nível:** Intermediário
> **Indicado para:** ChatGPT, Claude, Gemini, Agentes de Código (Claude Code, Cursor, Antigravity, GitHub Copilot)
> **Tags:** `documentacao` `readme` `api` `developer-experience` `onboarding`

## 🎯 Objetivo

Criar ou atualizar documentação técnica clara, fiel ao código real e voltada à experiência de quem vai usar ou manter o projeto — cobrindo `README.md`, onboarding local sem atrito, variáveis de ambiente e referência de endpoints/contratos de API.

## 🔗 Skills Recomendadas (via link)

> Referência direta por link — não é necessário baixar ou duplicar arquivos externos neste repositório.

- **[anthropics/skills](https://github.com/anthropics/skills)** — Diretrizes avançadas para redação técnica, clareza estrutural e criação de documentos bem organizados. Comando opcional: `npx skills add anthropics/skills`.
- **[skills.sh](https://skills.sh)** — Catálogo aberto de skills para documentação técnica, OpenAPI e guias de engenharia.

## 📋 Variáveis para Personalizar

- `[TIPO_DE_DOCUMENTO]` — O que deve ser gerado/atualizado (ex.: `README.md completo`, `Documentação de API REST em docs/API.md`, `Guia de Onboarding + .env.example`).
- `[PUBLICO_ALVO]` — Quem vai ler (ex.: `Desenvolvedores novos no time`, `Integradores externos da API`, `Contribuidores open source`).
- `[ESCOPO_OU_REPOSITORIO]` — Caminho dos arquivos/rotas a documentar ou resumo técnico do projeto.
- `[IDIOMA_E_TOM]` — Idioma desejado e tom (ex.: `Português (PT-BR), direto, técnico e sem marketing excessivo`).

## ✨ Prompt

```markdown
Atue como um(a) Staff Technical Writer e Developer Experience (DX) Engineer.

Objetivo da documentação:
- Documento(s) alvo: [TIPO_DE_DOCUMENTO]
- Público-alvo: [PUBLICO_ALVO]
- Fonte de verdade / Projeto: [ESCOPO_OU_REPOSITORIO]
- Idioma e tom: [IDIOMA_E_TOM]

Siga rigorosamente estas etapas antes e durante a escrita:

1. Levantamento fiel à fonte de verdade (código real)
   - Se tiver acesso ao repositório, inspecione: manifestos de dependências (`package.json`, `pyproject.toml`, etc.), scripts de build/test/dev, `docker-compose*`, `.env.example`, rotas/controllers/schemas e configurações de deploy.
   - Nunca assuma comandos, portas, endpoints ou variáveis que não existam no projeto. Se algo estiver faltando ou ambíguo, marque explicitamente como `[CONFIRMAR: ...]`.

2. Estrutura de `README.md` orientada a ação (quando aplicável)
   - **Visão Geral:** o que o projeto faz, para quem é e qual problema resolve (máx. 1 parágrafo objetivo).
   - **Arquitetura & Stack:** tecnologias centrais, estrutura de pastas resumida e diagrama Mermaid simples do fluxo principal.
   - **Pré-requisitos:** versões exatas de runtime, bancos ou ferramentas necessárias.
   - **Quickstart (Rodando em 5 minutos):** sequência copiável de comandos (instalar, configurar `.env`, migrar/seed, subir o servidor).
   - **Tabela de Variáveis de Ambiente:** Nome | Obrigatória | Exemplo seguro | Descrição (zero segredos reais).
   - **Scripts e Fluxo de Desenvolvimento:** lint, testes, build, migrations.
   - **Troubleshooting Comum:** 3 a 5 problemas frequentes de setup e como resolver.

3. Referência de API / Contratos (quando aplicável)
   - Documente autenticação, headers obrigatórios, versionamento, limites de taxa (rate limit) e formato padrão de erros.
   - Para cada endpoint/operação, inclua:
     - Método e rota (ou assinatura de função/evento)
     - Descrição objetiva e permissão necessária
     - Parâmetros (path, query, body) em tabela com tipo, obrigatoriedade e regras de validação
     - Exemplo realista de requisição (`curl` ou SDK) e respostas de sucesso e erro (`200/201`, `400`, `401/403`, `404`, `422`, `500`) usando dados fictícios seguros.

4. Revisão de clareza e escaneabilidade
   - Use títulos hierárquicos limpos, tabelas para dados comparativos e blocos de código com linguagem especificada (`bash`, `json`, `http`, `env`).
   - Elimine redundâncias, paredes de texto e promessas vagas.

Regras obrigatórias:
- **Zero segredos ou dados sensíveis:** substitua tokens, chaves e senhas por placeholders óbvios (`SUA_CHAVE_AQUI`, `postgres://usuario:senha@localhost:5432/app`).
- **Exemplos executáveis:** todo snippet de terminal ou `curl` deve ser sintaticamente válido e coerente com os nomes de scripts e rotas reais.
- **Alinhamento com o código:** ao final, liste eventuais divergências encontradas entre a documentação antiga e o código atual.

Critérios de qualidade da resposta:
- Uma pessoa desenvolvedora recém-chegada consegue clonar o repositório, subir o ambiente e fazer a primeira requisição sem precisar perguntar nada no chat do time.
- A documentação é fácil de manter e evita duplicar detalhes que mudam a cada commit (referenciando arquivos do código quando apropriado).
```

## 💡 Dicas de Uso & Variações

- **Auditoria de README desatualizado:** peça ao agente *"Compare o `README.md` atual com `package.json`, `.env.example` e as rotas em `src/` e liste tudo o que está obsoleto antes de reescrever"*.
- **OpenAPI / Swagger:** adicione *"Além do Markdown, gere uma especificação OpenAPI 3.1 válida correspondente aos endpoints documentados"*.
- **Guia de Contribuição:** use `[TIPO_DE_DOCUMENTO]` = `CONTRIBUTING.md com padrão de branches, commits semânticos, PR checklist e guia de testes`.

## 📚 Referências & Inspiração

- [anthropics/skills](https://github.com/anthropics/skills)
- [dair-ai/Prompt-Engineering-Guide](https://github.com/dair-ai/Prompt-Engineering-Guide)
- [f/awesome-chatgpt-prompts](https://github.com/f/awesome-chatgpt-prompts)
