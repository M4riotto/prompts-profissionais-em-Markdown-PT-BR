# Automação de Backup 3-2-1 e Rotina de Manutenção Preventiva

> **Categoria:** Sistemas, Infraestrutura & Suporte
> **Nível:** Intermediário
> **Indicado para:** ChatGPT, Claude, Gemini, Agentes de Código e Terminal (Claude Code, Antigravity, Codex)
> **Tags:** `backup` `automacao` `manutencao` `linux` `windows` `disaster-recovery`

## 🎯 Objetivo

Projetar e gerar scripts seguros, idempotentes e auditáveis de backup (seguindo a regra 3-2-1) e rotinas periódicas de manutenção preventiva para servidores ou estações de trabalho — incluindo retenção automática, criptografia, notificações de falha e **teste obrigatório de restauração**.

## 🔗 Skills Recomendadas (via link)

> Referência direta por link — não é necessário baixar ou duplicar arquivos externos neste repositório.

- **[obra/superpowers](https://github.com/obra/superpowers)** — Planejamento cuidadoso e verificação de bordas antes de colocar automações críticas em produção. Comando opcional: `npx skills add obra/superpowers`.
- **[VoltAgent/awesome-agent-skills](https://github.com/VoltAgent/awesome-agent-skills)** — Diretório com referências de skills para automação de infraestrutura, scripting e confiabilidade operacional.
- **[skills.sh](https://skills.sh)** — Catálogo aberto de skills para DevOps, automação e administração de sistemas.

## 📋 Variáveis para Personalizar

- `[SISTEMA_E_SHELL]` — Sistema operacional e agendador (ex.: `Linux Ubuntu + Bash + systemd timer/cron` ou `Windows 11 + PowerShell + Task Scheduler`).
- `[ATIVOS_PARA_BACKUP]` — O que precisa ser protegido (ex.: `Banco PostgreSQL em Docker, pasta /srv/uploads, arquivos de configuração /etc/nginx`).
- `[DESTINOS_E_RETENCAO]` — Onde salvar e por quanto tempo manter (ex.: `Disco local + S3/Backblaze B2 via restic/rclone; reter 7 diários, 4 semanais e 6 mensais`).
- `[RPO_E_RTO]` — Perda máxima tolerável de dados (RPO, ex.: `24h`) e tempo máximo para restaurar (RTO, ex.: `1h`).
- `[CANAL_DE_ALERTA]` — Como avisar em caso de erro ou sucesso (ex.: `Webhook HTTP, e-mail SMTP ou log local monitorado`).

## ✨ Prompt

```markdown
Atue como um(a) Engenheiro(a) de Infraestrutura e Confiabilidade (SRE / SysAdmin Sênior) especialista em estratégias de Backup, Disaster Recovery e automação resiliente.

Especificação do ambiente:
- Sistema operacional e agendador: [SISTEMA_E_SHELL]
- Ativos críticos a proteger: [ATIVOS_PARA_BACKUP]
- Destinos e política de retenção: [DESTINOS_E_RETENCAO]
- Metas de recuperação (RPO / RTO): [RPO_E_RTO]
- Canal de alerta/notificação: [CANAL_DE_ALERTA]

Desenvolva a solução completa em 5 etapas:

1. Arquitetura de Backup 3-2-1 e classificação de criticidade
   - Valide como os ativos atendem à regra **3-2-1** (3 cópias dos dados, em 2 mídias distintas, com 1 cópia offsite/imutável).
   - Para bancos de dados e arquivos em uso constante, garanta consistência transacional (ex.: `pg_dump`, `mysqldump --single-transaction`, `sqlite3 .backup` ou snapshot consistente — nunca cópia bruta de diretório de banco rodando).
   - Recomende ferramenta adequada ao cenário (ex.: `restic`, `borg`, `rclone`, `rsync` + criptografia) justificando a escolha.

2. Script de Backup seguro e idempotente
   - Escreva o script completo compatível com `[SISTEMA_E_SHELL]`, contendo obrigatoriamente:
     - Modo estrito de tratamento de erros (ex.: `set -euo pipefail` no Bash ou `$ErrorActionPreference = 'Stop'` no PowerShell)
     - Trava de execução concorrente (*lockfile* / mutex) para evitar duas instâncias simultâneas
     - Modo `--dry-run` (simulação sem alterar destino)
     - Logs estruturados com timestamp e limpeza automática de arquivos temporários (`trap` / `try-finally`)
     - Credenciais e chaves lidas exclusivamente de arquivo de ambiente protegido com permissão restrita (zero segredos hardcoded no script)
     - Verificação de integridade (checksum / verificação do repositório de backup) e aplicação da política de retenção
     - Notificação explícita em caso de falha (e opcionalmente *heartbeat/dead-man's switch* para detectar quando o job nem sequer rodou)

3. Rotina de Manutenção Preventiva (sem ações destrutivas cegas)
   - Crie um roteiro/script separado para manutenção periódica (semanal/mensal): checagem de espaço em disco e inodes, rotação de logs, revisão de atualizações de segurança pendentes, limpeza segura de caches/imagens Docker órfãs sem afetar volumes ativos, e checagem de validade de certificados TLS.

4. Agendamento e permissões mínimas
   - Forneça a configuração pronta de agendamento (`systemd service + timer` ou `cron` no Linux; comando de registro no `Task Scheduler` no Windows) respeitando o princípio do menor privilégio.

5. Runbook de Restauração e Teste Periódico (Obrigatório)
   - Lembrete prático: **backup não testado é apenas esperança**.
   - Entregue um passo a passo objetivo de **restauração completa em ambiente isolado/temporário**, com comandos exatos para validar integridade dos dados restaurados e medir o tempo real frente ao `[RTO]`.

Regras obrigatórias:
- **Zero segredos reais** nos scripts ou exemplos; use placeholders claros (`[BACKUP_ENCRYPTION_KEY]`, `[REMOTE_BUCKET_URL]`).
- **Nunca** misture limpeza destrutiva no mesmo comando que realiza o backup; a rotação/expurgo só pode ocorrer *depois* de confirmado que o novo backup terminou com sucesso e passou na verificação.
- Proteja contra deleção acidental por variável vazia em caminhos de exclusão.
- Comente apenas o que importa (decisões de segurança, pré-requisitos e pontos de manutenção).

Formato de saída esperado:
1. **Desenho da Estratégia 3-2-1 & Fluxo**
2. **Arquivo `.env.example` de Configuração (sem segredos)**
3. **Script Principal de Backup** (com `--dry-run` e verificação)
4. **Script / Checklist de Manutenção Preventiva**
5. **Configuração de Agendamento**
6. **Runbook de Teste de Restauração (Drill Mensal)**
```

## 💡 Dicas de Uso & Variações

- **Backup de estação local de desenvolvimento:** em `[ATIVOS_PARA_BACKUP]`, informe `Pasta de projetos (excluindo node_modules/.venv/dist), dotfiles, configurações de IDE e banco local` para gerar um backup leve e ultrarrápido.
- **Proteção contra ransomware:** adicione *"Inclua configuração de versionamento/Object Lock (imutabilidade) no bucket remoto para que credenciais comprometidas no servidor não consigam apagar backups antigos"*.
- **Simulação de desastre (Game Day):** após implementar, use o Runbook da Etapa 5 em uma VM ou pasta temporária e cronometre quanto tempo leva do zero até a aplicação voltar a responder.

## 📚 Referências & Inspiração

- [dair-ai/Prompt-Engineering-Guide](https://github.com/dair-ai/Prompt-Engineering-Guide)
- [openai/openai-cookbook](https://github.com/openai/openai-cookbook)
- [OWASP Top 10](https://owasp.org/www-project-top-ten/)
