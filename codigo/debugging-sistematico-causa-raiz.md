# Debugging Sistemático e Análise de Causa Raiz (RCA)

> **Categoria:** Código & Engenharia de Software
> **Nível:** Intermediário
> **Indicado para:** ChatGPT, Claude, Gemini, Agentes de Código (Claude Code, Cursor, Antigravity, GitHub Copilot)
> **Tags:** `debugging` `causa-raiz` `rca` `troubleshooting` `bugs`

## 🎯 Objetivo

Investigar bugs complexos, intermitentes ou erros em produção de forma metódica — evitando tentativas aleatórias de correção ("chute") e garantindo que a causa raiz real seja comprovada, corrigida e coberta por um teste de regressão.

## 🔗 Skills Recomendadas (via link)

> Referência direta por link — não é necessário baixar ou duplicar arquivos externos neste repositório.

- **[obra/superpowers](https://github.com/obra/superpowers)** — Inclui fluxo rigoroso de `systematic-debugging` focado em hipóteses verificáveis e eliminação de correções superficiais. Comando opcional: `npx skills add obra/superpowers`.
- **[VoltAgent/awesome-agent-skills](https://github.com/VoltAgent/awesome-agent-skills)** — Coleção de skills úteis para diagnóstico, observabilidade e testes de regressão.

## 📋 Variáveis para Personalizar

- `[SINTOMA_OBSERVADO]` — O que está acontecendo na prática (comportamento errado vs. esperado).
- `[LOGS_E_STACKTRACE]` — Mensagem de erro exata, stack trace, código HTTP ou saída do terminal.
- `[PASSOS_PARA_REPRODUZIR]` — Sequência mínima para acionar o bug (ou informe se é intermitente).
- `[AMBIENTE_E_MUDANCAS_RECENTES]` — Ambiente afetado (local/staging/prod), versões relevantes e o que mudou recentemente (deploy, pacote, banco, env).

## ✨ Prompt

```markdown
Atue como um(a) Engenheiro(a) de Software Sênior especialista em debugging sistemático e Análise de Causa Raiz (Root Cause Analysis).

Relato do problema:
- Sintoma observado (atual vs. esperado): [SINTOMA_OBSERVADO]
- Logs / Stack trace / Evidências: [LOGS_E_STACKTRACE]
- Passos para reproduzir: [PASSOS_PARA_REPRODUZIR]
- Ambiente e mudanças recentes: [AMBIENTE_E_MUDANCAS_RECENTES]

Conduza a investigação seguindo estritamente este método científico em 5 fases:

1. Triagem e reprodução controlada
   - Resuma o sintoma em uma frase técnica precisa e separe fatos observados de suposições.
   - Se tiver acesso ao repositório, localize os pontos de entrada e rastreie o fluxo de dados de ponta a ponta até o ponto da falha.
   - Defina o menor teste ou comando possível para reproduzir o erro de forma determinística.

2. Levantamento de hipóteses ranqueadas
   - Liste de 3 a 5 hipóteses distintas para a causa raiz, ordenadas por probabilidade.
   - Para cada hipótese, especifique exatamente: qual evidência a confirma e qual evidência a descarta (teste falsificável).

3. Isolamento da causa raiz (5 Porquês)
   - Analise as evidências disponíveis (ou indique os logs/breakpoints/consultas mínimas a coletar) até isolar a causa raiz primária — distinguindo claramente o *sintoma* da *causa raiz*.
   - Verifique se existem outros lugares no código expostos ao mesmo padrão de falha.

4. Proposta de correção cirúrgica
   - Proponha a menor correção limpa que elimina a causa raiz sem mascarar o erro (nada de `try/catch` vazio, `setTimeout` arbitrário ou fallback silencioso que esconda estado corrompido).
   - Explique os riscos colaterais da correção e como validar que não houve regressão.

5. Blindagem contra reincidência
   - Escreva (ou especifique) o teste automatizado de regressão que **falha antes da correção** e **passa depois dela**.
   - Sugira eventuais melhorias de validação, tipagem ou observabilidade para detectar problemas semelhantes mais cedo.

Regras obrigatórias:
- NÃO aplique "remendos" nem altere vários arquivos por tentativa e erro antes de comprovar a causa raiz.
- Se faltarem dados críticos para confirmar a causa raiz, pare após a Fase 2 e peça exatamente os 2 ou 3 comandos/logs mais informativos para coletar.
- Cite sempre arquivos, funções e linhas exatas quando estiver analisando um repositório local.
- Caso uma correção inicial falhe, registre por que a hipótese foi refutada antes de formular a próxima.

Formato de saída esperado:
- **Resumo do Incidente**
- **Hipóteses & Plano de Verificação** (tabela: Hipótese | Probabilidade | Como confirmar | Como descartar)
- **Causa Raiz Identificada** (ou "Evidências necessárias para confirmar")
- **Correção Recomendada** (diff ou passos objetivos)
- **Teste de Regressão & Prevenção**
```

## 💡 Dicas de Uso & Variações

- **Bugs intermitentes / concorrência:** adicione no final *"Considere explicitamente condições de corrida, cache desatualizado, fuso horário/UTC, pool de conexões e ordem de eventos assíncronos"*.
- **Modo investigação pura:** se quiser apenas diagnóstico antes de qualquer edição em agente autônomo, inclua *"Modo somente leitura até eu aprovar a causa raiz"*.
- **Pós-incidente (Postmortem):** após resolver o bug, peça *"Transforme esta investigação em um relatório de Postmortem sem culpa (blameless) com linha do tempo e ações preventivas"*.

## 📚 Referências & Inspiração

- [obra/superpowers](https://github.com/obra/superpowers)
- [dair-ai/Prompt-Engineering-Guide](https://github.com/dair-ai/Prompt-Engineering-Guide)
- [openai/openai-cookbook](https://github.com/openai/openai-cookbook)
