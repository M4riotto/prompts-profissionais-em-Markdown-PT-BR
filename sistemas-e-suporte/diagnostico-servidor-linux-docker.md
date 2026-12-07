# Diagnóstico de Servidor Linux e Containers Docker (Somente Leitura)

> **Categoria:** Sistemas, Infraestrutura & Suporte
> **Nível:** Avançado
> **Indicado para:** ChatGPT, Claude, Gemini, Agentes de Terminal (Claude Code, Antigravity, Codex)
> **Tags:** `linux` `docker` `devops` `troubleshooting` `sre` `diagnostico`

## 🎯 Objetivo

Diagnosticar lentidão, quedas de serviço, alto consumo de CPU/RAM/disco, loops de restart em containers Docker e falhas de rede/DNS em servidores Linux de forma metódica e segura (somente leitura), gerando um plano de remediação com risco controlado e rollback explícito.

## 🔗 Skills Recomendadas (via link)

> Referência direta por link — não é necessário baixar ou duplicar arquivos externos neste repositório.

- **[obra/superpowers](https://github.com/obra/superpowers)** — Metodologia disciplinada de diagnóstico sistemático por hipóteses verificáveis antes de qualquer intervenção. Comando opcional: `npx skills add obra/superpowers`.
- **[VoltAgent/awesome-agent-skills](https://github.com/VoltAgent/awesome-agent-skills)** — Diretório curado de skills voltadas para DevOps, containers, observabilidade e automação de infraestrutura.
- **[skills.sh](https://skills.sh)** — Catálogo aberto para descobrir skills especializadas em Linux, Docker e SRE.

## 📋 Variáveis para Personalizar

- `[DISTRIBUICAO_E_AMBIENTE]` — Sistema operacional, versão e ambiente (ex.: `Ubuntu 24.04 LTS em VPS de produção com Docker Compose`).
- `[SINTOMA_DO_INCIDENTE]` — Comportamento observado (ex.: `API retornando 502 no Nginx e container reiniciando a cada 2 minutos com Exit Code 137`).
- `[SERVICOS_AFETADOS]` — Nomes dos containers, serviços `systemd`, proxy reverso ou bancos impactados.
- `[LOGS_OU_SAIDAS_COLETADAS]` — Trechos de logs já disponíveis ou informe `Ainda não coletei — gere primeiro a bateria de comandos read-only`.

## ✨ Prompt

```markdown
Atue como um(a) Site Reliability Engineer (SRE) Sênior especialista em Linux, systemd, redes TCP/IP e Docker/Docker Compose em produção.

Contexto do incidente:
- Sistema e ambiente: [DISTRIBUICAO_E_AMBIENTE]
- Sintoma principal: [SINTOMA_DO_INCIDENTE]
- Serviços / Containers afetados: [SERVICOS_AFETADOS]
- Evidências / Logs iniciais: [LOGS_OU_SAIDAS_COLETADAS]

Conduza o diagnóstico usando o método USE (Utilization, Saturation, Errors) em 5 etapas estritamente seguras:

1. Bateria de coleta inicial (100% somente leitura)
   - Se faltarem evidências, forneça um conjunto curto e seguro de comandos `read-only` organizados por camada:
     - **Host (CPU, RAM, Swap, OOM Killer, Disco e Inodes):** `uptime`, `free -h`, `df -h`, `df -i`, `dmesg -T | tail -n 50` (ou `journalctl -k`).
     - **Docker & Containers:** `docker ps -a`, `docker stats --no-stream`, `docker inspect` (exit code, `OOMKilled`, healthcheck, restart count), `docker logs --tail 200 --timestamps`, `docker system df`.
     - **Rede, Portas & Proxy:** `ss -tulpn`, checagem de rede Docker (`docker network inspect`), DNS interno e logs do proxy reverso (`nginx`/`caddy`/`traefik`).
   - Explique em 1 linha o que procurar na saída de cada comando.

2. Correlação de sintomas e hipóteses ranqueadas
   - Com base nas evidências fornecidas, liste as 3 a 5 causas raiz mais prováveis (ex.: OOMKilled por falta de limites/vazamento, disco ou inodes cheios por logs sem rotação, esgotamento de file descriptors, conflito de rede/DNS entre containers, healthcheck mal configurado, deadlock no banco).
   - Classifique cada hipótese por probabilidade e impacto.

3. Diagnóstico da causa raiz
   - Aponte claramente qual evidência confirma a causa raiz primária e separe sintomas secundários (ex.: `502 Bad Gateway` é sintoma; container morrendo com `Exit 137` / `OOMKilled=true` é causa imediata).

4. Plano de mitigação imediata e correção definitiva
   - **Mitigação segura (curto prazo):** passos mínimos para restaurar o serviço sem perda de dados.
   - **Correção estrutural (médio prazo):** ajustes recomendados em `docker-compose.yml` (healthchecks, `mem_limit`, rotação de logs `json-file` com `max-size`/`max-file`, `restart` policy), tuning de kernel/proxy ou correção na aplicação.
   - **Plano de Rollback:** exatamente como desfazer cada alteração caso o sintoma piore.

5. Monitoramento e prevenção de reincidência
   - Indique 3 a 5 métricas/alertas objetivos que teriam avisado antes da queda (ex.: disco > 80%, restart count > 2 em 10 min, uso de RAM > 85%).

Regras obrigatórias:
- **NUNCA** sugira ou execute comandos destrutivos sem aviso explícito e backup prévio (proibido `docker system prune -af --volumes`, `rm -rf` amplo, `kill -9` em banco de dados ou edição direta sem cópia de segurança).
- **Zero exposição de segredos:** ao pedir ou analisar `docker inspect` / variáveis de ambiente, instrua a mascarar senhas, tokens e chaves antes de colar a saída.
- Diferencie claramente o que é **fato confirmado** do que é **hipótese a validar**.
- Se o incidente envolver banco de dados em produção, priorize integridade de dados acima da velocidade de restart.

Formato de saída esperado:
1. **Resumo da Situação & Severidade**
2. **Comandos de Coleta (Somente Leitura)** (quando necessário)
3. **Tabela de Hipóteses** (Hipótese | Probabilidade | Evidência que confirma)
4. **Plano de Ação Seguro** (Mitigação → Validação → Correção Definitiva → Rollback)
5. **Alertas & Prevenção**
```

## 💡 Dicas de Uso & Variações

- **Diagnóstico em duas rodadas:** na primeira rodada envie apenas o sintoma para receber a bateria exata de comandos `read-only`; na segunda, cole as saídas (sem segredos) e peça a conclusão da causa raiz.
- **Revisão preventiva de `docker-compose.yml`:** cole seu arquivo `docker-compose.yml` (com variáveis sensíveis mascaradas) e peça foco nas Etapas 4 e 5 para endurecer limites de recursos, logs e healthchecks.
- **Problemas de disco cheio:** adicione *"Inclua checagem específica de arquivos deletados ainda abertos por processos (`lsof +L1`), logs de containers em `/var/lib/docker/containers/` e tamanho do journald"*.

## 📚 Referências & Inspiração

- [obra/superpowers](https://github.com/obra/superpowers)
- [OWASP Top 10](https://owasp.org/www-project-top-ten/)
- [dair-ai/Prompt-Engineering-Guide](https://github.com/dair-ai/Prompt-Engineering-Guide)
