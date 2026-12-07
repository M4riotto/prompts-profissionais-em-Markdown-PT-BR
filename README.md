# AI Prompts Vault

> Biblioteca aberta, organizada e pronta para uso de **prompts profissionais em Markdown (PT-BR)**, separados por categoria e integrados a **Agent Skills por referência direta via link** (sem precisar baixar arquivos de terceiros).

![Prompts](https://img.shields.io/badge/prompts-42-blue)
![Categorias](https://img.shields.io/badge/categorias-9-brightgreen)
![Idioma](https://img.shields.io/badge/idioma-PT--BR-yellow)
![Licença](https://img.shields.io/badge/licen%C3%A7a-MIT-lightgrey)

---

## Como usar este repositório

1. **Escolha uma categoria** na tabela abaixo e abra o arquivo `.md` do prompt desejado.
2. **Preencha as variáveis** listadas em `📋 Variáveis para Personalizar` (quando houver; vários prompts são plug-and-play).
3. **Copie o bloco `✨ Prompt`** e cole no seu LLM favorito (ChatGPT, Claude, Gemini) ou agente de código (Claude Code, Antigravity, Cursor, GitHub Copilot, Codex).
4. **(Opcional) Potencialize com Agent Skills por link:** cada prompt indica skills oficiais via URL direta — consulte o **[Catálogo de Agent Skills](./skills/README.md)** para usar ou instalar sob demanda com `npx skills add <owner/repo>`.

> **Privacidade & Segurança:** todos os prompts deste acervo são genéricos e livres de dados sensíveis. Antes de enviar contextos da sua empresa ou projetos privados para ferramentas de IA, remova sempre chaves de API, senhas e dados pessoais.

---

## 📂 Categorias Disponíveis

| Pasta | Foco | Prompts |
| :--- | :--- | :---: |
| [`codigo/`](./codigo) | Auditoria, arquitetura (ADR), code review, debugging, refatoração SOLID, TDD e docs | 7 |
| [`edicao-e-video/`](./edicao-e-video) | Vídeo 9:16 por código (HyperFrames/FFmpeg), trailers, animação 3D (Three.js), Remotion e capas | 5 |
| [`sistemas-e-suporte/`](./sistemas-e-suporte) | Diagnóstico Windows (somente leitura), Linux/Docker, segurança de ambiente dev e backups | 4 |
| [`criacao-de-conteudo/`](./criacao-de-conteudo) | Calendário editorial, carrosséis, landing pages, artigos/threads e newsletters | 5 |
| [`roteirista/`](./roteirista) | Roteiros para YouTube, Reels/TikTok/Shorts, VSL, documentários curtos e podcasts | 5 |
| [`mentor-e-carreira/`](./mentor-e-carreira) | Mentor socrático, simulador de entrevistas, currículo/LinkedIn/portfólio e plano de carreira | 4 |
| [`cursos-e-estudos/`](./cursos-e-estudos) | Arquitetura de cursos, tutor Feynman, exercícios/flashcards e síntese crítica de livros | 4 |
| [`design-e-produto/`](./design-e-produto) | PRD e discovery, auditoria UI/UX & design system, pesquisa JTBD e pitch decks | 4 |
| [`produtividade-e-negocios/`](./produtividade-e-negocios) | Meta-prompt (engenheiro de prompts), síntese de reuniões, OKRs e análise de concorrência | 4 |
| [`skills/`](./skills/README.md) | **Catálogo curado de Agent Skills por link** + repositórios de engenharia de prompts | Guia |

---

## 📑 Índice Completo de Prompts

### 💻 Código & Engenharia de Software (`codigo/`)
- [Auditoria Completa de Projeto (Somente Leitura)](./codigo/auditoria-completa-de-projeto.md)
- [Code Review Sênior de Pull Request](./codigo/code-review-senior-pull-request.md)
- [Arquitetura de Sistema e ADR (Architecture Decision Record)](./codigo/arquitetura-de-sistema-e-adr.md)
- [Debugging Sistemático e Análise de Causa Raiz](./codigo/debugging-sistematico-causa-raiz.md)
- [Refatoração de Código Legado com SOLID e Clean Code](./codigo/refatoracao-codigo-legado-solid.md)
- [Estratégia de Testes Automatizados e TDD](./codigo/estrategia-testes-automatizados-tdd.md)
- [Documentação Técnica, README Profissional e Referência de API](./codigo/documentacao-tecnica-readme-api.md)

### 🎬 Edição & Vídeo Programático (`edicao-e-video/`)
- [Pipeline Autônomo de Edição de Vídeo Vertical 9:16 por Código](./edicao-e-video/pipeline-reel-vertical-por-codigo.md)
- [Trailer Cinematográfico de Lançamento 100% por Código](./edicao-e-video/trailer-cinematografico-por-codigo.md)
- [Curta de Animação 3D Determinística (Three.js + HyperFrames)](./edicao-e-video/curta-animacao-3d-threejs-hyperframes.md)
- [Vídeo Programático em React com Remotion](./edicao-e-video/video-programatico-remotion-react.md)
- [Direção Visual de Thumbnails e Capas de Alto CTR](./edicao-e-video/direcao-visual-thumbnails-e-capas.md)

### 🛠️ Sistemas & Suporte Técnico (`sistemas-e-suporte/`)
- [Diagnóstico Completo de Performance no Windows (Somente Leitura)](./sistemas-e-suporte/diagnostico-performance-windows-somente-leitura.md)
- [Diagnóstico de Servidor Linux e Containers Docker (Somente Leitura)](./sistemas-e-suporte/diagnostico-servidor-linux-docker.md)
- [Auditoria de Segurança de Ambiente de Desenvolvimento](./sistemas-e-suporte/auditoria-seguranca-ambiente-dev.md)
- [Automação de Backups e Rotina de Manutenção Preventiva](./sistemas-e-suporte/automacao-backup-e-rotina-manutencao.md)

### ✍️ Criação de Conteúdo & Copywriting (`criacao-de-conteudo/`)
- [Estratégia de Conteúdo Editorial para 30 Dias](./criacao-de-conteudo/estrategia-conteudo-editorial-30-dias.md)
- [Carrossel de Alta Retenção para Redes Sociais](./criacao-de-conteudo/carrossel-alta-retencao-redes-sociais.md)
- [Copywriting de Landing Page de Alta Conversão](./criacao-de-conteudo/copywriting-landing-page-alta-conversao.md)
- [Artigo Técnico Profundo e Thread Viral](./criacao-de-conteudo/artigo-tecnico-e-thread-viral.md)
- [Newsletter Semanal de Curadoria e Análise](./criacao-de-conteudo/newsletter-semanal-curadoria.md)

### 🎥 Roteirista (`roteirista/`)
- [Roteiro para YouTube de Alta Retenção](./roteirista/roteiro-youtube-alta-retencao.md)
- [Roteiro para Reels, TikTok e Shorts Virais](./roteirista/roteiro-reels-tiktok-shorts-viral.md)
- [Roteiro de VSL (Video Sales Letter)](./roteirista/roteiro-vsl-video-de-vendas.md)
- [Roteiro de Documentário Curto e Storytelling](./roteirista/roteiro-documentario-curto-storytelling.md)
- [Roteiro e Pauta de Podcast e Entrevista](./roteirista/roteiro-podcast-e-entrevista.md)

### 🧭 Mentor & Carreira (`mentor-e-carreira/`)
- [Mentor Técnico Socrático](./mentor-e-carreira/mentor-tecnico-socratico.md)
- [Simulador de Entrevista Técnica e Comportamental (STAR)](./mentor-e-carreira/simulador-entrevista-tecnica-e-comportamental.md)
- [Otimização de Currículo, LinkedIn e Portfólio](./mentor-e-carreira/otimizacao-curriculo-linkedin-portfolio.md)
- [Plano de Carreira e Framework de Tomada de Decisão](./mentor-e-carreira/plano-de-carreira-e-tomada-de-decisao.md)

### 🎓 Cursos & Estudos (`cursos-e-estudos/`)
- [Arquiteto de Curso Completo (Ementa, Módulos e Aulas)](./cursos-e-estudos/arquiteto-de-curso-completo.md)
- [Tutor Feynman e Aprendizado Acelerado](./cursos-e-estudos/tutor-feynman-aprendizado-acelerado.md)
- [Gerador de Exercícios Práticos, Projetos e Flashcards](./cursos-e-estudos/gerador-exercicios-projetos-e-flashcards.md)
- [Síntese Crítica de Livros, Papers e Artigos](./cursos-e-estudos/sintese-critica-de-livros-e-artigos.md)

### 🎨 Design & Produto (`design-e-produto/`)
- [PRD e Discovery de Produto](./design-e-produto/prd-e-discovery-de-produto.md)
- [Auditoria UI/UX e Design System (Nielsen + WCAG)](./design-e-produto/auditoria-ui-ux-e-design-system.md)
- [Pesquisa de Usuários, Personas e Jobs-to-be-Done (JTBD)](./design-e-produto/pesquisa-de-usuarios-personas-jtbd.md)
- [Pitch Deck e Proposta Comercial Consultiva](./design-e-produto/pitch-deck-e-proposta-comercial.md)

### 📈 Produtividade & Negócios (`produtividade-e-negocios/`)
- [Engenheiro de Prompts (Meta-Prompt)](./produtividade-e-negocios/engenheiro-de-prompts-meta-prompt.md)
- [Síntese Executiva de Reuniões e Plano de Ação](./produtividade-e-negocios/sintese-reunioes-e-plano-de-acao.md)
- [Planejamento Trimestral com OKRs](./produtividade-e-negocios/planejamento-trimestral-okrs.md)
- [Análise de Concorrência e Posicionamento Estratégico](./produtividade-e-negocios/analise-concorrencia-e-posicionamento.md)

---

## 🔗 Agent Skills por Link

Todos os prompts que se beneficiam de workflows especializados trazem links diretos para repositórios públicos de skills — sem duplicar código de terceiros neste repositório. Veja a lista organizada em **[`skills/README.md`](./skills/README.md)**, incluindo:

- [skills.sh](https://skills.sh) · [VoltAgent/awesome-agent-skills](https://github.com/VoltAgent/awesome-agent-skills)
- [anthropics/skills](https://github.com/anthropics/skills) · [vercel-labs/agent-skills](https://github.com/vercel-labs/agent-skills) · [obra/superpowers](https://github.com/obra/superpowers)
- [heygen-com/hyperframes](https://github.com/heygen-com/hyperframes) · [remotion-dev/skills](https://github.com/remotion-dev/skills) · [nextlevelbuilder/ui-ux-pro-max-skill](https://github.com/nextlevelbuilder/ui-ux-pro-max-skill)

---

## 🤝 Como Contribuir

Quer adicionar ou aprimorar um prompt? Confira o modelo padrão em [`TEMPLATE-PROMPT.md`](./TEMPLATE-PROMPT.md) e as orientações em [`CONTRIBUTING.md`](./CONTRIBUTING.md).

## 📄 Licença

Distribuído sob a licença **MIT**. Consulte [`LICENSE`](./LICENSE) para mais detalhes.
