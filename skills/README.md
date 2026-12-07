# Catálogo de Agent Skills (Referência por Link)

> **Filosofia deste diretório:** em vez de copiar ou duplicar arquivos `SKILL.md` de terceiros dentro deste repositório, mantemos **referências diretas por link** aos repositórios oficiais e registros públicos. Assim você sempre consulta a versão mais atualizada da skill, respeita licenças e evita bloat no repositório.

---

## O que são Agent Skills?

**Agent Skills** são pacotes abertos e modulares de instruções (`SKILL.md`), scripts e referências usados por agentes de IA modernos (como **Claude Code**, **Antigravity**, **Cursor**, **GitHub Copilot**, **Codex** e **Windsurf**). Elas são carregadas sob demanda apenas quando a tarefa precisa daquele conhecimento especializado.

### Como usar sem baixar nada neste repo

Você tem duas formas práticas:

1. **Via referência direta no prompt:** cole o link do repositório ou do `SKILL.md` oficial junto ao prompt para agentes com acesso à web/documentação.
2. **Via CLI oficial (`skills.sh`) direto no projeto onde vai executar a tarefa:**
   ```bash
   # Buscar skills por tema
   npx skills find <tema>

   # Adicionar uma skill sob demanda no seu projeto
   npx skills add <owner/repo>
   ```

---

## 🧭 Diretórios e Registros Centrais

| Recurso | Link Oficial | Descrição |
| :--- | :--- | :--- |
| **skills.sh** | [skills.sh](https://skills.sh) | Registro central, ranking e CLI (`npx skills`) para descobrir e instalar skills abertas em múltiplos agentes. |
| **Awesome Agent Skills** | [VoltAgent/awesome-agent-skills](https://github.com/VoltAgent/awesome-agent-skills) | Curadoria comunitária com centenas de skills oficiais e da comunidade (frameworks, cloud, bancos de dados, testes). |

---

## 💻 Código, Arquitetura & Engenharia

| Skill / Coleção | Link Oficial | Instalação Opcional | Quando Usar |
| :--- | :--- | :--- | :--- |
| **Superpowers** | [obra/superpowers](https://github.com/obra/superpowers) | `npx skills add obra/superpowers` | Fluxo disciplinado de especificação, planejamento, TDD (Red-Green-Refactor), debugging e code review. |
| **Vercel Agent Skills** | [vercel-labs/agent-skills](https://github.com/vercel-labs/agent-skills) | `npx skills add vercel-labs/agent-skills` | Boas práticas modernas para React, Next.js, performance web e arquitetura frontend/fullstack. |
| **Anthropic Skills (Dev)** | [anthropics/skills](https://github.com/anthropics/skills) | `npx skills add anthropics/skills` | Inclui `mcp-builder`, `webapp-testing` e `skill-creator` para construir servidores MCP, testar apps web e criar novas skills. |

---

## 🎬 Vídeo Programático, Motion Design & Arte por Código

| Skill / Coleção | Link Oficial | Instalação Opcional | Quando Usar |
| :--- | :--- | :--- | :--- |
| **HyperFrames** | [heygen-com/hyperframes](https://github.com/heygen-com/hyperframes) | `npx skills add heygen-com/hyperframes` | Produção de vídeos 100% em HTML/CSS/GSAP/WebGL (`/hyperframes`, `/hyperframes-cli`, `/media-use`, `/reverse-any-video`). |
| **Remotion Skills** | [remotion-dev/skills](https://github.com/remotion-dev/skills) | `npx skills add remotion-dev/skills` | Criação de vídeos programáticos em React com Remotion (animações, legendas, áudio e composição). |
| **Anthropic Skills (Criativo)** | [anthropics/skills](https://github.com/anthropics/skills) | `npx skills add anthropics/skills` | Inclui `canvas-design`, `algorithmic-art` e `theme-factory` para peças visuais e arte generativa. |

---

## 🎨 UI/UX, Frontend & Design Systems

| Skill / Coleção | Link Oficial | Instalação Opcional | Quando Usar |
| :--- | :--- | :--- | :--- |
| **UI/UX Pro Max** | [nextlevelbuilder/ui-ux-pro-max-skill](https://github.com/nextlevelbuilder/ui-ux-pro-max-skill) | `npx skills add nextlevelbuilder/ui-ux-pro-max-skill` | Inteligência de design system com estilos, paletas, pares tipográficos, acessibilidade e anti-padrões. |
| **Frontend Design (Anthropic)** | [anthropics/skills](https://github.com/anthropics/skills) | `npx skills add anthropics/skills` | Skill `frontend-design` focada em interfaces autorais e acabamento de produção sem estética genérica de IA. |

---

## 📄 Documentos, Apresentações, Escrita & Negócios

| Skill / Coleção | Link Oficial | Instalação Opcional | Quando Usar |
| :--- | :--- | :--- | :--- |
| **Anthropic Skills (Docs & Enterprise)** | [anthropics/skills](https://github.com/anthropics/skills) | `npx skills add anthropics/skills` | Skills `pdf`, `docx`, `pptx`, `xlsx`, `doc-coauthoring`, `brand-guidelines` e `internal-comms` para documentos executivos, apresentações e planilhas. |

---

## 📚 Repositórios de Referência em Engenharia de Prompts

Além de Agent Skills, estes repositórios públicos são excelentes referências complementares para estudar técnicas avançadas:

- **[dair-ai/Prompt-Engineering-Guide](https://github.com/dair-ai/Prompt-Engineering-Guide)** — Guia aberto de referência com técnicas como Chain-of-Thought, ReAct, RAG e avaliações.
- **[anthropics/prompt-eng-interactive-tutorial](https://github.com/anthropics/prompt-eng-interactive-tutorial)** — Tutorial prático interativo sobre estruturação clara, tags XML e exemplos few-shot.
- **[openai/openai-cookbook](https://github.com/openai/openai-cookbook)** — Receitas práticas para saídas estruturadas, avaliações e padrões de agentes.
- **[f/awesome-chatgpt-prompts](https://github.com/f/awesome-chatgpt-prompts)** — Maior acervo comunitário de personas e casos de uso.
- **[promptslab/Awesome-Prompt-Engineering](https://github.com/promptslab/Awesome-Prompt-Engineering)** — Hub curado de ferramentas, papers e frameworks de prompting.
- **[x1xhlol/system-prompts-and-models-of-ai-tools](https://github.com/x1xhlol/system-prompts-and-models-of-ai-tools)** — Arquivo de estudo de system prompts e arquiteturas de ferramentas modernas de IA.
