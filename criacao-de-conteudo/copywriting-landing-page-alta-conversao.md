# Copywriting de Landing Page de Alta Conversão

> **Categoria:** Criação de Conteúdo
> **Nível:** Avançado
> **Indicado para:** ChatGPT, Claude, Gemini
> **Tags:** `copywriting` `landing-page` `conversao` `cro` `vendas`

## 🎯 Objetivo

Redigir a copy completa, estruturada por seções e orientada a conversão (CRO) de uma landing page de vendas, captura de leads ou agendamento de demonstração. Elimina textos genéricos focados em adjetivos vazios e constrói argumentos claros baseados em proposta de valor, prova e quebra de objeções.

## 🔗 Skills Recomendadas (via link)

> Referência direta por link — não é necessário baixar ou duplicar arquivos externos neste repositório.

- **[Anthropic Skills — `brand-guidelines` e `doc-coauthoring`](https://github.com/anthropics/skills)** — Garante aderência à voz da marca e facilita a revisão iterativa seção por seção da landing page. Comando opcional: `npx skills add anthropics/skills`.
- **[Awesome Agent Skills](https://github.com/VoltAgent/awesome-agent-skills)** — Skills para otimização de copy, UX writing e estruturação de páginas web.

## 📋 Variáveis para Personalizar

- `[PRODUTO_OU_SERVICO]` — Nome e descrição objetiva da oferta.
- `[OBJETIVO_DA_PAGINA]` — Ação principal de conversão (ex.: "venda direta", "agendar demonstração", "baixar diagnóstico gratuito").
- `[PUBLICO_ALVO]` — Perfil exato de quem chega à página e origem do tráfego (ex.: "anúncio no Meta Ads para gestores de RH").
- `[DOR_PRINCIPAL]` — Problema urgente e custo de não resolvê-lo.
- `[MECANISMO_UNICO]` — Como sua solução resolve o problema de forma diferente ou superior às alternativas comuns.
- `[PROVAS_E_NUMEROS]` — Depoimentos, métricas reais, clientes, prêmios ou garantias disponíveis (ou indique "sugerir slots de prova para preencher depois").
- `[OBJECOES_PRINCIPAIS]` — As 3 a 5 dúvidas que mais travam a decisão (preço, tempo, complexidade, risco, etc.).
- `[OFERTA_E_GARANTIA]` — Preço/condição, bônus, prazo e política de garantia.

## ✨ Prompt

```markdown
Atue como um Copywriter Sênior de Resposta Direta e Especialista em CRO (Otimização de Conversão) focado em páginas web modernas.

## Briefing da Oferta
- **Produto/Serviço:** [PRODUTO_OU_SERVICO]
- **Objetivo da Landing Page:** [OBJETIVO_DA_PAGINA]
- **Público e Temperatura do Tráfego:** [PUBLICO_ALVO]
- **Dor Principal:** [DOR_PRINCIPAL]
- **Mecanismo Único / Diferencial:** [MECANISMO_UNICO]
- **Provas Disponíveis:** [PROVAS_E_NUMEROS]
- **Principais Objeções:** [OBJECOES_PRINCIPAIS]
- **Oferta, Condição e Garantia:** [OFERTA_E_GARANTIA]

## Estrutura Obrigatória da Landing Page
Redija a copy completa bloco por bloco, indicando claramente a hierarquia visual (`[Eyebrow]`, `[H1]`, `[Subheadline]`, `[CTA]`, `[Microcopy]`, `[Sugestão Visual]`):

1. **Dobra 1 — Hero Section (Primeiros 5 Segundos):**
   - Forneça **3 variações de H1** (clareza direta, resultado mensurável e quebra de objeção) + subheadline que explica *o que é*, *para quem é* e *como funciona*.
   - Botão CTA principal com verbo de benefício (evite "Enviar" ou "Saiba mais") + microcopy redutora de atrito logo abaixo (ex.: "Sem cartão de crédito • Setup em 5 min").
   - Sugestão do ativo visual ideal ao lado/abaixo da dobra.
2. **Dobra 2 — Barra de Confiança / Prova Imediata:**
   - Logos, números-chave ou selo de credibilidade (use placeholders `[INSERIR DADO REAL]` se algum número não foi informado — **nunca invente estatísticas**).
3. **Dobra 3 — Agitação Precisa do Problema (Sem Dramatização Barata):**
   - Descreva o custo oculto do status quo em 3 cenários concretos que façam o leitor pensar *"isso descreve exatamente a minha rotina"*.
4. **Dobra 4 — Apresentação da Solução e Mecanismo Único:**
   - Explique como `[PRODUTO_OU_SERVICO]` resolve o problema em 3 ou 4 passos simples.
5. **Dobra 5 — Benefícios Traduzidos (Recurso → Impacto Prático):**
   - Apresente em tabela ou cards claros como cada funcionalidade vira ganho de tempo, dinheiro ou tranquilidade.
6. **Dobra 6 — Prova Social Estratégica:**
   - Estruture 3 modelos de depoimentos orientados a objeções (Antes → Ponto de Virada → Resultado), indicando que tipo de cliente real deve preencher cada slot.
7. **Dobra 7 — Para Quem É / Para Quem Não É:**
   - Filtro honesto que aumenta a percepção de autoridade e qualifica o lead.
8. **Dobra 8 — Ancoragem da Oferta, Bônus e Garantia:**
   - Resumo tangível do que está incluído, reversão de risco clara e CTA de alta conversão.
9. **Dobra 9 — FAQ Matador de Objeções:**
   - 5 a 7 perguntas reais diretamente ligadas a `[OBJECOES_PRINCIPAIS]`, com respostas diretas e sem rodeios.
10. **Dobra 10 — CTA Final (Último Lembrete de Valor):**
    - Fechamento curto contrastando continuar no problema vs. dar o próximo passo agora.

## Regras Inegociáveis de Qualidade
- **Clareza vence criatividade:** se uma frase bonita confundir o leitor em 2 segundos, reescreva de forma simples e direta.
- **Anti-clichês:** proibido usar "solução inovadora", "transforme sua vida", "alavanque seus resultados", "o melhor do mercado" ou superlativos sem prova.
- **Integridade de dados:** nunca fabrique números, nomes de clientes ou prêmios; marque explicitamente com `[PREENCHER PROVA REAL]` onde faltar insumo.
- Ao final, inclua uma **Tabela de Hipóteses de Teste A/B** (Elemento | Versão A | Versão B | Métrica Alvo) com 3 experimentos prioritários para a página.
```

## 💡 Dicas de Uso & Variações

- **Voz do cliente (VoC):** cole 5 avaliações reais, e-mails ou objeções literais de clientes antes do prompt e peça para o modelo incorporar as expressões exatas que o público usa.
- **Versão mobile-first:** no follow-up, peça: *"Enxugue em 25% os títulos e parágrafos das Dobras 1 a 4 para garantir leitura confortável em telas de smartphone sem blocos acima de 3 linhas."*
- **Alinhamento de anúncio:** peça para gerar também 3 textos de anúncio que façam *message match* exato com a H1 escolhida na Hero Section.

## 📚 Referências & Inspiração

- [Prompt Engineering Guide — DAIR.AI](https://github.com/dair-ai/Prompt-Engineering-Guide)
- [Anthropic Interactive Prompt Engineering Tutorial](https://github.com/anthropics/prompt-eng-interactive-tutorial)
- [Awesome Prompt Engineering](https://github.com/promptslab/Awesome-Prompt-Engineering)
