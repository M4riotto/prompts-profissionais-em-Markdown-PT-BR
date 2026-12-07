# Auditoria de Segurança de Ambiente de Desenvolvimento e Repositórios

> **Categoria:** Sistemas, Infraestrutura & Suporte
> **Nível:** Intermediário
> **Indicado para:** ChatGPT, Claude, Gemini, Agentes de Código e Terminal (Claude Code, Cursor, Antigravity)
> **Tags:** `seguranca` `appsec` `devsecops` `ambiente-dev` `secrets` `hardening`

## 🎯 Objetivo

Realizar uma revisão preventiva de segurança na estação de trabalho de desenvolvimento, nos repositórios Git e no fluxo de dependências/CI — detectando vazamento de segredos, permissões excessivas, pacotes suspeitos, exposição indevida em rede local e lacunas de proteção antes que virem incidente real.

## 🔗 Skills Recomendadas (via link)

> Referência direta por link — não é necessário baixar ou duplicar arquivos externos neste repositório.

- **[obra/superpowers](https://github.com/obra/superpowers)** — Fluxo estruturado de verificação e revisão rigorosa sem pular etapas de segurança. Comando opcional: `npx skills add obra/superpowers`.
- **[VoltAgent/awesome-agent-skills](https://github.com/VoltAgent/awesome-agent-skills)** — Diretório curado com referências de skills para AppSec, revisão de dependências e automação segura.
- **[skills.sh](https://skills.sh)** — Catálogo aberto para descobrir skills especializadas em segurança e DevSecOps.

## 📋 Variáveis para Personalizar

- `[SISTEMA_OPERACIONAL]` — SO da máquina de desenvolvimento (ex.: `Windows 11 + WSL2`, `macOS`, `Linux Ubuntu`).
- `[ECOSISTEMA_E_FERRAMENTAS]` — Linguagens, gerenciadores de pacotes e ferramentas locais (ex.: `Node.js/npm, Docker Desktop, Git, SSH, extensões de IDE, MCP servers`).
- `[ESCOPO_DA_AUDITORIA]` — Escolha entre `Repositório específico`, `Estação de desenvolvimento completa` ou `Ambos`.
- `[NIVEL_DE_EXPOSICAO]` — Contexto do trabalho (ex.: `Projetos open source públicos`, `Repositórios privados de clientes com acesso a nuvem`).

## ✨ Prompt

```markdown
Atue como um(a) Engenheiro(a) de Segurança de Aplicações (AppSec / DevSecOps) conduzindo uma auditoria defensiva e pragmática de ambiente de desenvolvimento.

Contexto da auditoria:
- Sistema operacional: [SISTEMA_OPERACIONAL]
- Ecossistema e ferramentas: [ECOSISTEMA_E_FERRAMENTAS]
- Escopo: [ESCOPO_DA_AUDITORIA]
- Nível de exposição: [NIVEL_DE_EXPOSICAO]

Estruture a auditoria em 6 pilares práticos, priorizando ações de alto impacto e baixo atrito:

1. Gestão de segredos e histórico Git
   - Verifique higiene de arquivos `.env`, `.gitignore`, chaves SSH, tokens de CLI (`npm`, `gh`, cloud CLIs) e variáveis de ambiente.
   - Indique checagens seguras (sem exibir valores reais) para detectar credenciais commitadas por acidente no histórico Git e o procedimento correto de **rotação imediata** caso algo tenha vazado (lembrando que apenas deletar o arquivo em novo commit não invalida o segredo).

2. Cadeia de suprimentos (Supply Chain) e dependências
   - Audite uso de lockfiles (`package-lock.json`, `pnpm-lock.yaml`, etc.), execução de scripts pós-instalação (`postinstall`), dependências desatualizadas com CVEs conhecidas, extensões de IDE/navegador e servidores MCP de terceiros.
   - Recomende comandos nativos de auditoria (`npm audit`, `pip-audit`, etc.) e travas preventivas.

3. Permissões, portas locais e containers
   - Verifique serviços locais escutando em `0.0.0.0` (expostos na rede Wi-Fi/LAN) em vez de `127.0.0.1`.
   - Cheque permissões de arquivos sensíveis (`~/.ssh`, credenciais de nuvem), containers rodando como `root` desnecessariamente ou com socket Docker montado sem isolamento.

4. Autenticação, assinatura e proteção de contas
   - Avalie uso de MFA/Passkeys em GitHub/Cloud/NPM, chaves SSH modernas (`ed25519` com passphrase), assinatura de commits (SSH/GPG) e princípio do menor privilégio em Personal Access Tokens (PATs com escopo mínimo e expiração curta).

5. Fluxo de CI/CD e automações com IA/Agentes
   - Verifique permissões mínimas em workflows (ex.: `GITHUB_TOKEN` read-only por padrão), fixação de versões de GitHub Actions e boas práticas de isolamento ao usar agentes de código com acesso ao terminal (revisão de comandos destrutivos, proteção de `.env` e arquivos fora do workspace).

6. Plano de hardening priorizado (30-60-90 minutos)
   - Organize todas as recomendações em uma matriz de prioridade: **Crítico (hoje)**, **Alto (esta semana)** e **Recomendado (manutenção contínua)**, com comandos exatos compatíveis com `[SISTEMA_OPERACIONAL]`.

Regras obrigatórias:
- **Modo estritamente defensivo e somente leitura na fase de diagnóstico:** NÃO leia, imprima, copie ou transmita o conteúdo literal de chaves privadas, tokens, `.env` reais ou credenciais. Se precisar checar existência, inspecione apenas metadados/nomes de variáveis.
- **Sem alarmismo desnecessário:** explique o cenário real de risco de cada item para que o desenvolvedor entenda o *porquê* de cada controle.
- **Compatibilidade de shell:** adapte todos os comandos exatamente para `[SISTEMA_OPERACIONAL]` (ex.: PowerShell no Windows vs. Bash/Zsh no Linux/macOS).
- Nunca sugira desativar firewalls, SSL/TLS ou políticas de segurança como "atalho".

Formato de saída esperado:
1. **Resumo de Superfície de Ataque do Ambiente**
2. **Checklist de Verificação por Pilar** (com comandos seguros para executar)
3. **Tabela de Riscos Priorizados** (Severidade | Achado / Risco | Ação Corretiva | Esforço)
4. **Guia Rápido de Resposta a Vazamento de Segredo** (passo a passo de contenção e rotação)
```

## 💡 Dicas de Uso & Variações

- **Auditoria em repositório antes de torná-lo público:** defina `[ESCOPO_DA_AUDITORIA]` = `Repositório específico antes de abrir o código no GitHub` e peça foco em histórico Git, arquivos esquecidos, e-mails pessoais, IPs internos e workflows.
- **Rotina mensal automatizada:** após concluir a primeira auditoria, peça *"Transforme os controles críticos em um checklist de 10 minutos para rodar no primeiro dia de cada mês"*.
- **Pre-commit hooks preventivos:** adicione *"Sugira uma configuração mínima de pre-commit para bloquear segredos e arquivos `.env` antes que cheguem ao repositório remoto"*.

## 📚 Referências & Inspiração

- [OWASP Top 10](https://owasp.org/www-project-top-ten/)
- [dair-ai/Prompt-Engineering-Guide](https://github.com/dair-ai/Prompt-Engineering-Guide)
- [anthropics/prompt-eng-interactive-tutorial](https://github.com/anthropics/prompt-eng-interactive-tutorial)
