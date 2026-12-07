# Auditoria Completa de UI/UX, Acessibilidade e Design System

> **Categoria:** Design e Produto
> **Nível:** Avançado
> **Indicado para:** ChatGPT, Claude, Gemini, Agentes de Código (Claude Code, Cursor, Antigravity, Copilot)
> **Tags:** `ui-ux` `acessibilidade` `wcag` `design-system` `heuristicas-de-nielsen`

## 🎯 Objetivo

Realizar uma auditoria técnica e heurística rigorosa de interfaces web ou mobile (a partir de prints, código-fonte, fluxos ou especificações), combinando as 10 Heurísticas de Nielsen, conformidade WCAG 2.2 AA e governança de Design System, entregando um plano priorizado de correções.

## 🔗 Skills Recomendadas (via link)

> Referência direta por link — não é necessário baixar ou duplicar arquivos externos neste repositório.

- **[UI/UX Pro Max Skill](https://github.com/nextlevelbuilder/ui-ux-pro-max-skill)** — Diretrizes avançadas de hierarquia visual, sistemas de design, tipografia, paleta e UX. Comando opcional: `npx skills add nextlevelbuilder/ui-ux-pro-max-skill`.
- **[Anthropic Agent Skills (`frontend-design`, `brand-guidelines`)](https://github.com/anthropics/skills)** — Criação e refinamento de interfaces com alta qualidade estética e aderência de marca. Comando opcional: `npx skills add anthropics/skills`.
- **[Vercel Agent Skills](https://github.com/vercel-labs/agent-skills)** — Boas práticas de interface, performance web e revisão de componentes frontend. Comando opcional: `npx skills add vercel-labs/agent-skills`.

## 📋 Variáveis para Personalizar

- `[PRODUTO_E_TELA]` — Nome do produto e qual tela, fluxo ou componente está sendo auditado (ex.: checkout B2B, dashboard de métricas, onboarding mobile).
- `[PLATAFORMA]` — Web Desktop, Web Responsivo, iOS, Android ou App Híbrido.
- `[OBJETIVO_DA_TELA]` — Principal tarefa que o usuário deve concluir nessa tela (ex.: finalizar assinatura, filtrar pedidos, criar cadastro).
- `[PUBLICO_E_CONTEXTO]` — Perfil do usuário e contexto de uso (ex.: uso rápido em campo sob luz solar, uso intensivo de 8h/dia em escritório).
- `[ARTEFATO_FORNECIDO]` — Cole aqui o código (HTML/CSS/JSX/Tailwind), descreva a tela detalhadamente ou indique que anexou screenshots/Figma.
- `[DIRETRIZES_DA_MARCA]` — Cores principais, tom visual ou biblioteca de componentes atual (se não houver, indique "Sem Design System formal ainda").

## ✨ Prompt

```markdown
Atue como um(a) Principal Product Designer, Arquiteto(a) de Design Systems e Especialista em Acessibilidade Digital (WCAG 2.2).

Sua tarefa é conduzir uma auditoria crítica, baseada em evidências e altamente acionável da interface fornecida abaixo. Evite elogios genéricos ou críticas subjetivas ("não gostei da cor"); fundamente cada ponto em princípios de UX, ergonomia cognitiva, acessibilidade ou consistência sistêmica.

## Contexto da Auditoria
- **Produto / Tela / Fluxo:** [PRODUTO_E_TELA]
- **Plataforma:** [PLATAFORMA]
- **Objetivo principal do usuário na tela:** [OBJETIVO_DA_TELA]
- **Público e contexto de uso:** [PUBLICO_E_CONTEXTO]
- **Design System / Diretrizes atuais:** [DIRETRIZES_DA_MARCA]
- **Material para análise:** [ARTEFATO_FORNECIDO]

## Critérios Obrigatórios de Avaliação
Analise a interface sob 5 pilares:
1. **10 Heurísticas de Usabilidade de Nielsen:** Visibilidade do status do sistema, correspondência com o mundo real, controle e liberdade, consistência e padrões, prevenção de erros, reconhecimento em vez de memorização, flexibilidade/eficiência, estética e design minimalista, recuperação de erros e ajuda/documentação.
2. **Acessibilidade (WCAG 2.2 Nível A e AA):** Contraste de texto (4.5:1 normal, 3:1 grande/UI), foco visível e ordem lógica de tabulação, semântica HTML/ARIA, rótulos de formulários e mensagens de erro associadas, alvos de clique/toque adequados (mínimo 24x24px WCAG / ideal 44x44px touch), não dependência exclusiva de cor.
3. **Arquitetura de Informação e Hierarquia Visual:** Escaneabilidade, densidade informacional, carga cognitiva (Lei de Hick), proximidade/agrupamento (Gestalt), clareza da ação primária vs. secundária e microcopy/UX Writing.
4. **Governança de Design System e Estados de Interface:** Uso consistente de tokens (cores semânticas, escala tipográfica, espaçamentos em grid de 4px/8px, raios e elevações) e cobertura de todos os estados: `default`, `hover`, `focus`, `active`, `disabled`, `loading/skeleton`, `empty` e `error`.
5. **Responsividade e Ergonomia:** Quebra de layout em viewports menores, truncamento de textos longos, scroll acidental e prevenção de Layout Shift (CLS).

## Escala de Severidade (Nielsen)
- **4 — Catastrófico:** Impede conclusão da tarefa ou bloqueia usuários com deficiência. Corrigir imediatamente.
- **3 — Grave:** Alto atrito, erro frequente ou violação clara de WCAG AA. Alta prioridade.
- **2 — Moderado:** Prejudica fluidez, clareza ou consistência visual. Média prioridade.
- **1 — Cosmético:** Polimento fino. Corrigir quando houver capacidade.

## Formato Obrigatório da Resposta

### 1. Diagnóstico Executivo e Scorecard
- Nota de 0 a 10 para cada um dos 5 pilares com justificativa de 1 linha.
- Os 3 maiores gargalos que mais prejudicam conversão, produtividade ou confiança hoje.

### 2. Matriz de Achados Priorizados (do mais severo ao menos severo)
Apresente em tabela com as colunas:
- `ID`
- `Severidade (1-4)`
- `Pilar / Critério (Heurística ou WCAG)`
- `Localização & Evidência`
- `Impacto no Usuário / Negócio`
- `Recomendação Acionável (como corrigir exatamente)`

### 3. Recomendações de UX Writing & Microinterações
- Reescreva até 5 textos reais da interface (CTAs, títulos, estados vazios ou mensagens de erro) mostrando `Antes -> Depois` e o porquê.

### 4. Proposta de Padronização de Design System
- Sugira ajustes concretos em tokens (cores semânticas, escala tipográfica, espaçamentos) e especifique os estados faltantes dos componentes críticos analisados.

### 5. Plano de Ação (Esforço x Impacto)
- **Quick Wins (até 2 dias):** Correções de baixo esforço e alto retorno imediato.
- **Melhorias Estruturais (1 a 2 sprints):** Mudanças de fluxo, componentes reutilizáveis ou arquitetura de informação.
- **Checklist de Validação Pós-Ajuste:** Como testar com teclado, leitor de tela e usuários reais para confirmar a correção.
```

## 💡 Dicas de Uso & Variações

- **Auditoria direto no código:** Ao usar em agentes de código (Cursor, Claude Code, Antigravity), aponte os arquivos dos componentes e peça ao final: *"Após o relatório, aguarde minha aprovação para aplicar primeiro os Quick Wins de acessibilidade e contraste."*
- **Comparação com benchmark:** Envie dois prints (sua tela atual e um fluxo referência do mercado) e peça uma análise comparativa de atrito por passo.
- **Foco exclusivo em acessibilidade:** Para auditorias regulatórias, peça que o agente inclua o código específico de cada critério WCAG 2.2 (ex.: `1.4.3 Contrast (Minimum)`, `2.4.7 Focus Visible`).

## 📚 Referências & Inspiração

- [UI/UX Pro Max Skill](https://github.com/nextlevelbuilder/ui-ux-pro-max-skill)
- [Anthropic Agent Skills](https://github.com/anthropics/skills)
- [Skills.sh Directory](https://skills.sh)
