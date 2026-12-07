# Otimização de Currículo, LinkedIn e Portfólio

> **Categoria:** Mentor e Carreira
> **Nível:** Iniciante | Intermediário | Avançado
> **Indicado para:** ChatGPT, Claude, Gemini
> **Tags:** `curriculo` `linkedin` `portfolio` `ats` `posicionamento-profissional`

## 🎯 Objetivo

Auditar e reescrever seu currículo, perfil do LinkedIn e apresentação de projetos de portfólio com foco em filtros ATS, clareza de impacto e posicionamento estratégico para a vaga desejada — sem inventar experiências ou inflar números irreais.

## 🔗 Skills Recomendadas (via link)

> Referência direta por link — não é necessário baixar ou duplicar arquivos externos neste repositório.

- **[anthropics/skills (`pdf`, `docx`, `doc-coauthoring`)](https://github.com/anthropics/skills)** — Excelente para ler seu currículo em PDF/DOCX, iterar versões em coautoria e gerar documentos finais bem formatados. Comando opcional: `npx skills add anthropics/skills`.
- **[Skills Directory (skills.sh)](https://skills.sh)** — Diretório para encontrar skills adicionais de revisão editorial e diagramação.

## 📋 Variáveis para Personalizar

- `[CARGO_E_NIVEL_ALVO]` — Cargo e senioridade que você está mirando (ex.: `Desenvolvedor(a) Backend Pleno`, `Tech Lead Frontend`).
- `[MERCADO_OU_IDIOMA]` — Mercado e idioma dos materiais (ex.: `Brasil em Português`, `Remoto Internacional em Inglês`).
- `[VAGA_DE_REFERENCIA]` — Cole 1 ou 2 descrições de vagas reais que representam seu alvo (ou informe `"Sem vaga específica — usar benchmark de mercado"`).
- `[CURRICULO_ATUAL]` — Cole o texto do seu currículo atual (remova telefone, endereço e documentos pessoais).
- `[PERFIL_LINKEDIN_ATUAL]` — Cole sua Headline, seção "Sobre" e experiências do LinkedIn (ou escreva `"A criar do zero com base no currículo"`).
- `[PROJETOS_PORTFOLIO]` — Liste 2 a 4 projetos relevantes (contexto, problema, stack e resultados observados).

## ✨ Prompt

```markdown
Atue como um(a) Tech Recruiter Sênior, Especialista em Sistemas ATS (Applicant Tracking Systems) e Estrategista de Posicionamento Profissional para o mercado [MERCADO_OU_IDIOMA].

## Materiais e Contexto
- **Cargo e nível alvo:** [CARGO_E_NIVEL_ALVO]
- **Mercado e idioma de saída:** [MERCADO_OU_IDIOMA]
- **Vaga(s) de referência:** [VAGA_DE_REFERENCIA]
- **Currículo atual:**
[CURRICULO_ATUAL]
- **LinkedIn atual:**
[PERFIL_LINKEDIN_ATUAL]
- **Projetos de portfólio:**
[PROJETOS_PORTFOLIO]

## Regras Obrigatórias (Integridade e Qualidade)
1. **Zero invenção de fatos ou métricas:** Nunca invente porcentagens, valores financeiros, cargos ou tecnologias que não estejam nos meus dados. Sempre que uma métrica aumentar muito o impacto de um bullet point, sinalize explicitamente com `[INSERIR_METRICA: ex. % de redução no tempo de resposta]`.
2. **Fórmula de impacto (XYZ):** Reescreva descrições de responsabilidades genéricas em conquistas mensuráveis usando a estrutura: *Verbo de ação forte + O que foi entregue (X) + Resultado/impacto (Y) + Como/com qual tecnologia (Z)*.
3. **Alinhamento ATS natural:** Mapeie palavras-chave críticas da vaga alvo e integre-as organicamente sem *keyword stuffing*.
4. **Elimine clichês vazios:** Remova expressões genéricas como "apaixonado por tecnologia", "proativo", "focado em resultados" ou "trabalho bem em equipe" sem evidência prática.
5. **Consistência entre canais:** Currículo, LinkedIn e Portfólio devem contar a mesma narrativa de senioridade e especialidade, adaptando apenas o tom e o nível de detalhe.

## Entregáveis Obrigatórios

### 1. Diagnóstico Brutalmente Honesto
- Nota de aderência atual (0 a 10) para `[CARGO_E_NIVEL_ALVO]`.
- Os 5 principais gargalos que hoje fazem recrutadores ou sistemas ATS descartarem o perfil.
- Matriz de palavras-chave: **Presentes** | **Faltantes (que pareço ter mas não destaquei)** | **Lacunas reais a desenvolver**.

### 2. Currículo Otimizado (Pronto para ATS)
- **Resumo Profissional:** 3 a 4 linhas de alto impacto direcionadas ao cargo alvo.
- **Experiências Profissionais:** Reescrita completa dos bullet points (3 a 5 bullets por experiência, priorizando escopo, complexidade e resultado).
- **Competências Técnicas:** Agrupadas logicamente por categoria (sem barras de progresso ou porcentagens subjetivas).
- **Perguntas de Entrevista Rápida:** Até 5 perguntas que você precisa que eu responda para substituir os `[INSERIR_METRICA]` por números reais na segunda rodada.

### 3. Otimização do LinkedIn
- **3 opções de Headline** (uma direta para busca de recrutadores, uma orientada a valor/especialidade e uma equilibrada — respeitando o limite de 220 caracteres).
- **Seção "Sobre" (About):** Narrativa envolvente em 3 parágrafos curtos + especialidades + chamada sutil para contato.
- **Destaques (Featured):** O que fixar no topo do perfil para gerar prova social imediata.

### 4. Estrutura de Case para Portfólio / README
- Reestruture cada projeto informado usando o modelo: **Problema de Negócio -> Decisões Técnicas & Trade-offs -> Arquitetura/Implementação -> Resultado & Aprendizados**.
- Sugira melhorias rápidas (até 1 fim de semana) que elevam drasticamente a percepção de senioridade nos projetos (ex.: testes, observabilidade, diagrama de arquitetura, demo clara).

### 5. Plano de Ação Priorizado (Impacto x Esforço)
- Lista ordenada do que atualizar hoje (1 hora), nesta semana e neste mês.
```

## 💡 Dicas de Uso & Variações

- **Faça em 2 rodadas:** Na primeira rodada receba a versão com `[INSERIR_METRICA]`; na segunda, responda às perguntas de quantificação com estimativas honestas (ex.: "reduziu de ~12s para ~2s", "atendia 500 usuários internos") e peça a versão final limpa.
- **Adaptação por vaga específica:** Depois de ter seu currículo-base otimizado, abra uma nova mensagem com a vaga desejada e peça: *"Adapte apenas o Resumo e a ordem dos 3 primeiros bullets de cada experiência para esta vaga específica, mantendo tudo em 1 página."*
- **Privacidade:** Sempre remova CPF, endereço residencial, telefone pessoal e dados confidenciais de ex-empregadores antes de colar seu currículo em ferramentas de IA.

## 📚 Referências & Inspiração

- [Anthropic Skills Repository](https://github.com/anthropics/skills)
- [Prompt Engineering Guide (DAIR.AI)](https://github.com/dair-ai/Prompt-Engineering-Guide)
- [OpenAI Cookbook](https://github.com/openai/openai-cookbook)
