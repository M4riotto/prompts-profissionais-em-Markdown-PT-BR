# Diagnóstico Completo de Performance no Windows (Somente Leitura)

> **Categoria:** Sistemas & Suporte Técnico
> **Nível:** Iniciante / Intermediário
> **Indicado para:** Agentes com acesso ao terminal PowerShell no Windows
> **Tags:** `windows` `powershell` `performance` `diagnostico` `somente-leitura`

## 🎯 Objetivo

Investigar causas reais de lentidão, travamentos ou alto consumo de recursos em um computador Windows de forma 100% segura, executando apenas consultas de leitura e traduzindo os achados para linguagem acessível antes de qualquer alteração no sistema.

## 🔗 Skills Recomendadas (via link)

> Referência direta por link — não é necessário baixar arquivos neste repositório.

- **[VoltAgent/awesome-agent-skills](https://github.com/VoltAgent/awesome-agent-skills)** — Diretório curado de skills de automação, DevOps e diagnóstico de sistemas.
- **[skills.sh](https://skills.sh)** — Registro oficial para localizar skills de sistemas e operações (`npx skills find windows`).

## 📋 Variáveis para Personalizar

- Nenhuma variável obrigatória — pronto para copiar e executar em qualquer máquina Windows.
- *(Opcional)* Informe um sintoma específico no início, por exemplo: *"O problema acontece principalmente ao abrir o navegador ou após acordar da suspensão."*

## ✨ Prompt

```markdown
Faça um diagnóstico completo de performance e lentidão neste PC Windows usando apenas comandos de leitura.

Investigue o sistema e me entregue um relatório claro em português, organizado nas seções abaixo:

1. Uso atual de recursos
   - Top 10 processos consumindo mais CPU, Memória RAM e Disco no momento.
   - Resumo do uso total de RAM, CPU e tempo de atividade (uptime) desde a última reinicialização real.

2. Inicialização e segundo plano
   - Programas, tarefas agendadas e serviços não essenciais iniciando com o Windows ou rodando continuamente em segundo plano.

3. Armazenamento e saúde do disco
   - Espaço livre e percentual ocupado em cada unidade.
   - Pastas temporárias, caches pesados ou arquivos de hibernação/paginação fora do normal.
   - Status de saúde dos discos (SSD/HD) via consultas de leitura (SMART/PhysicalDisk).

4. Rede, energia e estabilidade do sistema
   - Plano de energia ativo e eventuais limites de desempenho.
   - Drivers com alerta/erro no Gerenciador de Dispositivos.
   - Erros críticos ou alertas recorrentes nas últimas 48–72 horas no Visualizador de Eventos do Windows (System e Application).

5. Plano de ação priorizado
   - Liste as causas mais prováveis da lentidão em ordem de impacto (Alto / Médio / Baixo).
   - Para cada causa, explique a solução recomendada, classificando o nível de risco (Seguro / Moderado / Avançado) e o benefício esperado.

Regras obrigatórias:
- Execute APENAS comandos de leitura/consulta no PowerShell (ex.: Get-Process, Get-CimInstance, Get-WinEvent, Get-PhysicalDisk, Get-ScheduledTask, powercfg /getactivescheme).
- NÃO encerre processos, NÃO apague arquivos, NÃO altere o Registro do Windows e NÃO desative serviços ou tarefas ainda.
- Não exiba nem registre dados pessoais, credenciais ou caminhos sensíveis desnecessários.
- Explique cada achado em linguagem simples, sem tecniquês desnecessário.
- Ao final, pergunte quais otimizações eu autorizo você a aplicar passo a passo.
```

## 💡 Dicas de Uso & Variações

- **Permissões:** algumas consultas do Visualizador de Eventos ou saúde de disco (SMART) trazem mais detalhes quando o terminal está aberto como Administrador; caso contrário, o agente deve reportar o que exigiu elevação sem falhar a análise.
- **Comparação:** salve o relatório antes e depois das otimizações autorizadas para medir o ganho real de memória livre e tempo de inicialização.

## 📚 Referências & Inspiração

- [Documentação Oficial PowerShell (Microsoft Learn)](https://learn.microsoft.com/powershell/)
