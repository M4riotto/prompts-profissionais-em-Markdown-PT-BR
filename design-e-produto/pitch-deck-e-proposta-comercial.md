# Pitch Deck Executivo e Proposta Comercial Orientada a Valor

> **Categoria:** Design e Produto
> **Nível:** Intermediário
> **Indicado para:** ChatGPT, Claude, Gemini, Agentes de Código (Claude Code, Cursor, Antigravity, Copilot)
> **Tags:** `pitch-deck` `proposta-comercial` `storytelling` `vendas-b2b` `apresentacao`

## 🎯 Objetivo

Estruturar uma narrativa comercial ou de captação de alta conversão, gerando o roteiro slide a slide de um Pitch Deck executivo (com direção visual e notas de orador) e/ou uma Proposta Comercial B2B ancorada em ROI, escopo claro e opções estratégicas de investimento.

## 🔗 Skills Recomendadas (via link)

> Referência direta por link — não é necessário baixar ou duplicar arquivos externos neste repositório.

- **[Anthropic Agent Skills (`pptx`, `docx`, `pdf`, `brand-guidelines`)](https://github.com/anthropics/skills)** — Geração real de apresentações PowerPoint, documentos comerciais em Word/PDF e aplicação consistente da identidade da marca. Comando opcional: `npx skills add anthropics/skills`.
- **[Awesome Agent Skills](https://github.com/VoltAgent/awesome-agent-skills)** — Descoberta de skills complementares para comunicação executiva e negócios.

## 📋 Variáveis para Personalizar

- `[MODO_DE_ENTREGA]` — Escolha: `Pitch Deck (Investidores)`, `Pitch Deck (Vendas Enterprise)`, `Proposta Comercial B2B` ou `Ambos (Deck + Proposta)`.
- `[EMPRESA_OU_PROJETO]` — Nome e resumo do produto, serviço ou empresa.
- `[DESTINATARIO]` — Quem vai ler/decidir (ex.: Diretor de Operações de rede varejista, fundo Seed B2B SaaS, sócio-fundador de PME).
- `[PROBLEMA_DO_CLIENTE]` — Dor principal, gargalo atual e custo estimado de não resolver o problema.
- `[SOLUCAO_E_DIFERENCIAL]` — Como sua oferta resolve a dor e por que ela é superior às alternativas atuais.
- `[PROVAS_E_TRACAO]` — Cases, métricas, clientes, pilotos, certificações ou resultados já alcançados (se for projeto inicial, informe "Estágio inicial / MVP").
- `[MODELO_COMERCIAL]` — Faixa de preço, formato de cobrança, prazo de entrega ou rodada pretendida (ex.: R$ 15k–45k em 3 opções, SaaS anual, captação Seed).

## ✨ Prompt

```markdown
Atue como um(a) Estrategista Comercial Sênior, Especialista em Storytelling Executivo e Consultor(a) de Vendas Consultivas B2B.

Seu trabalho é transformar as informações abaixo em um material persuasivo, direto ao ponto, sem jargões vazios ("solução inovadora líder de mercado") e estruturado para acelerar uma decisão executiva ("Sim" claro ou próximo passo concreto).

## Dados de Entrada
- **Formato desejado:** [MODO_DE_ENTREGA]
- **Empresa / Oferta:** [EMPRESA_OU_PROJETO]
- **Audiência / Decisor:** [DESTINATARIO]
- **Problema e custo da inação:** [PROBLEMA_DO_CLIENTE]
- **Solução e diferencial real:** [SOLUCAO_E_DIFERENCIAL]
- **Provas sociais / Tração:** [PROVAS_E_TRACAO]
- **Modelo comercial / Investimento:** [MODELO_COMERCIAL]

## Regras Obrigatórias
1. **Títulos orientados a conclusão (Action Titles):** Cada slide deve ter um título que resuma a mensagem principal (ex.: "Processos manuais custam 18h/semana por analista"), e nunca títulos genéricos ("O Problema", "Nossa Solução").
2. **Densidade limpa:** Máximo de 3 a 5 bullets curtos por slide. Tudo que for detalhamento vai nas **Notas do Orador**.
3. **Zero números inventados:** Onde faltarem métricas reais, use marcadores explícitos como `[INSERIR_METRICA: ex. % de redução de tempo]` com orientação de como coletar ou estimar.
4. **Ancoragem em valor e ROI:** Antes de apresentar preço, quantifique o impacto financeiro, operacional ou de mitigação de risco.

## Estrutura Obrigatória da Entrega

### Parte A — Roteiro de Pitch Deck (10 a 12 Slides)
*(Incluir quando `[MODO_DE_ENTREGA]` envolver Pitch Deck)*

Siga esta sequência narrativa:
1. **Capa & Posicionamento em 1 frase** (o que é, para quem e qual transformação gera)
2. **O Cenário e a Dor Quantificada** (por que o status quo está quebrado hoje)
3. **Custo da Inação** (o que acontece em 6–12 meses se nada mudar)
4. **A Solução e Como Funciona** (fluxo simples em 3 passos, foco em clareza)
5. **Diferencial Competitivo** (comparativo honesto frente a alternativas atuais e status quo)
6. **Provas, Tração ou Caso de Uso** (resultados concretos ou projeção transparente de piloto)
7. **Plano de Implementação / Roadmap** (como começa sem gerar caos na operação do cliente)
8. **Mercado / Escala** *(para investidores)* ou **Segurança, Governança & SLA** *(para vendas B2B)*
9. **Modelo Comercial / Investimento & Retorno (ROI)** (estrutura clara e payback estimado)
10. **Próximo Passo Imediato (CTA)** (data, decisão esperada e responsável)

Para **cada slide**, entregue exatamente:
- **Título do Slide (Action Title)**
- **Conteúdo na Tela** (enxuto, pronto para colar)
- **Direção Visual / Layout sugerido** (tipo de gráfico, diagrama, tabela ou mock)
- **Notas do Orador** (o que falar em 30–60 segundos para gerar conexão)

### Parte B — Proposta Comercial Executiva (Documento)
*(Incluir quando `[MODO_DE_ENTREGA]` envolver Proposta Comercial)*
1. **Resumo Executivo Personalizado** (espelhando o diagnóstico conversado com o cliente)
2. **Objetivos Mensuráveis do Projeto** (KPIs que definirão sucesso)
3. **Escopo Detalhado e Entregáveis** (o que está incluído + seção explícita de **Premissas e Exclusões** para evitar scope creep)
4. **Cronograma por Fases e Responsabilidades** (Matriz simples: O que nós fazemos x O que precisamos do cliente)
5. **Opções de Investimento (3 Níveis: Essencial, Recomendado e Completo)** — tabela comparativa com ancoragem de valor e destaque claro da opção recomendada
6. **Condições Comerciais, Validade e Garantia / Mitigação de Risco**
7. **Próximo Passo para Assinatura e Kickoff**

### Parte C — Preparação para Objeções (Playbook Rápido)
- Liste as **5 objeções mais prováveis** do decisor (`[DESTINATARIO]`) sobre preço, prazo, risco de troca, prioridade interna ou ROI.
- Para cada objeção, forneça uma resposta curta, empática e baseada em valor, seguida de uma pergunta de avanço.
```

## 💡 Dicas de Uso & Variações

- **Exportação direta para arquivo:** Se estiver usando um agente com a skill `pptx` ou `docx` da Anthropic, adicione ao final: *"Após minha aprovação do roteiro, gere o arquivo `.pptx` (ou `.docx`) pronto com design limpo e paleta profissional."*
- **Versão "One-Pager" para e-mail:** Após gerar a proposta completa, peça: *"Condense esta proposta em um e-mail executivo de até 180 palavras pronto para enviar ao decisor junto com o PDF."*
- **Personalização por vertical:** Cole a página "Sobre" ou o relatório anual da empresa cliente no contexto para espelhar vocabulário e prioridades estratégicas reais.

## 📚 Referências & Inspiração

- [Anthropic Agent Skills](https://github.com/anthropics/skills)
- [OpenAI Cookbook](https://github.com/openai/openai-cookbook)
- [Prompt Engineering Guide](https://github.com/dair-ai/Prompt-Engineering-Guide)
