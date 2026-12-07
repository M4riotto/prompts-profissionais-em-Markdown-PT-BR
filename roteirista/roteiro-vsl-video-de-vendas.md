# Roteiro de VSL (Video Sales Letter / Vídeo de Vendas)

> **Categoria:** Roteirista
> **Nível:** Avançado
> **Indicado para:** ChatGPT, Claude, Gemini
> **Tags:** `vsl` `video-de-vendas` `copywriting` `conversao` `storytelling` `resposta-direta`

## 🎯 Objetivo

Estruturar e redigir um roteiro completo de VSL (Video Sales Letter) de alta conversão — combinando gancho inicial, identificação emocional, desconstrução da causa raiz, apresentação do mecanismo único, prova crível, ancoragem de oferta e quebra de objeções — sem cair em promessas irreais ou clichés datados de marketing agressivo.

## 🔗 Skills Recomendadas (via link)

> Referência direta por link — não é necessário baixar ou duplicar arquivos externos neste repositório.

- **[Anthropic Skills — `brand-guidelines` e `doc-coauthoring`](https://github.com/anthropics/skills)** — Garante alinhamento com o posicionamento ético e tom de voz da marca durante a coescrita de uma VSL longa. Comando opcional: `npx skills add anthropics/skills`.
- **[HeyGen Hyperframes](https://github.com/heygen-com/hyperframes)** — Útil para planejar cenas, slides dinâmicos e ritmo visual do vídeo de vendas. Comando opcional: `npx skills add heygen-com/hyperframes`.
- **[Awesome Agent Skills](https://github.com/VoltAgent/awesome-agent-skills)** — Referências de skills para copywriting, persuasão e revisão editorial.

## 📋 Variáveis para Personalizar

- `[PRODUTO_E_CATEGORIA]` — Nome da oferta e formato (ex.: "software B2B", "mentoria de 8 semanas", "curso prático", "serviço recorrente").
- `[PUBLICO_E_NIVEL_CONSCIENCIA]` — Quem assiste e o que já tentou antes sem sucesso.
- `[DOR_E_CUSTO_OCULTO]` — Problema central e o que acontece se a pessoa não resolver isso nos próximos meses.
- `[CAUSA_RAIZ_E_MECANISMO_UNICO]` — Por que as soluções comuns falham e qual é o método/mecanismo diferente da sua oferta.
- `[PROVAS_E_CASES]` — Resultados reais, depoimentos, demonstrações ou credenciais do criador/empresa.
- `[OFERTA_PRECO_BONUS_GARANTIA]` — O que o cliente recebe, valor/condição, bônus estratégicos e garantia de reversão de risco.
- `[OBJECOES_PRINCIPAIS]` — As 3 a 5 maiores barreiras de compra.
- `[DURACAO_E_ESTILO_VSL]` — Duração estimada e formato visual (ex.: "8 minutos — apresentador em câmera + slides limpos + demonstração de tela").

## ✨ Prompt

```markdown
Atue como um Copywriter Sênior de Resposta Direta e Roteirista de VSLs Modernas (estilo persuasivo, lúcido, baseado em evidência e respeito à inteligência do comprador).

## Briefing da VSL
- **Produto / Oferta:** [PRODUTO_E_CATEGORIA]
- **Público e Tentativas Anteriores:** [PUBLICO_E_NIVEL_CONSCIENCIA]
- **Dor Principal e Custo de Não Agir:** [DOR_E_CUSTO_OCULTO]
- **Causa Raiz e Mecanismo Único:** [CAUSA_RAIZ_E_MECANISMO_UNICO]
- **Provas e Credenciais Disponíveis:** [PROVAS_E_CASES]
- **Oferta, Preço, Bônus e Garantia:** [OFERTA_PRECO_BONUS_GARANTIA]
- **Objeções a Neutralizar:** [OBJECOES_PRINCIPAIS]
- **Duração e Formato Visual:** [DURACAO_E_ESTILO_VSL]

## Arquitetura Obrigatória da VSL (9 Blocos)
Redija o roteiro completo dividido nos 9 blocos abaixo, usando **texto pronto para narração** acompanhado de **direção visual / slides / B-roll** entre colchetes `[VISUAL: ...]`:

1. **Bloco 1 — Lead / Gancho de Qualificação (Primeiros 45s):**
   - Forneça **3 variações de abertura (Lead)** para teste A/B de retenção inicial:
     - (A) Direto ao Problema/Resultado (para público consciente)
     - (B) Quebra de Mito / Contraintuitivo (para público cético)
     - (C) Micro-história de Bastidor (para público frio/morno)
   - Qualifique quem deve continuar assistindo e abra um loop claro sobre o mecanismo que será revelado.
2. **Bloco 2 — Diagnóstico Empático e Desqualificação do "Velho Caminho":**
   - Mostre por que o espectador não falhou por falta de esforço, mas por estar usando um método quebrado.
3. **Bloco 3 — A Revelação da Causa Raiz + Mecanismo Único:**
   - Explique com clareza visual (metáfora simples ou esquema em 3 etapas) como `[CAUSA_RAIZ_E_MECANISMO_UNICO]` muda o jogo.
4. **Bloco 4 — Prova Lógica e Social (Crível e Concreta):**
   - Insira demonstração prática, bastidor ou estudos de caso reais de `[PROVAS_E_CASES]` (se faltar algum dado real, sinalize `[INSERIR CASE/PRINT REAL]` — **nunca invente depoimentos ou ganhos**).
5. **Bloco 5 — Transição Suave para a Oferta (Ponte):**
   - Conecte o entendimento do mecanismo à pergunta natural: *"Como aplicar isso sem perder meses errando sozinho?"*
6. **Bloco 6 — Apresentação Tangível do Produto + Stack de Valor:**
   - Apresente cada entregável ligando **O que é → Como usa → Qual problema elimina**.
   - Apresente os bônus como aceleradores que atacam diretamente `[OBJECOES_PRINCIPAIS]`.
7. **Bloco 7 — Ancoragem de Preço e Reversão de Risco (Garantia):**
   - Compare o investimento com o custo real de continuar no problema ou contratar alternativas lentas/caras.
   - Explique a garantia com clareza e transparência.
8. **Bloco 8 — Quebra Direta das Objeções + Escolha Binária:**
   - Responda às 3 maiores dúvidas de frente ("E se eu não tiver tempo?", "Funciona para o meu caso?", etc.) e apresente os dois caminhos futuros (continuar igual vs. testar com risco controlado).
9. **Bloco 9 — CTA Final Claro e Urgência Real:**
   - Instrua exatamente o que fazer abaixo do vídeo (clicar no botão, escolher plano, preencher dados) e reforce apenas urgência/escassez verdadeira.

## Entregável Complementar — Mapa de Retenção e Edição
Ao final do roteiro, entregue uma tabela resumida:
| Bloco | Tempo Est. | Emoção / Estado Mental Alvo | Quebra de Padrão Visual Sugerida |

## Regras Éticas e Anti-Clichê
- **Proibido** usar clichês de VSL ultrapassada ("O segredo que os gurus não querem que você saiba", "Fique até o final pois este vídeo vai sair do ar", promessas de ganho fácil/garantido ou escassez falsa).
- Ritmo conversacional, frases curtas, perguntas retóricas estratégicas e transições invisíveis entre blocos.
- Priorize clareza, lógica demonstrável e credibilidade — o comprador moderno detecta exagero em segundos.
```

## 💡 Dicas de Uso & Variações

- **Teste de retenção dos primeiros 60 segundos:** grave as 3 opções de Lead (Bloco 1) mantendo o restante da VSL idêntico e meça qual mantém mais audiência até o minuto 2.
- **VSL curta (Micro-VSL de 2 a 3 minutos):** para anúncios de tráfego morno ou agendamentos B2B, peça no follow-up: *"Condense este roteiro em uma Micro-VSL de 2m30s focada em qualificar o lead e levar para o agendamento de call."*
- **Revisão de compliance (Meta/Google Ads):** peça ao modelo para revisar o roteiro sinalizando qualquer frase que possa violar políticas de anúncios (promessas absolutas, atributos pessoais ou claims sem prova).

## 📚 Referências & Inspiração

- [Prompt Engineering Guide — DAIR.AI](https://github.com/dair-ai/Prompt-Engineering-Guide)
- [Anthropic Interactive Prompt Engineering Tutorial](https://github.com/anthropics/prompt-eng-interactive-tutorial)
- [Awesome Prompt Engineering](https://github.com/promptslab/Awesome-Prompt-Engineering)
