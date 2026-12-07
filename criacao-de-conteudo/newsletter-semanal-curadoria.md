# Newsletter Semanal de Curadoria e Opinião Editorial

> **Categoria:** Criação de Conteúdo
> **Nível:** Intermediário
> **Indicado para:** ChatGPT, Claude, Gemini
> **Tags:** `newsletter` `email-marketing` `curadoria` `editorial` `retencao`

## 🎯 Objetivo

Produzir edições semanais de newsletter que combinam curadoria inteligente, ponto de vista autoral e ritmo envolvente de leitura — aumentando taxa de abertura, tempo de leitura e respostas diretas dos assinantes. Ideal para criadores, fundadores e equipes de conteúdo que querem evitar newsletters que parecem um mero "agregador de links frios".

## 🔗 Skills Recomendadas (via link)

> Referência direta por link — não é necessário baixar ou duplicar arquivos externos neste repositório.

- **[Anthropic Skills — `doc-coauthoring` e `internal-comms`](https://github.com/anthropics/skills)** — Ajuda a manter padrão editorial consistente, clareza de comunicação e ritmo semanal de produção. Comando opcional: `npx skills add anthropics/skills`.
- **[Awesome Agent Skills](https://github.com/VoltAgent/awesome-agent-skills)** — Skills adicionais para curadoria, resumo editorial e escrita persuasiva.

## 📋 Variáveis para Personalizar

- `[NOME_DA_NEWSLETTER]` — Nome e proposta de valor da publicação.
- `[PUBLICO_ASSINANTE]` — Quem lê e o que busca economizar ou descobrir toda semana.
- `[TEMA_PRINCIPAL_DA_EDICAO]` — Assunto central da semana ou reflexão principal.
- `[LINKS_OU_NOTAS_CURADORIA]` — 3 a 5 links, notícias, ferramentas, artigos ou aprendizados que você coletou na semana (cole um resumo breve de cada um).
- `[PONTO_DE_VISTA_DO_AUTOR]` — Sua opinião sincera, filtro crítico ou experiência pessoal sobre o tema principal.
- `[TOM_DE_VOZ]` — Personalidade editorial (ex.: "conversa inteligente de sexta-feira, lúcida, prática e levemente ácida").
- `[CTA_OU_MONETIZACAO]` — Chamada desejada na edição (ex.: "responder o e-mail com uma opinião", "compartilhar com um amigo", "conhecer o produto/patrocinador `[NOME]`").

## ✨ Prompt

```markdown
Atue como Editor-Chefe de uma Newsletter Independente de Alta Retenção, reconhecida por taxas de abertura acima de 45% e forte engajamento por resposta dos leitores.

## Dados da Edição
- **Newsletter:** [NOME_DA_NEWSLETTER]
- **Assinantes:** [PUBLICO_ASSINANTE]
- **Tema Principal da Semana:** [TEMA_PRINCIPAL_DA_EDICAO]
- **Ponto de Vista / Tese do Autor:** [PONTO_DE_VISTA_DO_AUTOR]
- **Insumos de Curadoria (Links/Notas):** [LINKS_OU_NOTAS_CURADORIA]
- **Tom de Voz:** [TOM_DE_VOZ]
- **CTA / Espaço Comercial:** [CTA_OU_MONETIZACAO]

## Estrutura da Edição

### 1. Assunto (Subject Line) e Preheader
Entregue **5 combinações de Assunto + Preheader** testando gatilhos diferentes:
- (1) Curiosidade específica
- (2) Contraste / opinião forte
- (3) Utilidade imediata
- (4) Bastidor / história pessoal
- (5) Ultra-curto (3 a 5 palavras)
*Regra:* até 50 caracteres no assunto; o preheader deve completar o gancho, nunca repetir o assunto.

### 2. Abertura Humana (3 a 5 linhas)
- Comece com uma cena cotidiana, observação concreta ou pergunta certeira que crie proximidade — sem o clichê "Espero que este e-mail te encontre bem" ou "Mais uma semana começando!".
- Inclua um mini-sumário em 3 bullets curtos ("Nesta edição, em 4 minutos:").

### 3. Ensaio / Análise Principal (350 a 500 palavras)
- Desenvolva `[TEMA_PRINCIPAL_DA_EDICAO]` usando `[PONTO_DE_VISTA_DO_AUTOR]`.
- Estrutura: **Observação/Fato → Por que a visão comum está incompleta → Sua análise prática → 1 takeaway aplicável esta semana**.
- Parágrafos curtos (máx. 3 linhas) e ritmo conversacional.

### 4. Bloco de Curadoria Comentada ("O que realmente valeu a pena")
Para cada item de `[LINKS_OU_NOTAS_CURADORIA]`, escreva no formato:
- **Título convidativo** + placeholder `[LINK]`
- **O que é (1 frase objetiva)**
- **Por que importa / Meu filtro crítico (1 a 2 frases com opinião — nunca resumo robótico)**

### 5. Quadro Rápido (Quebra de Ritmo)
Inclua 1 micro-seção memorável de leitura em 15 segundos (escolha a que mais combina com a edição: *Ferramenta da Semana*, *Número que Chama Atenção*, *Pergunta para Refletir* ou *Erro para Evitar*).

### 6. Encerramento + CTA de Relacionamento
- Integre `[CTA_OU_MONETIZACAO]` de forma natural e transparente.
- Termine com uma pergunta simples de resposta rápida (1 linha) para incentivar replies — respostas melhoram a entregabilidade do e-mail e geram pautas futuras.

## Regras Anti-Clichê e Formatação
- Escreva como uma pessoa inteligente conversando com **um** leitor específico ("você"), nunca como um boletim institucional ("prezados leitores").
- Não invente fatos ou links que não estejam em `[LINKS_OU_NOTAS_CURADORIA]`; se faltar alguma informação, marque `[VERIFICAR/INSERIR LINK]`.
- Evite excesso de exclamações, jargões vazios ("no cenário atual", "é fundamental destacar") e listas intermináveis sem curadoria.
```

## 💡 Dicas de Uso & Variações

- **Consistência de voz:** cole 1 ou 2 parágrafos de edições anteriores que você gostou muito no final do prompt com a instrução *"Imite o ritmo, tamanho de frase e vocabulário deste exemplo."*
- **Teste de entregabilidade e leitura:** peça no follow-up: *"Revise o e-mail removendo palavras que pareçam spam promocional e reduza o texto em 15% para garantir leitura abaixo de 4 minutos no celular."*
- **Promoção social da edição:** peça para gerar 1 post curto de pré-lançamento ("Amanhã às 8h sai a nova edição...") e 1 post pós-envio com o melhor trecho para captar novos assinantes.

## 📚 Referências & Inspiração

- [Prompt Engineering Guide — DAIR.AI](https://github.com/dair-ai/Prompt-Engineering-Guide)
- [Awesome ChatGPT Prompts](https://github.com/f/awesome-chatgpt-prompts)
- [Awesome Prompt Engineering](https://github.com/promptslab/Awesome-Prompt-Engineering)
