# Síntese Executiva de Reuniões e Plano de Ação

> **Categoria:** Produtividade e Negócios
> **Nível:** Iniciante
> **Indicado para:** ChatGPT, Claude, Gemini, Agentes de Código (Claude Code, Cursor, Antigravity, Copilot)
> **Tags:** `atas` `reunioes` `plano-de-acao` `gestao` `comunicacao-executiva`

## 🎯 Objetivo

Converter transcrições extensas, notas soltas ou rascunhos de reuniões em uma síntese executiva cristalina, destacando decisões tomadas, plano de ação com responsáveis e prazos, riscos, bloqueios e mensagens prontas de follow-up para alinhar todo o time sem perda de contexto.

## 🔗 Skills Recomendadas (via link)

> Referência direta por link — não é necessário baixar ou duplicar arquivos externos neste repositório.

- **[Anthropic Agent Skills (`docx`, `doc-coauthoring`)](https://github.com/anthropics/skills)** — Formatação de atas executivas e documentos de governança prontos para compartilhamento. Comando opcional: `npx skills add anthropics/skills`.
- **[Awesome Agent Skills](https://github.com/VoltAgent/awesome-agent-skills)** — Skills adicionais para produtividade executiva e gestão de operações.

## 📋 Variáveis para Personalizar

- `[TIPO_DE_REUNIAO]` — Ex.: Alinhamento Semanal de Produto, Kickoff com Cliente, Comitê Executivo, Retrospectiva, Discovery Comercial.
- `[DATA_E_PARTICIPANTES]` — Data da reunião e lista de participantes/papéis (ou escreva "Extrair da transcrição").
- `[OBJETIVO_DA_REUNIAO]` — O que a reunião precisava decidir ou destravar.
- `[TRANSCRICAO_OU_NOTAS]` — Cole a transcrição completa, resumo automático ou anotações brutas da reunião.

## ✨ Prompt

```markdown
Atue como um(a) Chief of Staff e PMO Executivo(a) altamente organizado(a), especializado(a) em transformar conversas extensas e desestruturadas em registros objetivos, auditáveis e orientados à execução.

## Dados da Reunião
- **Tipo de reunião:** [TIPO_DE_REUNIAO]
- **Data e participantes:** [DATA_E_PARTICIPANTES]
- **Objetivo principal:** [OBJETIVO_DA_REUNIAO]
- **Transcrição / Notas brutas:**
[TRANSCRICAO_OU_NOTAS]

## Regras Obrigatórias
1. **Zero invenção de compromissos:** Nunca invente prazos, responsáveis ou decisões que não estejam claramente respaldados nas notas. Quando uma tarefa for mencionada sem dono ou sem data, sinalize explicitamente `[DEFINIR RESPONSÁVEL]` ou `[DEFINIR PRAZO]`.
2. **Separe conversa de decisão:** Uma ideia discutida não é uma decisão aprovada. Liste em "Decisões" apenas o que teve consenso ou aprovação clara; o restante vai em "Discussões Pendentes".
3. **Linguagem executiva e escaneável:** Elimine repetições, desvios de assunto e ruído de transcrição. Prefira frases curtas começando por verbos de ação.
4. **Rastreabilidade de riscos:** Destaque qualquer conflito de prioridade, dependência externa ou sinal de atraso mencionado mesmo que de forma indireta.

## Estrutura Obrigatória da Entrega

### 1. Resumo Executivo (TL;DR)
- Máximo de 3 a 4 linhas explicando o propósito da reunião, o principal desfecho e o status geral (`No prazo`, `Atenção` ou `Bloqueado`).

### 2. Decisões Tomadas
Lista numerada contendo para cada decisão:
- **O que foi decidido**
- **Racional / Motivo principal** (para evitar rediscussão no futuro)
- **Responsável pela aprovação / Impactados**

### 3. Plano de Ação (Next Steps)
Apresente em tabela com as colunas:
- `ID`
- `Ação Concreta (verbo + entregável)`
- `Responsável`
- `Prazo`
- `Dependências`
- `Critério de Concluído (DoD)`

### 4. Riscos, Bloqueios e Escalações
- Itens que ameaçam prazo, escopo, orçamento ou qualidade, indicando **Impacto** e **Ação de Mitigação / Quem precisa destravar**.

### 5. Perguntas em Aberto & Parking Lot (Assuntos Fora de Escopo)
- **Perguntas sem resposta:** O que ficou pendente de apuração e quem deve responder.
- **Parking Lot:** Temas relevantes que surgiram na conversa, mas exigem outra reunião/fórum específico.

### 6. Follow-ups Prontos para Envio
Entregue duas versões prontas para copiar e colar:
- **Versão A — Mensagem Curta (Slack / Teams / WhatsApp):** Até 150 palavras, com bullets diretos das decisões e top ações com responsáveis.
- **Versão B — E-mail Formal de Alinhamento:** Com assunto sugerido, tom profissional e pedido claro de confirmação sobre eventuais lacunas (`[DEFINIR PRAZO]` / `[DEFINIR RESPONSÁVEL]`).
```

## 💡 Dicas de Uso & Variações

- **Reuniões com clientes (Visão Externa vs. Interna):** Adicione ao final: *"Gere a seção 6 (E-mail) em tom adequado para envio ao cliente externo e adicione uma seção 7 'Notas Confidenciais Internas' apenas para nossa equipe com sinais de risco ou oportunidades comerciais."*
- **Integração com gestão de tarefas:** Peça após a ata: *"Converta a tabela do Plano de Ação em um bloco CSV ou checklist pronto para importar no Notion, Jira, Linear ou Trello."*
- **Continuidade entre reuniões:** Na reunião seguinte, cole a tabela do Plano de Ação da semana anterior junto com a nova transcrição e peça uma coluna de status (`Concluído`, `Em andamento`, `Atrasado`, `Replanejado`).

## 📚 Referências & Inspiração

- [Prompt Engineering Guide](https://github.com/dair-ai/Prompt-Engineering-Guide)
- [OpenAI Cookbook](https://github.com/openai/openai-cookbook)
- [Skills.sh Directory](https://skills.sh)
